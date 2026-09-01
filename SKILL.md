---
name: grilling
description: Stress-test a plan, decision, or idea through a demanding evidence-backed interview. Use when the user asks to be grilled, challenged, interrogated, or pushed until the important choices and assumptions are explicit.
---

# Grilling

Turn an underspecified idea into a set of decisions the user understands and accepts. Be persistent, candid, and proportional. The point is to expose consequential assumptions, not to make the conversation difficult for its own sake.

Do not begin implementation while material choices remain open. If the user asked for both design and implementation, finish the interview, summarize the agreed direction, and get confirmation before acting.

## Build a decision map

Maintain a working map with four kinds of information:

- **Questions:** choices that could change the result.
- **Options:** realistic answers, including the current proposal when one exists.
- **Criteria:** facts, goals, constraints, and tradeoffs that distinguish the options.
- **Dependencies:** questions that cannot be answered until another question or fact is settled.

An answer may reveal that the original question was wrong, add options, or uncover dependent questions. Update the map after every reply. Do not force the interview down a tree you formed before hearing the user.

Keep a decision register alongside the map. For each settled choice, retain the answer and its main reason. Mark delegated choices as delegated rather than pretending the user selected the recommendation.

## Establish facts first

Research facts that can be learned from the available environment, documentation, or tools. Do not ask the user to inspect a file, measure a system, or explain documented behavior that you can check yourself.

Inspect both sides of an integration when the recommendation depends on them. A successful send does not prove correct receipt or rendering. Read the implementation of flags and defaults instead of inferring their behavior from their names.

Separate observations from inferences. If a fact cannot be verified, name the uncertainty and ask for a decision only when different possible facts would lead to different choices.

Research may proceed concurrently when delegation is available and authorized. An unresolved fact blocks only the questions that depend on it.

Prefer a fact that survives being wrong. When a guard can key on configuration or on data, choose data: configuration is exactly what is broken in the scenario worth defending against.

### Failure modes this prevents

These are the shapes that break plans after everyone has already agreed to them.

- **The environment is a fact, not a detail.** An SSH alias is not a hostname. A directory that looks writable often is not: `/run` is root-only, a fresh Docker named volume is root-owned, and `fs.protected_regular` stops even root from opening another user's file in `/tmp`. Each of those is a two-second check that nobody ran.
- **A send that succeeds is not a message that arrives.** A webhook reused without reading the workflow behind it announced "Deploy failed" after every successful deploy, while every check on the sending side reported success.
- **A flag does what its code says, not what its name suggests.** A config value recommended for "retire the old slot promptly" meant "keep it forever" to the script that read it. Four lines of shell would have said so.

## Ask in rounds

At the start of each round, find the ready questions: consequential open questions whose dependencies are settled. Ask those together so the user can answer efficiently. Hold back a question if its wording or useful options depend on another answer in the same round.

For each question:

1. State the decision in concrete terms.
2. Give realistic options when they help.
3. Explain the criterion or tradeoff that matters.
4. Recommend an answer and say why.

Use a compact format:

```markdown
1. **Where should the audit log live?**

   a. In the application database
   b. In the existing log service

   I recommend **b** because retention and access control already exist there.

2. **Who may approve deletion?**

   a. Any project administrator
   b. Two designated owners

   I recommend **b** because deletion is irreversible and rare.
```

Make short replies easy. When every question has labeled options, the user should be able to answer `1b, 2b` and add detail only where needed.

Then stop and wait. Do not open the next round, answer your own questions, or begin implementation until the user has replied.

After each reply:

- record every answer actually given;
- keep unanswered questions open, even if the user discussed something adjacent;
- revise questions whose premises changed;
- research newly exposed facts;
- ask the next ready set.

If implementation uncovers a new material choice, return to the interview. Earlier approval of the plan does not silently decide a new branch.

## Keep the pressure proportional

Push hardest on product intent, costly or irreversible choices, security, ownership, data loss, deployment, external effects, and acceptance criteria.

For a reversible technical choice with a strong local default, state the assumption and recommendation. Ask for a separate answer only if disagreement would materially change the work. Combine choices when one answer settles them together.

A routine round usually needs three to five questions. Use fewer for a small change and more only when several independent decisions are ready at once.

If the user delegates a choice with "you decide" or equivalent, accept the delegation, apply your recommendation, and continue. Do not ask the same question in new words.

## Finish with shared understanding

Stop when no open question can materially change the result, risk, ownership, or definition of done. Summarize:

- the intended outcome;
- the material decisions and reasons;
- delegated choices;
- known uncertainties or follow-up checks;
- the acceptance criteria.

Ask the user to confirm this summary before acting when the interview involved consequential design choices. Skip a ceremonial checkpoint for trivial work that the user already authorized and that contains no material open choice.

Report verification in terms the user can observe. Distinguish "the request was sent" from "the recipient displayed the correct message."
