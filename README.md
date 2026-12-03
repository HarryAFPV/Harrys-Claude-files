# Running Claude Code as a manager of agents: a playbook

This setup has one Claude Code session manage a team of agents working in parallel on your project. It works for any codebase.

**Read this first: the model is the same for everyone.** What makes this setup work is what you build up around it:
1. **Memory:** your rules and corrections, saved as you go.
2. **Project rules:** a strong `CLAUDE.md` and test gates in the repo.
3. **Good briefs:** each agent gets a precise brief.
4. **Real review:** independent reviewers who try to break the work.

Sections 1–3 get you set up. Sections 4–9 are the templates; copy them and adjust.

---

## 1. Install and settings

- **Claude Code:** the VS Code extension, or `claude` in a terminal.
- **Plugins:** type `/plugin`, open **Discover**, search, and install.
  - **Cloudflare** (`cloudflare/skills`): Cloudflare skills plus its MCP server (Workers, DNS, WAF and security settings, deploys). Use a least-privilege API token.
  - **Claude Security plugin** (`anthropics/claude-plugins-official`): a team of agents that hunts for exploitable flaws and challenges every finding.
- **Built-in commands:** `/code-review`, `/security-review`, `/simplify`. Plus `/memory`, to see what's remembered.

Merge these into `~/.claude/settings.json`; don't replace the file:

```json
{
  "permissions": {
    "allow": ["Bash", "Read", "Edit", "Write", "Agent", "SendMessage", "TaskStop", "Monitor"],
    "deny":  ["Bash(git push --force*)", "Bash(git push -f*)"],
    "defaultMode": "acceptEdits"
  },
  "effortLevel": "high",
  "agentPushNotifEnabled": true
}
```

An agent waiting on a permission prompt stops until you answer it. Check your editor when you come back.

## 2. The project `CLAUDE.md` (the most important file)

Put this at the repo root. Agents read it on every start. Keep it short, specific and true.

```markdown
# <Project> — rules for every agent

## How work is done
- One task = one branch + one git worktree under .wt/<task>. Never work in the main checkout, never on main.
- An implementer never merges its own work. An integration lane merges; a different agent reviews.
- Every fix ships with a test that FAILS on the old code and passes on the new. Prove it in the report.
- Lean code: if 1000 lines can be 100, write 100. No speculative abstractions, no helpers with one caller.
- Commits: small, one idea each, message says why. (Signed, if we sign.)

## Never
- Never force-push or rewrite pushed history. Never push to main/release branches without the owner's say-so.
- Never print, commit or copy secrets. Secrets go through stdin or env, never on a command line.
- Never touch <production / real devices / customer data> beyond read-only, unless the brief says so.
- Never kill processes by pattern (pkill -f); kill exact PIDs only.
- Never put build output on the system disk; use <build dir> and delete it afterwards.

## Tests and gates
- Unit: <command>. Integration: <command>. Lint/format: <command>.
- Timing tests are load-sensitive: if one fails on a busy machine, re-run it alone before calling it a bug.
- Security-relevant changes (auth, parsing outside input, crypto, permissions) need a second reviewer.

## UI
- New screens: render the real UI to images and get the owner's approval before building.
- Small fixes (spacing, wording, dead buttons) are pre-approved.

## Owner decisions
- <Record standing decisions here as one-liners, with dates.>
```

Also add a short `CLAUDE.md` in each big component folder for its local conventions, such as test command, file layout and gotchas.

## 3. Memory: how the manager learns you

Claude Code keeps a memory folder (`~/.claude/projects/<project>/memory/`) with an index file, `MEMORY.md`, that loads into every session. Tell the manager to save:
- every correction you give;
- every standing decision;
- every hard-won fact.

Save them as **one fact per file**, with the reason. Over weeks this becomes the biggest quality lever.

Example memory file (`feedback-tests-fail-first.md`):

```markdown
---
name: tests-fail-first
description: Every fix needs a test proven to fail on the old code
metadata:
  type: feedback
---
Owner, 2026-11-20: "a test that passes either way proves nothing".
**Why:** reviewers kept finding tests that stayed green with the fix removed.
**How to apply:** in every brief, ask the agent to revert its fix, show the test failing, then restore it; reviewers re-check this.
```

Types worth using:
- **feedback:** how you want it to work.
- **project:** decisions and state, with absolute dates.
- **reference:** where things are.
- **user:** your role and preferences.

Tell it to update an existing file rather than add duplicates, and to delete memories that turn out wrong.

Starter memories to give it on day one:
- "Give honest time estimates from the real remaining steps. Don't pad, and don't rush."
- "Don't ask A-or-B questions on small things. Decide for the best product and tell me. Ask only for big changes."
- "Speak plainly: one idea per sentence, and only show commands I have to run."
- "Ration usage when I say so. Use a cheaper model for routine lanes."

## 4. Lane brief (implementer)

```
Lane "<task>". Repo <path>: new worktree .wt/<task>, branch <task> from origin/<base>.

Goal: <the owner's words, one paragraph>.
Known so far: <evidence with file:line; what's ruled out>.
Read first: <CLAUDE.md sections, plan/ADR files, related memory notes>.

Do:
1. Reproduce it with a test first; it must fail on today's code.
2. Fix it lean, at the right layer.
3. Check the same bug in the obvious sibling places; fix those only if the same small change covers them, otherwise list them.

Gates: <exact test commands>. Build output only under <build dir>/<task>, deleted afterwards.
Rules: see CLAUDE.md "Never". Don't merge. No deadline; do it properly.
Report (under 15 lines): cause with evidence, fix, the failing-then-passing test, open items, branch tip.
```

**Model:** strongest for design, safety and security work; Sonnet for routine fixes, renders and re-runs.

## 5. Adversarial reviewer brief (this catches the real bugs)

```
Independent review, second reviewer. Branch origin/<task> (<commit>) in <repo>.
Read the plan/ADR, then the code and tests themselves — not the author's summary.

The change claims: <one paragraph>.

Try to break it:
1. Can it block or drop something that must work? (list the must-work cases)
2. Can the bad thing still happen by another path? (other entry points, retries, races, restarts, stale state)
3. What happens when a dependency is down, slow, or restarted mid-way? Does it fail closed?
4. Do the tests fail with each check removed? Remove each one and run them; show it.

Read-only, no commits. Any build only under <build dir>/review-<task>, deleted afterwards.
Verdict: SAFE TO SHIP, or the blocking issues with file:line and a minimal fix; then non-blocking items. Concise.
```

Feed the blocking items back to the implementer, then have the reviewer check the final tip again.

## 6. Integration lane brief

```
You are the integration lane "<release>". Base: origin/<base>. Make branch <release>.
Merge finished lanes as they become ready (I'll name them), not all at once. Order: <list>.
After each merge run the affected gates. Resolve conflicts keeping BOTH lanes' intent; if a conflict
needs a design decision, skip that lane and tell me.
Keep machine load reasonable (max 2 heavy jobs); re-run timing failures alone before calling them real.
Never push to main/release branches yourself; push <release> only. Never force-push.
Report a 3-line status when everything ready is merged and green, and at the end the final SHAs.
```

## 7. Background lanes for idle hardware

- **Fuzz/sanitizer lane:** add libFuzzer harnesses for every parser that reads outside input, and run ASan and UBSan over the unit tests. Have the lane report findings to you; it fixes nothing itself. You then hand each finding to the owning lane.
- **Soak or simulation lane:** run the system for hours under load and failure injection, recording crashes, leaks and false alarms. If it finds a bug, it writes a failing repro and hands it to the owning lane.
- **Limits:** cap these lanes' CPU and memory, and pause them (or shrink them) while builds run.

## 8. The manager's watch script

Run this as a background monitor. It prints one line per event: an agent idle for 10 minutes, a lane's diff over 600 lines, low disk or low memory. Fill in your agents' output files and worktrees.

```bash
#!/bin/bash
# watch.sh — one line per event; each event reported once until it clears.
TASKS=<dir where agent output files live>
declare -A AG=( [lane1]=<agent-id> [lane2]=<agent-id> )
declare -A WT=( [lane1]=<repo>/.wt/lane1 [lane2]=<repo>/.wt/lane2 )
BASE=origin/main
declare -A SEEN
while true; do
  now=$(date +%s)
  for k in "${!AG[@]}"; do
    f=$TASKS/${AG[$k]}.output; [ -e "$f" ] || continue
    idle=$(( now - $(stat -L -c %Y "$f") ))
    if [ $idle -gt 600 ]; then [ -z "${SEEN[i_$k]}" ] && echo "IDLE $k ${idle}s" && SEEN[i_$k]=1; else unset SEEN[i_$k]; fi
    w=${WT[$k]}; [ -d "$w" ] || continue
    add=$(git -C "$w" diff --numstat "$(git -C "$w" merge-base HEAD $BASE)" | awk '$1~/^[0-9]+$/{s+=$1}END{print s+0}')
    [ "$add" -gt 600 ] && [ -z "${SEEN[b_$k]}" ] && echo "BIG $k +$add lines" && SEEN[b_$k]=1
  done
  d=$(df --output=avail -BG / | tail -1 | tr -dc 0-9); [ "$d" -lt 8 ] && [ -z "${SEEN[disk]}" ] && echo "DISK ${d}G free" && SEEN[disk]=1
  m=$(free -g | awk '/Mem:/{print $7}'); [ "$m" -lt 3 ] && [ -z "${SEEN[mem]}" ] && echo "MEM ${m}G free" && SEEN[mem]=1
  sleep 60
done
```

**What the manager does with each event:**
- **IDLE:** ask the agent for a two-line status, including the exact PID of what it's waiting on.
- **BIG:** review the diff. If it's bloated, ask for a lean pass.
- **DISK or MEM:** shrink or pause the background lanes.

## 9. A day, and overnight

1. **Morning:** say what you want in plain words. The manager starts 5–10 lanes, and you answer design questions as rendered pictures come in.
2. **Midday:** the integration lane merges as lanes finish. Reviewers check the risky ones, then the manager builds and ships the result.
3. **Afternoon:** you test. Issues become new lanes the same day.
4. **Overnight:** give it a list and a usage limit ("stop at 50 %"). It can't read the meter, so tell it to ration: no more than 3 agents at a time, Sonnet for routine work, and a stop when the list is done. Ask for a short morning summary.

## 10. Habits that keep quality high

- **Ask for evidence.** "Show the log line", "show the test failing on the old code".
- **Correct it once, and say "remember this".** It goes into memory and stays fixed.
- **Don't give agents deadlines.** Speed comes from running lanes in parallel and merging as they finish.
- **Push back on size.** If a change looks big for what it does, ask for the 100-line version.
- **Keep one manager session per project.** Let it run long: auto-compaction keeps the important context.
