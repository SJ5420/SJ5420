# SJ — AI Commerce Systems Builder

Solo e-commerce founder and indie systems builder operating a multi-agent AI organization and local-first automation stack across cross-border and domestic commerce workflows.

**Live Architecture Showcase:** [sj5420.github.io/ai-commerce-os](https://sj5420.github.io/ai-commerce-os/)

---

## System Architecture

```mermaid
flowchart LR
    Owner["Founder (Discord + Mobile Web)"] --> Org["OpenClaw Multi-Agent Org (9 Role Agents)"]
    Org --> Triage["Executive Assistant & Escalation Pipeline"]
    Triage --> CodeAgent["Read-Only Coding Agent & Dev Tickets"]
    Org --> Ops["Unified Operations Hub (Node.js)"]
    Org --> Ship["Cross-Border Logistics & Customs Automation"]
    Org --> Source["Seasonal Sourcing Engine (Node 24 + SQLite)"]
    Ops --> Gate["Human-in-the-Loop Approval Gate"]
    Ship --> Gate
```

---

## Production Systems Built

| System | Role | Stack | Verification |
|---|---|---|---|
| **Multi-Agent Operations (`OpenClaw`)** | 9 role-based AI agents (executive triage, CS drafting, ordering, logistics, coupon, sourcing, listing) with quota watchdog and failover routing | OpenClaw, Node.js, Discord, launchd | Live production ops |
| **Unified Operations Hub** | Multi-channel order aggregation, real-time margin and ROAS accounting, inquiry workbench, catalog sync, and competitor price watcher | Node.js, Vanilla JS, Tailscale HTTPS | 2,460+ automated tests |
| **Cross-Border Logistics Automation** | Multi-forwarder HTTP and browser sync, Gmail invoice and tracking evidence matching, automated VAT refund audit, customs sheet verification | Node.js, Python, Gmail API, HTTP | 710+ automated tests |
| **Seasonal Sourcing Engine** | 5-year wholesale and search trend analysis, lunar holiday peak adjustment, margin reverse calculator, and supplier price comparison | Node 24, built-in `node:sqlite` (zero external deps) | 170+ automated tests |
| **AI Usage Menubar (`AI BAR`)** | Native macOS menubar monitor syncing multi-model usage quotas across Mac mini and MacBook over Tailscale | Swift, macOS MenuBar, Tailscale | Live production ops |
| **Product Motion Pipeline** | Converting still product imagery into looping high-quality GIF assets for commerce detail pages | Node.js, FFmpeg, AI motion tools | Active creative workflow |

---

## Engineering Guardrails

- **Strict Human-in-the-Loop Gates:** Automated agents prepare previews, verify live state, and draft actions, while outbound customer replies, supplier orders, payments, and store writes require explicit owner approval.
- **Privacy & Isolation First:** Sensitive ledgers, credentials, and customer records stay strictly local and are filtered out before any automated model escalation.
- **Automated Verification:** Core business modules are backed by over 3,500 automated unit and integration tests plus post-write live re-verification.

---

## Next Up: Integrating xAI & Grok

- **Executive Assistant Brain:** Routing OpenClaw executive triage and failover to Grok to reduce quota contention across 9 active agents and speed up error-to-dev-ticket handoffs.
- **Parallel CLI Engineering:** Using `Grok Build` alongside existing coding agents for independent UI iterations, test expansion, and tooling scripts.
- **Commerce Motion Pipeline:** Feeding `Grok Imagine` image-to-video outputs directly into my FFmpeg GIF pipeline for rapid detail-page media production.
- **Real-Time Market Radar:** Tracking live international brand launches, restocks, and product sentiment for cross-border sourcing.
