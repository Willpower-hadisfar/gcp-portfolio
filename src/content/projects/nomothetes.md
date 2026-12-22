---
order: 0
title: "Powerworks Storyboard (Nomothetes)"
subtitle: "Free, Open-Source GWT Spec Canvas with Hats & Temporal Clocks"
category: "Architecture"
summary: "Open-source visual specification canvas for gathering Given/When/Then scenarios without event-modelling ceremony — featuring the Hat Filter, deterministic Temporal Clocks, zero-visibility BYO Identity (OIDC SSO), and Gherkin export."
tech: ["Node.js", "REST API", "OIDC SSO", "Gherkin", "WCAG 2.1 AA"]
repoUrl: "https://github.com/Powerworks-Global/nomothetes-engine"
---

# Powerworks Storyboard (Nomothetes Engine)

*Open-source engine powering the free, unlimited Powerworks Storyboard workspace — live overview at [powerworks.global/storyboard-canvas](https://www.powerworks.global/storyboard-canvas/).*

A visual specification canvas for **gathering Given/When/Then (GWT) scenarios without events**. One canonical set of Elemental Slices (`Boundary`, `Projection`, `Invariant`, `Mutation`, `Temporal`) sits underneath so business, engineering, compliance, and audit stakeholders share one source of truth before code is written.

### What Shipped Through December 2026

- **The Hat Filter & Three-Tier Progressive Disclosure:** View the exact same slice graph through role-specific Hats — starting simple (*Builder* / *Reviewer* on day one) and unlocking Universal & Custom Domain Hats (*Executive, Eng, QA, DevOps/SRE, Legal/Compliance, Auditor, AI Agent*, plus project-specific roles like FundBridge's **8 UCITS Domain Hats**) across *Guided → Daily → Power* tiers.
- **Temporal Clocks (Time Element):** First-class `Temporal` slices model `warning_at`, `deadline_at`, and explicit `evaluated_at` inputs (never raw system wall-clock) with idempotent overdue/drift state transitions and zero duplicate alerts.
- **Zero-Visibility Ownership & Hardening:** Bring Your Own Identity (**OIDC Authorization Code + PKCE S256**, `RS256`/`ES256` JWKS verification) auto-provisions isolated customer organisations; strict CSRF/Origin checks, auth rate limiting, and hash-chained audit receipts protect every mutation and export.
- **Gherkin Export & Completeness Checks:** One-click `.feature` export (`Feature:`, `@slice:` tags, `Rule:`, `Scenario:`, `# OPEN BLOCKER:`) paired with deterministic checks for missing GWTs, open Red Questions, unwritten projection elements, and missing clock anchors.
- **WCAG 2.1 AA & Dark Mode:** Skip links, `:focus-visible` indicators, `prefers-reduced-motion`, `aria-live` announcements, and persistent dark mode toggle.

### "What Decent Looks Like" — Showcase Boards

- **To-Do List** — lightweight 2-Hat starter with optional deadline toggle.
- **PowerGym** — everyday fitness SaaS workflow showcase.
- **K9Crush (`K9DatingApp`)** — open-source shelter adoption showcase paired with code.
- **FundBridge (UCITS Clearing)** — fictitious regulated EU financial board built alongside Alan Barry (8 Domain Hats, statutory citations, and Temporal Clocks; zero IP leakage).
