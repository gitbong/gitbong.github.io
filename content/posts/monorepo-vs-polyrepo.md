---
title: 'Monorepo vs Polyrepo: Who Pays for Integration?'
date: 2023-01-05T09:00:00+11:00
draft: false
tags: ["architecture"]
---

If you've ever had to change a shared library in a polyrepo setup, you know how it goes. You make the change, cut a release, then open a PR in every repo that uses it. Half of them sit there for weeks. One team is still on the version from two years ago and nobody wants to touch it.

In a monorepo the same change is one PR. But CI takes forty minutes, three other teams have to approve it, and you end up fixing tests in code you've never seen.

Most monorepo vs polyrepo debates get stuck on tools or on "what Google does". I think the actual difference is simpler than that. It comes down to when integration happens and who has to deal with it.

In a monorepo, the person making the change deals with it, at the time they make it. In a polyrepo, the people consuming the change deal with it, whenever they get around to upgrading. Most of the other differences come from that.

## A couple of things it isn't

It isn't monolith vs microservices. A monorepo is about where code lives, not how it's deployed. You can have fifty independently deployed services in one repo, and plenty of people do.

It also isn't really about size. Google and Meta run monorepos. Amazon has mostly been polyrepo for years. They're all huge. Size changes what tooling you need, but it doesn't pick the model for you.

## One commit, how much code?

Git gives you atomic commits within a single repo. That's it.

In a monorepo, that covers everything. You can rename a function in a shared library and fix every caller in the same PR. After it merges, the whole codebase agrees with itself.

In a polyrepo, a commit only covers one project. Anything that spans projects becomes a sequence: change the library, publish, upgrade consumers one at a time. For a while, old and new versions are both running around in production.

So part of the choice is just this: how much of your code do you want to be able to change in one go?

## Who gets the bill

Say the platform team needs to make a breaking change to a shared `auth` library.

In a monorepo, they make the change and CI runs the tests for everything that depends on `auth`. If the car loan service breaks, the platform team can't merge until it's fixed, either by fixing it themselves or getting the car loan team to help. Once it's in, everyone is on the new version.

In a polyrepo, they publish `auth@3.0.0` and they're done. Each consuming team upgrades when it suits them and sorts out the breakage on their own. Some do it the same week. Some are still on `2.x` a year later, and by then the upgrade is so big nobody wants to own it.

Both approaches pay the same cost in the end. The monorepo pays it early, and the person who caused it pays. The polyrepo pays it later, spread across everyone else, and it tends to grow the longer it's left.

## What a version number is actually for

In a polyrepo, a version number is how teams protect themselves from each other. `^2.1.0` basically means "I'll take small changes, but anything bigger waits until I'm ready." It's a way of saying "not yet".

In a monorepo with source dependencies, there's no "not yet". Whatever is on main is what you get. So you need something else to do that protective job: tests that run across affected projects, CODEOWNERS, a rule that breaking changes go in as add-new, migrate, remove-old, and feature flags for behaviour changes.

That's why people say a monorepo needs good build and test infrastructure. It's not a nice-to-have. The tests are doing the job version numbers used to do. If your tests are flaky or thin, a monorepo turns into a place where anyone can quietly break anyone else.

## The complexity just moves

Neither option makes the hard parts go away. They show up in different places.

| | Monorepo | Polyrepo |
|---|---|---|
| Build and CI | Hard (incremental builds, affected detection, caching) | Easy |
| Changes across projects | Easy | Hard |
| Keeping dependencies current | Easy | Hard |
| Team boundaries and access control | Hard, you have to add them | Easy, you get them for free |
| Independent releases | Takes some design | Easy |

With a monorepo you're mostly paying in tooling. With a polyrepo you're mostly paying in coordination between teams. What your organisation is actually good at probably matters more than which one sounds better on paper.

## You don't have to pick one for the whole repo

This is the part I think gets missed. The decision isn't really made at the repo level. It's made for each dependency.

If an app depends on a library through `workspace:*`, it always gets the latest code, and whoever changes the library is responsible for not breaking it. If it depends on `"@org/auth": "2.1.0"`, it's pinned, and the app's team decides when to upgrade.

You can mix these in the same monorepo. Libraries a team uses internally can be source dependencies. Something like auth or a repayment calculator, which lots of teams rely on and which is expensive to get wrong, can be published and pinned. Going the other way, a polyrepo setup can soften the "everyone upgrades eventually" problem with Renovate, shared CI templates and cross-repo search.

So instead of "monorepo or polyrepo?", I'd ask: for each shared thing, who should be on the hook when it changes, and when?

## If you're trying to decide

A few things I'd look at:

- How often do changes cut across projects? If it's all the time, a monorepo saves a lot of pain.
- How independent do teams need to be? Different stacks, different release schedules, or strict access rules (common in banking and other regulated industries) all push toward polyrepo.
- Who's going to look after the build system? A monorepo only stays fast if someone owns that. If nobody does, it gets slower every month until people start asking to split it up.

Both are reasonable choices. They just put the pain in different places. Work out where you'd rather have it.
