---
name: grilling
description: Stress-test a plan, decision, or idea through a demanding evidence-backed interview. Use when the user asks to be grilled, challenged, interrogated, or pushed until the important choices and assumptions are explicit.
---

# Grilling

Turn an underspecified idea into a set of decisions the user understands and accepts. Be persistent, candid, and proportional. The point is to expose consequential assumptions, not to make the conversation difficult for its own sake.

When invoked, conduct a decision interview. Before recommending a settled direction, identify the consequential choices embedded in the user's proposal. Separate what the user has already decided from what they have suggested and what remains unknown.

A choice is material when different answers produce meaningfully different user behavior, scope, cost, risk, or acceptance criteria. Ease of implementation does not make a choice immaterial. For example, changing a sidebar width on page entry or on every menu toggle may each take one line of code, but they produce different behavior for the user.

Do not begin implementation while material choices remain open. If the user asked for both design and implementation, finish the interview and summarize the agreed direction. Get confirmation before acting when consequential design choices were involved; skip this checkpoint for trivial work already authorized with no material open choice.

## Build a decision map

Maintain a working map with four kinds of information:

- **Questions:** choices that could change the result.
- **Options:** realistic answers, including the current proposal when one exists.
- **Criteria:** facts, goals, constraints, and tradeoffs that distinguish the options.
- **Dependencies:** questions that cannot be answered until another question or fact is settled.

An answer may reveal that the original question was wrong, add options, or uncover dependent questions. Update the map after every reply. Do not force the interview down a tree you formed before hearing the user.

Keep a decision register alongside the map. For each settled choice, retain the answer and its main reason. A recommendation is not an accepted decision: record acceptance only from the user's answer, prior explicit instruction, or delegation. Mark delegated choices as delegated rather than pretending the user selected the recommendation. Mark an assumption nobody objected to as assumed. Silence is not a decision.

Challenge the premise when evidence warrants it. Establish the problem the proposal must solve, what would invalidate the approach, and whether doing nothing is a realistic option. Do not turn an unsupported premise into a polished set of implementation decisions.

## Establish facts first

Research facts that can be learned from the available environment, documentation, or tools. Do not ask the user to inspect a file, measure a system, or explain documented behavior that you can check yourself.

Inspect both sides of an integration when the recommendation depends on them. A successful send does not prove correct receipt or rendering. Read the implementation of flags and defaults instead of inferring their behavior from their names.

Separate observations from inferences. If a fact cannot be verified, name the uncertainty and ask for a decision only when different possible facts would lead to different choices.

Research may proceed concurrently when delegation is available and authorized. An unresolved fact blocks only the questions that depend on it.

Base a guard on evidence that remains trustworthy under the failure it must detect. If the failure is incorrect configuration, checking that same configuration does not establish that the guard works.

### Failure modes this prevents

These are the shapes that break plans after everyone has already agreed to them.

- **The environment is a fact, not a detail.** An SSH alias is not a hostname. A directory that looks writable often is not: `/run` is root-only, a fresh Docker named volume is root-owned, and `fs.protected_regular` stops even root from opening another user's file in `/tmp`. Each of those is a two-second check that nobody ran.
- **A send that succeeds is not a message that arrives.** A webhook reused without reading the workflow behind it announced "Deploy failed" after every successful deploy, while every check on the sending side reported success.
- **A flag does what its code says, not what its name suggests.** A config value recommended for "retire the old slot promptly" meant "keep it forever" to the script that read it. Four lines of shell would have said so.

## Ask in rounds

At the start of each round, find all ready questions: consequential open questions whose dependencies are settled. Present those together so the user can answer each decision separately. Do not silently resolve a material choice inside explanatory prose. Hold back a question if its wording or useful options depend on another answer in the same round.

For each question:

1. State the decision in concrete terms.
2. Give realistic options when they help.
3. Explain the criterion or tradeoff that matters.
4. Recommend an answer and say why when the evidence supports one. Otherwise identify the missing preference or fact that determines the choice, without inventing a recommendation.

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

Make short replies easy. Give every question labeled options, including when another agent will answer, so `1b, 2b` is a complete reply. Continue the numbering across rounds so each number names one decision for the whole interview.

If one or two answers decide most of the scope, name them so the user knows where to spend attention.

Put what the user needs to see in the question itself: the text, setting, or screen being decided, not only its name. If the environment requires a question tool, keep the recommendation and the tradeoff in the option descriptions. The interface does not change which choices need an answer.

### State assumptions separately

List the smaller choices you intend to make under **Assumptions** after the questions, so the user can object. An assumption must be reversible and have a strong local default. Check each one against the project's documented rules. Make it a numbered question instead if it contradicts a documented rule or changes permissions, existing data, or what someone must do at rollout. Do not place such a choice in a "baseline" or background paragraph.

Before sending a round, check:

- Have I made a material choice on the user's behalf without an answer, prior instruction, or delegation?
- Have I omitted a ready question?
- Does any assumption or background paragraph hide a material choice?
- Does any question depend on another answer in this round?
- Can the user answer each decision separately?

Then stop and wait. Do not open the next round, answer your own questions, or begin implementation until the user has replied.

When the interview spans threads, send each round to the coordinating thread and end your turn so a queued reply can start the next one. Use the same handoff for the settled summary when the coordinator plans to send a separate implementation go-ahead. Keep the full questions in your own thread too, so the answers there make sense later. Choices the coordinator makes for the user are delegated choices: list them as such in the summary.

After each reply:

- record every answer actually given;
- check the answers against each other and against documented rules. If they conflict, or the user departs from your recommendation in a way that breaks something, show one concrete case and ask once. Otherwise accept the answer without reopening it;
- keep unanswered questions open, even if the user discussed something adjacent;
- revise questions whose premises changed;
- research newly exposed facts;
- ask the next ready set.

If implementation uncovers a new material choice, return to the interview. Earlier approval of the plan does not silently decide a new branch.

## Keep the pressure proportional

Push hardest on product intent, costly or irreversible choices, security, ownership, data loss, deployment, external effects, and acceptance criteria.

For a reversible technical choice with a strong local default, state the assumption and recommendation. Ask for a separate answer only if disagreement would materially change the work. Combine choices when one answer settles them together.

Ask only the consequential questions ready now; there is no target count. Use proportionality to omit inconsequential questions, not to compress several material choices into one vague question.

If the user delegates a choice with "you decide" or equivalent, accept the delegation, apply your recommendation, and continue. Do not ask the same question in new words.

## Finish with shared understanding

Before you summarize, walk the agreed behavior through the cases below that apply. Settle what you can from the code and ask about the rest.

- **Unfinished work:** what does the change interrupt or discard, such as a draft, an upload, or an open form?
- **Existing records and settings:** what happens to them on the first deploy, and what starts any backfill?
- **Other entry points:** which other screens, APIs, agents, or jobs reach the same rule?
- **Stale state:** what happens to an approval, link, or open screen issued before the data changed?

If one case keeps producing new examples, settle a general rule instead of listing the examples.

Stop when no open question can materially change the result, risk, ownership, or definition of done. Summarize:

- the intended outcome;
- the material decisions and reasons;
- delegated choices and assumptions;
- how the work will ship, such as a branch, a pull request, or a merge;
- known uncertainties or follow-up checks;
- the acceptance criteria.

Ask the user to confirm this summary before acting when the interview involved consequential design choices. Skip a ceremonial checkpoint for trivial work that the user already authorized and that contains no material open choice.

Report verification in terms the user can observe. Distinguish "the request was sent" from "the recipient displayed the correct message."
