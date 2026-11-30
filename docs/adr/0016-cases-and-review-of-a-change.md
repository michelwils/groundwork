# 0016. Cases and review of a change

**Status:** accepted

## Context

A change meets cases that its plan does not always list: at a trust boundary, a file that is missing, a link, a folder, a reserved name. A plan that leaves them out gives simple code, and the review then finds them one by one. Each fix decides a case on the spot, a decision may be reversed in the next round, and a fix may bring a defect that the next round finds. A review by an agent always finds something, so nothing ends the rounds but fatigue.

A review also tends to add code: guards, options, layers. It looks for defects and does not judge what makes a change good for the people who will read and maintain it. The [review checklist](../../CONTRIBUTING.md#review-checklist) lists what to verify, not how to weigh the quality of a change. The criteria depend on neither a language nor a technology stack.

## Decision

We will decide the cases of a change before its code, and we will review a change against criteria made for the people who read and maintain it, with a bound on the rounds.

- **Cases.** The plan of an agent, or the description of the pull request for a person, lists the cases that the change meets at its boundaries, and decides each one: handled, refused with an error, or out of scope. A case found later is decided and recorded in the pull request. A decision is reversed only for a fact that was not known when it was made.
- **Defects.** A review looks for defects first. A defect is a behaviour that is wrong, or a rule of the review checklist, such as security, data or logs, that the change breaks. A defect is always kept, whatever the criteria below say, and its fix may add code. The criteria complete this search and do not replace it.
- **Code.** A review of code judges:
  - proportion: the smallest change that settles the decided cases and that the issue asks for, with no generality, option or layer that no case asks for, no change unrelated to the issue, and no leftover such as dead code, commented-out code, a debugging trace or a `TODO` that no issue holds;
  - readability and intent: names say what, comments say why;
  - locality: a rule lives in one place, and changing it does not touch many files;
  - consistency with the repository: the code around it is the reference, not the taste of the reviewer;
  - robustness: errors are visible and their message says what to do;
  - tests that read as the specification of the behaviour, not as a mirror of the implementation.
- **Documentation.** The documentation is the files of the repository and the text of the pull request, of the issue and of the milestone, which are kept up to date as the work changes. A review of documentation judges:
  - accuracy: the text matches the code, and its commands were run; a change that alters a behaviour, a command or a rule changes in the same pull request the texts that state it;
  - reader and task: the text says who reads it and what that person wants to do, and the answer is found without reading the rest;
  - one source per fact: a fact is stated once and the other texts link to it;
  - text of the present: it describes what is decided, not the history of the work;
  - one word per thing: the same term names the same notion in the code, in the documentation and in the ADRs.
- **Findings.** A finding names its place, and its criterion or its defect. A finding that is not a defect is kept only if its fix makes the change simpler or safer to maintain, and a fix that adds code answers a decided case. Defects come first, then the other findings ranked by their effect on the reader. "No finding" is a valid result.
- **Bound.** A round reviews only what changed since the previous one and does not reverse the decision of a case without a new fact, though a defect in the way a case was handled is still kept. The rounds end when a round keeps no finding, or when a maintainer decides.
- **Skill.** groundwork provides the skill `review-change`, in `.claude/skills/`, which Claude Code reads, and in `.agents/skills/`, the place that the Agent Skills standard recommends to the other agents. It applies this ADR, by a procedure that names no criterion of its own and reads the ADR. A project whose agent reads neither place applies the ADR by hand.
- **Other rules.** The rules that the review checklist already holds, such as accuracy of commands, links, wording, security, data and logs, apply as they are and are not repeated here.

## Consequences

- A plan that lists the cases costs more at the start, and a case that nobody saw is still found at the review.
- A review keeps fewer findings that are not defects, and a fix of such a finding that adds code needs a case that justifies it. A defect is kept even when its fix adds code.
- The criteria stay a judgement. They give a reviewer, a person or an agent, the same questions to ask, and they do not make two reviews give the same result.
- A finding that is not a defect and that the criteria do not name is not kept, even if it is true. The criteria are changed by an ADR when one is missing.
- No tool checks them. Only the review applies them.
- The skill is in two places that must stay identical, a test checks it, and a tool that reads neither place has no skill. What the skill reports is still a judgement, and a person decides what to do with it.

## Options considered

- **A review without criteria.** It finds what the reviewer happens to notice, and it adds code to answer each finding.
- **Criteria alone, with no search for defects.** They judge the quality for the reader, and they would drop a defect that fits none of them.
- **A skill for each tool.** groundwork would then hold a file for each agent, and change with them. Two places hold the same file: one for Claude Code, one for the convention that the other agents share.
- **A fixed number of rounds.** It is arbitrary, and it can stop before a real defect is found.
- **Criteria per language.** They depend on the stack, and groundwork names none.
- **The criteria left to the tool that reviews.** The tool does not know the repository, and it changes with the tool.
