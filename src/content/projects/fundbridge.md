---
order: 2
title: "FundBridge — UCITS Clearing Showcase"
subtitle: "Fictitious Regulated Finance Reference Board (with Alan Barry)"
category: "Research"
summary: "A fictitious Irish/EU UCITS ManCo clearing-house specification proving Storyboard handles regulated financial systems — 8 UCITS Domain Hats, pinned statutory anchors, and deterministic Temporal Clocks with zero IP leakage."
tech: ["DORA", "UCITS / CP86", "Temporal Clocks", "Hat Filter", "Gherkin"]
---

# FundBridge — UCITS Clearing House Showcase

Built alongside **Alan Barry** as a fictitious, zero-IP-leakage reference architecture demonstrating how **Powerworks Storyboard** scales from simple everyday software into heavily regulated European financial services.

### What It Demonstrates

- **8 UCITS Domain Hats:** *ManCo Designated Person, ManCo CEO, iNED, Fund Administrator, Depositary, External Auditor, Tax Adviser,* and *Vested-Interest Stakeholder* — each seeing only the slices, rules, and decisions they own.
- **Pinned Statutory & Policy Anchors:** Requirements link directly to Irish/EU obligations (CBI UCITS Regulations, CP86, beneficial-ownership filing rules) instead of drifting in static Word documents.
- **Deterministic Temporal Clocks:** Models 14-day filing deadlines and passive breach watch clocks with explicit `warning_at`, `deadline_at`, and `evaluated_at` inputs — flagging `EXPIRED_UNFULFILLED` / `STATUTORY_DRIFT` cleanly with zero duplicate alerts.
- **Consensus Gate:** Locks acceptance criteria only when every slice clears open Red Questions and carries at least one confirmed `Given/When/Then` scenario.
