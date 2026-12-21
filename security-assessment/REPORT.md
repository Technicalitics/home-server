# Security Assessment and Detection Validation

## Self-Hosted Server on a Campus Network — Public Report

| Field | Value |
|---|---|
| Report ID | HSA-2026-11 / PUB-1.0 |
| Version | 1.0 |
| Date | 2026-12-14 |
| Author | Liam Nicoll |
| Contact | https://github.com/technicalitics · https://www.linkedin.com/in/liam-nicoll/ |
| Engagement window | 2026-11-20 – 2026-12-05 |
| Evidence base | 40 retained artifacts, cited as `E-01`–`E-40` |

**Statement of provenance.** This is a self-authored report on a server owned and operated by the author. The assessment was self-authorized. No client, employer, or third party commissioned it, and no third-party system was tested. The report is a sanitized public version of a longer internal record; the internal record remains the authoritative evidence set.

---

## Contents

1. Executive summary
2. Scope, authorization, and rules of engagement
3. Methodology
4. Environment and architecture
5. Results
6. Detection validation
7. Risk summary
8. Remediation plan
9. Limitations
10. Recommendations
- Appendix A — Engagement timeline
- Appendix B — Evidence index
- Appendix C — Attack register
- Appendix D — Publication and sanitization
- Appendix E — Glossary

---

## 1. Executive summary

### 1.1 Purpose

This report records a security assessment and detection-engineering engagement on a single self-hosted Linux server on a campus network. The server delivers media, photos, search, location tracking, identity, notifications, and a full observability stack to the owner over a private mesh VPN. The assessment treated the server as a real target: it was tested from three network positions, every action was logged, and every claim was tied to a retained artifact.

The engagement had two objectives:

1. Determine what an attacker on the campus network, on the mesh, or on the internet could actually reach.
2. Determine whether the server would detect an attack against its primary credential surface, SSH.

### 1.2 Result at a glance

| Measure | Result |
|---|---|
| Authorized attack events | 18, from three vantage points |
| Findings recorded | 16; 15 scored (F-13 merged into F-11; F-05 withdrawn) |
| Severity mix | 1 High, 7 Medium, 3 Low, 4 Info; no Critical |
| High findings | 1, remediated |
| Medium findings | 5 closed, 2 partially remediated |
| Low findings | 1 fixed, 2 open |
| Remediation actions completed | 8, all verified by acceptance test; 1 carries a documented limitation |
| Overall rating | **Medium** |
| Detection result | Five original SSH rules live-proven; one scenario remains replay-only |
| Residual Medium drivers | 5 |

### 1.3 Key results

1. **A 66-attempt SSH password attack produced zero alerts.** The evidence was captured for the entire attack. No SSH detection rule existed at the time; the first rule file was created at 19:07:17 (an engineering-record claim; see Section 6.2), after the attack ended. A separate telemetry gap meant the journal copy held 10 of the 66 failures; that gap is recorded under F-12 and is not a second cause of the zero-alert event.
2. **The internet-facing TCP surface was not reachable.** All four tested ports were silently dropped upstream, and only ICMP (ping) answered. For internet-origin traffic, the effective perimeter was the mesh VPN; SSH remained reachable from the campus network.
3. **The mesh was default-deny at the edge, with group-based access inside.** A peer without an access-control group reached nothing. A peer in a broad-access group reached all five tested ports; other groups are scoped to specific resources. The broad group was used deliberately to model a compromised administrator device.
4. **Three access findings were closed.** A web admin console that could return after a reboot, a media container that could reach the unauthenticated monitoring plane, and password-based SSH with no account lockout.
5. **Network telemetry was added and proven with positive events.** A real firewall-reject burst fired the reject rule, and a real peer membership change fired the peer-change rule. The mesh ACL drop rule was verified by position, not by a captured packet, and that limitation is recorded.
6. **The log pipeline was fixed forward, not backward.** A 24-hour forward backfill and a stream-health canary now bound future loss. The historical journal gap from the attack window remains a documented fact.
7. **The overall rating remains Medium.** The original exposure and telemetry risks are retired. The remaining drivers are the open log-injection defect, configuration drift, the slow-spray scenario, distributed low-rate attacks, and dependence on the campus border.

### 1.4 Detection outcome

The five original SSH detection rules have each fired on live traffic. That statement needs qualification, because the rule set changed after the first validation:

- The burst, spray, enumeration, and authentication-failure rules replay the original attack and have live fires.
- The penalty rule, in its current form, counts only penalty *activations* and requires more than two in ten minutes. The original attack produced two activations more than ten minutes apart, so the current rule would **not** cross on that dataset. It was live-proven on 2026-12-05 against a repeated-activation test. The original attack remains covered by the other four rules.
- The spray rule fired live on a burst, not on the slow spray its name describes. The slow-spray scenario remains replay-only.
- A sixth SSH rule, `ssh-success-after-failure`, is deployed but was not part of the five-rule validation.

### 1.5 Actions and residual risk

The remediation plan records eight completed actions (Section 8.1). All eight passed an acceptance test and are supported by a terminal transcript: removed the Cockpit console (F-03), moved the media companion off host networking (F-04), moved SSH to keys-only with source restriction and IPv6 drop (F-06), enabled PAM and account lockout (F-14a), added mesh and firewall telemetry (F-10), repaired the log backfill (F-12), retargeted and file-provisioned the rules with a live acceptance test (F-11), and recalibrated three rules (F-17).

The overall rating stays **Medium**. The remaining drivers are:

| Driver | Why it remains |
|---|---|
| Log injection (`F-14b`) | Rules still match message substrings without pinning the emitting process |
| Configuration drift (`F-16`) | Security-sensitive host configuration is kept private; a private baseline and drift check are the remaining controls |
| Slow-spray scenario | The spray rule has not fired on a one-per-minute spray |
| Distributed low-rate | Thresholds are absolute per source |
| Campus-border dependency | Internet exposure rests on an upstream control |

---

## 2. Scope, authorization, and rules of engagement

### 2.1 Authorization

The author is the system owner. The assessment was self-authorized on a server the author owns and operates. No third-party system, network, or service was tested. The campus border was observed from the outside only; it was not configured, probed for administrative access, or modified.

The scope and rules of engagement were written before testing began.

### 2.2 Scope

| Category | In scope | Out of scope |
|---|---|---|
| Host | The server, its operating system, containers, and listeners | Other campus hosts |
| Network | The host's campus interface and its mesh membership | The campus border itself |
| Services | All services delivered by the host | Third-party services and identity providers |
| Telemetry | The logging and alerting pipeline | The upstream campus network |
| Data | Configuration, logs, and scan output | Other users' data |

### 2.3 Vantage points

1. **Campus network.** A virtual machine on the same campus network, holding the owner's SSH key. This models a compromised administrator workstation, not a credential-free host.
2. **Enrolled mesh peer.** A deliberately enrolled peer, first without an access-control group and then with a broad-access group. This tested default-deny at the edge and the broad group's designed reach. The peer was revoked after the attack phase.
3. **External network.** A separate internet connection, used to confirm what the internet could actually reach.

### 2.4 Rules of engagement

- No aggressive timing against production containers.
- Every exploit had to be reversible.
- The test peer was revoked immediately after use.
- Every action went into a timestamped log.
- A detection was credited only after correlating the alert with the log store and the notification payload.
- No third-party system was touched.

### 2.5 Exclusions and limits

The assessment covers one host over a bounded window. It does not prove the absence of vulnerabilities outside the tested paths. Specific limits are recorded in Section 9.

---

## 3. Methodology

### 3.1 Standards applied

| Standard | Use in this report |
|---|---|
| **NIST SP 800-115** | Structured the engagement as planning, execution, and post-test analysis. The report includes methodology, results, analysis, and a remediation plan, as NIST §8 requires. |
| **PTES Reporting** | Separated the executive summary from the technical body so that a non-specialist reader and a technical reviewer can each use the document. |
| **CREST Guide to Penetration Testing 2022** | Added document control, tester identity, scope, validity issues, business-risk framing, and tactical plus root-cause recommendations. |
| **OWASP WSTG — Reporting** | Required reproducible evidence for each finding and a clear statement of impact. |
| **IIA Global Internal Audit Standards (2024)** | Used the audit finding structure: condition, criteria, cause, effect, and recommendation. |
| **ISO 24495-1:2023** | Applied plain-language principles: short sections, defined terms, and one idea per paragraph. |
| **MITRE ATT&CK** | Mapped detection rules to credential-access and discovery techniques. |

Severity is expressed on a qualitative scale rather than CVSS. The scale is defined in Section 3.5 and applied consistently across all 15 scored findings (F-13 is merged; F-05 is withdrawn). A CVSS vector would add comparability but would also imply a precision the underlying evidence does not support for every finding.

### 3.2 Phases

| Phase | Dates | Work |
|---|---|---|
| Scoping and authorization | 2026-11-20 | Scope, rules of engagement, baseline plan |
| Reconnaissance and baselining | 2026-11-21 – 11-22 | Socket, firewall, and service inventory; network scans |
| Access testing | 2026-11-22 | SSH credential attacks, mesh peer tests, web enumeration |
| Detection engineering | 2026-11-22 – 11-26 | Rule design, retargeting, replay, live validation |
| Remediation | 2026-11-30 – 12-04 | Exposure fixes, telemetry, pipeline health |
| Validation | 2026-12-05 | Live fire of the remaining replay-only rules; limitation retest |

### 3.3 Tools

Network and service testing used `nmap`, `ssh-audit`, `hydra`, `gobuster`, `ffuf`, `curl`, and `ssh`. Host inspection used `ss`, `journalctl`, `firewall-cmd`, `nft`, `sshd -T`, and `authselect`. Detection work used Grafana, Loki, LogQL, Prometheus, and Alloy. Container inspection used Docker networking and socket baselines.

Tools are named for reproducibility. Their output is retained as evidence; the report does not reproduce raw terminal transcripts.

### 3.4 Evidence and claim labels

Evidence is cited as `E-xx`. The index in Appendix B describes each artifact. Two classes of evidence are used:

- **Raw artifacts.** Logs, scan output, exports, wordlists, command output, and terminal transcripts.
- **Engineering records.** Contemporaneous working documents that describe configuration and changes. A claim that rests only on an engineering record is marked `UNVERIFIED` at the raw-artifact level.

Substantive claims carry one of five labels; the executive summary restates results from later sections without repeating every tag:

| Label | Meaning |
|---|---|
| `LIVE` | Observed in real time during a validation run |
| `REPLAY` | Derived by re-running a rule query against recorded logs |
| `INFERRED` | Derived by reasoning from evidence, not directly observed |
| `UNVERIFIED` | Asserted in a record but not confirmed by a raw artifact |
| `GAP` | Known missing evidence |

A `REPLAY` result proves the rule logic against historical data. It does not prove that the rule was deployed at the time. A `LIVE` result proves the deployed path for that event only.

### 3.5 Severity scale

| Rating | Definition | Count |
|---|---|---|
| **Critical** | Unauthenticated remote code execution or unauthenticated root | 0 |
| **High** | Detection failure on the primary credential surface | 1 |
| **Medium** | Requires campus or mesh access, a valid account, or a compromised authorized peer; or undermines an assurance claim | 7 |
| **Low** | Conditional, defense-in-depth, or requires a separate compromise | 3 |
| **Info** | A control statement or architectural fact, not a defect | 4 |

Critical is scoped to **unauthenticated** paths. `F-03` (a root web terminal from an authorized mesh peer) is Medium because it requires a compromised authorized peer. `F-11` (a total detection failure) is High because it removes the only signal on the primary credential surface. The two findings measure different things under the same rubric. Counts cover the 15 scored findings; F-13 is merged into F-11 and F-05 is withdrawn.

### 3.6 Metrics

Mean time to detect (MTTD) is the interval from the first failed authentication in a run to the firing notification. It is reported per run, not as a statistical mean. The burst rule was measured at 8.4 seconds, 47.4 seconds, and about 25 seconds across two runs (three measurements); the differences reflect rule evaluation timing and the test setup, not rule quality.

---

## 4. Environment and architecture

### 4.1 Host and services

The target is a single Linux host running containerized services behind a reverse proxy. There is no address translation in front of it.

| Service | Role | Exposure at assessment time (post-remediation state noted) |
|---|---|---|
| SSH | Remote shell; the primary credential surface | Campus network and mesh |
| Caddy | Reverse proxy and TLS (HTTPS) termination | Mesh; campus web ports rejected at the border |
| Authentik | Single sign-on (SSO) and forward authentication | Mesh via Caddy |
| Jellyfin | Media server | Mesh via Caddy |
| degoog | Search front end | Mesh via Caddy |
| OwnTracks | Location history | Mesh via Caddy, SSO-gated |
| Invidious + Companion | Video front end and helper | Mesh-gated; Companion now on a bridge network |
| Immich | Photo library | Mesh via Caddy |
| ntfy | Push notifications and alert delivery | Mesh via Caddy |
| Grafana, Loki, Prometheus, Alloy | Observability | Loopback only |
| Cockpit | Web admin console | Removed during the engagement |
| NetBird / WireGuard | Mesh and remote access | Intended remote door |

Rows that changed during remediation record the current state.

The observability stack matters to the detection findings. Grafana, Loki, Prometheus, and Alloy were bound to loopback and did not require authentication from a local process. That is normal for a single-host deployment, but it means any process sharing the host's network namespace is effectively inside the monitoring plane.

### 4.2 Network position

The host has a public IPv4 address and a global IPv6 address, with no NAT (network address translation). The campus border filters inbound TCP from the internet. From the campus network it filters most ports and actively rejects a small set. The host is directly addressed at layer 3 but not reachable on the tested TCP ports from the internet.

```text
Internet
  -> TCP 22/80/443/8282 filtered, no response; ICMP allowed
Campus border
  -> campus network
  -> mesh VPN, UDP 51820
Host: campus interface
Host: mesh interface
  -> services and telemetry
```

### 4.3 Enforcement layers

| Layer | What it controls | What it does not control |
|---|---|---|
| Campus border | Inbound internet TCP | Campus-to-host traffic, mesh traffic, UDP |
| Host firewall zone | Interface ingress; allows SSH, WireGuard, DHCPv6, ICMP | Traffic inside the mesh; container-to-host paths |
| Mesh ACL (nftables) | Peer-to-resource reachability on the mesh interface | Intra-group traffic (group-based by design) |
| Docker publishing | Container port exposure on the host | Host-network containers |
| Application authentication | Access to individual web services | Direct host or container access |
| SSH authentication | Remote shell access | Detection of failed attempts |

The table describes the assessment-time state. Remediation changes are recorded in Section 8. Each layer was tested from a position where it applied, and the report records which layer produced each result.

### 4.4 Observability

Grafana evaluates the alert rules from a provisioned file. Loki stores the logs. Alloy collects journal and file sources and ships them to Loki. Prometheus stores metrics. The pipeline is host-local; it does not depend on the campus network.

Two stream-health properties matter:

- Absence-of-attack rules use `noDataState: OK`, so a quiet stream does not page. A separate canary rule covers a silent pipeline.
- The canary detects a silent pipeline, not partial loss, misrouting, or upstream loss that never reaches the collector.

### 4.5 Trust model

The mesh is default-deny at the edge. Authorized groups differ: some grant broad access to the whole service set; others are scoped to specific resources. The test peer was placed in a broad-access group deliberately, to model a compromised administrator device. A peer without the access-control group reached no tested service. A peer in the group reached all five tested ports: SSH, the proxy on 80 and 443, the companion port, and the console port.

That is the group's designed behavior, not a per-service segmentation defect. The relevant control is knowing which devices are in the broad-access group and detecting a compromised one. The Cockpit finding mattered because a web admin console reachable from that group was a less-secure login path to the host.

---

## 5. Results

### 5.1 Findings register

| ID | Finding | Severity | Status |
|---|---|---|---|
| F-01 | Default-deny firewall zone | Info | Confirmed |
| F-02 | Loopback publishes and the host-network exception | Info | Confirmed; exception removed |
| F-03 | Cockpit console reachable from the mesh | Medium | Closed |
| F-04 | Host-network Companion reaches the monitoring plane | Medium | Closed |
| F-06 | Password SSH from campus and mesh, no lockout | Medium | Closed |
| F-07 | Inline penalties are prevention, not detection | Info | Confirmed |
| F-08 | Public addressing without NAT | Info | Confirmed |
| F-09 | WireGuard bound on all interfaces | Low | Open |
| F-10 | No mesh or firewall telemetry | Medium | Closed with limitation |
| F-11 | Zero alerts for the 66-attempt attack | High | Remediated |
| F-12 | Journal backfill loss and historical drops | Medium | Closed |
| F-13 | No rules provisioned | — | Merged into F-11 |
| F-14 | `UsePAM no` and log injection | Medium | Partial: lockout half closed, injection open |
| F-15 | Caddy access logging host-scoped | Low | Open |
| F-16 | Configuration provenance and drift | Medium | Partial |
| F-17 | Three calibration defects | Low | Fixed; calibration remains sensitive |

F-05 was withdrawn after review. The assessed host runs containers, not VMs, and a VM cannot share the host's network namespace. The concrete host-network case is F-04.

### 5.2 Detailed findings

#### F-01 — Default-deny firewall zone

| Field | Value |
|---|---|
| Severity | Info |
| Status | Confirmed |
| Affected asset | Host firewall zone |
| Condition | The host zone allows SSH, WireGuard, DHCPv6, and ICMP, and rejects the rest. A campus scan found port 22 open, 65,369 TCP ports silently filtered, and 165 actively rejected. |
| Criteria | Ingress should default to deny, with an explicit allow list. |
| Cause | Deliberate zone configuration. |
| Effect | Positive control. The host does not rely on a default-allow posture. The zone accepts SSH from any source, so it does not by itself restrict SSH to the campus or the mesh. |
| Evidence | `E-02`, `E-04`, `E-25` |
| Recommendation | Document both the border and host layers. Do not attribute the border's filtering to the host. Add an SSH source restriction at the host or border (see F-06). |
| Verification | Baseline capture and two scans. |
| Residual | None at Info. |

#### F-02 — Loopback publishes and the host-network exception

| Field | Value |
|---|---|
| Severity | Info |
| Status | Confirmed; host-network exception removed |
| Affected asset | Container port publishing; media companion |
| Condition | Nearly all service ports were bound to loopback. Two listeners were not: the reverse proxy on 80/443 and SSH on 22. A media companion ran in the host network namespace and bound port 8282 on all interfaces. |
| Criteria | Container publishes should be loopback-bound unless the exposure is intentional and documented. Host-network containers should be inventoried separately. |
| Cause | The companion used host networking so it could rotate the egress address it presents to a third-party service. That was a functional requirement, not an accident. |
| Effect | The companion bypassed the anti-leak rules that protect loopback publishes. Port 8282 became a separate exposure class, scored as F-04. It is now on a bridge network and has no host listener. |
| Evidence | `E-26`, `E-30`, `E-35` |
| Recommendation | Keep the loopback-publish convention. Inventory host-network containers with a socket listing, not with the compose file. |
| Verification | Post-change socket baseline shows no host listener on 8282. |
| Residual | None at Info beyond F-04. |

#### F-03 — Cockpit console reachable from the mesh

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Closed |
| Affected asset | Cockpit web console; root account |
| Condition | The console listened on port 9090. A peer in the broad-access group reached it; a peer without the access-control group did not. The working record says the root account had a usable password and no lockout, but that account state was not independently re-verified. |
| Criteria | A host administration console should not be reachable from a broad-access group without strong authentication and lockout. |
| Cause | The console was installed and bound on all interfaces, and the broad-access group grants reach to every service. |
| Effect | Post-authentication root on the host. This is full compromise, but it requires an authorized peer and a valid credential; there was no unauthenticated path. |
| Evidence | `E-16`, `E-17`, `E-18`, `E-26`, `E-30`, `E-36` |
| Recommendation | Remove the package and socket, close the port, and verify that the state survives a reboot and an automatic upgrade. |
| Verification | The package and socket are absent, nothing listens on 9090, and the state persisted across a reboot and an upgrade on 2026-11-30. |
| Residual | None open. Reopen if the package, socket, or listener returns. |
| Claim note | Port state is `LIVE`. The account-state claims are `UNVERIFIED`. |

#### F-04 — Host-network Companion reaches the monitoring plane

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Closed |
| Affected asset | Media companion container; Grafana, Loki, Prometheus, Alloy |
| Condition | The companion shared the host network namespace. It could reach the loopback-only monitoring services without traversing a firewall. Those services were unauthenticated from a local process. |
| Criteria | A container should not share the host network namespace without a documented need and a compensating control. |
| Cause | Host networking was required for egress-address rotation. |
| Effect | A flaw in the container, or a malicious dependency, could read logs, metrics, and dashboards, and possibly write to Grafana. It did not give host root by itself. The inbound exposure was mesh-gated. |
| Evidence | `E-03`, `E-17`, `E-26`, `E-30`, `E-35` |
| Recommendation | Move the container to its own bridge network, or add a targeted egress rule. The chosen fix was the bridge network, with rotation removed from scope. |
| Verification | The container is on a bridge, has no host listener, cannot reach the monitoring endpoints, still serves its application path, and has working IPv4 egress. |
| Residual | None open for the monitoring plane. Reopen if host networking returns or a monitoring endpoint becomes reachable from the container. |

#### F-06 — Password SSH from campus and mesh, no lockout

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Closed |
| Affected asset | SSH daemon |
| Condition | SSH accepted password and keyboard-interactive authentication from the campus network and the mesh. The host firewall accepted port 22 from any source. There was no account lockout because the shell configuration bypassed PAM (Pluggable Authentication Modules). OpenSSH's per-source penalties slowed a burst but did not stop a one-per-minute spray. |
| Criteria | A remote shell should require a phishing-resistant credential, restrict sources, and lock an account after repeated failures. |
| Cause | Default authentication settings and a firewall zone that allowed SSH from any source. |
| Effect | An attacker on the campus or the mesh could guess passwords at a slow rate indefinitely. A successful guess gave an interactive shell. |
| Evidence | `E-01`, `E-03`, `E-19`, `E-30`, `E-37` |
| Recommendation | Move to keys-only, restrict sources, enable account lockout, and drop IPv6 SSH where it is not needed. |
| Verification | Campus-wired and mesh logins succeeded; password authentication was refused; lockout counted failed attempts; the firewall rules and IPv6 drop were recorded on 2026-12-04. |
| Residual | The IPv6 drop is configured but was not exercised end to end. Campus Wi-Fi and public sources were not individually tested. The Docker zone accepts container-to-host traffic; with keys-only authentication this is accepted as low risk. |

#### F-07 — Inline penalties are prevention, not detection

| Field | Value |
|---|---|
| Severity | Info |
| Status | Confirmed |
| Affected asset | SSH per-source penalties |
| Condition | The penalty activated mid-burst for about 20 seconds. During the slow spray it issued a deferred five-second penalty about every 63 seconds and never activated. |
| Criteria | Prevention controls and detection controls should be evaluated separately. |
| Cause | The penalty is designed to slow repeated failures, not to alert. |
| Effect | It capped a burst but did not stop a one-per-minute spray. It produces log lines that a detection rule can use, but the penalty itself does not notify. |
| Evidence | `E-01`, `E-08`, `E-28` |
| Recommendation | Keep the penalty. Do not count it as a detection control. Alert on penalty lines. |
| Verification | Observed live during the 2026-11-22 attack and the 2026-11-26 runs. |
| Residual | None at Info; the bypass is scored under F-06. |

#### F-08 — Public addressing without NAT

| Field | Value |
|---|---|
| Severity | Info |
| Status | Confirmed |
| Affected asset | Host addressing |
| Condition | The host has a public IPv4 address and a global IPv6 address, with no NAT. The campus border filters inbound TCP. An external scan found the four tested TCP ports filtered and ICMP allowed; a control target was reachable. |
| Criteria | Internet exposure should not depend on a single upstream control. |
| Cause | Campus address allocation and border policy. |
| Effect | The campus border is the only internet-facing control. A border policy change would expose the host directly. |
| Evidence | `E-01`, `E-19`, `E-20`, `E-21` |
| Recommendation | Keep the border policy and add a host-level source restriction as defense in depth. |
| Verification | External IPv4 and IPv6 scans plus a control target. |
| Residual | Border dependency remains a Medium architectural driver. |

#### F-09 — WireGuard bound on all interfaces

| Field | Value |
|---|---|
| Severity | Low |
| Status | Open |
| Affected asset | WireGuard / mesh listener on UDP 51820 |
| Condition | The listener is bound on all interfaces and allowed by the host zone. |
| Criteria | A remote-access listener should be minimized, monitored, and have a defined key lifecycle. |
| Cause | Mesh design. |
| Effect | The bind address is not the main risk; WireGuard does not answer unauthenticated probes. The real risk is key compromise or a misconfigured peer. |
| Evidence | `E-04`, `E-25`, `E-26` |
| Recommendation | Monitor handshakes and audit key distribution and peer inventory. |
| Verification | `GAP` — the key-lifecycle review was not completed. |
| Residual | Low; key lifecycle remains open. |

#### F-10 — No mesh or firewall telemetry

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Closed with limitation |
| Affected asset | Mesh client, WireGuard handshakes, firewall rejects |
| Condition | Mesh logs were not shipped to the log store. WireGuard handshake activity was not collected. Firewall rejects were not logged, and the mesh packet-filter table had no log rules. |
| Criteria | The primary perimeter must be observable. A mesh scan, a new peer, or a reject burst should leave a trace. |
| Cause | No telemetry configuration for the mesh and firewall paths. |
| Effect | A mesh scan, a new peer, or a firewall reject could not be detected from the current telemetry. |
| Evidence | `E-16`, `E-17`, `E-25`, `E-27`, `E-38` |
| Recommendation | Enable reject logging, add log rules above the mesh drops, run a peer-membership differ, ship the logs, and alert on reject bursts and peer changes. |
| Verification | A real firewall-reject burst of 297 lines fired the reject rule at 15:19:30 and resolved at 15:22:30. A real peer change fired the peer-change rule at 15:25:30. The mesh ACL drop rule sits immediately above the drop and matches the same packets, but it was not confirmed with a captured packet. |
| Residual | The unauthorized mesh scan was not captured end to end. A rogue-capable peer was available on 2026-12-05, but removing it from the authorized group caused the mesh to withdraw the route before the scan, so no packets reached the host. The owner accepted the limitation rather than manufacture a policy race. |

#### F-11 — Zero alerts for the 66-attempt attack

| Field | Value |
|---|---|
| Severity | High |
| Status | Remediated |
| Affected asset | Alerting and SSH detection |
| Condition | A 66-attempt SSH password attack ran from 18:01:34 to 18:37:14 on 2026-11-22. It produced zero alerts. The evidence was captured for the entire attack. |
| Criteria | Repeated authentication failures on the primary credential surface should alert. |
| Cause | No SSH detection rule existed at the time. The first rule file was created at 19:07:17, after the attack ended. Separately, the journal copy available for later rule development began at 18:27:47 and held 10 of the 66 failures; that is the F-12 telemetry gap, not a second cause of this event. |
| Effect | Total detection failure on the primary credential surface. The failure was the absence of detection coverage; no rule was present to fire. |
| Evidence | `E-08`, `E-09`, `E-28`, `E-40` |
| Recommendation | Write, load, and validate the rules before testing, retarget them to the complete log and audit streams, and keep a live burst as the acceptance test. |
| Verification | Burst and spray fired live on 2026-11-26 (MTTD 8.4 s, 47.4 s, and about 25 s across the runs). Authentication failure fired live on 2026-12-05 with values 9 and 14; enumeration fired with 9; penalty fired with 6. All five original SSH rules have now fired live. |
| Residual | The slow-spray scenario remains replay-only. The current penalty rule does not cross on the original dataset; see Section 6.6. Log injection remains open under F-14b. |

#### F-12 — Journal backfill loss and historical drops

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Closed |
| Affected asset | Log collector, journal source, log store ingestion |
| Condition | The journal source read only five minutes of history. It was added mid-incident, so its earliest entry was 18:27:47 and it held 10 of the 66 real failures. A separate earlier collector start dropped 24,178 entries; the current drop counter is zero. |
| Criteria | Security logs should survive a restart with a bounded, documented loss. |
| Cause | A short backfill window and a read-from-end setting. |
| Effect | The journal copy could not prove the attack. The complete record was in the messages log from 17:35:11. |
| Evidence | `E-09`, `E-28`, `E-39` |
| Recommendation | Extend the forward backfill to 24 hours, read host files from the beginning, add a stream-health canary, and alert on write drops. |
| Verification | A collector stop fired the canary 7 minutes 51 seconds after the last canary line and resolved 53 seconds after recovery on 2026-12-01. |
| Residual | The guarantee is forward-looking. The historical journal gap remains and is documented, not repaired. The canary detects a silent pipeline, not partial loss. |

#### F-13 — No rules provisioned (merged into F-11)

| Field | Value |
|---|---|
| Severity | — |
| Status | Merged into F-11 |
| Condition | No SSH detection rule existed at the time of the attack. |
| Reason for merge | It produced the same zero-alert outcome from the same cause as F-11. Counting it separately would double-score one failure. |
| Effect | The ID is retained for traceability. |
| Evidence | `E-28` |

#### F-14 — `UsePAM no` and log injection

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Partial: F-14a closed, F-14b open |
| Affected asset | SSH authentication, session setup, and detection inputs |
| Condition | F-14a: the shell configuration bypassed PAM, which removed account lockout and session setup. F-14b: child processes inherit the SSH service's journal identity, so a logged-in user's command text can be counted as an SSH failure. The rules still match message substrings without pinning the emitting process. |
| Criteria | Detection inputs should be attributable to the process that emitted them, and authentication should invoke the platform's lockout and session controls. |
| Cause | F-14a: `UsePAM no`. F-14b: substring matching on a shared unit and no anchored message prefix. |
| Effect | F-14a removed lockout and session controls. F-14b lets a valid user fabricate or bury SSH failure lines, potentially triggering a false alert with a spoofed source address. The newer success-after-failure rule adds a false high-severity compromise path on the success side. |
| Evidence | `E-09`, `E-30`, `E-37`; current rule file |
| Recommendation | Add the journal syslog-identity field as a label, filter on the SSH identity, and anchor the message prefix. Do not rely on substring matching. Apply the same fix to the success rule. |
| Verification | F-14a verified on 2026-12-04: PAM enabled, lockout counted three failures. F-14b is not fixed. |
| Residual | Medium. The precondition is a valid SSH account. |

#### F-15 — Caddy access logging host-scoped

| Field | Value |
|---|---|
| Severity | Low |
| Status | Open |
| Affected asset | Reverse-proxy access logs; planned HTTP scanner rule |
| Condition | Access logging is enabled and captures mesh client addresses for the wildcard virtual hosts. Requests with a different host header, including a scanner hitting the bare address, are not access-logged. |
| Criteria | Access logs should cover all requests to the listener. |
| Cause | The logger is scoped to one wildcard host. |
| Effect | A planned HTTP scanner rule would be blind to direct-address scanners. The gap is documentation and scope, not a missing feature. |
| Evidence | `E-10`, `E-30` |
| Recommendation | Add a catch-all listener with access logging before deploying the scanner rule, and correct the runbook. |
| Verification | `GAP` — not fixed. |
| Residual | Low now; becomes Medium if the scanner rule ships without the catch-all log. |

#### F-16 — Configuration provenance and drift

| Field | Value |
|---|---|
| Severity | Medium |
| Status | Partial |
| Affected asset | Security-sensitive host configuration: SSH daemon, firewall, packet filter, watcher units, alert routing |
| Condition | Security-sensitive configuration has been changed directly on the host during incident response and remediation. The public repository is a sanitized reference, not a deployment mirror, so those changes are not represented there. |
| Criteria | Security-sensitive configuration should have a controlled, versioned source of truth, which may be private, and deployed state should be checkable against it. Public disclosure is not required. |
| Cause | Manual changes during incident response and remediation, with no private baseline or drift check. |
| Effect | Silent regression and unreproducible evidence. A finding can appear fixed while the deployed state differs. |
| Evidence | `E-30`, `E-34`, `E-37`, `E-38`, `E-39` |
| Recommendation | Keep the sensitive configuration in a private repository or encrypted store, and add a drift check that compares deployed state to that baseline. The public repository continues to hold service definitions and the sanitized report. |
| Verification | Partial. The public repository holds the non-sensitive service definitions and the sanitized report. SSH, firewall, packet-filter, watcher, and notification-routing configuration are intentionally private. A private drift check is the remaining action. |
| Residual | Medium until a private baseline and drift check exist. |

#### F-17 — Three calibration defects

| Field | Value |
|---|---|
| Severity | Low |
| Status | Fixed; calibration remains sensitive |
| Affected asset | Enumeration, penalty, and authentication-failure rules |
| Condition | Three rules looked correct on paper but were mis-calibrated. Enumeration counted connections rather than attempts. The penalty expression matched only one of two log-line shapes. The audit threshold sat exactly on the observed count, so it could not fire. |
| Criteria | Thresholds should be validated against observed event counts and scoped to the rule's window. |
| Cause | Calibration from design assumptions, and cumulative counts compared against windowed thresholds. |
| Effect | Missed or late detection. Cumulative counts can produce fire times that do not represent a windowed crossing. |
| Evidence | `E-11`, `E-12`, `E-13`, `E-14`, `E-28`, `E-40` |
| Recommendation | Treat every threshold as unvalidated until a live event clears it. Record observed event counts in the rule comment. Do not report a cumulative count as a windowed crossing. |
| Verification | All three rules fired live on 2026-12-05. The current enumeration rule counts distinct usernames and crosses the original dataset at 18:08:04. The current penalty rule counts activations and requires more than two. |
| Residual | Low. Calibration is timing-sensitive: eight staggered connections produced three invalid-user lines, while eight simultaneous connections produced six. A slow enumerator can stay under the threshold. |

---

## 6. Detection validation

### 6.1 The event

The attack had two credential phases.

| Time (EST) | Event | Evidence |
|---|---|---|
| 17:32:28–17:35:15 | Campus full TCP scan: port 22 open, 65,369 filtered, 165 actively rejected | `E-02` |
| 17:35:10–17:35:15 | First SSH probes; first penalty line at 17:35:12 | `E-08` |
| 17:43:18–17:43:24 | Service scan; one invalid-user line; web ports actively rejected | `E-03`, `E-08` |
| 17:48:56–17:49:05 | SSH fingerprint cluster: 27 audit records | `E-06`, `E-08` |
| 18:01:27 | Password burst starts, four threads | `E-07` |
| 18:01:34–18:01:50 | 32 failed passwords | `E-08` |
| 18:02:46–18:37:14 | Slow spray: 34 failures at about one per minute, 34 usernames | `E-07`, `E-08` |
| 18:37:14 | Spray ends | `E-08` |
| 19:07:17 | First rule file created after the attack; no rule existed during it | `E-28` |
| — | Alerts produced | **None** |

The attack did not obtain a credential. Its significance is that it should have produced several alerts and produced none.

### 6.2 Why it produced zero alerts

One cause produced the zero-alert result.

**No detection rule existed.** The first SSH rule file was created at 19:07:17, after the spray ended. There was no rule for the alerting service to evaluate at 18:01. The exact creation time is an engineering record (`UNVERIFIED` at the raw-artifact level); the absence of a rule at the time is confirmed by the system owner.

A separate telemetry gap affected the journal copy. The journal source was added mid-incident with a five-minute backfill; its earliest entry was 18:27:47, and it held 10 of the 66 real failures and none of the burst. That gap is recorded under F-12. It would have limited any rule written against that stream, but it did not cause this event, because no rule existed. The complete record was in the messages log from 17:35:11.

### 6.3 Current rule set

The deployed alert set holds twelve rules. Six are SSH rules; the five original rules are the ones covered by the live-validation claim.

| Rule | Purpose | Source | Logic | Severity | Validation |
|------------------|-------|--------|--------|--------|--------|
| `ssh-burst-5m` | Password brute force | messages | Per-source failed passwords >10 in 5m | high | `LIVE` 2026-11-26; `REPLAY` 18:01:38 |
| `ssh-spray-30m` | Password spraying | messages | Per-source failed passwords >15 in 30m | medium | `LIVE` on a burst 2026-11-26; slow spray `REPLAY` 18:18:28 |
| `ssh-enum-5m` | Username enumeration | messages | Distinct invalid usernames per source >5 in 10m | low | `LIVE` 2026-12-05 (A=9); `REPLAY` 18:08:04 |
| `ssh-penalty-10m` | Repeated source penalties | messages | Per-source penalty activations >2 in 10m | low | `LIVE` 2026-12-05 (A=6); no crossing on the original dataset |
| `ssh-authfail-5m` | Audit authentication failures | audit | Per-source failed login records >5 in 5m | medium | `LIVE` 2026-12-05 (A=9, A=14); `REPLAY` 17:35:13 |
| `ssh-success-after-failure` | Success after recent failures | messages + audit | Any success in 5m and >5 failures from the same source in 30m | high | Deployed; not part of the five-rule claim; not exercised |
| `log-pipeline-canary` | Silent log pipeline | messages | Canary line absent for 5m, held for 2m | high | `LIVE` 2026-12-01 |
| `loki-write-drops` | Log write drops | metrics | Write-drop counter increase over 10m | high | Deployed; not fault-injected |
| `audit-stream-missing` | Missing audit stream | audit | No audit lines in 30m, held for 5m | — | Deployed; not exercised |
| `netbird-peer-change` | Peer membership change | mesh watcher | Peer add/remove event in 5m | medium | `LIVE` 2026-12-04 |
| `netbird-drop-burst` | Mesh ACL drop burst | messages | Mesh drop lines in 5m, held for 2m | high | Verified by rule position; no captured packet |
| `firewall-deny-burst` | Firewall reject burst | messages | Reject lines per source in 5m, held for 2m | medium | `LIVE` 2026-12-04 (297 lines) |

All rules are evaluated every minute. Hold times range from zero to five minutes and are not part of the validation claim. The enumeration rule's UID still says "5m" although its window is 10 minutes; the UID was kept for continuity.

### 6.4 Replay results

Replay re-runs each rule's query against the recorded 2026-11-22 logs and reports the first timestamp at which the value **exceeds** the threshold inside the rule's window. This is a windowed count, not a cumulative count.

| Rule | Current threshold | First crossing | Label |
|---|---|---|---|
| `ssh-burst-5m` | 5m >10 | 18:01:38 (11th failure) | `REPLAY` |
| `ssh-spray-30m` | 30m >15 | 18:01:40 with the burst; 18:18:28 on spray alone | `REPLAY` |
| `ssh-enum-5m` | 10m, >5 distinct usernames | 18:08:04 (6th distinct username) | `REPLAY` |
| `ssh-penalty-10m` | 10m, >2 activations | **No crossing.** Two activations, more than ten minutes apart. | `REPLAY` |
| `ssh-authfail-5m` | 5m >5 | 17:35:13 (6th audit record) | `REPLAY` |

Two notes on the penalty rule:

- The legacy expression matched only the `new … deferred` line, so it counted deferred penalties rather than activations. That expression is retired; the current rule counts activations only.
- The current rule was live-proven on 2026-12-05 against a repeated-activation test. It is a better rule for its intended target, but it is narrower than the old one. The report does not claim that it replays the original attack.

### 6.5 Live validation

| Run | Date | Rule | Result |
|---|---|---|---|
| 1 | 2026-11-26 17:16–17:18 | Burst, spray | Fired for two sources; MTTD 8.4s and 47.4s. This run used a hand-merged hybrid, not the final file-provisioned set. |
| 1 | 2026-11-26 17:23:30 | Penalty | Fired once; the notification did not carry a source label. |
| 2 | 2026-11-26 21:01 | Burst, spray | Fired from the final file-provisioned set; MTTD about 25s. The spray fired on a burst, not a slow spray. |
| 3 | 2026-12-05 17:05:30 | Authentication failure | Fired with A=9; re-fired at 17:14:30 with A=14. |
| 3 | 2026-12-05 17:14:30 | Enumeration | Fired with A=9. |
| 3 | 2026-12-05 17:20:30 | Penalty | Fired with A=6. |

The move to keys-only did not remove the authentication-failure trigger: failed public-key authentication still writes a failed login record. The rule fired from the keys-only listener.

### 6.6 Coverage limits

These are properties of the deployed design or documented open items:

- **The penalty rule is narrower than the original attack.** It counts activations, and the original attack produced two activations more than ten minutes apart. The original attack is covered by burst, spray, enumeration, and authentication failure.
- **The slow-spray scenario is replay-only.** The spray rule fired live on a burst. A spray slower than about one failure every two minutes will not cross 15 in 30 minutes.
- **Distributed low-rate attacks evade the thresholds.** The rules count per source. Many sources, each below threshold, are not covered.
- **Message matching is substring-based.** A valid user can fabricate or bury SSH failure lines until F-14b is fixed.
- **The success-after-failure rule is untested and shares the injection weakness.** It can produce a false high-severity compromise alert.
- **No rule covers proxy 4xx responses.** F-15 is open.
- **The audit rule is noisy at its current threshold.** It fires on probe traffic, which may be acceptable for a medium-severity signal but will page on a port scan.
- **The mesh ACL drop rule is verified by position.** It matches the same packets as the drop rule above which it sits, but no captured packet proves it.

---

## 7. Risk summary

### 7.1 Rating method

Each finding is rated on the qualitative scale in Section 3.5. The overall rating is not an average. It is the highest rating that remains after remediation, adjusted for how many independent Medium drivers remain and whether any of them can be triggered by a low-trust position.

The original exposure and telemetry findings were Medium and are closed. The rating stays Medium because five Medium drivers remain, two of which are open (F-14b and F-16).

### 7.2 Residual drivers

| Risk | Rating | Why it remains | Trigger to revisit |
|---|---|---|---|
| SSH log injection (`F-14b`) | Medium | Rules still match message substrings without pinning the emitting process or anchoring the prefix | A fabricated or buried failure line; a rule change that reintroduces substring matching |
| Configuration drift (`F-16`) | Medium | Security-sensitive host configuration is maintained privately; a private baseline and drift check are the remaining controls | A "fixed" finding that cannot be checked against the private baseline |
| Slow-spray scenario | Medium | The spray rule fired live on a burst, not on a slow spray | A real slow spray that the rule misses; a test that exercises it |
| Distributed low-rate attack | Medium | Thresholds are absolute per source | A threat model that includes many sources |
| Campus-border dependency | Medium | Internet exposure rests on the campus border | A border policy change; a second external vantage reaches SSH |
| Unauthorized mesh scan not exercised | Low | The log rule is positioned correctly but not proven with a rogue peer | A rogue peer becomes available; a mesh drop produces no log line |
| WireGuard key lifecycle (`F-09`) | Low | The listener is intentional; key inventory is incomplete | Key rotation or peer inventory work completes |
| Proxy direct-address requests unlogged (`F-15`) | Low | No catch-all access log | Deploying the 4xx rule without a catch-all log |
| Rule calibration (`F-17`) | Low | Fixed and live-validated; thresholds remain sensitive | A new pattern that the calibrated thresholds miss |

### 7.3 Overall rating

**Overall rating: Medium.** The rating is driven by the open log-injection defect, configuration drift, the slow-spray scenario, distributed low-rate attacks, and the campus-border dependency. It is not driven by an active compromise; none was observed.

**What would raise the rating.** A second external vantage that reaches SSH; a weak or reused root password while the console is reinstalled; a companion compromise; or a device outside the intended administrator set in the broad-access group.

**What would lower it.** Fixing log injection, establishing a private configuration baseline and drift check, and validating or explicitly accepting the slow-spray scenario.

---

## 8. Remediation plan

### 8.1 Completed actions

| Finding | Action | Status | Verified | Evidence |
|---|---|---|---|---|
| F-03 | Removed the console package and socket; closed port 9090; verified persistence across reboot and upgrade | Closed | 2026-11-30 | `E-36`, `E-18` |
| F-04 | Moved the companion to a bridge network; no host listener; monitoring endpoints blocked; egress works | Closed | 2026-11-30 | `E-35` |
| F-06 | SSH keys-only; source restriction; account lockout; IPv6 drop | Closed | 2026-12-04 | `E-37` |
| F-10 | Reject logging; packet-filter log rules; peer-membership differ; log shipping; two alerts live, drop alert verified by rule position | Closed with limitation | 2026-12-04 | `E-38` |
| F-12 | 24-hour forward backfill; read-from-start; canary; write-drop alert | Closed | 2026-12-01 | `E-39` |
| F-11 | Retargeted rules to complete streams; file provisioning; live acceptance test | Remediated | 2026-11-26 and 2026-12-05 | `E-28`, `E-40` |
| F-17 | Recalibrated three rules; corrected stale annotation | Fixed | 2026-12-05 | `E-40` |
| F-14a | Enabled PAM; enabled lockout | Closed | 2026-12-04 | `E-37` |

### 8.2 Open actions

| Priority | Action | Finding | Acceptance test |
|---|---|---|---|
| 1 | Add the syslog-identity label, filter on the SSH identity, and anchor the message prefix | F-14b | A user command containing a failure string is not counted as an SSH failure |
| 2 | Keep a private baseline of the sensitive host configuration and add a drift check against it | F-16 | Deployed and private baseline values match in a repeatable check |
| 3 | Add a catch-all proxy access log before the 4xx rule | F-15 | A direct-address 404 appears in the log store |
| 4 | Exercise the slow-spray scenario | F-11 residual | The spray rule fires on a one-per-minute spray |
| 5 | Confirm the penalty notification always carries the source label; the 2026-11-26 payload did not, the 2026-12-05 payload did | F-11 | Every penalty notification includes the source |
| 6 | Complete the key inventory and peer review | F-09 | Every enrollment key and peer is accounted for |
| 7 | Provision the notification contact point and policy, or document the UI-managed exception | F-16 | The decision is recorded and, if provisioned, the route is in the private baseline |
| 8 | Add a debounce to the peer differ | F-10 limitation | A single partial snapshot does not produce an add/remove pair |
| 9 | Capture a mesh drop with a connected, unauthorized peer | F-10 limitation | A drop produces a log line and an alert |
| 10 | Test the IPv6 SSH drop and a public source end to end | F-06 limits | An IPv6 client and a public source are both refused |
| 11 | Evaluate per-identity or global detection for distributed low-rate attacks | F-11 residual | A many-source test crosses a defined threshold |

### 8.3 Verification standard

A remediation is not "closed" until three things exist:

1. A dated terminal transcript or raw artifact.
2. An acceptance test that could fail.
3. A persistence check where the change could regress on reboot, upgrade, or reload.

Two examples show why this matters. The console port was closed on the day of the assessment, but the finding was not closed until a reboot and an upgrade proved the package and socket would not return. The mesh telemetry rule looked correct on inspection, but it was not called proven until a real reject burst and a real peer change produced alerts.

---

## 9. Limitations

### 9.1 Scope limitations

- One host, one engagement window.
- The campus border was observed from outside; it was not administered or tested for administrative access.
- The external test covered four TCP ports and ICMP. UDP 51820 was not tested externally.
- The campus IPv6 scan did not save its output and did not record the source address.
- No packet capture proves the mesh ACL drop path. The rule is verified by its position above the drop and by matching the same packets.
- No third-party system was tested.

### 9.2 Evidence limitations

- The Cockpit account state (usable root password, no lockout) comes from a working record and is `UNVERIFIED` at the raw-artifact level. Only the port state is directly evidenced.
- The rule-file modification time is an engineering-record claim; the file itself is not in the evidence set.
- The second live run's per-rule counts come from an engineering record and are `UNVERIFIED` at the row level.
- The captured notifications contain five firing messages and no resolved message; no resolved notification is claimed.
- The success-after-failure, write-drop, and audit-stream rules are deployed but were not fault-injected.

### 9.3 Sanitization

The public report removes addresses, hostnames, the institution name, usernames, and mesh identifiers. It retains service names, generic ports, rule names, sanitized logic, and the evidence counts needed to make the claims checkable. Appendix D records the removal and retention decisions and the checks performed.

---

## 10. Recommendations

### 10.1 Priority actions

1. **Fix log injection before adding detection coverage.** Pin the syslog identity and anchor the message prefix on every rule that reads SSH lines. Until then, a valid user can create a false alert or hide a real one.
2. **Keep a controlled source of truth for sensitive configuration.** A finding is not fixed if the deployed state cannot be checked against a baseline. The baseline can be private; the requirement is that it is versioned and checked.
3. **Validate the slow-spray path.** The current spray rule is a long-window backstop, but it has only been proven on a burst. Either exercise it or record the scenario as accepted.
4. **Decide the distributed low-rate question.** Per-source thresholds cannot see a many-source attack. Add a per-identity or global rule, or state the risk as accepted.
5. **Document the mesh group model and review membership.** Record which groups grant broad access, which are scoped, and which devices belong to the broad-access group. The broad group is a deliberate design, so the control is membership review and peer-change detection, not segmentation.

### 10.2 Longer-term

- Add a catch-all proxy access log and deploy the HTTP scanner rule against it.
- File-provision the notification contact point and policy so that alert delivery is reproducible.
- Complete the WireGuard key inventory and peer review.
- Add a debounce to the peer differ and capture a real mesh drop.
- Test the IPv6 SSH drop and a public source end to end.
- Revisit the campus-border dependency with the network owner; the host should not rely on a single upstream control for internet exposure.

---

## Appendix A — Engagement timeline

All times are 2026, EST. Times marked `~` are approximate.

| Date | Time | Event | Evidence |
|---|---|---|---|
| 11-20 | — | Scope, authorization, and baseline plan | `E-30` |
| 11-21 | — | Socket and firewall baseline; enforcement layers mapped | `E-25`, `E-26` |
| 11-22 | 17:32:28–17:35:15 | Campus full TCP scan: port 22 open, 65,369 filtered, 165 rejected | `E-02` |
| 11-22 | 17:35:10–17:35:15 | First SSH probes; first penalty line at 17:35:12 | `E-08` |
| 11-22 | 17:43:18–17:43:24 | Service scan; one invalid-user line; web ports rejected | `E-03`, `E-08` |
| 11-22 | 17:46:14 | IPv6 campus scan attempted against an IPv4 literal; no targets | `E-05` |
| 11-22 | 17:46:55–17:46:58 | UDP scan: name and discovery ports rejected; 51820 open or filtered | `E-04` |
| 11-22 | 17:48:56–17:49:05 | SSH fingerprint cluster: 27 audit records | `E-06`, `E-08` |
| 11-22 | 17:50:21–17:50:23 | Owner public-key login from the campus test VM | `E-08` |
| 11-22 | 18:01:27 | Password burst starts, four threads | `E-07` |
| 11-22 | 18:01:34–18:01:50 | 32 failed passwords | `E-08` |
| 11-22 | 18:01:38 / 18:01:40 | Replay: burst and spray cross | `REPLAY` |
| 11-22 | 18:01:44 | Penalty activates for about 20 seconds | `E-08` |
| 11-22 | 18:02:46–18:37:14 | Slow spray: 34 failures, 34 usernames | `E-07`, `E-08` |
| 11-22 | 18:08:04 | Replay: enumeration crosses on distinct usernames | `REPLAY` |
| 11-22 | 18:18:28 | Replay: spray crosses on spray alone | `REPLAY` |
| 11-22 | ~18:32 | Journal source added with a five-minute backfill; earliest entry 18:27:47 | `E-09`, `E-28` |
| 11-22 | 19:07:17 | First rule file created after the attack; no rule existed during it (`UNVERIFIED` at the raw-artifact level for the exact time) | `E-28` |
| 11-22 | 20:33:04–20:33:07 | Unauthorized mesh peer: all five tested ports filtered | `E-16` |
| 11-22 | 20:35:17 | Authorized mesh peer: all five tested ports open | `E-17` |
| 11-22 | ~20:37 | Media directory enumeration; health endpoint reachable, API unauthorized | `E-22` |
| 11-22 | ~20:44 | Search fuzzing: 7,229 uniform responses, no signal | `E-23` |
| 11-22 | ~20:45 | Location API probes: all redirect to SSO | `E-24` |
| 11-22 | 21:05:42 | Authorized direct scan: SSH, proxy, and companion port open; console port closed | `E-18` |
| 11-22 | 23:46 | Campus IPv6 scan: SSH open; web ports filtered; output not saved | `E-01` |
| 11-22 | 23:58:19 | Proxy access line for a dashboard request | `E-10` |
| 11-24 | 19:54:55–19:54:59 | External IPv4: four ports filtered; control target reachable | `E-19`, `E-21` |
| 11-24 | 19:54:55–19:54:56 | External IPv6: four ports unreachable | `E-20` |
| 11-25 | — | Full replay against the complete messages stream | `E-29`, `E-30` |
| 11-26 | 17:16–17:18 | Live run 1: two sources, 16 failures each; burst and spray fire | `E-15`, `E-11` |
| 11-26 | 17:23:30 | Penalty fires without a source label | `E-15` |
| 11-26 | 17:44:28 | Collector restarts; drop counter resets to zero | `E-28` |
| 11-26 | 21:01:05–21:01:30 | Live run 2: 16 of 20 attempts; burst and spray fire; MTTD about 25s | `E-01`, `E-28` |
| 11-30 | — | Companion moved to a bridge; console package and socket verified absent | `E-35`, `E-36` |
| 12-01 | 21:20 / 21:35 | Canary fires 7m51s after the last line; resolves 53s after recovery | `E-39` |
| 12-04 | — | SSH keys-only, source restriction, lockout, and IPv6 drop configured; campus and mesh logins verified | `E-37` |
| 12-04 | 15:19:30–15:22:30 | 297 rejects fire the firewall rule; resolves | `E-38` |
| 12-04 | 15:25:30 | Real peer change fires the peer-change rule | `E-38` |
| 12-05 | 17:05–17:20 | Authentication-failure, enumeration, and penalty fire live | `E-40` |
| 12-05 | — | Mesh scan retest does not reach the host after group removal; limitation recorded | `E-40` |

---

## Appendix B — Evidence index

The evidence artifacts are retained privately. They are cited by ID so that a reviewer can trace a claim without the report reproducing raw logs, addresses, or hostnames.

| ID | Type | What it shows |
|---|---|---|
| `E-01` | Attack log | 18-event timestamped trail |
| `E-02` | Scan | Campus full TCP scan |
| `E-03` | Scan | Campus service scan with authentication methods |
| `E-04` | Scan | Campus UDP scan |
| `E-05` | Scan | Failed IPv6 campus scan; no targets |
| `E-06` | Scan | SSH fingerprint and algorithm audit |
| `E-07` | Tool output | Password-guessing command lines and session state |
| `E-08` | Log export | 943-row complete messages export, 17:35:11–23:46:07 |
| `E-09` | Log export | 118-row journal export, starts 18:27:47 |
| `E-10` | Log export | 1,000-row export with one proxy access line |
| `E-11` | Log export | 32 live failed-password rows |
| `E-12` | Log export | 10 live invalid-user rows |
| `E-13` | Log export | 5 penalty rows plus one stray proxy line |
| `E-14` | Log export | 15 audit failed-login rows |
| `E-15` | Notification capture | Five firing notifications; no resolved notification |
| `E-16` | Scan | Unauthorized mesh peer: all tested ports filtered |
| `E-17` | Scan | Authorized mesh peer: all tested ports open |
| `E-18` | Scan | Post-removal direct scan; console port closed |
| `E-19` | Scan | External IPv4 scan: filtered |
| `E-20` | Scan | External IPv6 scan: unreachable |
| `E-21` | Scan | External control target: reachable |
| `E-22` | Tool output | Media directory enumeration |
| `E-23` | Tool output | Search fuzzing; no signal |
| `E-24` | Tool output | Location API probes; all redirect to SSO |
| `E-25` | Host baseline | Firewall zones, services, and reject logging |
| `E-26` | Host baseline | Listener inventory and loopback binds |
| `E-27` | Log export | 1,000 mesh client errors; not scan telemetry |
| `E-28` | Engineering record | Rule inventory, changelog, and host verification |
| `E-29` | Engineering record | Query cookbook; contains pre-correction replay times |
| `E-30` | Engineering record | Working log, vantage points, and findings register |
| `E-31` | Engineering record | Earlier narrative; superseded |
| `E-32` | Wordlists | Usernames, passwords, and virtual hosts |
| `E-33` | Screenshot | Dashboard query view |
| `E-34` | Host verification | Socket, proxy, SSH, and collector checks quoted in records |
| `E-35` | Terminal transcript | Companion network isolation, 2026-11-30 |
| `E-36` | Terminal transcript | Console package and socket verification, 2026-11-30 |
| `E-37` | Terminal transcript | SSH hardening verification, 2026-12-04 |
| `E-38` | Terminal transcript | Mesh and firewall telemetry verification, 2026-12-04 |
| `E-39` | Terminal transcript | Pipeline health and backfill verification, 2026-12-01 |
| `E-40` | Terminal transcript | Live rule fires and limitation retest, 2026-12-05 |

---

## Appendix C — Attack register

| # | Time (EST) | Vantage | Action | Result | Detected at the time? |
|---|---|---|---|---|---|
| 1 | 11-22 17:32 | Campus | Full TCP scan | port 22 open; 65,369 filtered | No |
| 2 | 11-22 17:43 | Campus | Service and authentication scan | port 22 open; web ports rejected | No |
| 3 | 11-22 17:46 | Campus | UDP scan | 51820 open or filtered; others rejected | No |
| 4 | 11-22 17:49 | Campus | SSH fingerprint audit | Current SSH version; strong key exchange; configuration warnings | No |
| 5 | 11-22 18:01 | Campus | Password burst, four threads | 32 failures; no credential | No (`REPLAY` 18:01:38) |
| 6 | 11-22 18:02 | Campus | Password spray, one per minute | 34 failures, 34 usernames; no credential | No (`REPLAY` 18:18:28) |
| 7 | 11-22 20:33 | Mesh, no group | Port scan | All five tested ports filtered | No |
| 8 | 11-22 20:35 | Mesh, authorized | Port scan | All five tested ports open | No |
| 9 | 11-22 20:37 | Mesh, authorized | Media directory enumeration | Health endpoint reachable; API unauthorized | No |
| 10 | 11-22 20:44 | Mesh, authorized | Search fuzzing | 7,229 uniform responses; no signal | No |
| 11 | 11-22 20:45 | Mesh, authorized | Location API probes | All redirect to SSO | No |
| 12 | 11-22 21:05 | Mesh, authorized | Direct scan | SSH, proxy, and companion port open; console closed | No |
| 13 | 11-22 23:46 | Campus IPv6 | Port scan | SSH open; web ports filtered; output not saved | No |
| 14 | 11-24 19:54 | External | IPv4 scan | Four ports filtered; ICMP replies | No; never reached the host |
| 15 | 11-24 19:54 | External | IPv6 scan | Four ports unreachable | No; never reached the host |
| 16 | 11-26 17:16 | Mesh | Password burst | 16 failures; burst and spray fired | Yes, 8.4s |
| 17 | 11-26 17:17 | Mesh | Password burst | 16 failures; burst and spray fired | Yes, 47.4s |
| 18 | 11-26 21:01 | Mesh | Password burst, final rule set | 16 of 20; burst and spray fired | Yes, about 25s |

The split is 15 pre-validation events and 3 live-validation events. The attack log has 18 rows; three are dated 2026-11-26. The authorized mesh rows used a broad-access group deliberately, to model a compromised administrator device.

---

## Appendix D — Publication and sanitization

### D.1 Removal list

| Category | Removed | Why |
|---|---|---|
| IPv4 addresses | All host, peer, attacker, and gateway addresses | They identify the network and the author's location |
| IPv6 addresses | The global address and all peer addresses | Same |
| Hostnames | The server hostname, mesh domain, tenant domain, and test-host name | They resolve to the real network |
| Institution | The institution name | The author's affiliation is not part of the technical result |
| Usernames | Account names seen in the probes | They are real account identifiers |
| Mesh identifiers | Peer IDs, group names, and tenant identifiers | They identify the mesh |

### D.2 Retention list

| Category | Retained | Why |
|---|---|---|
| Service names | SSH, proxy, SSO, media, search, location, photos, notifications, observability, console, mesh | The architecture and findings are not understandable without them |
| Generic ports | 22, 80/443, 8282, 9090, 51820/udp | Standard or non-identifying; the exposure story depends on them |
| Counts and timings | 66 failures, 10 of 66 in the journal copy, 18 events, 30-minute rule-file gap, 25-second burst detection, live-fire values, 297 rejects, 7m51s / 53s canary, 24-hour backfill | They make the claims checkable |
| Rule names and logic | Rule IDs, source stream, threshold, window, evaluation interval, validation status | They describe the detection design without identifying the host |
| Finding IDs | F-01–F-17 (F-05 withdrawn) | They keep the public report traceable to the internal record |

---

## Appendix E — Glossary

| Term | Meaning |
|---|---|
| **Access group** | A named mesh group whose membership grants a peer reachability to resources |
| **ACL** | Access control list; here, the mesh packet-filter rules that decide peer-to-resource reachability |
| **Alloy** | The telemetry collector that reads files and the journal and ships them to the log store |
| **API** | Application programming interface; the HTTP endpoints a service exposes |
| **Canary** | A synthetic log line emitted on a schedule; its absence is the stream-health signal |
| **Campus border** | The upstream network control between the campus and the internet |
| **Cockpit** | A web-based host administration console that can grant a root terminal |
| **Collector** | The process that reads logs and forwards them to storage |
| **DHCPv6** | IPv6 address configuration protocol; the host firewall zone allows it |
| **EST** | Eastern Standard Time (UTC−5); the time zone for the timestamps in this report |
| **Forward authentication** | A proxy pattern where each request is checked against an identity provider before it is served |
| **Host-network container** | A container that shares the host's network namespace instead of using its own |
| **HSA** | Host security assessment; the prefix of this report's engagement ID (`HSA-2026-11`) |
| **HTTP** | Hypertext Transfer Protocol; the protocol served by the reverse proxy |
| **ICMP** | Internet Control Message Protocol; used for ping and allowed by the campus border |
| **Journal** | The systemd log store; here, the copy that started late |
| **LogQL** | The query language used to search logs in Loki |
| **Loki** | The log store queried with LogQL |
| **Mesh** | The WireGuard-based overlay network that delivers the services |
| **Messages log** | The rsyslog file that held the complete SSH record |
| **MTTD** | Mean time to detect; here, the interval from first failure to alert for one run |
| **nftables** | The Linux packet-filter framework used by the mesh |
| **`noDataState`** | The alert rule's behavior when its query returns no series |
| **PAM** | Pluggable Authentication Modules; supplies lockout and session setup |
| **Peer** | A device enrolled in the mesh |
| **Per-source penalty** | An SSH feature that refuses a source after repeated failures |
| **Replay** | Re-running a rule query against recorded logs; proves logic, not deployment |
| **Reverse proxy** | A server that terminates client connections and forwards to backends |
| **Rogue peer** | A mesh device enrolled without authorization, or one whose enrollment is stolen |
| **SSO** | Single sign-on |
| **UDP** | User Datagram Protocol; carries WireGuard on port 51820 |
| **Vantage** | The network position from which a test was launched |
| **Virtual host** | A hostname-based site served by the reverse proxy |
| **VM** | Virtual machine; the campus test host ran as a VM |
