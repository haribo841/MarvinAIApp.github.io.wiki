# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitignore](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/.gitignore) | Versioned file |
| [README.md](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/README.md) | Versioned file |
| [docs](https://github.com/haribo841/MarvinAIApp.github.io/tree/7330a148f2914d817b2054d644634ea0df43ec0b/docs) | Directory |
| [package-lock.json](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/package-lock.json) | Versioned file |
| [package.json](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/package.json) | Versioned file |
| [public](https://github.com/haribo841/MarvinAIApp.github.io/tree/7330a148f2914d817b2054d644634ea0df43ec0b/public) | Directory |
| [server.js](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/server.js) | Versioned file |
| [test](https://github.com/haribo841/MarvinAIApp.github.io/tree/7330a148f2914d817b2054d644634ea0df43ec0b/test) | Directory |
| [tools](https://github.com/haribo841/MarvinAIApp.github.io/tree/7330a148f2914d817b2054d644634ea0df43ec0b/tools) | Directory |

## Checks and evidence

Run `npm test` for the offline-server regression checks. The published status guide distinguishes local tests from the actual SonarQube Cloud quality gate. A green gate is not proof that the legacy model integration works.

The repository documents these check commands:

~~~powershell
npm test
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

Do not use npm start as the quick start: the legacy client/model and Socket.IO dependency mismatch still require work. A key formerly committed to Git must be revoked if it is still active. Never test or publish that credential.
