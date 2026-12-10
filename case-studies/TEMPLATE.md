# Case Study: <short title>

> Publish only after the disclosure checklist below passes in full.

## Context

What the system is, in public terms. Link the public advisory, fix commit, or
release notes — never a private report.

## Scope

Which surface was in scope, and which rules bounded the testing.

## Invariant

The property that was supposed to hold, stated plainly.

## Proof approach

How the break was demonstrated on my own test accounts or a local fork.
Sanitized: no payloads against live third-party infrastructure, no other
users' data, no credentials or tokens.

## Impact

What an attacker could do, with prerequisites stated explicitly. Severity
argued from prerequisites plus data/fund sensitivity.

## Disclosure status

- Reported: <date, channel>
- Fixed / advisory published: <date, public link>
- Permission to publish this writeup: <advisory / fix shipped / explicit>

## Lessons

What the root cause teaches: the variant pattern, where else it tends to
hide, and the check that would have caught it.

---

## Disclosure checklist (all must pass before publishing)

- [ ] A fix has shipped, a public advisory exists, or the project gave
      explicit permission.
- [ ] No details of any other private, pending, or unpatched finding.
- [ ] No report IDs, private tracker links, or triager correspondence.
- [ ] No credentials, tokens, personal data, or other users' data.
- [ ] Every claim is backed by the public record linked above.
- [ ] Severity and impact are stated without inflation.
