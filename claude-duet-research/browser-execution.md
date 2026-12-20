# Cloud computer and browser execution

## What is known

This is the best-documented part of Duet, mainly from the safety page (S-02) and the saved-logins article (S-03).

| ID | Finding | Label | Evidence | Confidence |
|---|---|---|---|---|
| BX-1 | Duet works on its own cloud computer and keeps working after every client closes. | OBSERVED | F-050 | High |
| BX-2 | The browser has its own dedicated cloud VM, separate from the model and from the agent's other cloud computers. | OBSERVED | F-051 | High |
| BX-3 | The agent drives the browser only through a fixed command set (open, click, type). Site code and cookies stay on the browser machine; cookies can't be read via commands. The agent gets page text, screenshots if used, and downloads. | OBSERVED | F-052 | High |
| BX-4 | Browser requests use a distinct User-Agent; IPs are published; sites can opt to block. | OBSERVED | F-053 | High |
| BX-5 | User can watch, take control, hand back. Agent sees nothing during user control; sees unsubmitted form text after; window closed if never handed back. | OBSERVED | F-054 | High |
| BX-6 | Password/card/code fields are hidden from the agent (best effort). | OBSERVED | F-055 | High |
| BX-7 | Sign-in state persists up to 7 days after last use, shared across Duet chats and tasks. Deleting a Claude chat clears only that chat's browser. | OBSERVED | F-056 | High |
| BX-8 | Passwords reach the browser encrypted with a single-use key that exists only on the browser machine; 1Password credentials go straight to the browser. | OBSERVED | F-062, F-063 | High |
| BX-9 | Connected-app tokens never enter the agent's machine; a proxy outside it substitutes placeholders at request time. | OBSERVED | F-061, P-001 | High |
| BX-10 | Duet has one persistent browser profile per user (cookie jar), separate from per-chat browsers in the regular Claude app. | INFERRED | BX-7 | High |
| BX-11 | The browser VM is a long-lived *profile* with short-lived *compute*: the 7-day sign-in persistence across tasks is easier to get by persisting the profile and starting VMs on demand than by keeping VMs up for days. | INFERRED | BX-7, cost reasoning | Medium |
| BX-12 | Managed Agents sandboxes are checkpointed when idle and kept 30 days; Duet's cloud computer may use the same mechanism. | INFERRED | P-004 | Low-medium |

**Unknowns:** VM technology, OS, browser engine, live-view transport, whether screenshots or accessibility trees drive the agent, resource limits, download scanning, VM lifetime, egress policy for the browser, where downloads go.

## Proposed design (PROPOSED)

### Two kinds of execution environment

| | Sandbox (cloud computer) | Browser VM |
|---|---|---|
| Purpose | Run Python/shell, transform files, build artifacts | Browse websites as the user |
| Agent interface | `exec`, `read_file`, `write_file`, `list_dir` tools | Fixed browser command set |
| Network egress | Allowlist via egress proxy (package mirrors, connector APIs with placeholder substitution) | Open internet, via a dedicated egress with published IPs; internal ranges blocked |
| Credentials | Placeholders only | Site cookies in profile; passwords injected from secure form |
| Persistence | Workspace volume per task; snapshot on idle | Profile volume per user (cookies, local storage), 7-day sign-in TTL |
| Isolation | Firecracker microVM per task | Firecracker microVM per user session |

Keeping them separate (BX-2) means code the agent writes can't read cookies, and a malicious site can't reach the agent's workspace.

### Diagram: browser execution infrastructure

```mermaid
flowchart TB
  subgraph Control["Control plane"]
    TG["Tool gateway"]
    CCP["Compute control plane<br/>(scheduler, leases, quotas)"]
    LVG["Live-view gateway<br/>(WebSocket, auth tokens)"]
    SF["Secure form service"]
  end

  subgraph Host["VM host (bare metal / nested-virt node)"]
    FC1["Firecracker microVM<br/>browser-agent + Chromium<br/>(user A session)"]
    FC2["Firecracker microVM<br/>sandbox (task T1)"]
    JAIL["jailer + cgroups<br/>seccomp"]
  end

  subgraph Storage
    PROF[("Profile volumes<br/>encrypted, per user")]
    WS[("Workspace snapshots")]
    DL[("Download quarantine<br/>bucket")]
  end

  subgraph Net["Network"]
    BEG["Browser egress<br/>(NAT, published IPs,<br/>block RFC1918/metadata,<br/>UA tag)"]
    PROXY["Credential egress proxy<br/>(placeholder substitution)"]
  end

  TG -- "browser.command" --> CCP
  CCP -- "vsock RPC" --> FC1
  CCP -- "vsock RPC" --> FC2
  FC1 -- "screencast" --> LVG
  LVG <-- "user input (lease holder only)" --> Client["Client live view"]
  SF -- "ciphertext" --> FC1
  FC1 --> BEG --> Internet["Websites"]
  FC2 --> PROXY --> APIs["Allowed APIs"]
  FC1 <--> PROF
  FC2 <--> WS
  FC1 -- "downloads" --> DL
  JAIL --- FC1 & FC2
```

### Compute control plane

Responsibilities:

1. **Provisioning:** keep a warm pool of booted microVMs per host (snapshot-restored Firecracker boots in ~150–300 ms); assign on request; attach the user's profile volume (browser) or task workspace (sandbox).
2. **Leases:** every VM has a lease owned by a task (sandbox) or user (browser). Heartbeat every 10 s from the owning workflow activity; lease expiry → snapshot and stop.
3. **Quotas:** per user max 1 browser VM and 3 sandbox VMs concurrently (configurable per plan); global capacity admission control.
4. **Command relay:** commands arrive over mTLS from the tool gateway, are forwarded over vsock to an in-VM agent (`browser-agent`, `sandbox-agent`). No inbound network into VMs.
5. **Teardown:** on task end; idle browser VMs stop after 10 min idle (profile persists).

### Browser command set

The agent never gets raw CDP. The in-VM `browser-agent` exposes a fixed API (BX-3):

| Command | Returns |
|---|---|
| `open(url)` | Page summary |
| `snapshot(mode="a11y"|"text"|"screenshot")` | Accessibility tree with element refs, extracted text, or a screenshot with password/card fields masked |
| `click(ref)` / `click_xy(x, y)` | New snapshot diff |
| `type(ref, text)` | Rejected on `input[type=password]`, card, OTP fields (detected by type, autocomplete attrs, heuristics) |
| `select(ref, value)`, `scroll`, `back`, `wait_for(text|ref)` | Status |
| `download(ref)` | Download handle (file goes to quarantine) |
| `request_credential(site)` | Starts secure form or password manager flow |
| `request_takeover(reason)` | Asks user to take control (CAPTCHAs, 2FA, payment) |

Masking happens in the VM before any pixels or text leave it. The agent cannot run JavaScript in the page, read cookies, or open `chrome://` / `file://` URLs.

### Python execution (sandbox)

- Image: minimal Linux, Python 3.12, common data/doc libraries (pandas, openpyxl, python-docx, python-pptx, reportlab, matplotlib), LibreOffice headless for conversions.
- Limits: 2 vCPU, 4 GB RAM, 10 GB disk per task (plan-dependent), 30 min per `exec` call, no GPU.
- Egress: package mirror + connector APIs through the credential proxy only.
- Files the agent wants to keep are written to `/outputs`; the artifact service ingests them (see "Artifact generation").

### Session persistence and disconnects

Nothing in the execution plane depends on the client:

1. The task runs in a Temporal workflow on servers; the workflow holds the VM lease.
2. Clients only subscribe to streams. Closing the app drops the stream, not the task.
3. Live view is optional; screencast stops when no viewer is connected (saves bandwidth), and resumes on reconnect.
4. If the user had control and disconnects, the lease times out after 5 min: the browser window is closed and a new one opened from the profile before the agent continues (matches BX-5).

### Takeover protocol

1. User calls `take-control` → control plane sets `controller=user`, pauses agent commands (they queue or fail with `user_in_control`), stops sending screenshots/text to the agent, issues input lease (5 min, renewable by activity).
2. Live-view gateway forwards input from the lease holder only.
3. `hand-back` → `controller=agent`; agent's next `snapshot` sees the current page (including unsubmitted fields, BX-5). UI warns: "Submit or clear forms before handing back."
4. Every control change is an audit event.

### Credential handling in the browser

| Mechanism | Flow |
|---|---|
| Secure password form | VM generates ephemeral key pair → public key to secure-form service → client iframe encrypts → ciphertext to VM → VM decrypts, types into the field via CDP `Input.insertText`, wipes key. Control plane and model see only `credential_entered: true`. |
| Saved login, "Ask every time" | Ciphertext in vault double-encrypted (vault key + passkey-derived key). User's passkey assertion unlocks the outer layer on the client; flow continues as above. |
| Saved login, "Always allow" | Vault decrypts with KMS-held key and sends to the VM over mTLS directly, bound to the exact origin. |
| Password manager (1Password) | VM requests via the manager's API; user approves in the manager; secret goes to the VM. |
| Site cookies | Stay in the profile volume (encrypted at rest with per-user key); never returned through commands. |

Autofill is bound to the exact registrable domain and scheme saved; the VM refuses to fill if the top-level origin differs (phishing defense).

### Artifact generation and downloads

| Path | Handling |
|---|---|
| Sandbox `/outputs/*` | Artifact service copies to object storage, computes hash, detects type, creates `artifacts` row + version |
| Browser downloads | Go to a quarantine bucket; malware scan (ClamAV + file-type allowlist + size limit 100 MB); macro-bearing Office files flagged; only then available to the sandbox or as an artifact |
| Opening downloads | Only in the sandbox, never in the browser VM |

### Resource limits

| Resource | Browser VM | Sandbox VM |
|---|---|---|
| vCPU / RAM | 2 / 4 GB | 2 / 4 GB (Max: 4 / 8 GB) |
| Disk | Profile 1 GB + tmp 2 GB | 10 GB |
| Concurrent per user | 1 | 3 |
| Max active time per task | 2 h | 4 h |
| Egress | 10 Mbit/s, 2 GB/day | Allowlist only |

### Network isolation

- VMs have no route to internal networks, cloud metadata endpoints (169.254.169.254), or other VMs.
- Browser egress: deny RFC 1918, link-local, loopback, internal DNS names; resolve DNS at the egress and re-check the resolved IP (DNS rebinding defense).
- Sandbox egress: explicit allowlist; everything else denied.
- All egress logged (host, bytes, task) for abuse investigation.

### Session termination

| Trigger | Effect |
|---|---|
| Task completes/cancels | Sandbox snapshotted (kept 7 days for retry), then destroyed; browser VM stopped if no other task needs it |
| Idle 10 min | Browser VM stopped; profile kept |
| 7 days since last use of a site | Site's cookies purged from profile (BX-7) |
| User deletes data / turns off | Profile and workspaces destroyed |
| Abuse detected | VM killed, profile frozen, security review |

### Complete browser task sequence

See [sequence-diagrams.md](sequence-diagrams.md#4-task-requiring-browser-automation).
