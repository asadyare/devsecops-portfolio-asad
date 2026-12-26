# DevSecOps Portfolio

Welcome to my DevSecOps Portfolio. This repository is the entry point to the DevSecOps portfolio.
It links all projects that together demonstrate end to end security
across build, deploy, runtime, and governance.

## Table of Contents

### DevSecOps Portfolio Index

This portfolio is designed as a system, not
standalone projects. Each repository has a single responsibility and
produces evidence consumed by others.

[AWS Guardrail Scanner](https://github.com/asadyare/aws-guardrail-scanner)

Read-only account audit:
Python and boto3 CLI that checks one AWS account against CIS AWS Foundations
Benchmark v3.0.0 and AWS Foundational Security Best Practices controls. It
can print a table, JSON, or SARIF, and exit non-zero when a finding meets
`--fail-on`. It does not call write APIs. Tests use pytest and moto and do
not call AWS. Pytest is configured to fail the run under 80% coverage.

Controls: account and bucket S3 Block Public Access, public ACLs and bucket
policies, IAM console MFA, root access keys and root MFA, access-key age,
security groups open to SSH, RDP, or all ports, default security groups,
multi-Region CloudTrail, and EBS encryption by default.

Tools: Ruff, mypy, pytest, Bandit, pip-audit, and Trivy on the container image.

`Python 3.12` `boto3` `pytest` `moto` `Docker`

[AWS Guardrail Pipeline](https://gitlab.com/asadyare/aws-guardrail-pipeline)

GitLab CI baseline:
Account-level Terraform guardrails, checked before anyone has credentials to
apply them. Default jobs do not run `terraform apply` and do not call AWS.
`guardrail-compliance` reads Terraform plan JSON with the Python standard
library. The control gate waits for the project-owned checks and fails the
pipeline when that report misses a high or critical control. CI evaluates a
committed plan fixture, and `terraform test` uses a mocked AWS provider. A
manual job can assume a role with GitLab OIDC and run a pinned commit of the
scanner above. The repository does not store static AWS keys.

Controls: account S3 Block Public Access (all four settings), EBS encryption
by default in two regions, a multi-Region CloudTrail with log validation and
a KMS-encrypted log bucket, an IAM password policy (length 14, complexity,
24 passwords remembered, 90-day maximum age), a service control policy that
denies tampering and is left unattached in the example, and AWS Config
managed rules for the same set.

Tools: Ruff, mypy, pytest, Bandit, pip-audit, Semgrep SAST, secret detection,
Checkov, Trivy config, KICS, Terraform validate, and the control gate.
Checkov and Trivy config fail the job on high and critical findings. The
GitLab SAST, secret detection, and KICS template jobs upload reports. GitLab
OIDC is used only by the manual live-read job.

`GitLab CI` `Terraform` `Python 3.12` `Checkov` `Trivy` `OIDC`

Completed 5-stage hands-on cybersecurity roadmap. Each lab is a separate
repository with notes and evidence from that stage.

[How Systems Talk](https://github.com/asadyare/how-systems-talk)

Stage 1 networking lab:
Linux, TCP/IP, DNS, HTTP, TLS, and cookie and session behaviour, captured
with Wireshark and Burp Suite. An offline Python analyser,
`scripts/pcap_summary.py`, reads committed pcaps and reports DNS queries,
TCP handshake candidates, and plaintext HTTP request lines. It does not
sniff live traffic or decrypt TLS. CI runs pytest, a screenshot metadata
check, and a Gitleaks scan of the full Git history.

Scope: network interfaces and routes, DNS lookup, TCP handshake and
teardown, TLS certificate checks, login token storage, and cookie
attributes versus Local Storage.

Tools: pytest, Gitleaks, and the offline pcap summary script.

`Linux` `Wireshark` `Burp Suite` `Python` `TCP/IP` `TLS`

[JWT Auth Lab](https://github.com/asadyare/jwt-auth-lab)

Stage 2 identity lab:
A FastAPI login service issues HS256 JWTs from scratch. The lab covers
authentication versus authorisation, least privilege, and an OAuth 2.0
authorisation-code flow with PKCE against a local Keycloak realm, plus
OIDC state and nonce checks. A stolen-token replay shows that a copied
bearer token still works after client-side logout. Hardening adds
signature and algorithm checks, owner and role checks, `jti` revocation,
refresh-token rotation, and pytest security tests. CI runs those tests,
pip-audit, and a digest-pinned Gitleaks scan.

Scope: JWT login, BOLA and BFLA checks, stolen-token replay, logout and
refresh-token reuse, OAuth 2.0 and OIDC, and MFA limits on a stolen token.

Tools: pytest, pip-audit, Gitleaks, FastAPI, and Keycloak.

`IAM` `OAuth 2.0` `OIDC` `JWT` `Python`

[OWASP Break-and-Fix Lab](https://github.com/asadyare/owasp-break-fix-lab)

Stage 3 application security lab:
OWASP Top 10 bugs for SQL injection, stored XSS, SSRF, and IDOR are
reproduced in a FastAPI app, proven with failing pytest cases, and fixed
in application code. Semgrep and OWASP ZAP were run against the planted
bugs and compared with manual testing. SHA-pinned GitHub Actions run
pytest, Semgrep with `--error`, Gitleaks, and pip-audit on push and pull
request.

Scope: SQL injection, stored XSS, IDOR, SSRF, scanner coverage from the
Semgrep and ZAP comparison, and CI regression checks for the application
fixes.

Tools: pytest, Semgrep, OWASP ZAP, Gitleaks, and pip-audit.

`OWASP Top 10` `Semgrep` `OWASP ZAP` `GitHub Actions` `Python`

[Kubernetes & Cloud Hardening Lab](https://github.com/asadyare/k8s-cloud-hardening-lab)

Stage 4 Kubernetes and cloud hardening lab:
A local Minikube cluster with Calico runs Kubernetes Goat. A privileged
container escape is replaced with a SHA256-pinned Chainguard image that
runs as non-root, with a read-only root filesystem and all capabilities
dropped. Wildcard RBAC is replaced with a namespace-scoped Role. Secrets
move from plaintext environment values to AWS Secrets Manager, IRSA, and
External Secrets Operator. Calico default-deny ingress NetworkPolicies
block untrusted pod traffic. Hardened Terraform covers least-privilege
IAM, S3 public access block and KMS encryption, security-group-to-security-group
Postgres, and encrypted EBS. SHA-pinned GitHub Actions run Trivy, Checkov,
and Gitleaks. An active `protect-main` ruleset requires those checks
before merge.

Scope: container escape and non-root hardening, RBAC wildcard fix, secrets
with IRSA, default-deny NetworkPolicies, Terraform IAM, S3, security group,
and KMS hardening, and a fail-closed CI gate.

Tools: Trivy, Checkov, Gitleaks, and GitHub Actions.

`Kubernetes` `Calico` `Terraform` `AWS IAM` `Trivy` `Checkov` `Gitleaks` `GitHub Actions`

[Detection & Response Lab](https://github.com/asadyare/detection-response-lab)

Stage 5 detection and response lab:
A local Docker Compose SIEM runs Nginx, Promtail, Loki, and Grafana on
`127.0.0.1`. Benign fixtures and a 4-stage attack chain feed 6 Sigma rules
and Loki LogQL alerts mapped to MITRE ATT&CK. Falco runs live with
`modern_ebpf` and custom container rules, with false-positive notes from
Docker Desktop healthchecks. AWS CloudTrail fixtures cover IAM persistence,
privilege escalation, and `StopLogging`. A Python script builds a unified
UTC incident timeline, and a NIST SP 800-61 runbook covers compromised
account and IAM response. SHA-pinned GitHub Actions replay the fixtures,
validate Falco rules, and run Gitleaks. An active `protect-main` ruleset
requires those checks before merge.

Scope: SIEM log collection, brute force, web exploit probes, sensitive
path reconnaissance, bulk export, container runtime detection, CloudTrail
IAM and logging detections, incident timeline, and the IR runbook.

Tools: Sigma validation, fixture replay, Falco rule validation, and Gitleaks.

`Loki` `Promtail` `Grafana` `Sigma` `Falco` `CloudTrail` `MITRE ATT&CK` `NIST SP 800-61` `GitHub Actions`

[Frontend Application](https://github.com/asadyare/portfolio-frontend)

Cloudflare Pages:
User facing application deployed with secure CI pipelines and protected by
downstream controls.

[Shared CI and Security Workflows](https://github.com/asadyare/portfolio-ci-cd-security)

Centralised CI
security workflows for secret scanning, dependency checks, container scanning, and policy validation used by all repositories.

[Daily Security Automation](https://github.com/asadyare/portfolio-daily-security)

Scheduled security
scans, alerting, and weekly reporting for post merge and post deploy
risk.

[Kubernetes Security](https://github.com/asadyare/portfolio-k8s-security)

Cluster security, workload hardening, network isolation, and runtime detection.

[Threat Modeling and Risk Register](https://github.com/asadyare/portfolio-threat-model)

Threat analysis, risk register, and control to evidence mapping.

Security Lifecycle Coverage Plan Threat modeling and risk analysis

Build CI security scanning and policy enforcement

Deploy Kubernetes admission, networking, and TLS controls

Run Runtime detection with Falco

Monitor Metrics, logs, alerts, and reports

Evidence CI logs Security alerts Weekly reports Runtime events

### Architecture

[![DevSecOps Architecture](diagrams/architecture.png)](diagrams/architecture.png)

Printable architecture pack documents CI, Kubernetes, runtime detection, and observability.

[DevSecOps Architecture pack](diagrams/DevSecOps_Architecture_Pack.pdf)

### Security Model Summary

- CI prevents insecure changes.
- Kubernetes enforces least privilege.
- Runtime detection catches active threats.
- Reporting provides governance and evidence.

This index represents the full security lifecycle.

Each project is linked to its own repository with detailed instructions on how to set it up and use it. Feel free to explore and reach out if you have any questions or suggestions.

## Contact

You can contact me via [walasaqo@gmail.com](mailto:walasaqo@gmail.com) or connect with me on [LinkedIn](https://www.linkedin.com/in/asad-hassan-20b540313/).

## License

This portfolio is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
