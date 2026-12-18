# Risk assessment

Gitar already rates authorisation, payments, schema migrations, incompatible public interfaces and destructive data operations as High. This file raises a few more areas. Repository criteria can raise the organisation's assessment but never lower it.

## High risk

- Cryptography and secrets handling: encryption, key management, credential storage, token generation
- CI, build and release configuration: pipeline definitions, deploy scripts, release automation
- Files under `.gitar/`: review policy, rules, skills and configuration

## Medium risk

- Configuration changes: environment variables, feature flags, timeouts
- Alerting and monitoring rules
