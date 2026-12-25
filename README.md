<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Scout: know every blocker before you migrate. Read-only discovery and readiness assessment.">

[![CI](https://github.com/zyvorai/scout/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/scout/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/scout?label=release&color=0071e3)](https://github.com/zyvorai/scout/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Documentation](https://zyvorai.github.io/scout/) &nbsp;·&nbsp; [API](docs/API.md) &nbsp;·&nbsp; [Deploy](docs/DEPLOY.md)

</div>

**Know which VMs are ready, which are not, and why, before anything moves.**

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

<table>
<tr>
<td width="33%" valign="top">

**Discover**

Demo data, VMware vCenter REST discovery, JSON or CSV inventory, and local RVTools, storage, DR and TCO files. [Import](docs/IMPORT.md)

</td>
<td width="33%" valign="top">

**Explainable readiness**

Every VM starts at 100; each deduction has a rule ID, severity, explanation and recommendation: Ready, Review or Blocked.

</td>
<td width="33%" valign="top">

**Migration waves**

A dependency graph and waves of workloads that cut over together.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Planning**

Downtime and maintenance-window planner, wave-plan validator with what-if, and a readiness diff for CI.

</td>
<td width="33%" valign="top">

**Reports**

HTML report, executive PDF, workbook, SARIF, CSV and a JSON API. [API](docs/API.md)

</td>
<td width="33%" valign="top">

**Policy**

Waivers with an expiry date and rule overrides. [Policy](docs/POLICY.md)

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Read-only and local**

vCenter credentials stay in memory; imported files are not uploaded; binds to localhost by default.

</td>
</tr>
</table>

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

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

Read [SECURITY.md](SECURITY.md) before reporting vulnerabilities. Contributing: [CONTRIBUTING.md](CONTRIBUTING.md).
