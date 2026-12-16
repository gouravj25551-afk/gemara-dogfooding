# Project Proposal: Dogfooding Gemara's Onboarding

**Program:** LFX Mentorship, Winter 2027 · **Organization:** OpenSSF · **Project:** Gemara
**Applicant:** Gourav Jain ([@gouravj25551-afk](https://github.com/gouravj25551-afk))
**Mentors:** Jenn Power, Hannah Braswell, Eddie Knight, Jason Meridth
**Prototype:** [README.md](README.md) in this repository: a newcomer walkthrough and three validated catalogs for Gemara's own CI

---

## 1. Problem Statement

Gemara asks every project that adopts it to do the same thing. Write down your objectives and the ways you can fail. Turn those into requirements, and the requirements into checks. Then keep logs that prove the checks ran. The OSPS Baseline and FINOS Common Cloud Controls already publish their controls this way.

Gemara has never done this for itself.

That isn't because the project lacks checks. `gemaraproj/gemara` runs schema evaluation, formatting, tidiness, fixture tests, a security-insights lint and a breaking-change check on every pull request. It also runs a weekly OSPS Baseline scan. The problem is that none of these checks is connected to the reason it exists. Why does `make breaking-check` exist? Which promise to adopters does it protect? What should happen when it's skipped? Today the answers live only in the maintainers' heads.

That leads to two concrete problems:

- **Drift.** The program description calls this "the greatest categorical risk" to the project. Without written objectives and failure modes, nobody can tell whether a new schema change, SDK feature or CI step still serves the original design or quietly moves away from it.
- **Onboarding.** A newcomer, the person Gemara most wants to reach, has no complete, real example of the full chain from objective to audit log. Each how-to teaches one artifact type with an invented example (`EXAMPLE.WEB`, `ORG.SSD`). Nothing shows how a real project connects them.

This proposal fixes both the same way. Use Gemara's own model on Gemara, starting from the newcomer's seat. Leave behind one complete, reviewed, validated chain for the two largest initiatives that any adopter can copy.

## 2. Project Understanding

### 2.1 The repositories in scope

| Repository | What it is | In scope |
|---|---|---|
| `gemaraproj/gemara` | The specification: one CUE schema per artifact type at the repo root (`controlcatalog.cue`, `threatcatalog.cue`, `policy.cue`, `evaluationlog.cue`, `auditlog.cue`, …), with `good-*`/`bad-*` fixtures under `test/test-data/` | **Full chain** |
| `gemaraproj/go-gemara` | The Go SDK: loading, validation helpers, OSCAL/Markdown conversion (`gemaraconv/`), bundles (`bundle/`) | **Full chain** |
| `gemaraproj/website` | gemara.openssf.org: tutorials, how-tos, model, ADRs | Friction log and docs fixes |
| `gemaraproj/gemara-mcp` | MCP server | Stretch goal |

The program asks for "a complete chain for a few repos" over "thin coverage of all of them". So the specification and the SDK get the full chain, and the website and MCP server get it only if time remains.

### 2.2 The chain to build

Each item of project work maps to one Gemara artifact type:

```
Initiative objectives       ->  Guidance catalog     (Layer 1)
Initiative features         ->  Capability catalog   (Layer 2)
Initiative failure modes    ->  Threat catalog       (Layer 2)
Requirements for CI checks  ->  Control catalog      (Layer 2, reusing OSPS Baseline where it fits)
Contributor & maintainer    ->  Policy               (Layer 3, incl. mitigated and accepted risks)
  requirements
CI check results            ->  Evaluation logs      (Layer 5)
Pre-release audit           ->  Audit log
```

### 2.3 What already exists, and what doesn't

From reading `.github/workflows/ci.yml` and the `Makefile` of the specification repo:

| Existing check | Make target | Protects against |
|---|---|---|
| Validate CUE schemas | `tidycheck`, `cuefmtcheck`, `lintcue` | A schema change that leaves the module unusable |
| Run Schema Test | `test` | A schema that accepts bad artifacts or rejects good ones |
| Check breaking changes | `breaking-check` (oasdiff against the last v1 release asset) | A breaking change shipped in a v1.x release |
| Validate the security-insights file | `lintinsights` | An invalid statement of the project's own security posture |
| OSPS Baseline Scanner (weekly) | workflow | Drift from the OpenSSF baseline |
| CodeQL (push, PR, weekly) | workflow | Vulnerabilities in the Go code and the GitHub Actions workflows |

**What doesn't exist:** the capability, threat and control catalogs that explain these checks, a policy that says which ones are mandatory and when, and evaluation logs that record whether they passed in Gemara's own format.

### 2.4 Constraints the work must respect

- **Every artifact must pass Gemara's own validation.** Each catalog, policy and log is validated with `cue vet -c -d '#<Type>' github.com/gemaraproj/gemara@<version>`, the same way the fixtures are tested. If Gemara's artifacts don't validate against Gemara's schema, that is a finding to report, not something to work around.
- **Cross-file references are not yet checked by the schema.** My prototype showed that a control can point at a threat that doesn't exist, or at a `reference-id` not declared in `metadata.mapping-references`, and `cue vet` accepts it. This is tracked in gemaraproj/gemara#584 and #585. Until it lands, the chain needs its own check that every reference resolves. I'd write that as a small Go test using go-gemara, which is itself a good dogfooding exercise for the SDK.
- **Follow the ADRs.** In particular ADR 0007 (isolate concepts from code) and ADR 0018 (promote nested concepts to catalogs), so the dogfooding artifacts look like what the project tells adopters to write.
- **Decisions are data.** Not every threat gets a control. For example, pinning the Security Insights schema download was proposed in gemaraproj/gemara#618 and closed as not planned. That belongs in the Policy as an **accepted risk** with its rationale, so a future auditor doesn't re-open it.

### 2.5 Prototype

Before applying I built a small version of weeks 1–6 ([README.md](README.md)):

- Followed the first tutorial as a newcomer and recorded how six common mistakes are reported. One gap that nobody had filed became [gemaraproj/website#104](https://github.com/gemaraproj/website/issues/104): a "Reading validation errors" docs page.
- Wrote [`capabilities.yaml`](capabilities.yaml), [`threats.yaml`](threats.yaml) and [`controls.yaml`](controls.yaml) for the specification repo's existing CI. All three pass `cue vet` against v1.6.0.

The prototype isn't a finished design. Its job is to show that the approach works and to surface the questions the mentors need to answer in week 1 (section 6).

## 3. Technical Approach (in Milestones)

### Milestone 1 (Weeks 1–2): Be the newcomer

1. **Scope:** Work through gemara.openssf.org exactly as a new adopter would: the first tutorial, then every how-to (guidance, threat assessment, control catalog, policy, mapping document, risk catalog, publish-bundle, export to OSCAL) and the Go SDK page. Ship a first small contribution.

2. **Implementation:** Keep a friction log in Markdown with one entry per problem: *where*, *what I expected*, *what happened*, *severity* (blocks onboarding / misleads / cosmetic) and *suggested fix*. Before filing anything, search the existing issues. Many newcomer findings are already filed (website#81, #86, #93, #94, #95, #97, #102), so the log links them instead of duplicating them. Set up local validation (`cue`, `make test`) so every later artifact is checked the same way CI checks fixtures. First contribution: the "Reading validation errors" page from website#104, if the maintainers agree.

### Milestone 2 (Weeks 3–4): Findings, quick fixes, and the design in prose

1. **Scope:** Turn the friction log into work, and agree on *what* to model before writing any YAML.

2. **Implementation:** Rank the friction log by severity. Open PRs for the quick fixes and file well-scoped issues with reproductions for the rest. In parallel, write the objectives, features and failure modes of the specification repo and go-gemara **as plain prose** in a short design doc. Correcting a sentence in review is much cheaper than correcting a catalog. Get mentor sign-off on two scoping questions here: is the "system" the repository or the schema as a product, and where do the dogfooding artifacts live?

### Milestone 3 (Weeks 5–6): Design approved (first evaluation, Feb 26)

1. **Scope:** Guidance, capability and threat catalogs for both initiatives, approved after at least two review rounds.

2. **Implementation:**
   - **Guidance catalog:** Gemara's objectives as guidelines (e.g. "artifacts that validated against v1.x keep validating within v1").
   - **Capability catalog:** the features, extended from the prototype's three capabilities to cover the SDK (loading, conversion, bundling).
   - **Threat catalog:** the failure modes, each linked to the capability it threatens.

   Every file passes `cue vet`. A small go-gemara test loads all three and confirms every cross-reference resolves, covering the gap in #584/#585 for our own artifacts. Review feedback stays in the PR so the reasoning is on record.

### Milestone 4 (Weeks 7–8): Controls and policy

1. **Scope:** A control catalog of CI checks and pre-release steps, and a policy that adopts it.

2. **Implementation:** Map each workflow step and Make target (table in 2.3) to a control, and each control to the threats it mitigates. Where an OSPS Baseline control already expresses the same requirement (branch protection, dependency updates via `dependabot.yaml`, security-insights), reference it through a mapping document instead of writing a duplicate. Mark requirements that are enforced only by reviewers today, such as "a constraint change must add or update a fixture", explicitly as manual. The **policy** then says which controls are required for PRs vs. releases and for contributors vs. maintainers. It also records accepted risks with their rationale, starting with #618.

### Milestone 5 (Weeks 9–11): Coverage and audit

1. **Scope:** Every control has a check that runs and produces an evaluation log. Write the pre-release audit process and run it once.

2. **Implementation:** For controls backed by an existing CI step, emit that step's result as a Gemara **evaluation log** and validate it against `#EvaluationLog`. For controls with no automated check, either add a small one (the fixture rule is a good candidate) or list it as a manual pre-release step in the policy. Then write the **pre-release audit** as a short, followable checklist that reads the policy, collects the evaluation logs and records the outcome. Run it once against a real release candidate to produce an **audit log**.

### Milestone 6 (Week 12): Publish and hand over

1. **Scope:** Artifacts merged into the Gemara repos, friction log and open issues handed over, late-April presentation prepared.

2. **Implementation:** Write a short "How Gemara uses Gemara" docs page that walks one real chain, from an objective to a threat, a control, the policy and an evaluation log in the audit, with links to each file. Hand over the friction log with the status of every entry. Prepare the presentation around that same single chain and the top friction findings.

## 4. Deliverables

| # | Deliverable | Where |
|---|---|---|
| 1 | Friction log with severity, status and linked issues/PRs | website repo or project discussion |
| 2 | Quick-fix docs PRs from the friction log, including the website#104 page | `gemaraproj/website` |
| 3 | Guidance, capability and threat catalogs for the specification repo and go-gemara | location agreed in week 3 |
| 4 | Control catalog (with OSPS Baseline mapping document) and policy with mitigated and accepted risks | same |
| 5 | Evaluation logs produced by CI for every automated control | CI artifacts / repo |
| 6 | Pre-release audit process and one audit log | specification repo |
| 7 | Reference-integrity test for the dogfooding artifacts using go-gemara | same |
| 8 | "How Gemara uses Gemara" docs page and the late-April presentation | `gemaraproj/website` |

## 5. Tentative Timeline

Dates assume a Monday, Jan 19, 2027 start, which lines up week 6 with the Feb 26 first evaluation. They will shift to match the official schedule.

| Phase | Dates (2027) | Objective |
|---|---|---|
| Week 1–2 | Jan 19 – Feb 1 | Newcomer walkthrough, friction log started, first contribution |
| Week 3–4 | Feb 2 – Feb 15 | Friction log ranked; quick fixes and issues filed; design in prose signed off |
| Week 5–6 | Feb 16 – Feb 26 | Guidance, capability and threat catalogs; two review rounds; reference-integrity test |
| **First evaluation** | **Feb 26, 2027** | **Design approved** |
| Week 7–8 | Mar 2 – Mar 15 | Control catalog with OSPS Baseline mapping; policy with accepted risks |
| Week 9–11 | Mar 16 – Apr 5 | Evaluation logs from CI; pre-release audit written and run; audit log |
| Week 12 | Apr 6 – Apr 12 | Artifacts published, friction log handed over, presentation prepared |
| **Final** | **Late April 2027** | **Complete, audited chain for the specification repo and go-gemara** |

**Risks and buffer:**
- If reviews take longer than planned, the website and MCP-server stretch goals are dropped first. The two core chains are never thinned to make room.
- If #584/#585 land upstream during the term, my reference-integrity test becomes a regression test for that feature instead of a workaround.

## 6. Questions for the Mentors (Week 1)

1. Should the dogfooding artifacts live inside `gemaraproj/gemara` (e.g. a `governance/` folder outside the published module) or in a separate repository?
2. For the specification repo, is the "system" being modelled the repository and its release process, or the schema as a product? The prototype models the repository.
3. Should accepted risks such as #618 go into the policy from the start, or wait until the control catalog is approved?
4. Which `gemara-version` should the artifacts declare if a new minor release ships mid-term: pin to the version at the start, or upgrade with each release?

## 7. Time Commitment

I'm a full-time undergraduate student (B.Tech CS & AI). I can give this project 5–6 hours a day on weekdays and 7–8 hours a day on weekends and holidays. I'm in IST (UTC+5:30), and I'll attend the bi-weekly Gemara meeting and stay active in `#gemara` on OpenSSF Slack.
