---
marp: true
theme: forge
paginate: true
footer: Personal SWE stack · Dec 2026
title: Personal SWE stack pitch
author: Saurav
---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# One login. One repo. No drift.

A self-hosted engineering stack for 1 to 10 people

<span class="small">Saurav · Dec 2026</span>

<!--
Pitch: one Keycloak login, the repo as the source of truth, and no tracker drift. Everything self-hosted on Docker.
-->

---

## The problem: tracker drift

<div class="cols">
<div>

<div class="flow">
<div class="card"><h3>Tracker</h3><p>says done</p></div>
<div class="arrow red">✕</div>
<div class="card"><h3>Code</h3><p>does otherwise</p></div>
</div>

### Same feature. Two truths.

Biggest gap in today's SDLC: Jira-style trackers drift from the real code.

</div>
<div>

### Where it shows up

- Tickets go stale after merge
- Specs live outside the repo
- Docs lag behind the code
- Every tool has its own login

</div>
</div>

<!--
Saurav's framing: the biggest problem in the current SDLC is drift between the tracker and the real implementation.
-->

---

## Principle: the repo is the source of truth

<div class="cols">
<div>

<div class="cols">
<div class="card"><h3>Specs</h3><p><code>specs/&lt;feature&gt;/</code> in md</p></div>
<div class="card"><h3>Docs</h3><p><code>docs/</code> built to a site</p></div>
<div class="card"><h3>Feature map</h3><p>markmap built from <code>specs/</code></p></div>
<div class="card"><h3>Issues and PRs</h3><p>Forgejo, linked to code</p></div>
</div>

</div>
<div>

### Ground rules

- Open source, self-hosted
- Docker Compose or K8s
- One Keycloak login
- No paywalled core features

</div>
</div>

<!--
Everything that describes the product lives next to the code and changes in the same PR.
-->

---

## The stack at a glance

<div class="card dark"><strong>Keycloak</strong> · one login for every tool below</div>

<br>

<div class="flow">
<div class="card"><span class="label">Sketch</span><h3>draw.io</h3></div><div class="arrow">→</div>
<div class="card"><span class="label">Design</span><h3>Penpot</h3></div><div class="arrow">→</div>
<div class="card"><span class="label">Plan</span><h3>AFFiNE</h3></div><div class="arrow">→</div>
<div class="card peach"><span class="label">Spec</span><h3>Spec Kit md</h3></div><div class="arrow">→</div>
<div class="card"><span class="label">Code</span><h3>Forgejo</h3></div><div class="arrow">→</div>
<div class="card"><span class="label">Ship</span><h3>Actions</h3></div>
</div>

<br>

<div class="cols3">
<div class="card mint"><h3 class="teal">Docs</h3><p>Sveltepress site</p></div>
<div class="card mint"><h3 class="teal">Drift check</h3><p>Script in Actions</p></div>
<div class="card mint"><h3 class="teal">Runs on</h3><p>Docker Compose</p></div>
</div>

<!--
Flow: sketch, design, plan, spec, code, ship. Tools without a login sit behind oauth2-proxy.
-->

---

## Code, CI and tracking: Forgejo

<div class="cols">
<div class="card dark">

<span class="label">Pick</span>

### Forgejo + Actions

Git, CI, issues and project boards in one app

**Paywall: none**

</div>
<div>

### Why

- Light: one container plus a runner
- Actions-compatible CI
- Assignees, milestones, labels, PR links
- Keycloak via built-in OIDC

### Alternatives

- **Gitea:** gates audit log, 2FA, SAML in Enterprise
- **GitLab CE:** heavy. Epics and group sync paid.

</div>
</div>

<!--
Forgejo covers code, CI and assigned dev work. Gap: no epics; milestones stand in for sprints.
-->

---

## Specs and docs: Sveltepress

<div class="flow">
<div class="card"><h3>Write</h3><p>Plain md in <code>docs/</code> and <code>specs/</code></p></div><div class="arrow">→</div>
<div class="card"><h3>Copy + build</h3><p>CI copies into <code>src/routes</code>, builds</p></div><div class="arrow">→</div>
<div class="card"><h3>Serve</h3><p>nginx behind oauth2-proxy</p></div>
</div>

<div class="cols">
<div>

### Why Sveltepress

- Svelte, matches the app stack
- Static files. Cheap to host.
- markmap and Mermaid via small components

</div>
<div>

### Alternatives

- **VitePress:** reads `docs/` as is. Mermaid viewer plugin.
- **MkDocs Material:** maintenance only to May 2027

</div>
</div>

<!--
Docs and Spec Kit specs are plain markdown in the repo. Sveltepress was Saurav's pick on Dec 8. The copy step is untested.
-->

---

## Plan and design

<div class="cols3">
<div class="card">

<span class="label">Plan and notes</span>

### AFFiNE

- Docs, canvas, kanban in one
- Free up to 10 seats
- No assignees: dev work goes to Forgejo

<span class="small">Alt: BookStack, Excalidraw</span>

</div>
<div class="card">

<span class="label">Design</span>

### Penpot

- Figma-class, open source
- OIDC and LDAP built in
- No paywall found

<span class="small">Alt: Graphite, Quant-UX</span>

</div>
<div class="card">

<span class="label">Diagrams</span>

### Mermaid + draw.io

- Mermaid: text in git, reviewed in PRs
- draw.io: free-hand, behind oauth2-proxy

<span class="small">Alt: D2, LikeC4, Excalidraw</span>

</div>
</div>

---

## SSO and paywall check

<div class="cols">
<div>

| Tool | Paywall | Keycloak login |
| --- | --- | --- |
| Keycloak | None | Is the login |
| Forgejo | None | Built-in OIDC |
| AFFiNE | **Free to 10 seats** | Built-in OIDC |
| Penpot | None found | Built-in OIDC |
| draw.io | None | oauth2-proxy |
| Docs site | None | oauth2-proxy |

</div>
<div class="card peach">

### <span class="red">Ruled out</span>

- Plane CE: SSO paid
- OpenProject: SSO add-on
- Docmost: SSO in Business
- Planka: OIDC moved to Pro
- Outline: BSL licence

</div>
</div>

<span class="small">Rule: most features free when self-hosted, every login through Keycloak.</span>

---

## How drift is prevented

**Rule:** the repo holds scope. The tracker only holds work in flight.

<div class="cols">
<div class="card"><h3>1 · Specs hold scope</h3><p>One spec.md per feature. Each requirement gets an FR ID.</p></div>
<div class="card"><h3>2 · Issues come from specs</h3><p>CI opens one Forgejo issue per spec.</p></div>
<div class="card"><h3>3 · PRs close issues</h3><p><code>Closes #N</code> required. Code and tests tagged with the FR ID.</p></div>
<div class="card peach"><h3 class="red">4 · CI fails on drift</h3><p>FR with no code, tag to a missing FR, issue with no spec.</p></div>
</div>

<span class="small">Feature map: markmap generated from <code>specs/</code> plus issue state. Never hand-kept.</span>

---

## Deploy: Docker Compose on one host

<div class="flow">
<div class="card peach"><h3>1 · Keycloak</h3><p>and oauth2-proxy</p></div>
<div class="card"><h3>2 · Forgejo</h3><p>and Actions runner</p></div>
<div class="card"><h3>3 · AFFiNE</h3><p>notes and planning</p></div>
<div class="card"><h3>4 · Penpot</h3><p>and draw.io</p></div>
<div class="card"><h3>5 · Docs site</h3><p>built by Actions</p></div>
</div>

<br>

<div class="cols3">
<div class="card"><h3>One compose file</h3><p>All services, one host</p></div>
<div class="card"><h3>Login first</h3><p>Keycloak goes up before anything else</p></div>
<div class="card"><h3>Grows later</h3><p>Same tools on K8s with Helm</p></div>
</div>

---

<!-- _class: lead -->
<!-- _footer: '' -->

# Next: three steps

1. **Host:** pick the machine for the compose stack
2. **Compose file:** write it, start with Keycloak
3. **Docs site:** test the Sveltepress copy step
