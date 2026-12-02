---
title: "UnmessyCleanExample"
date: 2025-11-30
tags: [".NET", "C#", "Blazor"]
summary: "A four-project Clean Architecture sample on .NET 10 that stays readable without pretending to be a bank."
description: "A four-project Clean Architecture sample on .NET 10 that stays readable without pretending to be a bank."
image: "/images/projects/unmessy-clean-example.png"
badges:
  - "C#"
  - ".NET"
  - "Blazor"
links:
  - icon: fab fa-github
    url: https://github.com/markheydon/UnmessyCleanExample
---

## Overview

**UnmessyCleanExample** is a small Clean Architecture reference I wrote after time away from day-to-day product development. Uncle Bob's essay is short. The samples people point at are not.

I could not find an example that was neither over the top nor wrong in practice. Four projects, dependencies pointing inward, nothing else pretending to be a framework.

## What is in it

- **Domain**: business logic and entities. No other project, no NuGet noise.
- **Application**: use cases and service interfaces. Depends on Domain only.
- **Infrastructure**: adapters. Data access and anything that talks to the outside world.
- **BlazorWebApp**: the UI. It depends inward; Domain does not know it exists.

Outer layers depend on inner ones. The core stays testable. I started from the default Blazor template on .NET 10 / C# 14 shortly after Visual Studio 2026 GA, then carved it up until the arrows went the right way.

## Technologies Used

- **C# / .NET 10** with a Blazor Web App UI.
- **Clean Architecture** layering with explicit project references.

## Repository

👉 [github.com/markheydon/UnmessyCleanExample](https://github.com/markheydon/UnmessyCleanExample)

---

Four boxes and a rule I can remember the next time I start a real app. Not a reference architecture for a bank.