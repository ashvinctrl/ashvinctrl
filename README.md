# Ashvin Sharma

Computer science student, graduating 2027, looking for VAPT, security analyst and detection engineering roles.

Most of my work is finding and fixing bugs in open-source security tools ([merged pull requests](https://github.com/search?q=is%3Apr+author%3Aashvinctrl+is%3Amerged+-user%3Aashvinctrl&type=pullrequests)).

## Detection engineering

- WithSecureOpenSource/chainsaw: [Sigma rules on Sysmon boolean fields such as `Initiated` could never fire on EVTX](https://github.com/WithSecureOpenSource/chainsaw/pull/252)
- Velocidex/velociraptor: [Sigma `*` and `?` were matched literally, which hid wildcard detections and broke wildcard filters](https://github.com/Velocidex/velociraptor/pull/5183), [bool to string equality in VQL was inverted](https://github.com/Velocidex/velociraptor/pull/5187), plus fixes in [vfilter](https://github.com/Velocidex/vfilter/pulls?q=is%3Apr+author%3Aashvinctrl+is%3Amerged)

## Supply chain and Kubernetes

- kubernetes/kubernetes: [`kubectl cluster-info dump` left pod logs, which often hold secrets, readable by other local users](https://github.com/kubernetes/kubernetes/pull/140189); [limit checks no longer rely on int64 overflow](https://github.com/kubernetes/kubernetes/pull/141181)
- sigstore/cosign: [a bundle entry with no hash crashed verification instead of failing it](https://github.com/sigstore/cosign/pull/5127)
- theupdateframework/go-tuf: [an unescaped delegated role name could point the metadata cache read outside its directory](https://github.com/theupdateframework/go-tuf/pull/810)
- anchore/grype: [one portage package with no digits in its version dropped every match in the scan](https://github.com/anchore/grype/pull/3655)
- aquasecurity/trivy: [CSAF VEX relationships crashed the scan with a nil pointer](https://github.com/aquasecurity/trivy/pull/11067)

## Offensive and OSINT

- projectdiscovery/nuclei-templates: [template for CVE-2026-30958, OneUptime arbitrary file read](https://github.com/projectdiscovery/nuclei-templates/pull/16449); [mongodb-unauth missed every MongoDB 6.0+ server](https://github.com/projectdiscovery/nuclei-templates/pull/16454)
- soxoj/maigret: [SSRF and local file read through report image URLs](https://github.com/soxoj/maigret/pull/2908), plus other fixes
- odysseus-dev/odysseus: owner scoping, path confinement and [SSRF IP pinning](https://github.com/odysseus-dev/odysseus/pull/5727) fixes

## Writeups

- [AcmePay pentest](https://github.com/ashvinctrl/acmepay-ctf-writeup): authorized one-day lab. IDOR, JWT forgery, SSRF through IPv6 loopback, SQL injection, mass assignment and path traversal, with a report and a reproduction script for each finding.

## Projects

- [Provn](https://github.com/ashvinctrl/PROVN): pre-commit scanner in Rust that blocks secrets and proprietary code before they are committed. Regex, entropy and tree-sitter layers, an optional local LLM layer, SARIF output, a GitHub Action, release binaries and a Homebrew tap.

## Certifications

CEH, AWS Solutions Architect Associate, Google Cybersecurity, Microsoft Cybersecurity Analyst

## Contact

[LinkedIn](https://linkedin.com/in/ashvinsharma24) · [Portfolio](https://ashvin-ebon.vercel.app)
