# Ouroboros Research Manuscript Archive

[![public-ci](https://github.com/mmjbds/ouroboros-papers/actions/workflows/public-ci.yml/badge.svg)](https://github.com/mmjbds/ouroboros-papers/actions/workflows/public-ci.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

The Ouroboros Project is a research program on AI systems that must reason about their own causal footprint, learn from action and failure, and carry auditable evidence into consequential decisions.

This repository is a source-manuscript archive. It is not the complete SOVEREIGN product, a model release, a production deployment, or a record of private training and customer systems.

## Manuscripts

| File | Research object |
|------|-----------------|
| `paper1_reflexive_intelligence.tex` | Reflexive intelligence in observer-participant environments |
| `paper2_reflexbench.tex` | Observer-depth evaluation and ReflexBench |
| `paper2_reflexbench_chinaxiv.tex` | ReflexBench source variant |
| `paper3_multi_reward_grpo.tex` | Multi-reward learning dynamics |
| `paper4_ouroboros_v22.tex` | Ouroboros architecture manuscript |
| `paper5_cognitive_lifecycle.tex` | Cognitive lifecycle and failure memory |
| `paper6_cognitive_reward_topology.tex` | Cognitive reward topology |

The two ReflexBench figure dependencies are included under `figures/`. The public CI compiles every listed manuscript and verifies [`CHECKSUMS.sha256`](CHECKSUMS.sha256). A passing build establishes source completeness for that commit; it does not validate the papers' scientific claims.

Submission and publication states can change independently of source files. Use the canonical public paper index and DOI records rather than badges or filenames:

- Paper index: https://mianzhang.org/papers/
- KDD 2026 technical index: https://mianzhang.org/papers/kdd-2026/
- Zenodo portfolio: https://zenodo.org/records/20027295

## Public and Private Boundary

Public manuscript source may describe concepts, definitions, formulas, experiments, and stated limitations. This repository does not release production orchestration, exact operational weights or thresholds, private prompts or datasets, tuning history, customer material, deployment automation, or unpublished research not present in the committed manuscripts.

The public release boundary is maintained at:
https://github.com/mmjbds/mianzhang.org/blob/main/OPEN_SOURCE_BOUNDARY.md

## Community

- Open research community: https://mianzhang.org/community/
- GitHub Discussions: https://github.com/mmjbds/mianzhang.org/discussions
- Contribution guide: https://github.com/mmjbds/mianzhang.org/blob/main/.github/CONTRIBUTING.md
- Repository contribution guide: [CONTRIBUTING.md](CONTRIBUTING.md)
- Private security route: [SECURITY.md](SECURITY.md)

## License

Author-created manuscript source is licensed under CC BY 4.0. Third-party style files, names, marks, figures, and other material retain their own terms. See [CONTENT_AND_MEDIA_LICENSE.md](CONTENT_AND_MEDIA_LICENSE.md).
