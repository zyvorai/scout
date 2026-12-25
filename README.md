<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/scout-banner-dark.png">
  <img src="docs/social/scout-banner-light.png" width="840" alt="Scout: know every blocker before you migrate. Read-only discovery and readiness assessment.">
</picture>

[![CI](https://github.com/zyvorai/scout/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/scout/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/scout?label=release&color=0071e3)](https://github.com/zyvorai/scout/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](https://zyvorai.github.io/scout/) &nbsp;·&nbsp; [API](docs/API.md) &nbsp;·&nbsp; [Deploy](docs/DEPLOY.md)

</div>

![The Scout dashboard served by scout serve](docs/scout-dashboard.png)

Scout assesses and plans migrations from virtualized estates to KVM/KubeVirt and other open platforms. It does **not** modify source workloads or execute migrations.

## Quickstart

Requires Go 1.26+.

```bash
git clone https://github.com/zyvorai/scout.git
cd scout
make build

./bin/scout scan --source demo --out scout.json   # a safe demo inventory
./bin/scout assess --file scout.json              # machine-readable assessment
./bin/scout serve --file scout.json               # local dashboard
```

Visit <http://127.0.0.1:18447>. For your own estate see [vCenter discovery](docs/OVERVIEW.md#vmware-vcenter-discovery) or [file import](docs/IMPORT.md).

## What you get

| Feature | What it does |
|---|---|
| **Discover** | Demo data, VMware vCenter REST discovery, JSON or CSV inventory, and local RVTools, storage, DR and TCO files. [Import](docs/IMPORT.md) |
| **Explainable readiness** | Every VM starts at 100; each deduction has a rule ID, severity, explanation and recommendation: Ready, Review or Blocked. |
| **Migration waves** | A dependency graph and waves of workloads that cut over together. |
| **Planning** | Downtime and maintenance-window planner, wave-plan validator with what-if, and a readiness diff for CI. |
| **Reports** | HTML report, executive PDF, workbook, SARIF, CSV and a JSON API. [API](docs/API.md) |
| **Policy** | Waivers with an expiry date and rule overrides. [Policy](docs/POLICY.md) |
| **Read-only and local** | vCenter credentials stay in memory; imported files are not uploaded; binds to localhost by default. |

vCenter fields that the basic VM endpoint does not return are treated as unknown rather than guessed.

## How it works

![Inventory in, a migration plan out](docs/ux/readme-how-it-works.jpg)

## Documentation

| Topic | Pages |
|---|---|
| Start | [Overview](docs/OVERVIEW.md) · [Import](docs/IMPORT.md) |
| Reference | [API](docs/API.md) · [Policy](docs/POLICY.md) · [Architecture](docs/ARCHITECTURE.md) |
| Run it | [Deploy](docs/DEPLOY.md) · [Security model](docs/OVERVIEW.md#security-model) |
| Project | [Roadmap](docs/ROADMAP.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md) |

## Support

Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License

**Free, with no order** ([Scout Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Scout is source-available under the **[Zyvor Production Licence v2.0](LICENSE)** (SPDX `LicenseRef-Zyvor-Production-2.0`, also in [LICENSES/](LICENSES/LicenseRef-Zyvor-Production-2.0.txt); see [NOTICE](NOTICE)).

- **Evaluation:** Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed.
- **Use beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md) needs a paid Order** under the Zyvor Production Licence v2.0. Buy / get a quote: [zyvor.dev/buy](https://zyvor.dev/buy) · [sales@zyvor.dev](mailto:sales@zyvor.dev).
- **Price:** INR 49,999 per assessment (one-time) incl. 18% GST in India; US$504 per assessment (one-time) excl. tax elsewhere. Buy: [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo.

**Zyvor Enterprise** adds what production teams ask for: supported releases, deployment and upgrade guidance, priority incident triage, a named technical contact and 24x7 critical intake. Plans and terms: [docs/SUBSCRIPTION-MODEL.md](docs/SUBSCRIPTION-MODEL.md) · [Pricing](https://zyvor.dev/pricing?utm_source=github&utm_medium=scout&utm_campaign=readme_license) · [Buy / get a quote](https://zyvor.dev/buy) · [sales@zyvor.dev](mailto:sales@zyvor.dev).

Read [SECURITY.md](SECURITY.md) before reporting vulnerabilities. Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
