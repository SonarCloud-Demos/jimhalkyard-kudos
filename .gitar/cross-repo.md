# Cross-repository analysis

Gitar already discovers related repositories under the same owner on every Enterprise review. Name here only the relationships discovery can miss, such as consumers that call this service over HTTP or read its tables without sharing a package, and what must stay consistent.

## Repositories that depend on this one

`[[ORG]]/[[FRONTEND_REPO]]` and `[[ORG]]/[[MOBILE_REPO]]` call the APIs this repository publishes. `[[ORG]]/[[CLIENT_SDK_REPO]]` wraps this service's endpoints. Request and response fields must stay compatible with them.

## Data consumers

`[[ORG]]/[[DATA_JOBS_REPO]]` reads the database tables this repository owns. `[[ORG]]/[[ANALYTICS_REPO]]` consumes events this service publishes. Column names and event schemas must stay compatible with them.

## Repositories to exclude

Ignore `[[ORG]]/[[ARCHIVED_REPO]]` (archived).
