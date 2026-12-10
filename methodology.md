# Methodology

A generic description of how I run authorized security research. No
target-specific details live in this document.

## Principles

- **Authorized scope only.** Testing stays inside the frozen official scope,
  on my own test accounts, with no real theft, no other users' data, and no
  denial of service.
- **Impact first.** The question that matters: can an attacker do this right
  now against a real user who took no unusual actions, and does it cause real
  harm — stolen funds, leaked data, account takeover, code execution?
- **Honest triage.** Prerequisites deflate severity. A finding with weak
  logic is downgraded or killed, not inflated.

## Phases

### 0. Scope freeze

Verify the program is live and eligible: scope assets, exclusions, rules,
submission channel, payout asset and identity requirements. Freeze it in
writing before touching anything. Sub-surfaces without official addresses or
source stay UNKNOWN rather than guessed.

### 1. Threat modeling

Enumerate actors (unprivileged user, privileged roles, off-chain operators,
governance), assets, and trust boundaries. For each boundary, write the
attacker story in one sentence: precondition, action, gain. List the
invariants whose break would move or freeze value.

### 2. Surface mapping

Mapping only. Enumerate every asset class named in the scope text —
contracts, consensus clients, relayers, SDKs, off-chain services, mobile
apps — as a lane or a recorded exclusion. Include excluded or no-bounty
client surfaces that interact with in-scope assets; they are part of the
attack surface even when they are not part of the payout surface.

### 3. Deep

Per value flow: invariant list, access-control and privilege graph,
edge-state matrix, deployment/configuration diff against audited or official
source. For web/API: auth boundaries, IDOR/BOLA, injection with safe
non-destructive proof, business logic, multi-step flows. For contracts:
accounting differentials, oracle and ordering assumptions, upgrade and
storage-layout diffs. Stateful fuzzing and invariant tests on local forks
where source and live state suffice.

### 4. Chained

A single bug is a signal. Map sibling endpoints in the same controller or
module, test the same pattern on each, and hunt for the second and third bug
that turn a low-severity issue into fund movement or persistence. Model
authorization lifecycle changes in long-lived streams and sessions.

### 5. Architectural

Design assumptions: dependency trust, integration boundaries, supply chain,
signing UX (blind signing, permit phishing, session keys), off-chain actors
(relayers, keepers, solvers, sequencers), cross-chain trust, and economic
incentive misalignment.

### 6. Protocol / crypto

Signature and message binding, replay matrices, proof soundness and journal
binding for ZK components, setup assumptions. Formal verification with
complete invariant specs where the target justifies it.

### 7. Retest and disclosure

After a fix, retest the exact claim. Disclosure follows the program's rules;
public writeups appear only after a fix, a public advisory, or permission.

## Filing gate

Before anything is reported:

- Demonstrated impact reaches fund movement or measurable persistence.
- The claimed attacker outcome is stated separately from the mechanism.
- Prerequisites are explicit.
- Duplicate checks run by root cause — across programs, public issues, and
  the project's own tracker — not by surface similarity.
- The official design is checked: intended behavior is not a bug.
- Reproduction is minimal and runnable by a triager.
- Severity is argued from prerequisites plus data/fund sensitivity, using the
  program's own tables.

## Closure

A hunt closes with a ledger: every lane tested, blocked, or explicitly
UNKNOWN/excluded with a reason. "Clean" means lane, angle, and phase
completeness — never an absolute claim while UNKNOWNs remain.
