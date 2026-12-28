# Knowledge-Driven Software Engineering (KDSE) - Part 1: A Unified Engineering Methodology

<img src="./../Images/KDSE_Agile_Complement_Software_Lifecycle_Infographic.png" 
     alt="Knowledge-Driven Software Engineering" 
     width="800" style="float: right; margin-left: 10px;">

_The evolution of software is not simply the correction of defects or the preservation of existing behaviour._

_It is a continuous process of introducing, changing, extending and sometimes retiring expected behaviour._

_A new application version may therefore be perfectly correct in relation to its new requirements while deliberately behaving differently from its predecessor._

_Conversely, a version may preserve all previously verified behaviour but fail to implement its newly introduced requirements._

_These are not new issues. What has become a challenge today is their accumulation — a compounding effect resulting from advancements in artificial intelligence_
_and the difficulties Agile methodologies face in addressing the complete Software Development Life Cycle (SDLC)._

_The compounding effect is an engineering observation, not a proven universal property._

_A significant step forward would be to stop treating concepts such as Git, OKF, RAM and AI-assisted programming as separate, independent entities._

# The methodology

In light of this, I propose expanding the concept of a "mutant" and the scope of an "oracle's" responsibilities, 
while preserving the established mathematical foundations of the RAM model and the classical understanding of mutation testing.

This lets us define the foundation of a coherent **Knowledge-Driven Software Engineering** methodology.

An important terminological distinction must be made:
- In classical mutation testing, a `test mutant` is an artificially modified program, typically created to evaluate the effectiveness of a test suite.
- In the extended KDSE model, a `Generalised Application Mutant` represents an evolving application version resulting from intentional or unintentional changes.

There is no need to change the definition of classical mutation testing; it is sufficient to clearly distinguish between these concepts.

I propose introducing the term "Generalised Application Mutant" (GAM), with the mutants currently used in testing serving as a specific subcategory thereof.

Consequently, the GAM model can be applied not only to regression detection but also to verifying compliance with requirements and assessing software evolution.
Also, we have to clarify that intentional changes can still be incorrect.

In this way, KDSE integrates Git, OKF, RAM, and AI-assisted programming into a unified engineering approach.

Although each element addresses a distinct aspect of the software development life cycle, they complement one another.

This approach defines a unified, knowledge-based software engineering methodology, comprising:
- Git as a foundation,
- OKF as a knowledge model,
- RAM as a behavioural verification model, and
- AI-assisted programming as the means of implementation.

KDSE is intended to complement Agile and AI-assisted development approaches, rather than replace them.

It is worth noting that "Agile Vibe Coding" is neither a widely adopted engineering methodology nor an established formal term. 
It is better understood as an emerging approach to iterative software development supported by AI and conducted within defined engineering constraints, 
maintaining human accountability and independent verification of results.

# A revised understanding of the software development lifecycle

The software development lifecycle can be sequential, iterative, incremental or evolutionary. 
Waterfall should not be confused with inherently iterative approaches such as Agile, Scrum or Kanban.

Regardless of the chosen development process, software applications evolve through changes introduced in response to requirements, 
defects and new engineering knowledge.

Each iteration can introduce:
- New capabilities.
- New business rules.
- Modified business rules.
- Architectural changes.
- Performance improvements.
- Security enhancements.
- Bug fixes.
- Technical debt remediation.
- Changes to operational requirements.
- Removal or replacement of existing functionality.

Consequently, the relationship between successive versions is not necessarily behavioural equivalence.
The old, preserved, modified, added and retired requirements must be explicitly distinguished.

Consider two application versions:

**Pₙ  ── Δₙ ─►  Pₙ₊₁**

Where:
- **Pₙ** is the existing application version.
- **Pₙ₊₁** is the evolved application version.
- **Δₙ** represents the changes introduced between the versions.

These changes can be intentional, accidental or a combination of both.

The verification objective must therefore answer three separate questions:
1. Does the new version preserve behaviour that is still required?
2. Does the new version implement the behaviour required by the new specification?
3. Have any unintended behavioural changes or defects been introduced?

The original regression-only formulation addresses primarily the first and third questions.

The expanded RAM model must address all three.

# Introducing the Generalised Application Mutant

Let us assume the following definition.

> [!IMPORTANT]
> **Generalised Application Mutant (GAM)**:
> 
> A version of an application derived from an existing version through a defined set of changes, 
> representing an evolutionary state of the application that is subject to engineering verification.
> A GAM may contain intentional changes, unintended changes, or a combination of both. Its classification 
> as a valid evolution or a faulty implementation is determined through verification against the applicable engineering knowledge and requirements.

**A GAM is not necessarily defective.** It may represent an intentional and valid evolution of the application.

We should distinguish three classifications of application and verification artefacts:

| Category | Description | Purpose |
|----------|-------------|---------|
| **Evolutionary GAM** | A new application version containing intentional changes | Verify requirements fulfilment and behavioural evolution |
| **Fault GAM** | An application version containing accidental or deliberately introduced defects | Detect unintended behaviour and regression |
| **Test GAM** | An artificially modified implementation used in conventional mutation testing | Evaluate the effectiveness of the test suite |

This distinction is fundamental.

An evolutionary GAM can be rejected because its implementation does not satisfy its approved requirements.

A faulty GAM may arise unintentionally during development or be deliberately created for verification experiments.

A test mutant is a controlled experimental artefact and should not be confused with a candidate application release.

## Generalised mutant model

We can express a GAM as:

**Gₙ₊₁ = M(Pₙ, Δₙ)**

Where:  
- **Pₙ** represents the predecessor application.
- **M** represents the transformation process.
- **Δₙ** represents the change set.
- **Gₙ₊₁** represents the resulting application version.

However, **Δₙ** should distinguish between:
- **Approved change set**: what the engineering team intended to change.
- **Actual change set**: what the implementation actually changed.

These are not necessarily identical, particularly when AI agents are involved.

Consider introducing: 

**Δₙ<sup>approved</sup>** 

and

**Δₙ<sup>actual</sup>**

The difference between them becomes an important verification input.

An AI agent may implement the requested change but also introduce unintended changes elsewhere.

> [!IMPORTANT]
> This distinction could become one of the strongest features of KDSE.

The transformation can involve human developers, AI agents, automated refactoring tools or a combination of these.

The important point is that the resulting application version becomes an object of independent verification.

An AI-generated application version must therefore be treated exactly like a human-generated version. 
Its origin does not change the verification requirements.

# Requirements as a part of the oracle

> The oracle should not merely compare two versions and determine whether their outputs differ.

**The oracle should evaluate whether the observed behaviour is consistent with the intended behaviour of the application**.

We therefore need to distinguish two kinds of expected behaviour.

> A. Preserved behaviour

Behaviour that remains required from the predecessor version.

> B. Evolved behaviour

Behaviour introduced, modified or explicitly retired through approved requirements and engineering decisions.

Let:
- Rₙ represent the approved requirements applicable to version _n_.
- Rₙ₊₁ represent the approved requirements applicable to version _n+1_.

We can classify requirements into:

**Rₙ = R<sub>preserved</sub> ∪ R<sub>old modified</sub> ∪ R<sub>retired</sub>**

**Rₙ₊₁ = R<sub>preserved</sub> ∪ R<sub>new modified</sub> ∪ R<sub>added</sub>**

The sets represent logical requirement identities and their approved versions, rather than necessarily identical document entries.

This creates a clear relationship between the engineering knowledge model and behavioural verification.

A further distinction should be made:
- A modified requirement may retain its identity while changing its specification.
- A replacement requirement may receive a new identity and maintain an explicit relationship with the retired requirement.
- A requirement may be retired without the corresponding functionality being immediately removed, for example during a controlled deprecation period.

This will be important when developing the OKF knowledge model.

The OKF repository provides the authoritative requirement definitions and their change history.

RAM evaluates the implementation against those definitions.

## Revised oracle responsibilities

Let us assume that the oracle evaluates four dimensions:

| Dimension | Question |
|-----------|---------|
| Requirement conformance | Does the new version satisfy its approved requirements? |
| Behavioural preservation | Does it preserve the previously required behaviour? |
| Behavioural change | Are intentional differences consistent with approved changes? |
| Quality and constraints | Does it satisfy applicable invariants, security, performance and operational constraints? |

This is broader than conventional regression testing.

A candidate version may:
- Pass regression verification but fail a new requirement.
- Satisfy new requirements but break existing functionality.
- Produce intentional differences that are not authorised.
- Satisfy functional requirements but violate a security or operational constraint.

The oracle must distinguish these outcomes.

# The expanded RAM model

Let's retain the original RAM structure:

**RAM = (D, T, E, Ω, Q)**

Where:

| Element | Meaning |
|---------|---------|
| **D** | Domain of comparisons |
| **T** | Test selections |
| **E** | Execution and observation |
| **Ω** | Oracle and behavioural evaluations |
| **Q** | Final regression decision |

> We should expand its definitions and responsibilities, rather than unnecessarily replace the model.


## Domain – D

The domain represents the conditions under which application behaviour is evaluated.

A more comprehensive definition is:

**D = X × Env × S × C**

Where:
- **X** – inputs and test scenarios.
- **Env** – execution environment.
- **S** – application state.
- **C** – relevant execution context.

The domain should cover the scenarios relevant to both preserved and newly introduced requirements.

The comparison domain should be classified into:
- Preserved behavioural scenarios.
- Modified behavioural scenarios.
- New behavioural scenarios.
- Retired behavioural scenarios, where appropriate for historical comparison.

This classification prevents us from treating every difference between versions as a defect.

## Test selection – T

Test selection must reflect the changes introduced by the GAM.

We would retain the risk-based test selection principle:

**T = Select(D, R, C)**

Where the selected tests depend on the domain, requirements and change context.

However, a fundamental problem remains: **how do we know that the selected tests are sufficient?**

A candidate must not be accepted simply because all selected tests pass.

> **An essential for risk-based verification**:
> Test selection must provide demonstrable coverage of the applicable verification obligations. 
> Uncovered requirements, untested behavioural areas and limitations of the verification strategy must be explicitly identified in the verification evidence.

The selection process should consider:
- Changed application components.
- Dependencies and affected services.
- New and modified requirements.
- Existing regression scenarios.
- Security and operational risks.
- Historical defect information.
- Mutation-testing results.

Importantly, test selection should not be restricted to directly modified code.

A change in one service may affect several dependent components.

## Execution and observation – E

The execution phase produces observations from the predecessor and candidate versions.

For applicable scenarios, both versions should be executed under sufficiently controlled conditions.

**Oₙ(d) = Pₙ(d)**

**Oₙ₊₁(d) = Gₙ₊₁(d)**

These observations may include:
- Returned values.
- State transitions.
- Database changes.
- Events and messages.
- External service interactions.
- Exceptions and error responses.
- Performance measurements.
- Security-relevant outcomes.

Not every observation should be compared using strict equality.

> Normalisation, permitted tolerances and nondeterministic behaviour must be explicitly defined by the relevant oracle contract.

## Oracle – Ω

This is where the expanded methodology makes its most significant contribution.

Let's introduce a **Requirements-Aware Behavioural Oracle (RABO)**.

Its responsibility is to evaluate the candidate application against both its approved requirements and the behavioural obligations inherited from its predecessor.

We can define:

**Ω: (D, Oₙ, Oₙ₊₁, Rₙ, Rₙ₊₁, Δ<sup>approved</sup>, Δ<sup>actual</sup>, K) → V**

Where 
- **V** is a structured verification result, 
- **K** represents the applicable verification contracts, invariants and engineering constraints.

Requirements alone may not specify every observable property.

For example, a mortgage application may have a valid affordability calculation but still violate a data-isolation constraint or an API contract.

The oracle should therefore evaluate more than functional acceptance criteria.

An additional clarification is essential:

> **The oracle must not derive its expected results exclusively from the implementation being tested.**

Its reference expectations should be independently justified through approved requirements, contracts, mathematical models, invariants or other authoritative evidence.

This is especially important for AI-generated code and AI-generated tests.

The oracle should independently evaluate four dimensions:

**V = (V<sub>R</sub>, V<sub>P</sub>, V<sub>C</sub>, V<sub>Q</sub>)**

Where:

| Component | Evaluation |
|-----------|-----------|
| **V<sub>R</sub>**  | Requirements conformance |
| **V<sub>P</sub>**  | Preservation of required behaviour |
| **V<sub>C</sub>**  | Conformance of intentional behavioural changes |
| **V<sub>Q</sub>**  | Quality and engineering constraints |

Each dimension should produce an explicit outcome:

**vᵢ ∈ {Pass, Fail, Inconclusive, NA}**

NA means that a dimension is genuinely not applicable, not that verification has been omitted.
Its non-applicability must be justified and recorded. NA must not be used to conceal an unverified obligation.

For example:
- A new capability must satisfy its approved acceptance criteria.
- An unchanged capability must preserve its required behaviour.
- A modified business rule must produce the newly specified result.
- A retired capability must no longer be required, although any migration or deprecation obligations may still apply.
- A security constraint must remain satisfied even when functional behaviour changes.

The oracle must not automatically accept a behavioural difference merely because the developer or AI agent intended it.

The difference must be supported by an approved requirement or decision.

## Decision – Q

The final RAM decision should reflect all applicable verification dimensions.

Let V<sub>m</sub> represent the set of mandatory verification dimensions 
and V<sub>a</sub> the set of applicable mandatory dimensions after justified NA exclusions.

The decision rule is:
```
Q(V) = {
             Reject         if any mandatory dimension fails
             Inconclusive   if any mandatory dimension is inconclusive
             Accept         if all applicable dimensions pass
}
```

NA is a dimension-level status, not an overall acceptance decision. 
If no applicable mandatory dimensions remain, the overall result should be treated as undefined or not assessable rather than automatically accepted.

This retains the original four principal verification statuses:
- NA
- Accept
- Reject
- Inconclusive

> [!IMPORTANT]
> Inconclusive requirements should be reported separately.

The result must also explain why a candidate was rejected or why acceptance was not possible.

A distinction should be made between the decision to accept a candidate within the RAM process and approval for production deployment.

A candidate may meet the specific RAM verification requirements and yet still require additional authorisation regarding deployment, operation or organisational governance.

For example:
```text
Candidate: Version 1.2.0

Requirements conformance: PASS
Behavioural preservation: PASS
Behavioural change: PASS
Security constraints: PASS
Operational constraints: INCONCLUSIVE

Overall decision: INCONCLUSIVE

Reason:
Production deployment readiness evidence
for the revised external service dependency
has not been provided.
```

> [!IMPORTANT] 
> **RAM acceptance means that the candidate has satisfied the defined verification scope.** 
>
> **It does not constitute proof that the entire application is defect-free or that it is automatically ready for production deployment.**

# Mutation testing as a part of an evolutionary verification model

We should preserve conventional mutation testing as a distinct technique.

However, the expanded GAM concept allows us to organise verification into two complementary activities.

## Two levels of mutation-based verification

**Level A – Application evolution verification**

Generalised Application Mutants (RAM / RABO):
- Version n → Version n+1.
- New requirements and changed requirements.
- Behavioural preservation.
- Requirements conformance.
- Unintended behavioural differences.

**Level B – Test-suite effectiveness verification**

Conventional Test Mutants (Mutation testing):
- Controlled source-code mutations.
- Fault detection.
- Test sensitivity.
- Oracle effectiveness.
- Identification of weak or missing tests.

> [!IMPORTANT]
> The Level A evaluates the evolved application. 
> The Level B evaluates the effectiveness of the verification mechanisms used to assess it.

This distinction is important because a test suite may pass against both versions while failing to detect a deliberately introduced fault.

Likewise, a test suite may successfully kill all relevant test mutants while the candidate version still fails a new business requirement.

**Neither form of evidence replaces the other.**

## Revised metrics

Let us retain the previously established distinction between MSP and MSO.
- **MSP – Mutation Score of the Program**: measures the proportion of applicable, non-equivalent program mutants detected by the test suite.
- **MSO – Mutation Score of the Oracle**: measures the oracle's effectiveness in distinguishing the defined mutated behaviours from the expected behaviours.

Their exact operational definitions, denominators and treatment of equivalent or unresolved mutants should be fixed in the formal RAM specification.

> MSP and MSO must not be treated as independent proof of software correctness.

Mutation testing provides evidence about the sensitivity of the test and oracle mechanisms to the selected mutations. 
Its results depend on mutant selection, equivalence classification and the adequacy of the observation model.

> **RCR must always be reported alongside the number of inconclusive requirements.**

Otherwise, excluding inconclusive requirements from the denominator could make the conformance rate appear artificially high.

We should additionally introduce two requirements-related measures:

**Requirements Verification Coverage (RVC)**

**RVC = (Requirements with completed verification \ Applicable requirements) × 100**

**Requirements Conformance Rate (RCR)**

**RCR = (Verified requirements passing \ Requirements with conclusive verification) × 100**

> [!IMPORTANT]
> RVC and RCR metrics must be reported separately.

A high RVC does not necessarily mean the application meets its requirements. 

Likewise, a high RCR based on a small subset of requirements does not demonstrate comprehensive verification.

Neither metric should conceal mandatory failures or inconclusive results.

> Do not combine these measures into one overall quality score. 
> The individual dimensions provide more useful engineering information.

For example:

| Measure | Result |
|---------|--------|
| Applicable requirements | 100 |
| Completed verification | 80 |
| Passing requirements | 72 |
| Failing requirements | 8 |
| Inconclusive requirements | 20 |
| RVC | 80% |
| RCR | 90% |

> [!WARNING]
> The 90% RCR must not be interpreted as 90% overall requirements conformance.

For this reason, it is particularly important to heed warnings against combining individual indicators into a single, overall quality assessment.

---

# The fundamental engineering principles and axioms

Let's establish a set of foundational principles before defining detailed procedures.

These should be strong enough to guide the methodology but not so prescriptive that they restrict different development environments or delivery approaches.

The following are proposed KDSE axioms.

> **Axiom 1 – Engineering Knowledge is a First-Class Asset**

An application is not merely its source code.

It comprises source code, business rules, requirements, architecture, decisions, interfaces, policies, operational procedures and verification evidence.

All relevant engineering knowledge must be identifiable, maintainable and traceable throughout the application lifecycle.

> **Axiom 2 – Git is the Authoritative Engineering History**

Git provides the authoritative version-controlled history of the application and its associated engineering artefacts.

Every significant change should be attributable, reviewable and traceable.

A Git commit establishes historical provenance; it does not, by itself, establish correctness or approval.

> **Axiom 3 – Knowledge Must Have a Canonical Representation**

Every managed engineering concept should have an identifiable authoritative representation.

Knowledge should be:
- Human-readable.
- Machine-readable where practical.
- Version-controlled.
- Explicitly related to other knowledge.
- Independently maintainable.

OKF provides the foundation for this representation.

> **Axiom 4 – Changes Must Preserve or Explicitly Change Behaviour**

Every software modification must be evaluated against its expected behavioural consequences.

An unchanged behaviour should remain equivalent within its defined comparison scope.

An intentional behavioural change must be supported by an explicit specification or accepted decision.

> **Axiom 5 – Verification must be independently justified**

Verification must not rely exclusively on the implementation being verified.

Absolute independence is not always achievable. For example, a test generated from the same implementation assumptions as the application can reproduce the same misunderstanding.

Verification therefore requires explicit expectations, contracts, reference results, invariants or other justified oracles.

A passing test is evidence against a defined oracle, not proof of universal correctness.

> **Axiom 6 – AI is an Engineering Assistant, Not an Authority**  

AI may propose requirements, designs, code, tests, documentation and modifications.

However, AI-generated output must be subject to appropriate validation, review, security constraints and acceptance.

The human or formally authorised decision-maker retains accountability.

> **Axiom 7 – Engineering Changes Must Be Traceable**

Significant changes should establish relationships between:
- Business needs.
- Capabilities.
- Business rules.
- Architectural decisions.
- Implementation.
- Verification.
- Deployment and operational consequences.

Traceability should be achievable without requiring every relationship to be manually duplicated in multiple systems.

> **Axiom 8 – Risk Determines Verification Depth**

Not every change requires the same level of verification.

The extent of testing, independent review, security assessment and acceptance evidence should reflect the potential impact and likelihood of failure.

> **Axiom 9 – Automation Must Be Reproducible**

Engineering activities should be automated where practical, repeatable and capable of producing verifiable evidence. 
So reproducibility of automated engineering processes is essential.

This includes builds, tests, static analysis, knowledge validation, mutation testing, deployment and release verification.

> **Axiom 10 – Simplicity and Adaptability Must Be Preserved**

The methodology must not introduce unnecessary bureaucracy.

It should support different team sizes, development processes, technologies and delivery models.

The minimum necessary engineering controls should be applied according to risk and complexity.

> **Axiom 11 – Reproducibility and Provenance of Accepted Application States**

Every accepted application version must have sufficient associated information to identify and, where technically feasible, reproduce its build and verification context.

The evidence should identify:
- Git commit and relevant repository state.
- Application version.
- Build configuration.
- Dependency versions.
- Relevant configuration identifiers.
- Test-suite version.
- RAM and oracle versions.
- Verification results.
- Relevant environment characteristics.

> **Axiom 12 – Separation of Generation, Verification and Acceptance**

> The methodology must distinguish three responsibilities.

| Responsibility | Role |
|---------------|------|
| Generation | Human developer or AI agent produces changes |
| Verification | Independent automated or human mechanisms evaluate the changes |
| Acceptance | Authorised person or governance process decides whether the result is acceptable |

This is particularly important for AI-assisted programming.

An AI agent may generate code and tests, but it must not be assumed that those tests independently establish the correctness of its own output.

The oracle should use independently justified requirements, contracts, invariants or reference evidence.

Where full independence is not achievable, the limitation must be documented.

> **Axiom 13 – Evidence-Based Engineering**

> Every significant engineering decision and acceptance decision should be supported by identifiable evidence.

Evidence should be:
- Relevant to the decision.
- Traceable to the applicable version.
- Sufficient for the risk involved.
- Reproducible where practical.
- Independently reviewable.
- Retained according to its governance requirements.

This principle applies to functional correctness, architecture, security, operational readiness, risk acceptance and compliance.

---

# Integrating the expanded model into KDSE

## The relationship between OKF, RAM and the application lifecycle

The revised methodology should establish a formal relationship between engineering knowledge and verification.

This is essential: requirements cannot be verified reliably if they are not explicitly defined, versioned and connected to the implementation.

I propose the following relationship:

![KDSE application evolution](../Images/KDSE_application_evolution.png)

This gives us a complete feedback loop.

A new requirement changes the knowledge baseline. The implementation produces a new GAM. 
RAM evaluates it against the revised requirements and preserved behavioural obligations. 
The resulting evidence supports the acceptance decision.

If the candidate is rejected, the engineering team investigates and introduces another change.

If accepted, the new version becomes the baseline for the next iteration.

## A practical example: evolving a C# mortgage application

Let us consider a simplified mortgage affordability application.

Version 1.1 provides an affordability calculation and an eligibility decision.

Version 1.2 introduces a new affordability rule and changes the calculation.

The expected evolution might look like this:

| Requirement | Version 1.1 | Version 1.2 |
|-------------|------------|------------|
| BR-001: Calculate disposable income | Existing | Preserved |
| BR-002: Determine eligibility | Existing | Modified |
| BR-003: Include additional expenditure | Not present | New |
| BR-004: Record assessment outcome | Existing | Preserved |

The new version must satisfy the modified and new requirements without breaking the preserved ones.

A simplified C# implementation might be:

```
public sealed record Applicant(
    decimal Income,
    decimal ExistingCommitments,
    decimal AdditionalExpenditure);

public sealed record Assessment(
    decimal DisposableIncome,
    bool Eligible);

public interface IAffordabilityPolicy
{
    Assessment Assess(Applicant applicant);
}

public sealed class AffordabilityPolicyV12
    : IAffordabilityPolicy
{
    public Assessment Assess(Applicant applicant)
    {
        var disposableIncome =
            applicant.Income
            - applicant.ExistingCommitments
            - applicant.AdditionalExpenditure;

        return new Assessment(
            disposableIncome,
            disposableIncome >= 0);
    }
}
```

For this simplified example, the approved BR-003 requirement defines disposable income as income less existing commitments and additional expenditure. 

The eligibility rule is that the resulting value must be non-negative.

The RAM verification process would not simply compare the outputs of versions 1.1 and 1.2.

Instead, it would evaluate:
1. Whether BR-001 remains satisfied.
2. Whether BR-002 follows its revised definition.
3. Whether BR-003 is implemented correctly.
4. Whether BR-004 remains operational.
5. Whether additional constraints, such as input validation and security, remain satisfied.

For a preserved requirement, an independent comparison oracle may require behavioural equivalence.

For a modified requirement, the new expected result must come from the approved requirement definition, not the old implementation.

For a new requirement, the oracle must establish the expected behaviour from its acceptance criteria.

This is the practical difference between regression-only verification and requirements-aware behavioural analysis.

## Revised KDSE formal specification

```text
Knowledge-Driven Software Engineering
(A Git-centric, knowledge-driven, AI-assisted and behaviourally verified software engineering methodology.)

Part I – Foundations
1. Introduction, objectives and scope.
2. Relationship with Agile and established SDLC practices.
3. Terminology and definitions.
4. Foundational axioms and engineering principles.

Part II – Engineering Knowledge
5. Git as the authoritative engineering repository.
6. OKF-based canonical knowledge representation.
7. Knowledge entities, metadata and relationships.
8. Knowledge lifecycle, ownership and governance.

Part III – Software Evolution and Verification
9. Generalised Application Mutant (GAM).
10. Requirements evolution and behavioural classification.
11. Formal RAM model.
12. Requirements-Aware Behavioural Oracle (RABO).
13. Conventional mutation testing and oracle effectiveness.
14. Verification metrics and acceptance decisions.

Part IV – AI-Assisted Engineering
15. AI-assisted programming and iterative development.
16. Generation, verification and acceptance separation.
17. Security boundaries and human accountability.

Part V – Lifecycle Integration
18. Integrated SDLC and CI/CD architecture.
19. Reproducibility and engineering provenance.
20. Risk, security, compliance and operational readiness.
21. Evidence management and release governance.

Part VI – Practical Implementation
22. Reference repository structure.
23. OKF validation tooling.
24. RAM engine and oracle implementation.
25. C#/.NET reference application.
26. Worked evolutionary and fault-mutation examples.
27. Metrics, evaluation and future development.
```

A normative terminology convention:
- **MUST** – mandatory requirement for KDSE conformance.
- **SHOULD** – recommended practice unless a justified exception exists.
- **MAY** – optional implementation choice.

## The revised 13 axioms

| No. | Axiom |
|-----|-------|
| 1 | Engineering knowledge is a first-class asset. |
| 2 | Git is the authoritative engineering history. |
| 3 | Knowledge must have a canonical representation. |
| 4 | Changes must preserve or explicitly evolve behaviour. |
| 5 | Verification must be independent of implementation. |
| 6 | AI is an engineering assistant, not an authority. |
| 7 | Engineering changes must be traceable. |
| 8 | Risk determines verification depth. |
| 9 | Automation must be reproducible. |
| 10 | Simplicity and adaptability must be preserved. |
| 11 | Accepted engineering states must have reproducible provenance. |
| 12 | Generation, verification and acceptance must be separated. |
| 13 | Engineering decisions must be evidence-based. |

These are proposed KDSE axioms, not established mathematical axioms. 

They are normative engineering principles from which detailed requirements and procedures will be derived.

## Decisions to establish before implementation

| Subject | Proposed decision |
|---------|-----------------|
| Methodology | KDSE – Knowledge-Driven Software Engineering |
| Relationship with Agile | Complementary, never a replacement |
| Knowledge format | Existing OKF specification, with an engineering application profile |
| Repository | Git as authoritative version-controlled engineering history |
| Evolution model | Generalised Application Mutants |
| Verification | Expanded RAM |
| Oracle | Requirements-Aware Behavioural Oracle |
| Mutation testing | Retain conventional mutation testing as a separate verification technique |
| AI | Controlled, iterative, human-accountable implementation |
| Acceptance | Evidence-based and risk-dependent |
| Metrics | Separate requirement, regression, mutation and verification measures |

There are two further design safeguards to consider as particularly important:

> **First**: An approved requirement change must not automatically make a previously correct behaviour acceptable to remove. 
> Its impact on existing users, contracts, integrations and operational obligations must be evaluated.

> **Second**: A candidate must not be accepted simply because all selected tests pass. Test-selection adequacy, 
> untested requirements and oracle limitations must be visible in the verification report.

These safeguards will prevent the methodology from becoming a mechanism for formally approving incomplete verification.

---

# Final recommendation

Originally, we described KDSE as a Git-centric methodology for managing engineering knowledge and verifying software evolution.

We can now define it more precisely:

> **Knowledge-Driven Software Engineering (KDSE) is a knowledge-driven methodology for the controlled evolution of software applications.**

It integrates canonical engineering knowledge, version-controlled lifecycle management, requirements-aware behavioural verification, 
conventional mutation testing and AI-assisted programming into a unified, iterative engineering process.

Its central proposition is that every application version represents an engineered state that must be understood and evaluated in the context of:

- Its predecessor and approved change history.
- Its current approved requirements.
- Its architectural and business constraints.
- Its intended and actual behavioural changes.
- Its verification evidence.
- Its operational and security obligations.

Importantly, the methodology does not assume that the next application version must behave identically to its predecessor.

> Instead, it requires that 
> **every observed behavioural difference within the defined verification scope must either be justified by approved evolution or identified as an issue requiring investigation**. 

This extends the objective beyond conventional regression testing towards a comprehensive approach to behavioural verification and controlled software evolution.

> [!IMPORTANT]
> Any differences in behavior falling within the scope of the verification must be explained.

The central KDSE engineering principles are:

- **Every version is an evolution.**
- **Every change has a reason.**
- **Every requirement has an authoritative definition.**
- **Every significant decision has traceability.**
- **Every acceptance has supporting evidence.**

The responsibilities are complementary:

- Git preserves the version-controlled history.
- OKF preserves the engineering knowledge.
- AI assists the engineering process.
- GAM represents application evolution.
- RAM evaluates behavioural evolution.
- RABO evaluates requirements-aware behavioural correctness.
- Human governance provides accountability and acceptance.

_...to be continued..._

---

# See also

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)