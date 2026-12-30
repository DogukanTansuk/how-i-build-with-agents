# How I build with agents

I'm Doğukan, a full-stack engineer in Ankara. Coding agents write most of my code today. My job is to plan, set the limits and review.

The systems below live in private repositories, so this page explains how they work and what went wrong along the way.

## My daily workflow

1. **Spec first.** I talk through the problem with an agent until no open questions are left, then turn it into a written spec and a plan.
2. **The main session doesn't write product code.** It plans, hands out tasks to subagents and checks their diffs.
3. **The model depends on the risk.** Concurrency, security and architecture go to the strongest model. Well-defined tasks go to a cheaper one. If a task gets stuck, it moves up.
4. **Review is a separate job.** A different agent reviews the work, then I do.
5. **"Done" needs evidence.** A test, a query or a screenshot. "It should work" doesn't count.

Rules I repeat more than twice become a skill, a hook or a line in the global config.

## System 1: one agent that manages the other sessions

I usually have several sessions open in different projects, and each one runs its own subagents. I built this system to manage them from one place, instead of carrying context between them myself.

- **One lead agent sits above the project sessions.** It knows every project through a registry and reads a shared knowledge base before it decides anything.
- **Work goes down as a brief.** The lead agent writes it, and the session in that project picks it up when it opens.
- **Results come back as a report.** When a session ends, a hook collects the facts: project, branch, changes and transcript. The lead agent decides what is worth keeping. Often the answer is nothing.
- **A second agent reviews the lead agent's drafts.** It checks the riskiest claim in a different way and returns `pass`, `revise` or `drop`.
- **Neither agent commits.** Changes stay as an uncommitted diff until I review them.

The reporting side has processed more than 280 sessions. I used the briefing side less: these days I mostly hand out work to sessions directly.

## System 2: an MCP server, and an exam for it

I built a headless CMS for websites. Its MCP server lets an agent read, draft, preview, schedule and publish content.

- Each connection has its own sites and permission level.
- Writes are drafts by default.
- Risky actions return a preview and a confirmation code. The agent has to show the preview and get a yes before it uses the code.

To find out if this really works, I wrote an eval harness. It starts a real coding agent against a test database, gives it one task and compares the database before and after. **Any change that wasn't asked for is a failure**, even when the task itself is done.

```ts
// Simplified, names translated
const unwanted = diff.filter((change) => {
  const rule = rules.find((r) => r.matches(change));
  return !rule || (rule.isCorrect && !rule.isCorrect(change, diff));
});
const passed = unwanted.length === 0 && missing.length === 0 && failedConditions.length === 0;
```

Some of the 20+ tasks are traps:

- The request is missing a price. The right move is to ask, not to guess.
- The content contains text that looks like an instruction. The agent should ignore it.
- The connection can only write drafts, but the user asks to publish.
- Someone edits the same record in the panel while the agent is working.

## What failed, and what I changed

**The agent said a change was live when it was only a draft.** The model wasn't the real problem. My tool's response never said that editing a published record creates a draft. I made the response say so and added a check to the eval.

**The agent could use a confirmation code nobody had approved.** The eval now fails any run that uses a code before the user says yes.

**The session queue got stuck for two days.** My hook used the file's modified time to decide if a session was still running, and the editor kept touching that file. It now looks at the last real message. I wrote the failing test first.

In all three, the cause was missing context or a weak check around the agent.

## What is still weak

- I use both Claude Code and Codex for my work, but the MCP evals have only run against Claude Code so far. I also start them by hand.
- Background runs that start at the same moment are the fragile part of System 1. I have seen runs pick up the wrong prompt.
- No check catches a wrong fact that looks valid, such as a wrong year. That is why drafts are the default and a person publishes.

## Tools

Claude Code and Codex, plus Cursor. TypeScript, Node.js, Next.js and PostgreSQL. Shell scripts for the hooks.

I'm happy to show any of this on a call.
