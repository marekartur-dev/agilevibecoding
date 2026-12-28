# Knowledge-Driven Software Engineering (KDSE) - Part 3: Git-Centric Engineering: Beyond Source Code Version Control

<img src="./../Images/KDSE_3_Git-Centric_Engineering.jpeg" 
     alt="Knowledge-Driven Software Engineering" 
     width="800" style="float: right; margin-left: 10px;">

_Up to this point, we have focused on the context of KDSE and OKF, as well as their philosophy._

_In this Part 3 of the series, let us try to understand how Git evolves from a source-code version-control system_ 
_into the versioned, traceable coordination layer for engineering artefacts._

# Introduction

Git is commonly understood as a distributed version-control system used primarily to manage source code. 
In a modern software engineering environment, however, its role can be considerably broader.

Software changes rarely involve source code alone. They can affect requirements, architecture, interfaces, business rules, 
test specifications, infrastructure, security policies, operational procedures and supporting documentation.

If these artefacts are managed independently, without consistent versioning and traceability, it becomes difficult to establish 
exactly what changed, why it changed, which engineering decisions were involved and whether the resulting system satisfies the intended requirements.

Within Knowledge-Driven Software Engineering (KDSE), Git provides a common foundation for managing the evolution of engineering artefacts 
and maintaining a traceable history of engineering changes.

This does not mean that Git replaces Agile development practices or specialised engineering tools. 
Rather, it provides an engineering foundation that can be integrated with an Agile workflow, supporting the development, 
review and verification of changes as part of normal software delivery.

This article explores that role, introduces the Engineering Change Set (ECS) as a means of organising related engineering changes, 
and considers how existing practices such as Pull Requests can support the process.

# What Should Git Actually Manage?

A software repository should not necessarily contain every artefact associated with a software system. 
However, it should provide access to the engineering information needed to understand, review and reproduce its evolution.

Depending on the system and project, this may include:

- Source code and application configuration.
- Requirements and acceptance criteria.
- Architecture descriptions and design decisions.
- API specifications and interface contracts.
- Business rules and domain models.
- Test specifications and test data definitions.
- Regression analysis and oracle definitions.
- Infrastructure-as-code and deployment configuration.
- Security requirements and relevant policies.
- Operational procedures and technical documentation.

The objective is not to force all engineering information into one repository. Some artefacts may appropriately remain in specialised systems, 
such as requirements-management platforms, test-management tools or monitoring systems.

Where that is the case, the engineering repository should retain stable references, identifiers and version information sufficient to establish the relationship 
between those artefacts and the corresponding software changes.

If Git is intended to provide a reliable engineering history, it is worth briefly acknowledging that the integrity of that history matters.

For example:
- The identity of the change author and reviewers should be attributable.
- Accepted changes should be associated with identifiable repository revisions.
- Relevant release references should be protected against accidental alteration.
- AI-generated contributions should remain identifiable where provenance is required.

Git provides the mechanisms for maintaining version history, tracking changes, supporting collaboration 
and identifying the exact state of the engineering artefacts associated with a particular release.

The important distinction is that Git manages the evolution of the artefacts, while the KDSE knowledge model provides their engineering meaning and relationships.

# Git and the Engineering Knowledge Model

Part 2 introduced OKF as the canonical engineering knowledge model within KDSE.

Git and KDSE OKF have complementary responsibilities:

- **OKF** provides a structured representation of engineering knowledge and the relationships between its entities.
- **Git** maintains the version history and evolution of the corresponding engineering artefacts.
- **KDSE** brings these capabilities together within a coherent engineering methodology.

This separation is important. Git can record that a file has changed, but it cannot independently establish the engineering significance of that change.

For example, a modification to a C# method may implement a new business rule, correct an existing defect, alter an interface contract 
or introduce an unintended behavioural difference. Understanding which of these applies requires engineering context.

By maintaining links between implementation changes and relevant knowledge entities, the repository can support questions such as:

- Which requirement motivated this change?
- Which business rules or contracts are affected?
- Which architectural decisions constrain the implementation?
- Which tests are intended to verify the change?
- What evidence supports its acceptance?

The objective is to make engineering changes understandable and traceable, rather than treating source-code differences 
as sufficient documentation of the development process.

# Engineering Change Sets (ECS)

A central concept in this approach is the **Engineering Change Set (ECS)**.

> KDSE introduces an ECS as an engineering construct for coordinating and tracing related changes throughout the software lifecycle.

An ECS represents a logically related collection of engineering changes associated with a modification, extension or correction of a software system.

Its purpose is to provide a common engineering context for understanding and coordinating the different artefacts affected by a change.

An ECS should not be confused with a project-management work item or a conventional change request. 
Those entities primarily describe and manage a unit of work. 

> **An ECS provides an engineering view of the change, connecting its motivation and requirements with affected engineering artefacts, **
> **implementation, verification and acceptance evidence. **

A backlog item may initiate an ECS, and one or more work items or PRs may contribute to its implementation, 
but they do not necessarily represent the complete engineering change.

An ECS may include, where applicable:

- The objective and scope of the change.
- Related requirements and acceptance criteria.
- Affected business rules and contracts.
- Architectural or design considerations.
- Implementation changes.
- Test specifications and verification scenarios.
- Impact and regression analysis.
- Verification results and supporting evidence.
- Review decisions and acceptance status.

Not every ECS needs to contain all these elements. Its contents depend on the nature, complexity and risk of the change.

For example, a small defect correction may require only a description of the defect, the affected implementation, 
a regression test and the corresponding verification evidence. 
A significant change to a business process may require additional requirements, architecture, contract and security assessments.

An ECS is a logical engineering construct. It is not synonymous with a Git commit, branch, Pull Request or release. 
It may span multiple commits and Pull Requests, and may refer to artefacts maintained outside Git.

## ECS Definition Within an Agile Process

An important practical consideration is that an **ECS does not necessarily have to be completely defined before development starts**.

In an Agile environment, the understanding of a change often develops incrementally. 
Initial requirements may be refined, technical constraints may become apparent during implementation, 
and additional verification scenarios may be identified through testing and review.

Consequently, the ECS should be treated as an evolving engineering record rather than 
a fixed specification that must be completed at the beginning of a development activity.

Its definition can emerge and become more precise through the team's existing activities:

- **Backlog refinement:** identify the engineering objective, initial scope, relevant requirements and known dependencies.
- **Development planning:** establish the expected change boundaries and identify the engineering artefacts likely to be affected.
- **Implementation:** record relevant design decisions, implementation changes and newly identified dependencies.
- **Testing and verification:** associate test specifications, regression analysis and evidence with the change.
- **Review:** assess whether the change is sufficiently complete, consistent and supported by evidence.
- **Acceptance:** record the outcome and the resulting state of the engineering change.

These are not intended to introduce an additional lifecycle alongside Agile. 
They describe how the ECS can provide engineering continuity across activities that already take place within an Agile team.

The ECS may initially contain only a change objective and a reference to a backlog item. 
Its content is then extended as the work progresses.

The important requirement is that the final engineering record accurately represents what was changed, 
why it was changed and how the resulting change was verified.

## ECS Identity and Lifecycle

Every ECS should have a persistent identifier and a recorded lifecycle status. 
Its record should identify:
- the change objective
- current scope
- relevant engineering references
- associated implementation activities and 
- verification state

The ECS should retain its history as the change evolves. Changes to scope, requirements or acceptance conditions should be traceable, 
rather than silently replacing the original understanding of the change.

> Evolution of an ECS should not remove the distinction between refinement of the original change and the introduction of additional scope. 

> Related work may be incorporated where it remains within the original engineering objective. 
> Materially different changes should be separately identifiable and linked where necessary. 

> This preserves the integrity of the engineering history and prevents an ECS from becoming an unbounded collection of unrelated modifications.

This is especially relevant to iterative development, where scope can expand gradually and sometimes unintentionally.
Its lifecycle may include states such as:

- Proposed
- In Progress
- Under Review
- Verified
- Accepted
- Implemented
- Rejected or Withdrawn

> [!WARNING]
> States like ___Accepted___, ___Implemented___ and __Verified__ should not automatically be treated as interchangeable states. 
>
> A change may be implemented but not yet verified, or verified but awaiting an organisational acceptance decision.

The exact state model should be defined by the engineering organisation and should reflect its development and governance practices.

Acceptance should indicate that the applicable engineering and verification conditions have been satisfied, not merely that implementation work has been completed.

I suggest avoiding the imposition of a universal ECS state machine. A detailed specification can be developed later, 
alongside specific projects aimed at formalising the ECS within the KDSE framework.

# Pull Requests as Engineering Change Reviews

**Pull Requests (PRs)** are widely used in collaborative software development to propose changes to a shared codebase.

Within KDSE, their role can be extended beyond conventional source-code review. 
A PR can provide a practical review point for the engineering changes associated with an ECS.

The PR should make it possible for reviewers to understand not only what has changed in the implementation, 
but also the purpose, engineering context and verification status of the change.

Depending on the scope, a PR may include or reference:

- The associated ECS and its objective.
- Relevant requirements and acceptance criteria.
- A summary of implementation changes.
- Affected interfaces, contracts and business rules.
- Design decisions or deviations from existing architecture.
- Test changes and verification results.
- Regression analysis and relevant evidence.
- Known limitations, risks or outstanding work.

This does not mean that every PR must contain a large collection of documents. 
The amount of information should be proportionate to the change. 
A link to an existing, versioned engineering artefact may be sufficient.

## PR Review Within Agile Development

The review scope and required reviewers should be proportionate to the engineering impact and risk of the change. 
A local implementation correction may require a conventional code review and automated verification. 
A change affecting public interfaces, security controls, data integrity or architectural boundaries 
may also require review by the relevant domain or technical authority.

Review responsibilities should therefore be determined by the affected engineering concerns, rather than solely by code ownership. 
Automated checks can provide evidence against defined conditions, but they do not replace engineering judgement where interpretation, 
risk assessment or acceptance decisions are required.

The PR review process is iterative in nature and should be integrated into standard development practices and team collaboration guidelines.
A PR review serves as an engineering verification, with its scope tailored to the level of risk.

It is not necessary to create a separate formal approval process for every engineering change. 
Instead, the review should establish whether the proposed implementation is consistent with the intended change 
and whether the available evidence is sufficient for the team's acceptance criteria.

Depending on the change, reviewers may consider:

- Does the implementation address the intended requirement or defect?
- Are the acceptance criteria covered?
- Are relevant business rules and contracts preserved or intentionally modified?
- Are architectural and security implications understood?
- Are appropriate tests included and executed?
- Has the potential impact on existing behaviour been considered?
- Are identified risks and limitations adequately documented?

A PR may be reviewed more than once as implementation and supporting evidence evolve. 
Additional commits may address review comments, and the associated ECS may be updated accordingly.

It is also important to distinguish between approval of a code change and acceptance of the engineering change as a whole.
A technically satisfactory code review does not, by itself, establish that all relevant requirements have been satisfied 
or that unacceptable behavioural regressions have been excluded.

The PR is therefore a review mechanism within the wider engineering process, not the sole authority for determining the correctness of a change.
A review can reveal missing requirements or an incorrect understanding of the original change, requiring the ECS itself to be revised. 
That is an important feedback loop.

## Relationship Between ECS and PRs

The relationship is not necessarily one-to-one.

An ECS may be implemented through several PRs, particularly where work is divided between components, services or development activities. 
Conversely, a PR may contain several closely related implementation changes associated with the same ECS.

The essential requirement is that the relationship remains identifiable and traceable.

For example:

- ECS-0042 describes a change to mortgage eligibility rules.
- PR-101 modifies the eligibility service.
- PR-102 updates the API contract and associated integration tests.
- PR-103 updates the user interface and acceptance scenarios.

All three PRs can refer to ECS-0042, providing a common engineering context without requiring the work to be implemented as a single indivisible change.

This arrangement supports incremental development while retaining visibility of the overall engineering objective.

# Impact Analysis and Engineering Traceability

A change to one part of a software system may affect other components, requirements, contracts or operational assumptions.

KDSE uses the relationships defined in the engineering knowledge model to support impact analysis.

For example, a change to a business rule may affect:

- Requirements and acceptance criteria.
- Application services implementing the rule.
- API contracts and integrations.
- Database structures or stored data.
- Automated tests and regression scenarios.
- Operational or compliance documentation.

These relationships help identify potential impacts, but they do not automatically establish that every related artefact must change.

Impact analysis should distinguish between:

- **Potential impact:** an artefact or component may be affected and requires assessment.
- **Confirmed impact:** the change has a demonstrated effect on the artefact or component.
- **No required change:** the relationship has been considered and the existing artefact remains valid.

The result of the assessment should be reflected in the relevant ECS and, where appropriate, in the associated PRs.

This creates traceability between the original engineering objective, the affected artefacts, the implementation and the resulting verification evidence.

It also makes subsequent maintenance easier because engineers can understand the context of previous changes without reconstructing it solely from commit history.

# Verification as Part of the Engineering Change Lifecycle

Implementation is only one part of an engineering change. The resulting software must also be verified against the intended requirements and existing behavioural expectations.

Within KDSE, verification considers two related questions:

1. Does the new or modified functionality satisfy the intended requirements?
2. Has the change introduced an unacceptable regression in existing behaviour?

These questions are related but not interchangeable. A change may correctly implement new functionality while unintentionally breaking existing behaviour. 
Equally, an application may pass existing regression tests while failing to implement the new requirement.

The Regression Analysis Model (RAM), introduced in the earlier mutation-testing work, provides a framework 
for evaluating behavioural differences between software versions.

In this context, the ECS provides the engineering context for the change, while RAM supports the analysis of its behavioural consequences.

Git identifies the relevant versions and preserves the history of the implementation and associated engineering artefacts. 
The knowledge model provides the relationships between requirements, implementation and verification. 
RAM evaluates the observed behaviour against the applicable expectations.

The results should be associated with the relevant ECS and retained as part of its verification record.

It is important to distinguish between test definitions, test execution results and verification evidence. 
A test specification describes what should be checked; an execution result records what happened under particular conditions; 
evidence supports the resulting engineering assessment.

A successful automated test run is valuable, but it should not automatically be interpreted as proof that every relevant requirement has been satisfied.

# Automating Engineering Change Validation

Git-based workflows can trigger and coordinate automated engineering validation, 
while the execution of individual checks may be delegated to specialised tools and services.

For example, a repository workflow can:

- Check that required ECS references are present.
- Validate the structure of relevant engineering artefacts.
- Check links between requirements, implementation and tests.
- Build the affected application components.
- Execute unit, integration and acceptance tests.
- Perform static analysis and security checks.
- Execute relevant regression analysis.
- Collect and associate verification results with the change.

The precise checks should depend on the type, scope and risk of the change.

Some checks can be performed automatically on every commit or PR. Others may require additional assessment, specialist tools or human review.

The objective is not to make every change pass through an identical sequence of checks. It is to make the applicable engineering expectations visible and repeatable.

In particular, a successful build or green CI pipeline should not be treated as sufficient evidence of engineering correctness. 
Automation can verify defined conditions, but the quality of the result still depends on the adequacy of the requirements, tests, oracles and acceptance criteria.

The detailed integration of KDSE with Agile practices, Scrum and CI/CD will be addressed separately later in this series.

# AI-Assisted Engineering Within the Git Workflow

AI-assisted development introduces additional opportunities and challenges for engineering change management.

An AI agent can support activities such as:

- Analysing an ECS and identifying potentially affected artefacts.
- Suggesting implementation changes.
- Generating or updating tests.
- Proposing acceptance scenarios and oracle definitions.
- Identifying possible regressions.
- Preparing change summaries and technical documentation.
- Creating or updating PRs.

However, AI-generated code and engineering artefacts should be treated as proposed changes that require appropriate validation and review.

The presence of an AI-generated implementation, test or explanation does not establish its correctness. 
The same engineering requirements apply regardless of whether a change was produced by a developer, an AI agent or a combination of both.

The Git workflow provides a traceable record of proposed changes, while the ECS maintains their engineering context. 
PR reviews and verification activities provide the mechanisms for assessing the resulting work.

This allows AI assistance to be incorporated into the existing engineering process without treating AI output as an independent source of engineering authority.

# Engineering Baselines and Release Traceability

A software release should be identifiable not only by its source-code revision but also by the engineering context in which it was produced.

Within KDSE, an engineering baseline can identify the relevant state of:

- Source code and application components.
- Requirements and acceptance criteria.
- Architecture and interface contracts.
- Relevant engineering decisions.
- Dependencies and configuration.
- Test specifications and verification configuration.
- Regression analysis and supporting evidence.
- Accepted engineering changes.

The baseline provides a reference against which subsequent changes can be assessed.

Git tags and commit identifiers can identify the relevant repository state, while versioned engineering artefacts 
and references establish the associated knowledge and verification context.

> Where engineering artefacts or dependencies are maintained outside Git, the baseline must identify their applicable versions or immutable references. 
> A link to a mutable external resource is not sufficient to reproduce the engineering context of a release.

This is particularly important when investigating production issues, maintaining older releases 
or determining whether a later change has affected previously accepted behaviour.
The reasoning behind important decisions should be retained.

For example, a reviewer may accept a deviation from an existing architecture because an alternative is technically justified. 
Recording only the PR approval loses that engineering rationale.

The ECS should therefore reference significant review decisions, including accepted deviations, unresolved risks and conditions of acceptance. 
This also connects naturally to the ADR concept already introduced in Part 2.

The objective is to preserve sufficient information to understand not only which software version was deployed, 
but also which engineering changes and verification results contributed to that version.

# Git Is Not a Replacement for Specialised Engineering Tools

Extending the role of Git does not mean that all engineering activities should be performed within Git.

Project-management systems, requirements-management tools, modelling environments, test-management platforms, CI/CD services, 
monitoring systems and cloud infrastructure tools all provide capabilities that may be more appropriate for particular tasks.

KDSE does not require these systems to be replaced.

Instead, the aim is to maintain consistent engineering relationships between them. Stable identifiers, 
version references and traceable links can connect externally managed artefacts with the corresponding ECS and repository history.

Git provides a common versioned engineering context, but specialised tools remain responsible for the functions they are designed to perform.

# Takeaways

Git-centric engineering extends the role of version control beyond source code to the management of engineering changes and their supporting knowledge.

Within KDSE, Git provides the history and traceability of engineering artefacts, while KDSE OKF provides the knowledge model needed to understand their meaning and relationships.

The Engineering Change Set introduces a common context for coordinating related changes across requirements, design, implementation and verification. 
Its definition can evolve naturally within an Agile development process, rather than requiring a complete specification before work begins.

**An ECS should support change relationships over time.**

PRs provide practical review points through which implementation changes and their engineering context can be assessed. 
Automated validation and behavioural analysis support that review, while engineering baselines preserve the relationship between releases, changes and verification evidence.

The intention is not to replace Agile practices or introduce an independent development lifecycle. 
It is to strengthen the engineering control and traceability of changes within the development processes already used by software teams.

In the next stages of KDSE, this approach will be considered alongside the broader model of software evolution and the integrated software engineering lifecycle.

To reinforce the distinction between the key concepts, let us recall:

![KDSE OKF ECS Git RAM](../Images/KDSE_OKF_ECS_Git_RAM.png)

_...to be continued..._

---

# See also

- [Knowledge-Driven Software Engineering (KDSE) - Part 1: A Unified Engineering Methodology](./KDSE_Part_1.md)
- [Knowledge-Driven Software Engineering (KDSE) – Part 2: OKF as the Canonical Engineering Knowledge Model](./KDSE_Part_2.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)