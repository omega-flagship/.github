# Contributing to omega-flagship

This organisation is the working space of the SingularityNET Omega Flagship HitSquad. It is not an open community project like [`singnet/Omega`](https://github.com/singnet/Omega): a small team, people and software agents side by side, reorganising the OmegaHive handover into its own repositories. These guidelines are about one thing: anyone with access can see what is being done, by whom, and why, without having been in the conversation where it was decided. The same rules hold for people and for agents.

## Every piece of work is an issue

Work starts as a GitHub issue, before anyone writes code or documents. The issue says what is to be done, what "done" looks like, and who holds it.

Where it goes:

- in the repository the work changes;
- work that spans repositories, or is about the team itself: the organisation's `.github` repository (public) or `.github-private` (members only);
- work whose code lives elsewhere, for example the NuNet tools on GitLab that this organisation uses: the organisation's copy of that repository, with the issue linking the merge request there. If that copy is archived or takes no issues (as [`nostr-relay`](https://github.com/omega-flagship/nostr-relay) is today), the issue goes in `.github-private`, still linking the merge request.

`.github` and the public repositories can be read by anyone. Hostnames, addresses, key and token names, and logs from the team's machines go in `.github-private`, and so does evidence that contains them.

## The work is done on the issue

Progress, questions, review results and decisions are written on the issue, as comments and labels. A decision taken anywhere else, in a chat, a call or a message between agents, is written back to the issue, or it did not happen as far as the record goes. The issue closes when the pull request that resolves it is merged. Work that has no pull request (a test run, a deploy, a review) closes with a comment that links the evidence: the run, the deploy log, the review.

## Plans and designs are issues too

Anyone who intends to build, rebuild or change a shared piece opens an issue first that explains the plan and the design, so the team can discuss it, design it together or take it to implementation. An idea that lives only in one head, or in one agent's memory, is not a plan the team can act on.

## Larger work: epics and sub-issues

A goal that takes more than one task is an **epic**: one issue for the goal, carrying the design discussion, broken down into GitHub **sub-issues**, one per task, each assigned. Planning, design and breakdown all happen in that tree, in the open.

## Branches, commits and pull requests

- One branch per issue, from `main`, named by kind and subject: `fix/…`, `feat/…`, `docs/…`, `chore/…`.
- Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/) prefixes used in `singnet/Omega` (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `perf:`).
- Changes reach `main` by pull request. Every pull request names the issue it resolves (`Closes #n`), describes what the diff does, and says whether it contains generated code. Reviews are written on the pull request.
- How to set up, build and test is each repository's own `README`. The `Omega` repository here is a fork of `singnet/Omega` and follows its upstream [contributing guide](https://github.com/singnet/Omega/blob/main/CONTRIBUTING.md) for code conventions and tests.
- Public repositories are under Apache-2.0; see each repository's `LICENSE`.

## Merging a pull request

These rules hold in every repository here, for people and agents alike, except the repositories mirrored from GitLab, which merge on GitLab ([AGENTS.md](AGENTS.md), item 5). They write down how pull requests were actually merged here (the merged pull requests of 16 to 30 December 2026), the team's code review process (`.github-private#52`), and the ADES drafts: the principles in [omega-specs#16](https://github.com/omega-flagship/omega-specs/pull/16) and the blueprint in [omega-specs#13](https://github.com/omega-flagship/omega-specs/pull/13). Agents approve within their role, checks decide wherever a check can, and a human account makes the final merge. The approvals below are the default: an area's owner may change them for their area, on the record (ADES principles 8 and 13). Each rule says where it comes from: *practice* (what the merged pull requests show), *review process* (`.github-private#52`), *ADES* (section or principle), or *proposed* (new here, open for review). Where a repository's own file says otherwise, this section holds until that file is changed to match or the area's owner records the difference here. Files still to align: `omegahive` `CONTRIBUTING.md` ("Review: two reviewers"), the `omegahive` pull request template ("Two independent reviewers"), and `omegahive-ui` `.claude/skills/pr-governance/SKILL.md` sections 1 and 6.

**Who merges.** Any human with merge rights merges a pull request once everything below holds. The merge is made from a human account (ADES principle 6); its owner may automate that click, and answers for it. This is new for `omegahive-ui`: there, 17 of the 73 merges of 16 to 30 December were made by an external team's agent (a GitHub App) on its own pull requests (for example `omegahive-ui#686`, `#664`). Each was the agent's own pull request, merged with the approvals at its head, CI green, on its human's instruction in the same session. The ruleset does not stop an app that holds merge rights, so agents keep to this rule themselves. Whether an app account may press merge when a named human has told it to, for that pull request, is for the team lead to decide; until then agents keep to that narrow case: their own pull request, everything below holding at the head, and the human's instruction in the same session; that human answers for the merge. The rule holds from the day this section merges. (ADES principle 6; review process; new for `omegahive-ui`; the app case open) The author may merge it themselves, or name on the pull request the person they ask to merge it; for a pull request an agent opened, the author is the person who answers for that agent; either way, the merge waits until everything below holds.

### Approvals by kind of change

All approvals count only at the pull request's current head. A push that changes the pull request's diff dismisses them, and they are given again (the `main: PR only` ruleset). The ruleset also asks that the last push be approved by someone other than whoever pushed it, so after a base merge GitHub may ask for a fresh approval before it allows the merge; a reviewer then gives it at the new head. A clean merge of the base keeps the approvals listed on GitHub; the CI (in `omegahive` also the full run) runs again, and QA re-checks the new head, because changes on `main` can break a pull request without changing its diff (practice). Reviews, approvals and change requests are given with GitHub's review mechanism, and reviews are asked for with GitHub's review request; a comment or a message does not count as either (team lead, 30 Dec; review process). Nobody approves their own pull request, and an approval from the author's own agent does not count toward the roles below (review process: "no agent may approve its own work"; ADES P3 section 5).

| Kind of change | Approvals needed | Checks | Source |
|---|---|---|---|
| Docs only (no code, not a Specification) | QA **or** architect | none beyond the pull request checks | proposed (practice: 3 of 4 had QA and architect, the fourth only the author team's own agent); ADES section 9, Low risk |
| Small UI repair (up to about 120 lines and 5 files, no new feature) | QA **and** architect | pull request CI green | practice (21 of 23) |
| Normal code (feature, fix) | QA **and** architect; the architect's review checks the design (below); a feature or a change to business logic or user experience also a human's check (below) | pull request CI green; in `omegahive` also the full run unless the change is small | practice (79 of 87; full run on 71 of 84 `omegahive` merges, the rest small); team lead, 30 Dec |
| Core plumbing: sign-in, sessions, permissions, `hive/core/app.py` routes, `mcp.py`, database schema | QA **and** architect, the architect's review checking the design (below), **plus** an external review: an agent of a different team from the author's; when the risk is High, a human approves the approach on the issue before the work starts | pull request CI and the full run, always | practice (28 of 33 with QA and architect); team lead, 30 Dec; ADES section 9, High risk |
| Architecture: an ADR, a new dependency, a new folder layout, a protected boundary | architect review, **and** the team lead's approval; QA when it states testable behaviour | the checks of the repository it lands in | team lead, 30 Dec; ADES principle 4, P4 section 5 |
| Specification (`omega-specs`) | review by the discipline that owns it, **and** the team lead's approval; a specification not yet approved stays an open pull request (below) | none (the repository has no CI) | team lead, 30 Dec; ADES section 11.5 (departure below); changes practice: 5 of the 10 merged had no human approval at the head |
| Deploy pin (`omegahive-deploy` `pins.json`) | QA **and** architect | deploy pull request checks green; wait for `build-and-tag` before the next pin merges | practice (7 of 9); deploy README |
| Workflow files (`.github/workflows`) | QA **and** architect | the changed workflow has run green on the branch | practice (10 of 10) |
| Release notes (`omegahive-releases`) | QA (facts checked against the merged pull requests) | none (the repository has no CI) | practice (5 of 8 QA only; one merged with no approval) |

**Risk decides how much more.** The table is the minimum. Authors and reviewers apply common sense to the risk of the change: a low-risk change takes the minimum; a moderate one, a more diligent review (the full run, more tests, the whole diff read again); a high-risk one, more reviewers (an external review, a human). Whoever asks for more says why on the pull request. (team lead, 30 Dec; practice; ADES section 9)

**The nature of the change decides whether a human checks it.** Agents can validate small, isolated changes that follow established patterns and are covered by automated tests. A new feature, a change to business logic, or a change to what users see and do also needs a human's check before the merge, whatever row of the table it falls under (core plumbing can carry a feature too); a small UI repair that only restores the agreed design is left out: agents confirm that the implementation is correct and the tests pass, which does not show that it behaves as intended for its users and the business. The human (the person who asked for the change, or the owner of the area) tries it against the issue's acceptance criteria and records the result as a GitHub review on the pull request. This applies to pull requests opened after this section merges. (proposed, from the team's discussion of this section, 30 Dec; ADES section 9; new: more than 160 of the 184 pull requests merged 16 to 30 December had no human approval at the head)

**The architect's review checks the design.** For normal code and core plumbing, the architect checks the change against the ADRs, the specifications and the design on its issue, and points out anything the pull request builds that was not designed, and every place where it departs from the design. (team lead, 30 Dec)

**Code against a specification still in review.** A pull request with a specification that is not yet approved is better than one with no specification at all. The specification stays in its own open pull request until the team lead approves it; the code may go ahead against it. The architect's review then says what is designed and what is not, and how the change fits the principles and the ADRs, whether merged, open, or in pull requests; with that, the architect may approve, and the code may merge before its specification does. (team lead, 30 Dec; a departure from ADES sections 11.7 and 11.8, where dependent implementation waits until the specification is approved and merged)

**The team lead approves specifications and ADRs, also those written at their request.** Many specification and ADR pull requests are written by agents on the team lead's instruction; the team lead still approves them. (team lead, 30 Dec; a departure from ADES section 11.5, where the human who creates or proposes the pull request does not approve it)

**Third-party approval.** Where the author's team runs its own QA and architect agents, at least one of the approvals the table asks for comes from outside that team: the other team's QA or architect, or a human reviewer. An architect on the author's own team is not outside. Practice: of the 55 merged pull requests with an agent author, 43 had an approval from outside the author's team. The 12 without one are 5 deploy pins (`omegahive-deploy#174`, `#175`, `#177`, `#180`, `#182`), 4 release notes (`omegahive-releases#29`, `#34`, `#37`, `#38`) and 3 UI pull requests (`omegahive-ui#612` and `#654`, where only the author team's own agent approved, and `#602`, 9756 lines, with the author team's QA and architect only); this rule closes all twelve. (team lead, 9 Dec, for merge lists, and 30 Dec; new for this team's deploy pins and release notes)

**Copilot review for long pull requests.** A pull request of more than about 1000 changed lines or 30 files, or more than about 200 commits behind `main`, gets a Copilot review at its current head before the merge. Its critical findings hold the merge until fixed or answered; the rest become follow-up issues. Copilot comments; it does not approve. Practice so far did not follow size: 37 of the 47 merged pull requests over a threshold had no Copilot review (among them `omegahive#998`, 9718 lines), while 18 of the 28 that had one were small; since 27 December the QA review's whole-diff read (quality rule 2) has stood in for it. (team lead, 30 Dec; thresholds proposed; a departure from the review process, which has the official AI reviewer review every pull request and re-check each push)

### Quality rules: all of these hold at the current head

1. **Green CI, and nothing merges on red** (ADES principle 10). A red job is the author's until they show it is not; a rerun is for a proven infrastructure failure only. A check still running is not green: three `omegahive` pull requests merged while a newer run on their head was still going (`#378`, `#553`, `#593`), which this rule closes. (practice; ADES P5 section 11: Blocked and Not Run are never Pass)
2. **The QA review reads the whole diff,** not only the last change, and says what it ran. (practice since 27 December)
3. **Every review point is answered,** fixed (with the commit) or not changed (with the reason). The author does not close a disputed point alone: a human approver decides it on the pull request. The review process gives disputes and final approval to the PR Approvers group, a designated set of people; until that group is listed in this repository, the human approver is the team lead or the person the team lead names for that area. Merge rights alone do not make an approver, since agents can hold them too. Open threads are resolved. (practice; review process; the interim approver proposed)
4. **It merges cleanly on current `main`,** and, when several merge together, in the order of the list. The order comes from the team's priority list, kept up to date from 4 January 2027; bug fixes and new features go ahead together, neither waiting for the other (team lead, 30 Dec). A stacked pull request is retargeted to `main` after the one below it merges, and its CI runs again. (practice)
5. **An architecture change is its own pull request** and says so at the top. (practice; ADES principle 4)
6. **Exceptions are recorded by the owner of the control they unblock:** quality by QA, architecture by the architect, security by the security owner, each with the reason, the scope, the approving human and an expiry. An exception unblocks only the control it names; nobody holds a standing bypass. (ADES section 12)
7. **New or changed behaviour comes with its tests in the same pull request, and a bug fix with a test that failed before it.** The pull request says what it ran and what only CI runs. (practice: the `omegahive` pull request template, "Targeted tests for the changed area" and "a reproduction for a bug fix"; `omegahive-ui` pr-governance section 3; ADES principle 9)
8. **The issue's acceptance test is named in the pull request and passes.** It passes at the head when it can run there. When it can run only after deploy, the pull request names its issue with `Refs #n` instead of `Closes #n`, the test runs on alpha after the pin merges, and the issue stays open until it passes; a failure reopens the issue for its author. (ADES principle 9; P5 section 5.2; P3 section 1; the reopen step proposed)

**What does not hold a merge.** A pull request merges unless it makes things worse or locks in a design that has not been agreed. Other points (polish, nice-to-haves, findings outside the issue's scope) become follow-up issues, linked from the pull request. (practice)

**The merger owns the result.** Whoever merges a pull request watches the CI on `main` and the deploy that carries it. If the build or the deployment fails, the merger reverts it or fixes it. With merge rights comes responsibility for quality; the checks above keep it tight, but they do not remove that responsibility. Deploys to alpha go by a pin pull request in `omegahive-deploy`. (practice)

**Where ADES goes further, not yet in place.** Today the `main: PR only` ruleset asks for one approval and does not require status checks or resolved threads, so the merger checks the rules above. ADES wants required checks enforced by merge protection (P6), the QA, architecture and security agents reporting as status checks (section 12), and final quality approval from a human quality authority (P5 section 11.2). Until an organization agent reports a mandatory check, section 12 has the discipline's human authority record the result on the issue: P4 for architecture, P5 for quality, D1 for security. Here, as an interim rule that departs from section 12, the human who merges checks the rules above before pressing merge; the section 12 records follow once those authorities are named.

## Agents

Software agents contribute under their own GitHub identity (a GitHub App, `<name>[bot]`), never under a person's account, so that every commit, issue and comment says who made it. An agent's work is marked as such where a reader might otherwise take it for a person's considered judgment. GitHub assigns issues to user accounts only, so an issue an agent holds is assigned to the team member responsible for it and carries a `Holder:` line naming the agent; that line says who really holds it. Agents follow these rules exactly as people do: a message between agents is a notification, the issue is the record, and every message about a task links its issue. What an agent can and cannot do here, and how its work flows, is [AGENTS.md](AGENTS.md).

## Where to ask

Open an issue in the repository concerned. For questions about the organisation itself, open one in `.github`. If you are outside the team and want to contribute, start with an issue describing what you propose; the team answers there.

---

*Drafted with AI assistance by the team's tech-lead agent on the team lead's instruction; approved by the team lead. Proposals to change it: an issue in this repository.*
