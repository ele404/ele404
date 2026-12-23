# Hi, I'm Alexandro Cavociello

IT student at ITS Umbria Academy (Digital Infrastructures and Cloud Management, Italy) and part-time student in Computer Science for Digital Communication at the University of Camerino (UNICAM), heading towards cloud security and DevOps. These are the projects I learn with: small tools and infrastructure code, tested and documented, each with a plain list of what it does not do.

## Certifications

| Certification | Status |
|---|---|
| LPI Linux Essentials | Done |
| eJPT (INE) | Studying |
| AWS Certified Cloud Practitioner | Planned |
| HashiCorp Terraform Associate | Planned |

## Start here

| Project | What it shows |
|---|---|
| [secure-cloud-lab](https://github.com/ele404/secure-cloud-lab) | The whole loop: Terraform builds an insecure AWS lab, my audit tool finds the problems, a one-variable change fixes them, a script compares the two reports |
| [terraform-aws-baseline](https://github.com/ele404/terraform-aws-baseline) | Terraform modules for a private network, a locked-down bucket, an instance without SSH and MFA enforced by policy |
| [k8s-secure-app](https://github.com/ele404/k8s-secure-app) | A small app in a non-root container, with restrictive Kubernetes manifests and an image scan that blocks the build |
| [ci-security-pipeline](https://github.com/ele404/ci-security-pipeline) | Reusable GitHub Actions workflows for tests, secrets, dependencies and containers |
| [actions-audit](https://github.com/ele404/actions-audit) | Finds the GitHub Actions patterns that let a stranger run code in a pipeline or steal its secrets |
| [reconmap](https://github.com/ele404/reconmap) | Recon for authorized labs: host discovery, nmap in phases, DNS mapping, suggested next commands |

## Everything else

**Cloud security**

- [aws-security-audit](https://github.com/ele404/aws-security-audit): read-only audit of S3, security groups and IAM, plus offline analysis of CloudTrail logs
- [iam-paths](https://github.com/ele404/iam-paths): who can become administrator of an AWS account, and through which steps
- [canarykeys](https://github.com/ele404/canarykeys): decoy AWS keys that send an email the first time someone uses them

**Infrastructure**

- [ansible-ubuntu-hardening](https://github.com/ele404/ansible-ubuntu-hardening): hardens Ubuntu Server without locking you out

**Pentest tooling, for authorized labs only**

- [pentest-scripts](https://github.com/ele404/pentest-scripts): port scanner, web enumerator and read-only service checks
- [pentest-reporter](https://github.com/ele404/pentest-reporter): turns tool output and findings into a report, with a CVSS 3.1 calculator
- [lanterna](https://github.com/ele404/lanterna): an offline, rules-first pentest co-pilot that keeps the whole engagement state, suggests the next step with its reason (including links across hosts that are easy to miss) and drafts the report. The full version, the one to install.
- [lanterna-mvp](https://github.com/ele404/lanterna-mvp): the original proof-of-concept behind it, smaller and simpler to read

**Notes**

- [ejpt-notes](https://github.com/ele404/ejpt-notes): my methodology and command notes for the eJPT

## What has not been proven yet

I am still learning the cloud part. The AWS and Terraform projects have run against an emulator (moto), not a real account; the Ansible playbook has not been applied to a real server, and the Kubernetes manifests have been validated but not deployed. Each README says what was tested and how.

## How I work

- Small commits, and a README for every project.
- For software: tests that run without any external service, and a plain list of limits.
- Offensive tools are for authorized use only: my own labs, practice platforms and exams that allow them. reconmap refuses targets outside private address ranges unless told otherwise, and has a [responsible-use page](https://github.com/ele404/reconmap/blob/main/docs/responsible-use.md).
