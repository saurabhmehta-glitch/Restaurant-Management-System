# Security Policy

## Project status

This repository is a development/demo application. Authentication and authorization are not currently included in the project scope. Do not deploy the API to a public or production environment without adding access controls and reviewing the deployment configuration.

## Reporting a vulnerability

Please do not publish exploitable details in a public issue. Contact the repository owner privately through the contact method listed on their GitHub profile. Include a description, steps to reproduce and potential impact. Avoid including real credentials or personal data in reports.

## Secrets and configuration

- Keep passwords, tokens and private keys out of source control.
- Use environment variables for local database credentials.
- If a secret is accidentally committed, revoke or rotate it immediately. Removing it in a later commit does not make the exposed secret safe.
