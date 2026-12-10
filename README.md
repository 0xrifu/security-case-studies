![0xrifu — Security Case Studies](assets/banner.svg)

I'm **0xrifu**, a security researcher working across smart contracts, web/API
systems, and code-only targets (clients, libraries, and services).

This repo collects sanitized case studies and the methodology behind them.
Entries appear here **only after public disclosure** — a fix shipped, a public
advisory, or explicit permission from the affected project. Nothing about
private, pending, or unpatched reports is published here.

**Navigate:** [Methodology](methodology.md) ·
[Case studies index](case-studies/README.md) ·
[Case study template](case-studies/TEMPLATE.md) ·
[Interactive page](docs/index.html)

## How a hunt runs

```mermaid
flowchart LR
    A[Scope freeze] --> B[Threat model]
    B --> C[Surface mapping]
    C --> D[Deep]
    D --> E[Chained]
    E --> F[Architectural]
    F --> G[Protocol / crypto]
    G --> H{Filing gate}
    H -->|demonstrated impact| I[Report]
    H -->|weak logic| J[Triage down / kill]
    I --> K[Retest &amp; disclosure]
```

<details>
<summary><strong>Methodology phases</strong></summary>

1. **Scope freeze** — official scope, rules, exclusions, and payout terms are
   verified and frozen before any testing.
2. **Threat model** — actors, assets, trust boundaries, and the invariants
   whose break would move or freeze value.
3. **Surface** — mapping only: every asset class named in the scope text is
   enumerated as a lane or a recorded exclusion.
4. **Deep** — value flows, authorization boundaries, and edge states, checked
   root-to-root: integrators, client/SDK surfaces that touch in-scope assets,
   and lifecycle state changes included.
5. **Chained** — single bugs are treated as signals; sibling endpoints and
   second-order effects are hunted for combined impact.
6. **Architectural** — design-level assumptions, dependency trust, and
   deployment/configuration drift.
7. **Protocol / crypto** — signature binding, replay, and proof assumptions
   where relevant.
8. **Retest & disclosure** — retest the exact claim after a fix; publish only
   after disclosure.

Full writeup: [methodology.md](methodology.md)

</details>

<details>
<summary><strong>Filing gate</strong></summary>

Findings pass a filing gate before they are reported:

- Demonstrated impact — fund movement or measurable persistence, proven on my
  own test accounts.
- The claimed attacker outcome stated separately from the mechanism.
- Explicit prerequisites; they deflate severity honestly.
- Duplicate checks by root cause, across programs and public trackers.
- Official design checked: intended behavior is not a bug.
- Minimal, triager-runnable reproduction.
- Severity argued from prerequisites plus data/fund sensitivity, using the
  program's own tables.

Weak logic gets triaged down rather than filed on hope.

</details>

<details>
<summary><strong>Disclosure policy</strong></summary>

- Case studies are published only after a fix ships, a public advisory
  appears, or the affected project gives explicit permission.
- Private, pending, or unpatched findings are never written up here — no
  mechanisms, no report identifiers, no hints.
- Testing stays inside frozen official scope, on my own test accounts: no
  real theft, no other users' data, no denial of service.
- Each entry follows the [template](case-studies/TEMPLATE.md), including its
  disclosure checklist.

</details>

## Selected public work

| Project | What it is |
| --- | --- |
| [Agent Spend Guard](https://github.com/0xrifu/agent-spend-guard) | Spending policy checks for AI agents, answered privately before payment |
| [Scope Freeze Check](https://github.com/0xrifu/scope-freeze-check) | Checks a scope-freeze note for completeness before a hunt starts |
| [ForkProof Kit](https://github.com/0xrifu/forkproof-kit) | Fork-based proof harnesses for Ethereum security research |
| [Allowance Guardian](https://github.com/0xrifu/allowance-guardian) | Allowance monitoring and revocation guardrails |

## Case studies

See the [case studies index](case-studies/README.md). It stays empty until a
finding is publicly disclosed; the [template](case-studies/TEMPLATE.md) shows
the format each entry follows.

## Services

- **Pilot scan** — a focused first pass over one surface, with a short memo.
- **Deep review** — the full methodology above applied to a defined scope.
- **Radar brief** — variant mining against recent incidents and advisories
  relevant to your stack.
- **Report-readiness check** — a filing-gate review of a draft report before
  submission.

## Contact

- Email: wdesu553@gmail.com
- X: [@0xrifuu](https://x.com/0xrifuu)
- Discord: zetzet44
- GitHub: [0xrifu](https://github.com/0xrifu)
