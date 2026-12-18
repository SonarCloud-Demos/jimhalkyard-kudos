# Gitar configuration

Gitar reads this folder on every pull request. This page is for the people who maintain it. Gitar does not load it.

| Folder | What it holds |
| --- | --- |
| `review/` | What the code review should look for beyond its defaults, and facts about this repository |
| `rules/` | Checks and automations, each with a `when` condition. Results appear under Verification in Gitar's pull request comment |
| `instructions/` | Facts every Gitar agent needs, such as build and test commands |
| `skills/` | Procedures a developer can ask Gitar to follow in a pull request comment |
| `config/` | Risk, automatic approval and automatic fix policies, read from the default branch |
| `cross-repo.md` | Repositories that depend on this one, for cross-repository analysis |

## Before you commit

- Replace every `[[PLACEHOLDER]]` with a value for this repository.
- Delete any line that does not apply rather than leaving its placeholder.
- Keep each file short and specific. Gitar already reviews for bugs, security issues, performance and test correctness, so add only what is particular to this repository.
- Merge changes through your normal review process. Policy in `config/` takes effect once it is on the default branch.

Comment `gitar display:verbose` on a pull request to see which rules ran and why.
