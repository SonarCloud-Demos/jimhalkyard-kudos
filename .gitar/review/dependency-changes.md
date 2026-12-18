# Dependency changes

Gitar's dependency risk checks already flag added or upgraded packages with known vulnerabilities or malicious versions. This file adds hygiene checks those do not cover.

## Scope

Dependency manifests and lockfiles: package.json, requirements.txt, go.mod, Cargo.toml, pom.xml, build.gradle and their lockfiles.

## Also flag

- A new production dependency with a version range that allows minor or major upgrades (such as `^1.0.0`, `>=2.0` or `*`).
- A manifest change with no matching lockfile change, or a lockfile change with no manifest change.
- A new dependency whose licence is on this list: `AGPL-3.0, SSPL-1.0, EUPL-1.1, CC-BY-NC-*, CC-BY-ND-*`.
- A new dependency that is marked deprecated or archived by its registry.

Development-only dependencies may use ranges.
