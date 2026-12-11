# CR + QA Hub

*[Türkçe](CR-QA-Hub-TR)*

The CR + QA Hub brings code review and QA together: merge requests, Jira issues, AI reviews by **your own agent**, test cases and reports. Open it from the QA tab. Sections: Inbox, MR Radar, AI reviews, test cases, plans, runs, load tests, defects, requirements, shared steps, Reports, Automation and Settings.

## Set it up

1. **Connections:** add a GitLab or GitHub connection and a Jira connection (Jira Cloud with email + API token, or Data Center with a personal access token).
2. **Link projects:** in Hub → Settings, link a Git project to a Jira project. Issue keys are read from MR titles, branches and descriptions.
3. **Keep it live (optional):** add the GitLab webhook so Radar and Inbox update at once.
4. **Connect your agent:** add PatchMan's MCP server to Claude Code (see [AI agents (MCP)](AI-Agents-MCP)). In Automation, pick the MCP server name you used (`patchman-local`, `patchman` or another name).

## Daily use

- **Inbox:** MRs waiting for your review, your stuck MRs and Jira issues waiting for your test, with snooze.
- **MR Radar:** open MRs as a table or board with signals (stuck, awaiting review, no Jira, Jira mismatch, no tests, large, collision, possibly AI-assisted). The board's columns are Author's turn, Reviewer's turn, Testing, Ready and Draft.
- **MR page:** Summary (whose turn it is, a "Ready to merge?" checklist and the rounds), Findings, Tests and Code. In the Git tool, an MR in a linked project gets a Quality tab with the same information.

## AI review with your own agent

- PatchMan never sends your code to an AI service. **Your** agent (for example Claude Code with the PatchMan MCP) reads the MR, its diff, the Jira acceptance criteria and linked tests (secrets redacted) and submits findings as a **draft**.
- People approve, edit or reject findings and post the approved ones to GitLab / GitHub under their own name, inline on the diff.
- **Rounds:** every push is a round. The agent gives a verdict (fixed, not fixed, partly, no longer applies) on every finding still open and reviews only what changed. After a rebase it reads the whole MR again. Undecided serious findings are carried into the new round.
- **Run with my agent** (desktop) starts Claude Code with the prompt, inside the MR panel.
- **Replies and decisions** (1.84.0+): replies to PatchMan's findings on the MR show up in the panel and in your Inbox, and the agent checks them against the code. You can decide each finding yourself: resolve its thread on the MR or reply on it. When the author has answered every open thread, it is the reviewer's turn.
- **Re-check** runs a fix check again; the new verdicts are merged in and the earlier one stays visible.
- **Finish — nothing to fix** (1.83.0+) closes a review with no findings to post, optionally with a "no issues found" note on the MR. The MR leaves your Inbox until it gets a new commit.

## AI rules and skills

Every check gets PatchMan's QA method (severities, a checklist, how to write and judge findings). On top of it:

- **Your own rules** and a one-line note for one run;
- **team rules and skills**, always or for some files (globs) or Jira projects, with a preview for any MR;
- **repository rules:** `.patchman/qa.md`, `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md` as review rules; `AGENTS.md`, `CLAUDE.md` and `.cursorrules` as conventions. They're read from the target branch, only for MRs into the default branch, so an MR can't change its own rules.

Every round records which rules it was given.

## Tools your agent may use

- Pre-approved: only the CR + QA tools (and the read-only `qa_rules`).
- Extra tools you add for runs you start by hand: Skill, Read, Grep, Glob, read-only PatchMan tools, or another MCP server's tools. **PatchMan can't check what another server's tool does, so add only ones that read.** The agent reads untrusted MR content.
- The night run never gets extra tools.

## Tests, automation and reports

- Test cases can be linked to an MR or a Jira key. Your agent can draft them from the acceptance criteria; they start as **drafts** until a person activates them. Results can be posted to the MR or to Jira.
- **Automation:** a night run of your agent on your Mac, scheduled test runs on the server, and MR events and a daily digest to Slack or Microsoft Teams.
- **Reports:** team-level trends (signals, lead time, test pass rate, defects, AI findings), never per person.
