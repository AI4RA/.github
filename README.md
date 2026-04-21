# AI4RA GitHub Org Files

This is the live `.github` repository for the `AI4RA` GitHub organization.

GitHub uses this special repository in two main ways:

- `profile/README.md` becomes the public organization profile shown at `https://github.com/AI4RA`
- shared community health files such as `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and issue templates become defaults for repositories across the organization unless a repository overrides them

## Included files

- `profile/README.md`: the public-facing organization profile
- `CONTRIBUTING.md`: contribution guidance across AI4RA repositories
- `CODE_OF_CONDUCT.md`: shared community standards
- `SECURITY.md`: vulnerability reporting guidance
- `SUPPORT.md`: where people should go for help
- `.github/ISSUE_TEMPLATE/`: default issue forms for bugs and research administration use cases
- `.github/pull_request_template.md`: a shared pull request template
- `docs/github-org-checklist.md`: a short launch and maintenance checklist for the organization settings
- `docs/ai4ra-github-avatar.png`: the current square avatar asset used for org-profile setup work

## Repository purpose

This repo is the organization-level home for shared governance and contributor-entry surfaces. Repository-specific contracts, catalogs, and evaluation semantics should live in the relevant project repo instead of here.

For AI4RA's current evaluation triad:

- `AI4RA/prompt-library` owns prompts, skills, agents, schemas, and component contracts
- `AI4RA/evaluation-data-sets` owns datasets, artifacts, and scoring references
- `AI4RA/evaluation-harness` owns execution wiring, provenance capture, and run artifacts
- `ui-insight/AI4RA-UDM` remains the shared UDM foundation where applicable

## Maintenance notes

- Keep `profile/README.md` aligned with the current public-facing repository set and ecosystem boundaries.
- Prefer repo-local `README`s, catalogs, and contributor guides for detailed contract and workflow documentation.
- Keep separate repositories, such as `AI4RA/discussions`, checked out beside this repo rather than nested inside it.

## Source notes

This repository reflects the live AI4RA GitHub org surfaces as of 2026-04-21.
