# Personal SWE stack (1 to 10 people)

Research synthesis. Dec 2026.
Source: Notion research doc "Self-hosted SWE stack: design, tracking, docs".

## Summary

- Goal: one login, one repo, no drift.
- Runs on one host with Docker Compose. Same tools move to K8s later.
- Keycloak is the only login. Tools without OIDC sit behind oauth2-proxy.
- Repo is the source of truth. Tracker only holds work in flight.
- CI fails when spec, issue and code disagree.

## Rules

- OSI open source. Self-hosted.
- Docker or K8s only.
- No paywalled core features when self-hosted.
- Login through Keycloak (or another SSO).
- Docs: plain md in `docs/`, built to a runbook site. Spec Kit SDD.
- Diagrams: Mermaid, interactive in the docs site.
- Out: fair-code, BSL, desktop-only, SaaS-only.

## Picks

| Area | Pick | Alternatives | Paywall | Keycloak login |
| --- | --- | --- | --- | --- |
| Identity | Keycloak | Authelia, Authentik | None | Is the login |
| Code, CI | Forgejo + Actions | Gitea, GitLab CE | None | Built-in OIDC |
| Code tracking | Forgejo issues + projects | Vikunja, Kaneo | None | Same as Forgejo |
| Notes, wiki, planning | AFFiNE | BookStack, Excalidraw | Free to 10 seats | Built-in OIDC |
| Design | Penpot | Graphite, Quant-UX | None found | Built-in OIDC |
| Diagrams (visual) | draw.io | Excalidraw, OpenFlowKit | None | oauth2-proxy |
| Diagrams as code | Mermaid | D2, LikeC4 | None | Renders in docs |
| Feature map | markmap, generated from `specs/` | Mermaid flowchart, Featmap | None | Docs site |
| Drift check | Script in Forgejo Actions | OpenFastTrace, StrictDoc | None | Runs in CI |
| Docs site | Sveltepress | VitePress, MkDocs Material | None | oauth2-proxy |
| Visual builder (optional) | Puck | GrapesJS | Core free | Lives in app |

## Flow

```mermaid
flowchart LR
  KC[Keycloak: one login] -.-> W & D & P & C & DOC
  W[Sketch: draw.io] --> D[Design: Penpot]
  D --> P[Plan: AFFiNE]
  P --> S[Spec: specs/ md]
  S --> C[Code: Forgejo]
  C --> CI[CI: Forgejo Actions]
  CI --> DOC[Docs: Sveltepress]
  CI --> RUN[Deploy: Compose]
```

## Drift (top goal)

Problem: tracker says one thing, code does another.

1. Spec: `specs/<feature>/spec.md` holds scope. Spec Kit IDs: `FR-001`, `SC-001`.
2. Issues: CI opens one Forgejo issue per spec. No scope typed in the tracker.
3. PRs: must say `Closes #N`. Forgejo closes the issue on merge.
4. Code and tests: tagged with the FR ID in a comment.
5. CI fails when: FR has no code or test, tag points to a missing FR, open issue has no spec.
6. Feature map: generated from `specs/` plus issue state. Never hand-kept.
7. Residual risk: code changes with no spec change. PR check asks for a `specs/` change or a `no-spec` label.

## Docs site

- Pick: Sveltepress (Saurav, Dec 8).
- Catch: pages must sit in `src/routes`. CI copies `docs/` and `specs/` in before build.
- Mermaid: no plugin. Small Svelte component: `mermaid` + `@panzoom/panzoom`. Zoom, pan, click.
- Clicks need Mermaid `securityLevel: loose`.
- markmap: vanilla JS. Call `markmap-view` from a component.
- Build in Forgejo Actions. Serve static files from nginx or Caddy behind oauth2-proxy.
- Fallback: VitePress + vitepress-mermaid-viewer. Reads `docs/` with no copy step.

## Tool notes

- Forgejo: one container plus a runner. Assignees, milestones, labels, PR links. No epics. Milestones stand in for sprints.
- Forgejo over Gitea: Gitea gates audit log, 2FA policy, SAML in Enterprise.
- AFFiNE: docs, canvas, kanban in one. No assignee field, no reminders. Dev work goes to Forgejo.
- Penpot: needs Postgres, Redis, S3. OIDC via flags. Free.
- draw.io, docs site: no login of their own. oauth2-proxy `--provider=keycloak-oidc`, `--allowed-group`.
- markmap: leaf holds two links, spec page and Forgejo issue. Fold, zoom, pan built in.

## Rollout (Compose, one host)

1. Keycloak and oauth2-proxy.
2. Forgejo and Actions runner.
3. AFFiNE.
4. Penpot and draw.io.
5. Docs site: built by Actions, served by nginx behind oauth2-proxy.

## Ruled out

- SSO or seats paid: Plane CE, OpenProject, Docmost, AppFlowy, Planka.
- Weak SSO: Taiga, Kanboard.
- Other: Focalboard (unmaintained), Huly (frozen), Outline (BSL), tldraw (license key), Webstudio (self-host not for production).

## Open

1. Host for the compose stack.
2. Compose file, then rollout step 1.
3. Untested: Sveltepress copy step, markmap link clicks.

## Links

- [Keycloak](https://www.keycloak.org/)
- [oauth2-proxy Keycloak OIDC](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/keycloak_oidc)
- [Forgejo](https://forgejo.org/), [linked references](https://forgejo.org/docs/latest/user/linked-references/)
- [AFFiNE](https://github.com/toeverything/AFFiNE)
- [Penpot](https://penpot.app/)
- [draw.io](https://www.drawio.com/)
- [Mermaid](https://github.com/mermaid-js/mermaid)
- [markmap](https://markmap.js.org/docs/markmap)
- [Sveltepress](https://sveltepress.site/)
- [VitePress](https://vitepress.dev/)
- [Spec Kit](https://github.com/github/spec-kit)
- [OpenFastTrace](https://github.com/itsallcode/openfasttrace)
