# Dogfooding Gemara before the mentorship: a newcomer's walkthrough

**Author:** Gourav Jain ([@gouravj25551-afk](https://github.com/gouravj25551-afk))
**Written:** December 2026, as pre-work for the LFX "Dogfooding Gemara's Onboarding" mentorship
**Full project proposal:** [PROPOSAL.md](PROPOSAL.md)
**Gemara version:** v1.6.0 · **CUE:** v0.18.1 (Homebrew) · **OS:** macOS

## Why I did this

The mentorship asks the mentee to "be the newcomer" in weeks 1–2, then describe Gemara's own work as Gemara artifacts. I wanted to know whether I could actually do that before asking for the role. So I did a small version: I followed the first tutorial as a newcomer. Then I wrote three real Gemara catalogs describing the CI checks that already run in `gemaraproj/gemara`, and validated them with Gemara's own schema.

This document covers what worked, what confused me, and what writing Gemara-for-Gemara taught me about the model. Many newcomer findings were already filed by others, so I link those instead of repeating them and spend the space on what was new.

## 1. The first tutorial

I followed [Write and validate your first control catalog](https://gemara.openssf.org/tutorials/first-control-catalog/) exactly as written.

| Step | Result |
|---|---|
| Install CUE | Worked, but the tutorial assumes Go just to install `cue`. On macOS, `brew install cue` was faster, and no Go was needed for the rest of the tutorial. Already reported in [website#86](https://github.com/gemaraproj/website/issues/86) and [website#102](https://github.com/gemaraproj/website/issues/102). |
| Validate the catalog | Passed. The first run took about 5 seconds while it fetched the module, as the tutorial warns. |
| Break the group name | Got exactly the documented error, including `./my-catalog.yaml:27:12`. |
| Fix it | Passed. |

**Verdict:** the tutorial works end to end and the "break it on purpose" step is the best part. A newcomer learns to read an error before they hit one by accident.

## 2. Error messages a newcomer will hit next

After the tutorial I made the mistakes I'd expect a new author to make and wrote down how each one is reported.

| Mistake | What `cue vet` says | Is it clear? |
|---|---|---|
| Typo in `group` | `invalid value ["EXAMPLE.WEB.ACCESS"] (does not satisfy list.Contains("EXAMPLE.WEB.ACESS"))` | Reads backwards: the *correct* list is called the invalid value. The tutorial explains it, which helps. Filed as [gemara#767](https://github.com/gemaraproj/gemara/issues/767). |
| Typo in `applicability` (`prod` instead of `production`) | Same shape, under `_applicabilityValidation."0-0-0"` | The `0-0-0` index (control, requirement, entry) is not explained anywhere I could find. |
| `metadata.type: Controlcatalog` | `empty disjunction`, listing `CapabilityCatalog` first | Points at the wrong artifact type. Filed as [gemara#685](https://github.com/gemaraproj/gemara/issues/685). |
| Missing `objective` | `controls.0.objective: incomplete value string` | "Incomplete value" is CUE vocabulary. A newcomer would understand "required field missing". |
| `gemara-version: "1.5.0"` validated against v1.6.0 | Accepted silently | Any string is accepted. Open question in [gemara#686](https://github.com/gemaraproj/gemara/issues/686). |
| `author.type: human` (lowercase) | Rejected, `conflicting values "Human" and "human"` | Clear enough once you see it. |

**Possible docs fix (filed as [website#104](https://github.com/gemaraproj/website/issues/104)):** a short "Reading validation errors" reference page that maps the four or five most common CUE messages to plain language (`incomplete value` → required field missing, `empty disjunction` → value not in the allowed list, `_xValidation."i-j-k"` → which entry). The tutorial already teaches one of them well, so this would extend a pattern that works.

## 3. Writing Gemara for Gemara

The program's goal is for Gemara to describe itself with its own model. I tried the first three links of that chain for the specifications repository, using only CI checks that exist today in `.github/workflows/ci.yml` and the `Makefile`.

| File | Type | What it says |
|---|---|---|
| [`capabilities.yaml`](capabilities.yaml) | `#CapabilityCatalog` | What the repo does for adopters: publishes schemas, keeps v1 backward compatible, publishes its own security-insights. |
| [`threats.yaml`](threats.yaml) | `#ThreatCatalog` | What would break those capabilities: an unusable module, a schema that accepts bad artifacts, a breaking change in a minor release, and an unpinned schema download. |
| [`controls.yaml`](controls.yaml) | `#ControlCatalog` | The existing checks (`tidycheck`/`cuefmtcheck`/`lintcue`, `make test`, `make breaking-check`, `make lintinsights`) written as controls linked to those threats. |

All three pass:

```bash
cue vet -c -d '#CapabilityCatalog' github.com/gemaraproj/gemara@v1.6.0 capabilities.yaml
cue vet -c -d '#ThreatCatalog'     github.com/gemaraproj/gemara@v1.6.0 threats.yaml
cue vet -c -d '#ControlCatalog'    github.com/gemaraproj/gemara@v1.6.0 controls.yaml
```

### What this taught me

**1. Most controls already exist. What's missing is the "why".** Every check in `ci.yml` maps cleanly to a threat. Nobody had to invent a control. The threat is only written down in people's heads, and that is the drift risk the program describes.

**2. Some requirements aren't automated, and the model makes that visible.** One requirement I wrote, "a schema-constraint change MUST add or update a `good-*` or `bad-*` fixture" (`GEMARA.SPEC.CTL02.AR02`), is enforced only by reviewers today. Writing it as an assessment requirement made the gap obvious. It's a candidate for a CI check, or an explicit manual step in the policy.

**3. Not every threat gets a control, and that's a legitimate answer.** `make lintinsights` downloads the Security Insights schema by git tag with no checksum (`GEMARA.SPEC.THR04`). Pinning it was proposed in [gemara#618](https://github.com/gemaraproj/gemara/issues/618) and closed as not planned because the target mostly runs in CI. That isn't a mistake to fix. It's a decision, and Gemara's Policy schema has a place for it: accepted risks. A complete dogfooding chain should record decisions like this so a future auditor doesn't re-open them.

**4. References across files are not checked.** I pointed a control at a threat that doesn't exist (`GEMARA.SPEC.THR99`), and at a `reference-id` that isn't in `metadata.mapping-references`. `cue vet` accepted both. Within one file, groups and applicability *are* checked, so a newcomer reasonably assumes references are too. This is already tracked in [gemara#585](https://github.com/gemaraproj/gemara/issues/585) and [gemara#584](https://github.com/gemaraproj/gemara/issues/584), and noted for the policy and risk guides in [website#94](https://github.com/gemaraproj/website/issues/94) and [website#97](https://github.com/gemaraproj/website/issues/97). For the mentorship this matters directly: until it's fixed, the dogfooding chain needs a review step (or a small go-gemara check) that confirms every threat and control reference resolves.

## 4. Questions I'd bring to the mentors

1. Should the dogfooding catalogs live in `gemaraproj/gemara` itself (e.g. a `governance/` folder) or in a separate repo, so they don't appear to be part of the published module?
2. For the specifications repo, is the right "system" the repository (CI and release process) or the schema as a product? I modelled the repository. The other reading would produce very different capabilities.
3. Should accepted risks like #618 go into the Policy now, or wait until the control catalog is approved?

## Scope and honesty note

These catalogs are a draft written by an outsider in one sitting. The threats and controls reflect what I could read in the repository, not decisions the maintainers have made. That is exactly the kind of thing the mentorship's review rounds are for.
