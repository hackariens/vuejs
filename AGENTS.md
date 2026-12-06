# AGENTS.md

Template repo for Vue.js projects: orchestrates a Docker Swarm deploy of a
`create-vue` app behind Traefik, with Cypress smoke tests.

## Setup

- Clone with submodules: `git clone --recursive ...`
  (`taskfiles/` is a submodule).
- Node version: `.nvmrc` = 24. `npm install` at repo root.
- Copy env: `cp .env.example .env` and set `SERVERNAME`
  (default `vuejs.traefik.me`).
- Local infra prerequisite: [lampy](https://github.com/koromerzhin/lampy)
  running (external `proxylampy` network + Traefik). CI checks it out at
  ref `6.1.1` into `./lampy` and runs `task exec` there.

## Commands

- `task lint:all` — runs `lint:yml`, `lint:md`, `lint:action`,
  `lint:docker`. Ignores `taskfiles/` and `apps/` for yml/md.
- `task create:apps` — generates `apps/` via
  `npx create-vue apps --default` (`apps/` is gitignored).
- `task update:viteconfig` — edits `apps/vite.config.{js,ts}` to add
  `server.allowedHosts: [SERVERNAME]`. Run after `create:apps`.
- `task exec` — full flow: pull images, create apps, update viteconfig,
  deploy stack, wait, list.
- `task shell` — shell into the `www` container.
- `task hooks:install` — point Git at the versioned `.githooks/`
  (pre-commit lint, commit-msg conventional, pre-push Cypress).
- Cypress: `npx cypress run` (or `open`). Reads `.env` via
  `cypress.config.js`; smoke test visits `https://${SERVERNAME}`. CI runs
  with `continue-on-error: true`.
- Release: `release-it` requires branch `main`; runs `task lint:all` in
  `before:init`. npm publish disabled.

## Gotchas

- `apps/` is generated and gitignored; never commit it.
- Deploy fails if the `proxylampy` network (lampy) is not running.
- Compose runs `node:26.8` in container; host Node is 24 per `.nvmrc`.
- `update:viteconfig` assumes `apps/vite.config.{js,ts}` exists and parses
  with regex; breaks if the create-vue template changes.
- No unit tests; only the Cypress e2e smoke test.
