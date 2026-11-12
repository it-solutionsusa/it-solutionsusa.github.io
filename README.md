# it-solutionsusa.github.io

[![site-check](https://github.com/it-solutionsusa/it-solutionsusa.github.io/actions/workflows/site-check.yml/badge.svg)](https://github.com/it-solutionsusa/it-solutionsusa.github.io/actions/workflows/site-check.yml) [![Provenance](https://img.shields.io/badge/provenance-SHA--256%20signed%20%2B%20Bitcoin%20timestamp-f7931a)](PROVENANCE/README.md)

Source of [it-solutionsusa.github.io](https://it-solutionsusa.github.io/): IT audit and security engineering notes by IT Solutions USA, covering Active Directory and VMware vSphere audit guides, vSphere 7, 8 and 9 control baselines, DMARC and email security, and network engineering.

## Automated checks

Every change runs `tools/check_links.py`, which verifies, across every published page:

- every internal link, image, video, script and stylesheet resolves to a file in this repository;
- every page has a title, a meta description and exactly one main heading.

The audit scripts behind the articles are maintained, tested and released in [audit-scripts](https://github.com/it-solutionsusa).

## License

Articles, videos, narration, images and diagrams: (c) 2026 IT Solutions USA, all rights reserved. Code samples: MIT License. See [/license](https://it-solutionsusa.github.io/license).

## Provenance

Every file in this repository is fingerprinted with SHA-256. The fingerprint list is signed with the IT Solutions USA code-signing certificate and timestamped in the Bitcoin blockchain with OpenTimestamps, as proof of authorship and integrity. See [PROVENANCE](PROVENANCE/README.md) to verify.

Documentation, articles, images and other non-code content: © 2026 IT Solutions USA. All rights reserved.
