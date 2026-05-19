<div align="center">

# Code Constitution™

**Inline compliance, on every pull request.**

A GitHub App that runs deterministic compliance engines on every PR — produces a structured verdict, a signed evidence pack, and a WORM-hashed audit trail. Auditor-defensible by design. **Never post-facto.**

[![Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/Compliance-to-Architecture/framework/blob/main/LICENSE)
[![Install on GitHub](https://img.shields.io/badge/Install-GitHub_App-181717?logo=github)](https://github.com/apps/code-constitution)
[![Live](https://img.shields.io/badge/Site-codeconstitution.com-0ea5e9)](https://codeconstitution.com)
[![Framework spec](https://img.shields.io/badge/Spec-Compliance--to--Architecture-10b981)](https://github.com/Compliance-to-Architecture/framework)
[![Constitution Amendment 2](https://img.shields.io/badge/Amendment_2-Event--driven_by_constitution-f59e0b)](https://github.com/Compliance-to-Architecture/dictionaries/blob/main/dictionaries/event-driven.json)

</div>

---

## What Code Constitution is

A GitHub App that produces three artefacts on every PR — **before merge**:

1. **A structured verdict** — `allow` / `block` / `require-review`, posted as a check run with inline annotations on the exact line and column.
2. **A cryptographically signed evidence pack** — content-addressed, persisted to durable storage. Auditors pull by URL. No email chain. No screenshot rounds.
3. **A WORM audit-trail row** — chain-hashed `sha256(prev_hash ‖ event)`. Any retroactive edit is detectable in O(n).

Built on the open **[Compliance-to-Architecture Framework™](https://github.com/Compliance-to-Architecture/framework)** (Apache-2.0, with patent grant). Anyone can build an alternative implementation of the same framework.

## What ships today

| Domain | Capability |
| --- | --- |
| **Free framework rule packs** | SOC 2 · ISO 27001 · GDPR · HIPAA · EU AI Act · DORA · NIS2 · DPDP India · ISO 42001 · NIST CSF · PCI DSS |
| **Sector packs** (paid) | Maritime (30 frameworks) · Legal (26) · Oil & Gas (30+) |
| **Engines** | Patent-safety · No-placeholder · Trademark consistency · HF model-card · BYOC vault · OIDC service auth · Inline verdict · 5-phase lifecycle · Streaming logs (≤30s) · Reconciliation · Crosswalk · WORM audit · Safe-fix auto-PR |
| **Trust model** | BYOC vault — customer credentials never at rest in CC. OIDC short-lived tokens. No long-lived shared secrets. |

## What it is NOT

- **Not an LLM**. Verdicts are 100% deterministic — same inputs + framework version → same output, replayable by fingerprint. LLMs may draft a remediation PR; they NEVER gate the merge. Auditor-defensibility requires replay; LLMs cannot satisfy that.
- **Not a linter**. Linters check style. Code Constitution checks compliance obligations against a regulator-authored control catalogue.
- **Not a continuous-monitoring agent**. CC operates at PR time (pre-merge gate + evidence pack + audit row). Runtime monitoring lives in a separate cross-cutting layer.

## Repositories in this org

| Repo | What it is |
| --- | --- |
| [`playbooks`](https://github.com/Code-Constitution/playbooks) | Operator playbooks — Maritime onboarding, EU AI Act prep, sector pack activation, BYOC vault setup |
| [`examples`](https://github.com/Code-Constitution/examples) | Sample `constitution.yaml` files, GitHub Actions integration snippets, evidence-pack consumer examples |
| `.github` | This org profile + community health files |

Framework spec, ontology, sector packs, dictionaries → **[`Compliance-to-Architecture`](https://github.com/Compliance-to-Architecture)** org.

## Event-driven by constitution

Constitution Amendment 2 (locked) forbids post-facto processing across the entire engine. Every verdict, every evidence pack, every audit-trail row, every log line fires within 30 seconds of its triggering event. Every event is indexed and queryable by time, tenant, source, kind, phase, severity, actor, entity, action.

The contract is verifiable by registry — published in the framework's public dictionaries: [event-driven taxonomy](https://github.com/Compliance-to-Architecture/dictionaries/blob/main/dictionaries/event-driven.json).

## Get started

- **Install the App**: <https://github.com/apps/code-constitution>
- **Read the docs**: <https://codeconstitution.com>
- **Learn the framework**: <https://compliancetoarchitecture.com>

## Licence

Repositories in this org ship under **Apache-2.0** with the framework's patent grant. The **Code Constitution™** trademark is NOT licensed; the mark identifies the original publishers.
