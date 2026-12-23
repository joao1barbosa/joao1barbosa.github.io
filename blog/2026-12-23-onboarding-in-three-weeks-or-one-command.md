---
slug: onboarding-in-three-weeks-or-one-command
title: "Onboarding in Three Weeks, or in One Command"
authors: [joao1barbosa]
tags: [devex, platform-engineering, docker, devcontainers, laravel]
image: /img/og-devex-onboarding.png
---

Joining a new backend and spending three weeks just getting it to run isn't a people
problem. It's a missing golden path.

This is the story of turning that three-week onboarding into a single command — and why
that kind of work is platform engineering, not a chore.

<!-- truncate -->

## Three weeks to a running environment

I joined a project's backend as part of a residency team: a Laravel API on PostgreSQL, with
a React Native app in front of it. Nothing exotic. And yet it took us about **three weeks**
to get a working development environment.

Not because anyone was careless — because the environment lived in one person's head. It
needed a specific PHP and Laravel version. The maintainer worked on macOS; the rest of us
were on Windows. PostgreSQL needed extensions in place before the schema would load. The
database dump didn't restore cleanly. And the one person who knew how it all fit together
had little time to sit with us. Every mismatch turned into another meeting.

That is the normal, invisible tax of tribal setup knowledge. It's also completely avoidable.

## One command instead

So, on my own time, I rebuilt the setup as a **DevContainer on top of Laravel Sail**. The
idea: you should be able to install any PHP version — or none — open the folder in your
editor, choose "Reopen in Container", and have the whole backend come up identically on any
machine.

The container does the work that used to be a checklist:

- Installs dependencies with Composer.
- Generates the application key and the JWT secret.
- Runs the database migrations.

One action, and the API is running — the same way on macOS, Windows, or Linux. The full
recipe is in my [notebook](/notebook/devex/reproducible-laravel-devcontainers).

## Making the environment complete, not just runnable

A dev environment is only as good as its fidelity to production, so I didn't stop at "it
boots":

- **An isolated test database.** A bootstrap script creates both the main database and a
  separate `_test` one, so the automated tests never touch development data — and the same
  wiring is ready to drop into a CI pipeline.
- **A mocked S3.** The app depended on AWS S3 for image uploads. Rather than hand every
  developer cloud credentials, I added **MinIO** to the stack — a local S3-compatible store
  — so upload features run offline, against a real object-storage API.
- **A fixed database dump.** I reworked the restore so a provided dump loads without errors,
  which had been one of the biggest time sinks.

## I didn't stop at the environment

The same instinct — leave it better than you found it — applied to the rest of the backend I
built there: a comprehensive automated test suite (unit tests for the real domain logic, not
just CRUD) running on that isolated database, and API documentation generated from the code
and published with Docusaurus.

The most rewarding feedback wasn't about any of the tools. The maintainer told me the setup
made *his* future easier. That's the whole point of developer experience: you turn setup
knowledge that lived in one head into a path anyone can walk.

## The takeaway

Reducing onboarding from three weeks to one command isn't glue work — it's leverage. Every
hour a new developer doesn't lose to environment drift is an hour spent on the product, and
every "reopen in container" is one less meeting. Treating the developer environment as a
product you ship to your teammates is exactly the mindset that separates writing code from
building a platform.

What's the longest you've ever spent just getting a project to run locally — and what would
one command have been worth?
