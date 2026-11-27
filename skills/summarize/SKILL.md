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

**Your turn** 👀
1. ...
- ...?
```

Output exactly this as rendered markdown (not in a code block) and nothing
else: no preamble, no closing line. Leave out a section (header included) when
it has nothing in it. 📌 and the status are always there.

### 📌 Problem

One line, two at most. Name the goal, not the activity ("Reconnect drops
pending ops after socket reopen", not "We were looking at the sync code").
Aim for the line that makes the user think "ah yes, that was it". Use their
words for it if they named it.

### Status

Pick one:

- **🟢 Ready for review**: the work is done; what's left is the user checking
  it.
- **🟠 Still \<verb\>ing**: the plan is clear and agreed, it "just" needs
  doing. Pick the verb that fits: implementing, debugging, testing, migrating,
  writing...
- **🔴 Not started**: no agreed plan yet, still figuring out what to do. Add a
  few words on what's unclear ("Not started: still deciding between A and B").

Picking between 🟠 and 🔴: is there an agreed plan? Then 🟠, even if no code has
changed yet. Waiting on a user answer that decides the plan is 🔴.

### Done

What was decided or fixed, a few short bullets, each starting with ✅. Decisions count as much as
code changes ("Decided to keep the old API, deprecate later"). Outcomes, not
process: no "read the file", "ran the tests", "investigated X". Skip file
paths and function names unless the user needs them to find the change.

### Next steps

A few short options for the next step. Mark the one(s) you'd do with
`(recommended)` at the end. If there's only one sensible next step, list just
that one.

### Your turn 👀

What only the user can do, in two parts:

1. **Verify steps**, in `/tell-me` style: a numbered list, one line per step,
   each starting with an imperative verb. Be exact: bare URLs, menu paths in
   quotes separated by `>`, commands and values in backticks, copy-pasteable.
   End with what to check ("check the log shows X"). Never guess a path or
   URL: mark it `(exact location unknown)` or use a `<placeholder>`.
2. **Open questions** you need answered, as `-` bullets after the steps, each
   ending with `?`.

## Rules

- **Short.** The whole recap fits in about 15 lines. The user asks follow-ups
  when they want more.
- **From the transcript only.** Don't run tools, re-read files, or check git
  to "refresh" the picture. If the transcript was compacted and something is
  unclear, say so in Your turn rather than guessing.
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
- ✅ Decided not to touch the presence heartbeat (same pattern, unlikely to hit)

**Next steps**
- Add a changelog entry (recommended)
- File a ticket for the heartbeat variant

**Your turn** 👀
1. Run `pnpm dev` in `examples/demo` and open http://localhost:3000
2. Type in the editor, turn off wifi, type more, turn wifi back on
3. Check all text survives the reconnect
- Should the heartbeat fix ship in this release too?
```

## Checklist

- [ ] 📌 is one line naming the goal
- [ ] Status matches: 🟢 done, 🟠 plan agreed, 🔴 no plan yet
- [ ] Exact headers: `**Status:**`, `**Done**`, `**Next steps**`, `**Your turn** 👀`
- [ ] Every Done bullet starts with ✅
- [ ] Empty sections left out entirely
- [ ] `(recommended)` on at least one Next steps option when there are several
- [ ] Your turn verify steps are a numbered `/tell-me`-style list: exact, one line each, nothing guessed
- [ ] Your turn questions come after the steps and end with `?`
- [ ] Nothing before or after the recap
