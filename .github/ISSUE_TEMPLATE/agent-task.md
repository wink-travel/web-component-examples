---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The Wink web components documentation at https://docs.wink.travel.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Plain HTML examples embedding the Wink web components / booking engine.

**Verify with:**
- Open the changed sample in a browser and check the console for errors

**Constraints for this repository:**
- Samples need a Wink Client ID from an application whose allowed domains include the host. Use clearly marked placeholders; never commit a real client secret.
- Keep each sample self-contained.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
