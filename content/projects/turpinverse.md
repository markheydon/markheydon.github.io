---
title: "Turpinverse"
date: 2026-07-19
tags: [".NET", "C#"]
summary: "A tongue-in-cheek open-source universe with personas, organisations, and a CSV export app for CRM-style demo data."
description: "A tongue-in-cheek open-source universe with personas, organisations, and a CSV export app for CRM-style demo data."
image: "/images/projects/turpinverse.png"
badges:
  - "C#"
  - ".NET"
  - "Blazor"
links:
  - icon: fas fa-link
    url: https://turpinverse.uk
  - icon: fab fa-github
    url: https://github.com/markheydon/turpinverse
---

## Overview

**Turpinverse** reframes the Dick Turpin legend as a tongue-in-cheek business universe: canonical characters, organisations, timeline events, and alias maps. Historical record where it exists, clearly marked fiction where it does not.

I built it because sample data for CRM demos is usually dreadful. I wanted structure that *could* be true, with a bit of dry humour, instead of another random name generator.

## What shipped

- A **canon dataset**: fifteen-plus personas, eight-plus organisations, timeline events, alias maps.
- A **Hugo site** at [turpinverse.uk](https://turpinverse.uk) for the universe docs.
- A **Blazor Server** app that exports contacts, accounts, deals, and cases as CSV, with cross-references left intact.

The export API works. Formatting for a specific CRM is still a moving target.

## Technologies Used

- **.NET 10** and **Aspire** for orchestration.
- **Hugo** for the public docs site.
- **Blazor Server** with a bit of Tailwind on the export UI.
- **CsvHelper** for export files.
- **Tests** include canon validation so the dataset cannot quietly disagree with itself.

## Live site

👉 [turpinverse.uk](https://turpinverse.uk)

## Repository

👉 [github.com/markheydon/turpinverse](https://github.com/markheydon/turpinverse)

---

Useful demo data that is more interesting to click through than yet another Contoso.