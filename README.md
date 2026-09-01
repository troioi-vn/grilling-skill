# Grilling

Grilling is an agent skill for stress-testing plans before the agent starts building. It turns vague intent into explicit decisions through a demanding, evidence-backed interview.

The agent researches facts, identifies the choices that matter, and asks independent questions together. Every question comes with a recommendation, so a round can often be answered with something as short as `1b, 2a, 3c`.

## Why use it?

Agents are good at filling gaps. That is useful during implementation and dangerous during design. A plausible assumption can quietly become architecture, policy, or a production side effect.

Grilling makes those assumptions visible. It is useful when you are:

- choosing an architecture or deployment strategy;
- turning an idea into a specification;
- reviewing a risky change before implementation;
- deciding ownership, security, or data-retention rules;
- trying to find the weak parts of your own proposal.

It is deliberately proportional. A reversible local choice may need no question. A costly decision with unclear ownership may need several rounds.

## How it works

The skill maintains a decision map containing questions, options, selection criteria, and dependencies. It asks only questions whose prerequisites are settled. Answers reshape the map and expose the next useful questions.

Before asking, the agent checks facts it can discover itself. It reads the code, configuration, documentation, or live state available to it. The user decides what should happen. The agent does the legwork needed to make that decision concrete.

A typical round looks like this:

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

The interview stops when the remaining choices cannot change the result, risk, ownership, or definition of done. For consequential work, the agent summarizes the decisions and waits for confirmation before acting.

## Installation

Clone the repository into the skills directory your agent reads.

Claude Code:

```bash
git clone https://github.com/troioi-vn/grilling-skill.git ~/.claude/skills/grilling
```

Codex:

```bash
git clone https://github.com/troioi-vn/grilling-skill.git ~/.codex/skills/grilling
```

For a project-local installation, use the directory your agent expects — `.claude/skills/` for Claude Code, `.agents/skills/` for Codex and others:

```bash
git clone https://github.com/troioi-vn/grilling-skill.git .claude/skills/grilling
```

Restart or reload the agent if it does not detect new skills during a running session.

## Usage

Invoke the skill directly:

```text
Use $grilling to stress-test this migration plan before we touch production.
```

You can also ask naturally:

```text
Grill me on this API design.
Challenge this plan until the important assumptions are explicit.
Interrogate this product idea before you write a specification.
```

The skill supports automatic discovery, so compatible agents may select it when your request clearly asks for this kind of interview.

## Intellectual roots

The protocol combines ideas from older design and decision methods:

- [IBIS](https://escholarship.org/uc/item/5cj786v8) represents a design discussion as issues, positions, and arguments.
- [Wicked-problem framing](https://link.springer.com/article/10.1007/BF01405730) explains why defining a problem and solving it change one another.
- [Dialogue Mapping](https://www.wiley.com/en-us/shop/general-introductory-business-management/dialogue-mapping-building-shared-understanding-of-wicked-problems-p-9780470017685) uses a live issue map to help a group reach shared understanding.
- [Questions, Options, and Criteria](https://www.tandfonline.com/doi/abs/10.1080/07370024.1991.9667168) records design choices and the criteria used to compare them.
- [Alexander's decomposition](https://christopher-alexander-ces-archive.org/book-overview/notes-on-the-synthesis-of-form/) separates a coupled design problem into smaller parts that can be solved and recombined.
- [Topological ordering](https://doi.org/10.1145/368996.369025) supplies the rule for asking questions only after their dependencies are settled.
- [The Delphi method](https://www.rand.org/pubs/research_memoranda/RM727z1.html) contributes repeated questionnaire rounds informed by earlier answers.
- [Bulk synchronous parallel computation](https://doi.org/10.1145/79173.79181) is the analogy behind batching independent questions between user replies.
- [Wideband Delphi](https://en.wikipedia.org/wiki/Wideband_Delphi) adapts Delphi rounds to collaborative software estimation.
- [Completed Staff Work](https://govleaders.org/completed-staff-work.php) argues that the researcher should present a finished recommendation instead of handing investigation back to the decision-maker.
- [Architecture decision records](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) preserve the context, choice, status, and consequences of significant decisions.
- [Repertory grids](https://en.wikipedia.org/wiki/Repertory_grid) reveal the criteria someone uses to distinguish alternatives.
- [Laddering](https://en.wikipedia.org/wiki/Ladder_interview) follows concrete preferences toward the goals behind them.

These methods came from different fields, but they converge on a useful shape for agent interviews: map the real decisions, order them by dependency, research before asking, and preserve why each answer won.

### Adjacent influences

These shape how the results are written down rather than how the interview is run.

- [Ubiquitous language](https://en.wikipedia.org/wiki/Domain-driven_design) gives collaborators shared terms for the domain.
- [Deep modules](https://web.stanford.edu/~ouster/cgi-bin/book.php) favor simple interfaces that hide substantial implementation complexity.
- [Continuous design](https://en.wikipedia.org/wiki/Continuous_design) treats design as work that changes with feedback rather than a single preliminary phase.

## Inspiration

[Matt Pocock's grilling skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md) is the reason this exists. It showed that a demanding interview could be packaged as an agent skill, and the two habits that make the format work — asking every ready question in one round, and attaching a recommendation to each — came from reading his version.

This is a rewrite rather than a fork. No text from the original remains, and the method has been rebuilt around the practices listed above. The debt is to the idea, not the wording, and it is a real one.
