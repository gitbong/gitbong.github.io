---
title: 'What "production-grade" CI/CD actually means'
date: 2022-12-15T09:45:13+11:00
draft: false
tags: ["intro"]
aliases: ["/posts/hello-world/"]
---

# What "production-grade" CI/CD actually means

![CI/CD pipeline](cd_cd.jpeg)

Ask most engineers what a CI/CD pipeline does and you'll get a list of steps: run the tests, scan the code, build an image, push it to a registry, deploy it. That list is correct, and it's also where a lot of pipelines stop.

A production-grade pipeline is less about the steps and more about the guarantees. Can you ship ten times a day without fear? Can you tell exactly what code is running in production? Can you undo a bad release in minutes? Can you prove to an auditor who approved what?

This post is the bar I use. It covers five principles, then what each part of the pipeline needs to do to meet them.

![Production-Grade CI Pipeline](REFB768002.jpg)

---

## Five principles

1. **Fast feedback.** Developers should know within minutes whether a change is safe. Slow pipelines get bypassed.
2. **Build once, promote everywhere.** The artifact you tested is the artifact you ship. Only configuration changes between environments.
3. **Separate deploy from release.** Deploying code and turning a feature on for customers are two different decisions.
4. **Every change is traceable.** From a running container, you can get back to the commit, the pull request, the test results and the approval.
5. **Rollback is boring.** Undoing a release is a routine, rehearsed action, not an incident.

---

## 1. Continuous integration

**Order the checks for fast feedback**

- On every pull request: lint, type check, unit tests, and a build. Aim for under 10 minutes.
- After that, or on merge: integration tests, contract tests and end-to-end tests.
- Quality gates (coverage, static analysis) **block the merge**. A gate that only warns gets ignored.

**Make tests trustworthy**

- End-to-end tests shouldn't depend on shared test environments you don't control. Run mocks or stubs as service containers in the pipeline, so you can test failure paths (timeouts, third-party errors, declines) every time.
- Use **consumer-driven contract tests** (e.g. Pact) between services, so a breaking API change fails the provider's build before it reaches an environment.
- Treat flaky tests as bugs. Quarantine them, fix them and track them. Never just re-run them until they pass.

**Shift security left**

- SAST (static analysis) on your own code.
- SCA (software composition analysis) on your dependencies.
- Scanning of container images and base images.
- Secret scanning, so credentials never reach the repository.
- Critical and High findings fail the build. Agree an exception process up front rather than deciding under pressure.

---

## 2. Artifacts and versioning

**Immutable artifacts**

- Build the image **once**. Tag it with the commit SHA (plus a build number or semantic version) and never overwrite a tag. `latest` is not a deploy target.
- Store it in a private registry (e.g. Artifactory or a cloud registry).
- At the higher end, generate an **SBOM** (software bill of materials) and **sign the image** so production only runs artifacts your pipeline built.

**Versioning strategy**

- **Applications:** version = commit SHA. What matters is traceability, not a pretty number.
- **Shared libraries** (UI component libraries, SDKs): **semantic versioning** with an automated changelog, so consumers know whether an upgrade is safe.
- **APIs:** evolve them backwards-compatibly. Add fields, don't change them. In GraphQL, deprecate fields rather than versioning the endpoint. In REST, introduce `/v2` only for a genuine breaking change, and set a sunset date for `/v1`.
- **Branching:** trunk-based development with short-lived branches and feature flags beats long-lived release branches that drift and merge painfully.

---

## 3. Dependency management

- **Lockfiles are committed**, and CI installs exactly what's locked (`npm ci`, not `npm install`).
- Packages come through an **internal registry or proxy**, so you're protected when a public package disappears or gets compromised.
- **Small, frequent upgrades**, automated with Renovate or Dependabot. Shelving upgrades is how teams end up with a vulnerability backlog nobody dares touch, and in regulated industries that becomes a compliance problem.
- **Base images are patched on a schedule** (e.g. fortnightly), not only when a scanner shouts.
- **Licence checks** in the pipeline.
- In a monorepo, keep a **single version policy** for shared packages, so two apps don't ship two versions of the same framework.

---

## 4. Continuous delivery and deployment

**Environment promotion**

- The same image moves dev → test → staging → production.
- Environment config and secrets are **injected at deploy time** from a secrets manager (e.g. Vault), never baked into the image.
- Each environment runs **smoke tests** right after deploy. A failed smoke test stops the promotion automatically.

**Safe production deploys**

- Use a deployment strategy that limits blast radius: **rolling**, **blue-green** or **canary**.
- Better still, use **automated rollback**: if error rate or latency breaches a threshold after deploy, traffic goes back without a human.
- **Database migrations are backward compatible** (the expand-and-contract pattern), so the previous version of the app still works against the new schema. That's what makes rollback actually safe.

**Release with feature flags**

- New features ship **dark** behind flags and are turned on gradually: internal users, then a pilot group, then everyone.
- A bad feature is switched off in seconds, without a redeploy.
- Flags have **naming conventions, owners and an expiry**. Stale flags are tech debt, so clean them up.

**Approvals and audit**

- Regulated environments need a production approval gate and change records. Automate the evidence (test results, scan reports, approver) so compliance is a by-product of the pipeline, not a spreadsheet.
- The pipeline itself is **code**, reviewed like any other code. Its credentials are least-privilege and short-lived (e.g. OIDC federation instead of long-lived keys).

---

## 5. After the deploy

- **Observability:** logs, metrics, traces and alerts are in place before the feature is turned on, not after the first incident.
- **Deploy markers** on dashboards, so "did the last release cause this?" takes seconds to answer.
- **Measure the pipeline**, using the four DORA metrics:
  - **Lead time for changes:** commit to production
  - **Deployment frequency**
  - **Change failure rate**
  - **Time to restore service**

  If you improve the pipeline and these numbers don't move, you improved the wrong thing.

---

## A quick self-check

| Question                                           | Production-grade answer                                             |
| -------------------------------------------------- | ------------------------------------------------------------------- |
| How long until a developer knows their PR is safe? | Under ~10 minutes                                                   |
| Is the artifact in prod the one that was tested?   | Yes: same image, promoted by tag                                    |
| Which commit is running in prod right now?         | Answerable in seconds                                               |
| Can you turn off a feature without deploying?      | Yes, with a flag                                                    |
| How do you roll back?                              | Redeploy the previous image or shift traffic, in minutes, rehearsed |
| Do Critical/High vulnerabilities reach prod?       | No: the build fails                                                 |
| How old is your oldest dependency upgrade PR?      | Days, not months                                                    |
| Can you show an auditor who approved a release?    | Yes, from pipeline records                                          |

---

## Closing thought

A pipeline isn't finished when it deploys. It's finished when the team trusts it enough to ship small changes often, and when shipping on a Friday afternoon is a non-event. The steps are the easy part. The guarantees are the job.
