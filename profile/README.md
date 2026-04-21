# AI4RA

AI4RA builds open, trustworthy, reusable infrastructure for research administration.

This GitHub organization is the home for AI4RA's public-facing technical products and shared assets: prompt and schema libraries, evaluation datasets, execution harnesses, MCP servers, and related reusable infrastructure. In contrast, `ui-insight` should generally remain the home for UI implementations of those products.

## How the repos fit together

A core AI4RA pattern is the evaluation triad:

- [`AI4RA/prompt-library`](https://github.com/AI4RA/prompt-library): prompts, skills, agents, schemas, and component contracts
- [`AI4RA/evaluation-data-sets`](https://github.com/AI4RA/evaluation-data-sets): datasets, artifacts, and scoring references
- `AI4RA/evaluation-harness`: the execution leg that discovers components and datasets, runs evaluations, and records provenance
- [`ui-insight/AI4RA-UDM`](https://github.com/ui-insight/AI4RA-UDM): the shared UDM foundation where applicable

These repositories are coordinated, but they are not interchangeable. Each owns a distinct contract surface and version history.

## Current repositories of note

- [`prompt-library`](https://github.com/AI4RA/prompt-library): versioned prompts, skills, agents, schemas, and component contracts
- [`evaluation-data-sets`](https://github.com/AI4RA/evaluation-data-sets): datasets, artifacts, and scoring references for evaluation
- `evaluation-harness`: evaluation execution, provenance capture, and reproducible run artifacts
- `mcp-efr`: emerging MCP-based workflow support in the AI4RA ecosystem

Other repositories in the organization are either nascent projects or org-supporting infrastructure.

## Boundary with ui-insight

- `AI4RA` should be the home for reusable public-facing products, contracts, catalogs, datasets, harnesses, MCP servers, and related technical assets.
- `ui-insight` should be the home for UI implementations, application shells, and end-user-facing interfaces that consume those products.

This is a working organizational boundary rather than a frozen one. If you think a repository is living in the wrong place, we want that feedback.

## Feedback welcome

We are still shaping the best structure for the AI4RA repository ecosystem. Feedback on repo boundaries, triad coordination, and what belongs in `AI4RA` versus `ui-insight` is welcome.

## Start here

- Website: [ai4ra.uidaho.edu](https://ai4ra.uidaho.edu)
- Project overview: [About AI4RA](https://ai4ra.uidaho.edu/about/)
- General inquiries: [Contact AI4RA](https://ai4ra.uidaho.edu/contact/)
- Updates: [Join our list](https://eepurl.com/i3PwH2) or [browse newsletters](https://ai4ra.uidaho.edu/newsletters/)
- Professional channels: [LinkedIn](https://www.linkedin.com/in/ai4ra-university-of-idaho-69854138a/) and [YouTube](https://www.youtube.com/@AI4RA-UniversityofIdaho)

AI4RA is led by the University of Idaho with partners across the research administration community and is supported by NSF Award [2427549](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2427549).
