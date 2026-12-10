![0xrifu — Security Case Studies](assets/banner.svg)

An evidence index of publicly disclosed security case studies. Each entry is a
sanitized writeup published only after disclosure; this repo holds the index,
the entry format, and the disclosure policy — not a profile. For who I am and
what else I build, see [github.com/0xrifu](https://github.com/0xrifu).

## Index

| Case study | Target type | Disclosed | Evidence |
| --- | --- | --- | --- |
| _None yet — entries appear only after public disclosure._ | | | |

Full index: [case-studies/README.md](case-studies/README.md)

## Disclosure policy

- An entry is published only after a fix ships, a public advisory appears, or
  the affected project gives explicit permission.
- Private, pending, or unpatched findings are never written up here — no
  mechanisms, no report identifiers, no hints.
- Testing stays inside frozen official scope, on my own test accounts: no
  real theft, no other users' data, no denial of service.
- Each entry follows the [template](case-studies/TEMPLATE.md), including its
  disclosure checklist, and states impact separately from mechanism with
  prerequisites made explicit.

```mermaid
flowchart LR
    A[Finding reported privately] --> B[Fix / advisory / permission]
    B --> C[Retest exact claim]
    C --> D[Sanitized writeup]
    D --> E[Indexed here]
```

## Also in this repo

- [Methodology](methodology.md) — how hunts run, from scope freeze to
  disclosure.
- [Case study template](case-studies/TEMPLATE.md) — the format and checklist
  every entry follows.
- [Interactive page](docs/index.html) — the disclosure pipeline, click-driven.
