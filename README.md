# AI4RA GitHub Org Files

This directory is set up to become the `.github` repository for the `AI4RA` GitHub organization.

GitHub uses that special repository in two ways:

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
- `docs/github-org-checklist.md`: a short launch checklist for the organization settings

## Suggested publish flow

1. Create a public repository named `.github` inside the `AI4RA` organization.
2. Copy the contents of this directory into that repository.
3. Commit `profile/README.md` on the default branch so the org profile renders.
4. Review `docs/github-org-checklist.md` and update any settings or contact details you want to customize.

## Source notes

This starter package is based on the live AI4RA website and the current public GitHub surface as of 2026-04-19.
