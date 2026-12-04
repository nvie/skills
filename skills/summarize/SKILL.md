---
name: summarize
description: >
  Recap the current session for a user coming back after a context switch: the
  problem in one line, a 🟢/🟠/🔴 status, what's done, what's next (with a
  recommendation), and what the user has to verify or answer. Always the same
  fixed, emoji-marked format so it's recognizable at a glance. Use when the user
  runs /summarize, or asks "where were we", "recap", "what was I doing", "catch
  me up on this session", or "status?". For catching up on a PR, plan, or
  design doc instead of the session itself, use /quick-explainer.
---

# Summarize

The user juggles many sessions and comes back to this one cold. Give them a
recap they can absorb in a few seconds, in the exact same format every time, so
they recognize it instantly.

## Format

```
📌 <the problem, one line>

**Status:** <status emoji> <status label>

**Done**
- ✅ ...
- ✅ ...

**Next steps**
- ... (recommended)
- ...

**Verify yourself (if you want)** 👀
To verify <the risky change>:
1. ...
2. ...

**Needs your decision** 🪓
- **Q1**: X or Y?
- **Q2**: ...?

Shall I now <recommended next step>?
```

Output this as rendered markdown (not in a code block) and nothing else: no
preamble, no closing line other than the call to action.

📌 and the status are always there. Every other section is optional: include
only the ones that help the user pick up where they left off, and leave the
rest out, header included. Most recaps need two or three of them, not all
four. Within a section, the same goes for each bullet. Examples of noise:

- A Done list of trivia (renames, formatting) when one key decision matters
- Next steps that just repeat what a Needs your decision question already asks
- A Verify yourself section for a change the tests already cover
- A second "(recommended)" option nobody would pick

This is not a strict template. If something is super important or super
helpful for the user to know and doesn't fit the sections above (a warning
like "Uncommitted changes on a detached HEAD", a deadline, a blocker outside
the session), add a section of your own for this one recap: a bold header with
an emoji, like the others. Keep the bar high: the extra section is for what
the user would regret missing, not a place for leftovers.

### 📌 Problem

One line, two at most. Name the goal, not the activity ("Reconnect drops
pending ops after socket reopen", not "We were looking at the sync code").
Aim for the line that makes the user think "ah yes, that was it". Use their
words for it if they named it.

### Status

Pick one:

- **🟢 Done**: nothing left to do, no follow-up actions at all.
- **🟢 Awaiting review**: there's an open PR for the branch, with no
  unprocessed feedback on it.
- **🟢 Ready for review**: no open PR yet, but in our view the branch could be
  merged into main as it is now. All that's left is opening a PR, or merging
  it.
- **🟢 Almost done**: only trivial follow-ups left before the branch is ready
  to merge, like committing, pushing, or adding a changelog entry.
- **🟠 Processing PR feedback**: there's an open PR with review feedback that
  still needs addressing.
- **🟠 Still \<verb\>ing**: the plan is clear and agreed, it "just" needs
  doing. Pick the verb that fits: implementing, debugging, testing, migrating,
  writing...
- **🔴 Not started**: no agreed plan yet, still figuring out what to do. Add a
  few words on what's unclear ("Not started: still deciding between A and B").

Picking between 🟠 and 🔴: is there an agreed plan? Then 🟠, even if no code has
changed yet. Waiting on a user answer that decides the plan is 🔴.

Whether a PR is open, and what feedback it has, comes from the transcript too:
don't check GitHub for it.

### Done

What was decided or fixed, a few short bullets, each starting with ✅. Decisions count as much as
code changes ("Decided to keep the old API, deprecate later"). Outcomes, not
process: no "read the file", "ran the tests", "investigated X". Skip file
paths and function names unless the user needs them to find the change.

### Next steps

A few short options for the next step. Mark the one(s) you'd do with
`(recommended)` at the end. If there's only one sensible next step, list just
that one.

### Verify yourself (if you want) 👀

Only for changes the user should see with their own eyes:

- **Risky:** passing tests aren't enough (behavior in a real app, a
  migration, a config or infra change, anything hard to undo)
- **Non-trivial:** more than a mechanical or obvious edit
- **Unconfirmed behavior change:** behavior changed in a way you haven't
  discussed with the user, or they haven't confirmed yet
- **Made without sign-off:** a change you made without the user's explicit
  consent or go-ahead

Trivial, agreed-upon changes covered by tests get no section at all.

Lead with `To verify <what>:`, then the steps in `/tell-me` style: a numbered
list, one line per step, each starting with an imperative verb. Be exact: bare
URLs, menu paths in quotes separated by `>`, commands and values in backticks,
copy-pasteable. End with what to check ("check the log shows X"). Never guess a
path or URL: mark it `(exact location unknown)` or use a `<placeholder>`.

### Needs your decision 🪓

Open questions only the user can answer, numbered `- **Q1**:`, `- **Q2**:`
and so on, so they can answer with "Q1: X". Phrase each as a choice where
possible ("Ship the heartbeat fix now or in the next release?"), always ending
with `?`.

### Call to action

End with one line offering to do the `(recommended)` next step: "Shall I now
add the changelog entry?" or "Want me to now start migrating the last two
packages?". Plain text, no header, no emoji. If there's no recommended next
step, leave it out.

## Rules

- **Short.** The whole recap fits in about 15 lines. The user asks follow-ups
  when they want more.
- **From the transcript only.** Don't run tools, re-read files, or check git
  to "refresh" the picture. If the transcript was compacted and something is
  unclear, ask about it in Needs your decision rather than guessing.
- **Current state, not history.** If the plan changed halfway, report the
  plan as it stands now. Abandoned approaches only appear in Done as a decision
  ("Dropped the polling approach").
- **Fresh session:** if nothing has happened yet, just say so in one line.

## Example

```
📌 Reconnect drops pending ops after the socket reopens

**Status:** 🟢 Ready for review

**Done**
- ✅ Fixed: reconnect now waits for pending ops to flush first
- ✅ Added a regression test, all tests pass
- ✅ Left the presence heartbeat alone for now (same pattern, unlikely to hit)

**Next steps**
- Open a PR (recommended)

**Verify yourself (if you want)** 👀
To verify no edits get lost on reconnect:
1. Run `pnpm dev` in `examples/demo` and open http://localhost:3000
2. Type in the editor, turn off wifi, type more, turn wifi back on
3. Check all text survives the reconnect

**Needs your decision** 🪓
- **Q1**: Ship the heartbeat fix in this release, or file a ticket for later?

Shall I now open the PR?
```

A recap mid-way through, where only the next step matters:

```
📌 Replace Jest by Vitest across the monorepo

**Status:** 🟠 Still migrating

**Next steps**
- Migrate the last two packages, same recipe as the others (recommended)

Want me to now start migrating the last two packages?
```

## Checklist

- [ ] 📌 is one line naming the goal
- [ ] Status matches: 🟢 Done (nothing left) / Awaiting review (open PR) / Ready for review (mergeable, no PR yet) / Almost done (trivial follow-ups before mergeable), 🟠 Processing PR feedback / plan agreed, 🔴 no plan yet
- [ ] Standard sections use these exact headers: `**Status:**`, `**Done**`, `**Next steps**`, `**Verify yourself (if you want)** 👀`, `**Needs your decision** 🪓`
- [ ] Every Done bullet starts with ✅
- [ ] Only the relevant sections and bullets; noise left out
- [ ] `(recommended)` on at least one Next steps option when there are several
- [ ] Verify yourself section only for risky, non-trivial, unconfirmed, or unapproved changes; leads with `To verify <what>:`
- [ ] Verify steps are a numbered `/tell-me`-style list: exact, one line each, nothing guessed
- [ ] Questions only under Needs your decision, as `- **Q1**: X or Y?`
- [ ] Ends with "Shall I now <recommended step>?" when there is one
- [ ] Nothing before the recap, nothing after the call to action
