# Dependency vulnerability triage policy

Status: adopted 2026-08-13 by owner decision and published as the organization's default security policy. Acceptance decisions are recorded in the organization's internal compliance records, and the tooling there refuses any dismissal not backed by a recorded acceptance.

## Why this exists

An auditor asking about dependency vulnerabilities does not ask how many alerts are open. They ask what the process is, who runs it, on what clock, and what evidence it leaves. The alert count answers none of that. This policy is the artifact; the alert count is a measurement taken under it.

The goal is not zero open alerts. A policy that demands zero is abandoned in the first month and then the organization has neither zero alerts nor a policy. The goal is that every open alert is in a known state: either inside its remediation clock, or accepted with a recorded reason and a named accepter.

## Scope

Every repository in the `snowcrash-labs` organization that GitHub raises Dependabot alerts for. Dependabot alerting is already enabled organization-wide, so this policy governs what happens after an alert is raised, not whether alerting exists.

## Repository states

Timelines are meaningless without saying which repositories are expected to ship fixes. Every repository carrying alerts is in exactly one state.

- **Active**: pushed to within the last 365 days and not archived. Remediation timelines below apply in full.
- **Dormant**: not archived and not pushed to in 365 days or more. No one is shipping these; a remediation timeline against them is fiction. Each dormant repository needs an explicit owner decision, one of: archive it (which stops alerting and is reversible), return it to active development, or accept its alerts under the accepted-risk path below with a reason recorded per repository.
- **Archived**: read-only by declaration. GitHub stops raising new alerts; existing alerts are accepted by construction, because an archived repository cannot receive a dependency upgrade.

Undeclared dormancy is the failure this policy is written against: a repository nobody has touched in three years is not a backlog item, it is an undeclared decision, and it inflates the alert count until the real number is invisible.

## Remediation timelines

Clocks start when the alert is created and apply to **active** repositories. Severity is GitHub's advisory severity.

| Severity | Runtime dependency | Development-only dependency |
|---|---|---|
| Critical | 7 days | 90 days |
| High | 30 days | 180 days |
| Medium | 90 days | best effort, reviewed quarterly |
| Low | 180 days | best effort, reviewed quarterly |

A development-only dependency (GitHub's `scope: development`) is not reachable by production traffic; it is reachable by a developer workstation and by CI, which is why it gets a longer clock rather than a free pass.

Meeting a timeline means the alert is closed: the dependency is upgraded to a patched version, the dependency is removed, or the alert is accepted under the path below. An alert past its timeline with none of those is a policy breach and is reported as such.

## Accepted risk

An alert may be accepted instead of fixed. Acceptance is recorded on the alert itself, as a GitHub dismissal carrying a reason and a comment, so that the evidence lives where the alert lives and survives everyone's memory.

Each acceptance must carry:

- **A dismissal reason** from GitHub's fixed set: `not_used`, `tolerable_risk`, `inaccurate`, `no_bandwidth`, or `fix_started`.
- **A dismissal comment** naming the person who accepted it, the date, and the specific reason the vulnerable path is not exploitable here. "Not internet reachable" is a claim; "this package is only imported by the offline batch job in `scripts/`, which reads no untrusted input" is a reason.
- **A review date.** No acceptance is permanent. `not_used` and `tolerable_risk` acceptances are revisited at the quarterly review; an acceptance whose justification has expired is reopened.

`no_bandwidth` and `fix_started` are explicitly temporary states, not acceptances. They are reviewed at the next quarterly review and either become a real acceptance, or a fix, or an escalation.

Acceptance is granted per repository and per class of alert, not per individual alert, because that is how the decision is actually made: someone decides that a dormant repository is dead, or that a development-only dependency in a given repository is out of the threat model. The decision is recorded once and applied to every alert it covers, including alerts raised later that fall inside the same class.

## Cadence and ownership

- **Weekly**: critical and high alerts in active repositories are reviewed. This is the only cadence that matters for the timelines above.
- **Quarterly**: the full inventory is recaptured; every acceptance is revisited; repository states are re-derived from push activity and stale dormancy decisions are escalated.
- **On adoption, then annually**: this document is reviewed.

The weekly review needs a named owner and acceptances a named approver, never the same person; the assignments are maintained in the organization's internal compliance records.

## Reporting

The measurement that goes to an auditor is not the total open count. It is: open alerts by severity and repository state; alerts past their timeline in active repositories; acceptances granted, by reason, with their review dates; and the trend of the first two across quarters. The underlying inventory and these figures are produced by the organization's internal compliance tooling on the quarterly cadence.
