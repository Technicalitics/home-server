# Self-Hosted Server Security Assessment — Public Report

**Author:** Liam Nicoll  
**Contact:** https://github.com/technicalitics · https://www.linkedin.com/in/liam-nicoll/  
**Engagement window:** 2026-11-20 – 2026-12-05  
**Report date:** 2026-12-14  
**Classification:** Public — sanitized  

---

## What this is

A sanitized security assessment and detection-validation report for a single self-hosted Linux server on a campus network. The server was tested from three positions: the campus network, an enrolled peer on a private mesh VPN, and the internet. The work covers 18 authorized attack events, 16 findings, remediation, and live validation of the SSH detection rules.

The report is written for technical and security reviewers. It follows the structure used by NIST SP 800-115, PTES, CREST, and the IIA Global Internal Audit Standards.

## Start here

| File | What it is |
|---|---|
| [`REPORT.md`](REPORT.md) | The full report: scope, methodology, findings, detection validation, risk, remediation, timeline, and evidence index |
| [`REPORT.pdf`](REPORT.pdf) | Portable copy of the report |
| [`header.tex`](header.tex) | LaTeX header used to keep headings with their tables when rebuilding the PDF |

If you have five minutes, read Section 1 (Executive summary) and Section 6 (Detection validation).

## Headline result

A 66-attempt SSH password attack produced **zero alerts**. The evidence was captured for the whole attack. No SSH detection rule existed at the time; the first rule file was created after the attack ended. A separate telemetry gap limited the journal copy, but it is recorded as its own finding, not as a second cause.

After remediation, the five original SSH rules have each fired on live traffic. The claim is qualified:

- Burst, spray, enumeration, and authentication-failure rules replay the original attack and have live fires.
- The current penalty rule counts penalty activations and does not cross on the original dataset. It was live-proven against a repeated-activation test.
- The spray rule fired live on a burst, not on a slow spray. The slow-spray scenario remains replay-only.
- A sixth SSH rule, success-after-failure, is deployed but is not part of the five-rule claim.

The overall rating is **Medium**. The remaining drivers are log injection, configuration drift, the slow-spray scenario, distributed low-rate attacks, and dependence on the campus border.

## Scope and disclaimer

This was a self-authorized assessment of a server owned and operated by the author. No client, employer, or third party commissioned it. No third-party system was tested. The campus border was observed from the outside only.

The report is not legal advice, a compliance certification, or a warranty that the system is free of vulnerabilities outside the tested paths.

## Sanitization

The report removes IP addresses, hostnames, the institution name, usernames, and mesh identifiers. It retains service names, generic ports, rule names, sanitized rule logic, and the evidence counts needed to make the claims checkable.

Appendix D records the removal list, the retention list, and the verification checks.

## Rebuilding the PDF

The PDF was generated with `pandoc` and `xelatex`:

```bash
pandoc REPORT.md -o REPORT.pdf \
  --pdf-engine=xelatex \
  --include-in-header=header.tex \
  -V geometry:margin=0.9in \
  -V fontsize=10pt \
  -V linestretch=1.05
```

## Attribution

The report is the author's work. If you reuse the structure or the lessons, attribute the source and keep the self-authorized, no-third-party disclaimer.
