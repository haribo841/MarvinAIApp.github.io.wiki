# Getting started

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Prerequisites

Node.js 22 or newer for the offline preview and a modern browser. This is source code, not a hosted AI service.

## First useful path

1. Clone the repository and open its root directory.
2. Run the offline preview without installing the historical backend dependencies.
3. Open http://127.0.0.1:3000. The input is intentionally disabled and no model request is sent.

Run from the cloned repository root unless a command changes directory:

~~~powershell
git clone https://github.com/haribo841/MarvinAIApp.github.io.git
cd MarvinAIApp.github.io
npm run preview
~~~

[Read the complete source README](https://github.com/haribo841/MarvinAIApp.github.io/blob/7330a148f2914d817b2054d644634ea0df43ec0b/README.md) before changing versions, configuration or input data.

## Before running anything

Do not use npm start as the quick start: the legacy client/model and Socket.IO dependency mismatch still require work. A key formerly committed to Git must be revoked if it is still active. Never test or publish that credential.
