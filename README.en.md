# Fio de Bordo
### A method for organizing AI-assisted work

[Português](README.md)

Fio de Bordo is an approach for turning an intention into verifiable work, with context, responsibilities, acceptance criteria, and continuity. It helps an individual or team coordinate AI-assisted activities without relying solely on the memory of a conversation.

This is an introductory, documentation-only edition. It is a manual guide: it does not provide an application, connect AI systems, install tools, or promise autonomy, operational security, or model performance.

## What it is for

- Establish a common starting point for a task.
- Define what should and should not be done.
- Separate execution from review.
- Record decisions, blockers, and delivery evidence.
- Allow another person or assistant to resume work without repeating everything.

## Workflow

```text
Intention → Mission → Execution → Review → Decision
                  ↑                    │
                  └──── Revision ───────┘
                                 ↓
                               Learning
```

1. **Intention:** define the problem and the expected outcome.
2. **Mission:** record the scope, responsible role, authorized inputs, acceptance criteria, and limits.
3. **Execution:** produce the specified deliverable. Record evidence, blockers, and material decisions.
4. **Review:** compare the result against criteria defined before execution. Use a different reviewer when possible.
5. **Decision:** accept, return for revision, block, or close the mission. A proposal does not become a rule simply because an AI suggests it.
6. **Learning:** record what was demonstrated. Keep improvement proposals separate from current rules and review them before adoption.

## Operating principles

- **Clear authority:** the responsible human sets goals, scope, authorization, and limits. The method guides work but does not replace consent.
- **Minimum context:** each activity receives only what it needs. Keep information from other people, clients, and projects separate.
- **Execution is not acceptance:** a delivered task has not necessarily passed review.
- **Evidence over assumption:** distinguish facts, hypotheses, tests, partial results, and missing information.
- **Controlled continuity:** changes to instructions, processes, and tools need justification, review, and approval appropriate to the risk.
- **Real limitations:** a guide does not grant access to data, credentials, tools, APIs, or other assistants. Use only authorized resources.

## How to try it

No installation is required:

1. Choose a small, reversible activity.
2. Complete the [mission template](templates/mission.md) using verifiable criteria and fictional or authorized inputs.
3. Use the template as a brief for yourself, a team, or an assistant of your choice. Do not supply passwords, personal information, or data that you cannot share.
4. Work within the defined scope and record evidence.
5. Complete the [review template](templates/review.md), record the decision, and link any new attempt to the previous mission.

Do not assume that an assistant can call another one, access files, or continue working in the background. Such capabilities depend on available tools and verified permissions.

## Fictional example: study guide

| Field | Example |
|---|---|
| Mission | Create a one-page study guide about an introductory topic |
| Input | Three fictional paragraphs for the exercise |
| Output | A guide with one definition, three main points, and one review question |
| Excluded scope | Search external sources, publish, or send the material to third parties |
| Acceptance | Every point matches the input; the text fits on one page; no unsupported facts |
| Result | An example file ready for review |
| Decision | Accept if every criterion is met; otherwise return with specific corrections |

The example describes a hypothetical mission, not a completed execution.

## What this edition does not include

It does not include an operational platform, integrations, credentials, private environments, user data, executable code, resident agents, or a support service. It does not demonstrate that a described procedure works across every assistant.

## Rights and contributions

This documentation edition is made available under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE.md). You may share and adapt the documentation, including commercially, with attribution, identification of changes and a license link, subject to the official terms.

Contributions through issues and pull requests are welcome; use fictional or authorized examples, without private data, credentials or unauthorized third-party material. Describe the proposal, rationale, scope and evidence when available. Inclusion is subject to review, not automatic.

This is documentation, not a software product. See [CONTRIBUTING](CONTRIBUTING.md).
