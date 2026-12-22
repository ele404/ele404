# Hi, I'm Alexandro Cavociello

IT student at ITS Umbria Academy (Digital Infrastructures and Cloud Management, Italy) and part-time student in Computer Science for Digital Communication at the University of Camerino (UNICAM), heading towards cloud security and DevOps. So far I have published one Python tool with automated tests, and my study notes for the eJPT.

## Certifications

| Certification | Status |
|---|---|
| LPI Linux Essentials | Done |
| eJPT (INE) | Studying |
| AWS Certified Cloud Practitioner | Planned |
| HashiCorp Terraform Associate | Planned |

## Projects

### Software: [reconmap](https://github.com/ele404/reconmap)

[![CI](https://github.com/ele404/reconmap/actions/workflows/ci.yml/badge.svg)](https://github.com/ele404/reconmap/actions/workflows/ci.yml)

A single-file recon tool for authorized labs: host discovery, nmap scans in phases, DNS mapping (records, zone transfer, subdomain brute force, crt.sh), and suggested next commands per service.

- More than 140 tests that need no network and no nmap, run by [CI](https://github.com/ele404/reconmap/blob/main/.github/workflows/ci.yml) on Python 3.9 and 3.13
- Python standard library only; the `scan` command also needs nmap
- What it does not do, and what was not tested, is written in its [limitations](https://github.com/ele404/reconmap#limitations)

### Documentation: [ejpt-notes](https://github.com/ele404/ejpt-notes)

My methodology and command notes for the eJPT, by course module and by exam domain. It is study material, not software: automated checks cover links and structure, not the commands.

### Next

More enumeration tools and a report generator for the pentest side, then AWS security auditing, Terraform and Ansible. None of these is public yet, and I am still learning the cloud and DevOps part.

## How I work

- Small commits, and a README for every project.
- For software: tests that run without any external service, and a plain list of limits.
- Offensive tools are for authorized use only: my own labs, practice platforms and exams that allow them. reconmap refuses targets outside private address ranges unless told otherwise, and has a [responsible-use page](https://github.com/ele404/reconmap/blob/main/docs/responsible-use.md).
