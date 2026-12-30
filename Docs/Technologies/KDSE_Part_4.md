# Knowledge-Driven Software Engineering (KDSE) - Part 4: Generalised Application Mutants (GAM): A Model of Software Evolution

<img src="./../Images/KDSE_GAM_Transformations_Application_Evolution_Workflow-1.png" 
     alt="Application Evolution Workflow" 
     width="800" style="float: right; margin-left: 10px;">

_Software evolution is an extremely important topic, which is why I have discussed it in numerous articles._
_I am returning to it once again, this time in the context of a discussion on the challenges of Knowledge-Driven Software Engineering._

_In this Part 4 of the series, let us try to understand a formal model for representing, understanding,_
_governing and tracing the evolution of an application as an engineering artefact._

# Introduction

Software applications are continuously evolving engineering artefacts.
Their evolution is driven by changing business needs, new functional requirements, modifications to business rules, 
architectural decisions, technological developments, regulatory obligations and operational constraints.

Consequently, software evolution cannot be understood solely as a sequence of source-code modifications or application releases.

A change to an application may affect several interconnected engineering dimensions. 
A modification to a business rule may require changes to requirements, domain models, interfaces, architectural components, 
implementation and associated engineering decisions. Conversely, an architectural change may affect existing contracts, 
dependencies and operational assumptions without intentionally changing the application's externally observable behaviour.

These relationships become increasingly important as applications grow in complexity and their engineering history accumulates.

An application may undergo hundreds or thousands of modifications during its lifetime. Understanding its current state 
requires more than knowing which source-code version is deployed. Engineers must also understand why the application has its current structure, 
which requirements it implements, which constraints apply, which decisions have been made and how its present state relates to previous versions.

This leads to a fundamental question:

**How can we formally represent, understand, govern and trace the evolution of an application as its requirements, architecture, 
business rules, constraints and implementation change over time?**

Within **Knowledge-Driven Software Engineering (KDSE)**, I propose addressing this question through the concept of the **Generalised Application Mutant (GAM)**.

GAM extends the concept of an application mutant into a general model of controlled engineering evolution.

Its purpose is not to introduce another development lifecycle or verification methodology. 
Rather, it provides a conceptual and formal representation of application evolution, connecting engineering intent, 
knowledge changes, implementation transformations and the resulting application states.

The central proposition is:

- **Every application version represents an identifiable engineering state.** 
- **Every modification represents a transformation of that state.**  
- **Every transformation should have an identifiable engineering purpose, defined scope, provenance and traceable relationship with its originating state.**
- **A transformation becomes part of the authoritative engineering history only when the applicable governance and acceptance conditions have been satisfied.**

# An Application as an Evolving Engineering Artefact

To establish GAM, we first need to distinguish an application from its implementation.

An implementation describes how a particular version of an application has been constructed. 
It does not, by itself, describe the complete engineering meaning of that application.

Consider an application that provides a particular business capability.
Its engineering identity may involve:

- The business capabilities it is intended to provide.
- The functional and non-functional requirements it must satisfy.
- The business rules governing its behaviour.
- Its architecture, components and dependencies.
- Its interfaces and contractual obligations.
- Its data structures and information relationships.
- Its security, regulatory and operational constraints.
- The engineering decisions explaining its design.
- Its implementation and configuration.

These elements collectively establish the engineering context within which the application exists and evolves.

The distinction is important because the same application may have several implementations during its lifetime, while retaining its fundamental business identity.

Equally, an application may retain much of its source code while undergoing substantial changes to its requirements, architecture, constraints or intended behaviour.

## Engineering State

Let an application at a particular point in its lifecycle be represented by an engineering state. 
An engineering state can be described by the following parameters:

**Sₙ = (Kₙ, Iₙ, Xₙ)**

where:

- **Kₙ** – engineering knowledge applicable to the application, including requirements, architecture, business rules, contracts, constraints, decisions and verification specifications or criteria.
- **Iₙ** – implementation artefacts associated with the application, including application source code, configuration, schemas, executable artefacts and verification artefacts such as test code and test data.
- **Xₙ** – relevant execution context, including application runtime and operational dependencies, as well as the environment in which verification is performed, where applicable.

These dimensions collectively describe the engineering knowledge, implementation artefacts and execution context applicable to a particular application state. 
Their scope includes verification-related elements where these form part of, or are relevant to, the engineering state being represented.

The context **Xₙ** establishes the conditions under which the application is intended to operate, including relevant dependencies, infrastructure and environmental assumptions.

The subscript ₙ identifies a particular engineering state, not necessarily a production release.

An engineering state therefore represents more than a Git commit, build number or deployment.
It represents a particular, identifiable configuration of engineering knowledge and its corresponding implementation.

## State Identity and Applicability

An important distinction must be made between the identity of an application and the identity of its individual engineering states.
The application retains its logical identity throughout its lifecycle, even though its requirements, architecture and implementation may change considerably.

An engineering state, however, has its own identity and applicability.
For example, a particular API contract may apply to several application versions, while a later contract revision applies only from a specified version onwards.

Similarly, a business rule may be valid for one business process or product configuration but not another.

Consequently, engineering knowledge must be interpreted in its applicable context.
A further question arises: **how can an engineering state be identified unambiguously?**

A practical state identity should include:

- The identity of the application.
- The versions of the applicable engineering knowledge.
- The implementation revision or set of implementation artefacts.
- The relevant configuration and execution context.
- The period of validity or applicability, where relevant.

These attributes provide the basis for distinguishing engineering states and reconstructing their composition.

A historical requirement should not automatically be considered authoritative for the current application. 
Equally, a current requirement should not be retrospectively assumed to have governed earlier versions.

This distinction provides the basis for understanding the evolution of an application without losing its engineering history.

# Generalised Application Mutants

The traditional concept of a software mutant originates in mutation testing, where a modified program is used to investigate the effectiveness of a verification process. 
GAM extends this concept.

A Generalised Application Mutant represents an application engineering state resulting from a defined transformation of an existing engineering state.
Formally:

**Mᵢ = μᵢ(Sₙ)**

where:

- Sₙ is the originating engineering state
- μᵢ is an identifiable engineering transformation
- Mᵢ is the resulting candidate mutant state

The transformation may affect engineering knowledge, implementation, execution context or any combination of these dimensions.

A GAM may represent a legitimate enhancement, an architectural modification, a corrective change, an experimental alternative or an intentionally introduced fault.
The correctness and acceptability of the resulting state are separate questions.

The essential characteristic of a GAM is that it represents a defined transformation whose origin, purpose, scope and consequences can be established.

## Mutation and Mutant

For formal consistency, two terms should be distinguished:

- **Mutation** – the transformation applied to an existing engineering state.
- **Mutant** – the resulting candidate engineering state.

> A mutant is the resulting candidate engineering state, whereas a GAM instance represents the complete engineering transition 
> that produces that state, including its origin, transformation, intent, changes and provenance.

This distinction allows the same transformation to be considered in different contexts and makes it possible 
to distinguish the engineering operation from the resulting application state.

I propose retaining three principal GAM categories, distinguished by the purpose of the transformation:
- Evolutionary Mutants
- Fault Mutants
- Test Mutants

The three categories represent the primary purpose of a GAM and should not necessarily be interpreted 
as mutually exclusive descriptions of every aspect of a transformation. 

A transformation may have a primary classification while also exhibiting characteristics associated with another category. 

Its classification should therefore be accompanied by relevant attributes describing its technical and engineering impact.

This approach helps avoid unnecessary debates over whether a specific transformation belongs exclusively to a single category.

## Evolutionary Mutants (EM)

> Evolutionary Mutants represent intended application evolution.

They arise from changes to business needs, requirements, architecture, business rules, technology, interfaces or operational constraints.

Examples include:

- Introducing a new business capability.
- Extending or modifying an existing business process.
- Changing a business rule.
- Replacing an architectural component.
- Introducing a new integration.
- Modifying a data model.
- Changing an interface contract.
- Adapting the application to new regulatory or operational requirements.

> Evolutionary Mutants are the central category within GAM.

Their purpose is to represent how an application develops in response to new or changed engineering knowledge.
An evolutionary change may preserve existing behaviour, extend it or intentionally modify it.

Importantly, an intended change is not automatically a correct change. 
Its implementation must remain consistent with the authorised engineering intent and applicable constraints.

For example, a corrective change may be an Evolutionary Mutant in the sense that it intentionally changes the application state, 
while its originating problem is a fault. Similarly, a transformation may include changes to both application behaviour and its verification specification.

## Fault Mutants (FM)

> Fault Mutants represent application states containing deviations from established engineering expectations.

These may arise from actual defects, incorrect implementations, unintended changes or deliberately introduced faults.
A deviation may concern:

- A requirement
- A business rule
- An architectural constraint
- An interface contract
- A data integrity condition
- A security requirement
- An operational constraint

Within GAM, the important aspect is not the mechanism used to detect the fault, 
but its relationship with the engineering knowledge that establishes the expected state.

A Fault Mutant therefore represents an application state that requires investigation 
because its implementation or behaviour may violate established engineering knowledge.

## Test Mutants (TM)

> Test Mutants represent transformations of the engineering knowledge and artefacts governing application verification. 

Unlike Evolutionary Mutants, they do not necessarily aim to change the application's functional or architectural behaviour. 
Their primary purpose is to modify, examine or evaluate how application correctness is specified and verified.

A Test Mutant may therefore change test specifications, test conditions, expected results, verification criteria, 
test data or test artefacts without changing the application implementation or its operational context.

Within the existing engineering state model:

**Sₙ = (Kₙ, Iₙ, Xₙ)**

verification-related elements are represented within the relevant dimensions.

Not every test-related artefact necessarily belongs to the application itself. 
Some may belong to a separate test platform or engineering toolchain. 
They can still be included in the state when they are relevant to the particular verification context, with their ownership and relationship recorded.

Consequently, a Test Mutant may transform the verification-related parts of the engineering state without necessarily changing the application implementation itself. 
Not every Test Mutant therefore results in a new application version, although it may establish a new version of the verification knowledge 
or artefacts associated with that application.

This approach preserves the simplicity of the existing engineering state model while recognising verification as an integral part of the broader engineering lifecycle. 
A separate verification dimension, for example **Vₙ**, could be introduced in a more detailed formal specification 
if the need for independent identity, versioning or lifecycle management of verification state justifies it.

Test Mutants remain a specialised application of mutation concepts. Their detailed construction and evaluation are outside the primary scope of this article.

## Classification Is Independent of Technical Impact

The three categories describe the engineering purpose of a mutation, not necessarily its technical impact.

For example, an Evolutionary Mutant may simultaneously involve:

- Functional changes
- Architectural changes
- Data model changes
- Interface changes
- Security changes

A useful GAM description should therefore distinguish its primary category from its affected engineering dimensions.

This avoids creating unnecessary mutant categories for every possible type of application modification.

# Knowledge-Driven Software Evolution

The fundamental contribution of GAM is the recognition that application evolution must be driven and interpreted through engineering knowledge.

A software modification should not be considered in isolation from the knowledge that establishes its purpose and constraints. 
For example, introducing a new business capability may require changes to several related engineering entities.

The originating business requirement may lead to:

1. New or modified functional requirements
2. Changes to business rules
3. Architectural modifications
4. New or modified interfaces
5. Changes to data structures
6. Implementation modifications
7. Updated engineering constraints and decisions

These changes are related, even when they affect different artefacts and are implemented by different engineers.

GAM represents the resulting transformation as a coherent engineering change rather than a collection of unrelated file modifications.

## Engineering Intent

Every meaningful evolutionary change should have an identifiable engineering intent.

Engineering intent establishes why a change is required and what the resulting engineering state is expected to achieve.
It should distinguish:

- The business or technical motivation
- The intended capability or modification
- The requirements affected
- The expected engineering consequences
- The constraints that must remain satisfied
- The conditions under which the change can be accepted

> Engineering intent is not equivalent to an implementation specification.

The same intent may be realised through different architectural or implementation approaches.

For example, a requirement to improve application scalability does not necessarily prescribe a particular architecture. Different implementations may satisfy the same requirement, subject to the applicable constraints and approved engineering decisions.

This separation is particularly important when AI-assisted engineering is involved.

An AI agent may propose an implementation, but it must not independently redefine the authoritative engineering intent or treat an inferred requirement as an approved decision.

## Requirement Evolution

Requirements are not static throughout the application lifecycle.
They may be:
- introduced
- extended
- modified
- superseded or 
- withdrawn.

GAM must therefore represent the relationship between successive requirement states.

Let: **Rₙ** represent the applicable requirements at engineering state **Sₙ**.

A subsequent state may have a different requirement configuration:

**Rₙ₊₁ = ε<sub>R</sub> (Rₙ, ΔR)**

where:

- **ΔR** represents the proposed requirement changes.
- **ε<sub>R</sub>** represents the resulting requirement evolution.

This is a conceptual transformation, not necessarily a simple addition or subtraction of requirements.

Each requirement change should retain its historical relationship with the preceding requirement.

Relevant relationships include (Relationship → Meaning):

- **Introduces** →  Establishes a new requirement 
- **Extends** → Adds conditions or capabilities 
- **Refines** → Provides a more precise definition 
- **Modifies** → Changes an existing requirement 
- **Supersedes** → Replaces an earlier requirement 
- **Withdraws** → Formally removes an applicable requirement 
- **Depends on** → Establishes a dependency on another requirement 

These relationships are important because changing a requirement does not automatically resolve its impact on other engineering obligations.

For example, superseding a business requirement does not necessarily invalidate an existing external interface contract or an obligation to retain historical data.

Such consequences must be explicitly considered.

## Knowledge Impact and Dependency Propagation

A significant aspect of GAM is the ability to identify the wider engineering impact of a proposed change.

Let the engineering knowledge model be represented as a directed relationship graph:

**G<sub>K</sub> = (N<sub>K</sub>, E<sub>K</sub>)**

where:

- **N<sub>K</sub>** represents identifiable engineering knowledge entities.
- **E<sub>K</sub>** represents relationships between those entities.

A change to one entity may affect other related entities.

For example:

```text
Requirement
    ↓
BusinessRule
    ↓
DomainModel
    ↓
Component
    ↓
Implementation
```

This is an illustrative dependency chain, not a mandatory sequence.

A change to a business rule may require an investigation of all related components, interfaces, data structures and constraints.

The set of potentially affected entities can be represented as:

**Impact(ΔK) = Closure<sub>G<sub>K</sub></sub>(ΔK)**

where the closure identifies the entities reachable through relevant dependency relationships from the changed knowledge entities.

The result is an impact set, not an assertion that every related entity must be modified.

The semantics of the relationships determine how impact propagates. 
Business rules, architectural dependencies, contractual relationships and implementation traceability may each establish different forms of dependency.

Engineers must determine which dependencies represent actual change obligations and which remain unaffected.
This distinction prevents indiscriminate propagation of changes throughout the application.

It also provides an important basis for automated impact analysis.

The graph above is illustrative rather than a universal dependency structure. 

In a practical engineering knowledge model, relationships are typed and may be many-to-many, bidirectional or conditional. 
Their direction and semantics determine whether a change to one entity may affect another. 

> **Impact analysis must therefore follow relevant dependency semantics** 
> rather than assume that every connected entity requires modification.

For example, an implementation may realise several requirements, and a business rule may be implemented by multiple components.

# The GAM Model of Application Evolution

The preceding concepts can be consolidated into a formal representation of an application transition.

Let:  

**Sₙ = (Kₙ, Iₙ, Xₙ)** 

represent the originating engineering state.
A transformation produces:

**Sₙ₊₁ = μ(Sₙ)**

Where the resulting candidate mutant is considered in the context of a particular transition, it corresponds to the resulting candidate state **Sₙ₊₁**. 

The previously introduced notation **Mᵢ** identifies the mutant, while **Sₙ₊₁** identifies its position in the evolution of the application.
However, the transformation alone does not adequately describe the engineering significance of the change.

I therefore propose defining a GAM transition as:

**GAMₙ = (Sₙ, μₙ, Γₙ, ΔKₙ, ΔIₙ, ΔXₙ, Pₙ, Sₙ₊₁)**

where:

- **GAMₙ** - the complete GAM transition, including its origin, transformation, intent, changes, provenance and resulting candidate state
- **Sₙ** – originating engineering state
- **μₙ** – transformation applied to that state
- **Γₙ** – engineering intent and justification
- **ΔKₙ** – changes to engineering knowledge
- **ΔIₙ** – changes to implementation
- **ΔXₙ** – changes to execution or operational context
- **Pₙ** – provenance and relationships establishing the origin and history of the transformation
- **Sₙ₊₁** – resulting candidate state

The engineering intent **Γₙ** describes the declared objective and justification of the transformation. 
Its authorisation status is established separately through the applicable governance process.

The change sets **ΔKₙ**, **ΔIₙ** and **ΔXₙ** describe the realised differences between the originating and resulting states across their respective dimensions.

The resulting candidate state is:  

**Sₙ₊₁ = μₙ(Sₙ)**

> The subscript ___n___ is a logical notation for identifying a state in an evolution sequence. 
> In a branching evolution graph, a unique state identifier is required independently of its position in any particular sequence.

The **GAM transition describes not only what changed, but also why the change occurred** and how it relates to the originating engineering state.

The GAM instance connects these concepts by describing both the transformation and its resulting state.

A GAM is not necessarily a defective application. It may represent a legitimate enhancement, an architectural modification, 
a corrective change, an experimental alternative or an intentionally introduced fault.

The correctness and acceptability of the resulting state are separate questions.

The essential characteristic of a GAM is that it represents an identifiable engineering transformation whose origin, purpose, scope and consequences can be established.

## The Difference Between Intended and Actual Evolution

An important distinction must be maintained between the intended transformation and the transformation actually realised.

The engineering intent **Γₙ** describes the declared objective and justification of the transformation.

The transformation **μₙ** represents the operation applied to the originating state, while **ΔKₙ**, **ΔIₙ** and **ΔXₙ** describe the changes actually realised.
These are not necessarily equivalent.

For example, a requirement may specify a new capability, while the implementation may introduce additional modifications that were neither required nor authorised.

Consequently, the existence of an approved change request does not establish that every resulting implementation modification is justified.

GAM should preserve the relationship between:

- The intended change.
- The approved knowledge modifications.
- The actual implementation modifications.
- The resulting engineering state.

This makes unexplained changes identifiable rather than allowing them to become part of the application simply because they appeared in a subsequent release.

## Engineering State and Engineering Change Sets

> Engineering states and Engineering Change Sets (ECS) represent different levels of engineering organisation 
> and should not be confused with collections of independent artefacts.

The components of an engineering state must maintain meaningful relationships.

An ECS groups related engineering changes for implementation and review. 

A GAM represents the transformation of an application engineering state, including its motivation, knowledge changes, 
resulting state and evolutionary lineage. 

An ECS may implement a GAM, and a GAM may involve more than one ECS. 
They describe related but different engineering concepts.

For example:

- An implementation element should have an identifiable relationship with the requirement or engineering decision it realises.
- An architectural component should be consistent with its applicable architectural description.
- An interface implementation should correspond to the applicable interface contract.
- A business rule should have an identifiable definition and applicability.
- A constraint should be associated with the engineering elements it governs.

We can express this as:

**Consistent(Sₙ) = Consistent(Kₙ, Iₙ, Xₙ)**

Here, consistency is understood as the degree to which the relationships between engineering knowledge, implementation 
and execution context satisfy their applicable constraints and expectations.

For example, it could be evaluated against explicit relationships and constraints, with outcomes such as: 
- satisfied
- violated
- unresolved
- not applicable

**This does not mean that every consistent relationship can be automatically proven.**

> It means that the engineering state must provide sufficient information to establish and investigate the consistency of its constituent elements.

An inconsistency may represent an actual defect, outdated knowledge, an incomplete relationship or an unresolved engineering decision.

The applicable consistency conditions can be represented as:

**Cₙ = {c₁, c₂, ..., cₜ}**

where each **cᵢ** represents an applicable consistency condition or relationship.

The consistency assessment of an engineering state is derived from the evaluation of the applicable conditions in **Cₙ**, 
rather than from the mere existence of relationships between its constituent elements.

They are related, but they are not interchangeable. An ECS may implement a GAM, and a GAM may involve more than one ECS.


# Relationships Between Successive Application Versions

An application evolves through a sequence of related engineering states.

A simplified representation is:

**S₀ →  S₁ → S₂ → ... → Sₙ**

Each transition represents a GAM transformation.
However, the relationship between successive states is not necessarily a simple linear progression.

Applications frequently have parallel development branches, alternative implementations, experimental versions and releases derived from different points in their history.

Consequently, the more general representation is a directed evolution graph:

**G<sub>A</sub> = (N<sub>A</sub>, E<sub>A</sub>)**

where:

- **N<sub>A</sub>** represents identifiable application engineering states.
- **E<sub>A</sub>** represents transformations connecting those states.

Each edge should identify the transformation, its engineering intent and the relevant knowledge changes.

## Types of Evolutionary Relationships

Successive states may have different engineering relationships.

- **Preservation** - The new state retains applicable engineering obligations without intentionally changing the corresponding behaviour or design characteristics.
- **Extension** - The new state introduces additional capabilities while retaining the applicable existing requirements.
- **Modification** - The new state changes existing requirements, architecture, business rules or implementation.
- **Replacement** - An existing engineering element is replaced by another, potentially with different internal structure or technology.
- **Retirement** - An existing capability, component, interface or requirement is formally withdrawn from the applicable engineering state.
- **Correction** - An identified inconsistency or defect is addressed, resulting in a corrected engineering state.

These relationships describe the nature of the evolution, not its verification outcome.
A single application transition may contain several of them.

For example, a release may extend a business capability, replace an architectural component, modify an interface and retire an obsolete feature.

GAM should be able to represent these changes within one coherent engineering transition.

## Engineering Lineage

An important consequence of representing evolution as a graph is that **every application state can be associated with its engineering lineage**.

Lineage establishes:

- Which engineering state originated the current state?
- Which transformations were applied?
- Which requirements and decisions motivated them?
- Which engineering entities were introduced, modified or retired?
- Which alternative states existed?
- Which transformations were accepted or rejected?
- Which resulting state was selected for further development?

This information is valuable when investigating defects, reconstructing historical decisions, maintaining legacy applications or evaluating the consequences of future changes.

It also enables engineers to understand not merely what the current application contains, but how and why it acquired its present characteristics.

# GAM Governance and Lifecycle

GAM requires a controlled lifecycle because not every proposed transformation should automatically become part of an application's authoritative engineering state.

A proposed change may be technically feasible but lack sufficient business justification.
An approved requirement may have unresolved architectural consequences.
An implementation may contain modifications outside the authorised scope.

These activities describe a typical governance process rather than an inflexible sequence. 
Feedback and reassessment may require earlier activities to be revisited as new information becomes available.

> GAM establishes the engineering context in which those evaluations take place.

These contexts can be reconciled by distinguishing:
- A proposed or exploratory transformation.
- An authorised transformation.
- A transformation that has been implemented and reconciled.
- An established engineering state.

Not every candidate needs to be authorised before it can be explored. 
However, a candidate should not become an authoritative engineering state without the required authorisation and governance.

This distinction will also make GAM more applicable to experimentation, alternative architectural proposals and AI-generated candidate implementations.

A candidate state may have incomplete engineering relationships.
The GAM lifecycle should make these distinctions explicit.

I propose the following lifecycle.

> 1. **Initiation**

A proposed evolution is identified.

Its origin may be a business requirement, defect, architectural concern, regulatory change, technological opportunity or operational need.

The proposal establishes the initial engineering intent and identifies the originating application state.

> 2. **Definition**

The proposed transformation is described.

Its definition should establish:

- The source engineering state.
- The purpose and classification of the GAM.
- The affected knowledge entities.
- The intended changes.
- The anticipated impact.
- Relevant dependencies and constraints.
- The required engineering decisions.
- The proposed acceptance conditions.

The level of detail should be proportionate to the complexity and risk of the change.

> 3. **Impact Analysis**

The relationships between affected engineering entities are examined.

This includes identifying potentially affected requirements, business rules, architecture, contracts, components, data models and operational assumptions.

The analysis should also identify conflicting or superseded knowledge.

Its purpose is to establish the scope of the transformation before the resulting engineering state is accepted.

> 4. **Authorisation**

The engineering intent and relevant knowledge changes are reviewed by the appropriate authorities.

Authorisation establishes that the proposed transformation is legitimate within the applicable business and technical context.

This does not prescribe a particular development workflow or replace established Agile review practices.

It establishes the engineering principle that implementation changes must have an identifiable and authorised purpose.

> 5. **Construction**

The candidate state is produced.

This may involve changes to requirements, architectural descriptions, implementation, configuration, interfaces or other engineering artefacts.

The candidate must remain associated with its originating state and defined transformation.

> 6. **Reconciliation**

The resulting engineering state is examined to establish whether the actual changes correspond to the authorised intent.

This stage is particularly important.

It identifies:

- Missing changes.
- Unauthorised modifications.
- Inconsistent engineering relationships.
- Outdated knowledge.
- Unresolved dependencies.
- New assumptions or constraints.

The objective is to ensure that the resulting engineering state can be understood as a coherent outcome of the proposed evolution.

> 7. **Establishment of the New State**

Once the applicable engineering governance and verification requirements have been satisfied, the candidate may be established as an accepted engineering state.

Establishment means that the state becomes authoritative within the engineering history. 
It does not necessarily mean that the state has been deployed to production.

Its identity, relationships, applicability and provenance become part of the application's authoritative engineering history.

The previous state remains available as historical knowledge.

This is important because evolution should extend the engineering history rather than overwrite it.

# GAM Lifecycle and Verification States

The GAM lifecycle and its verification outcome should be modelled independently.

- A proposed transformation may be authorised but not yet implemented.
- A candidate may be constructed but not verified.
- A candidate may have passed verification but still require an engineering approval.

Similarly, a rejected candidate may be corrected and submitted for another evaluation.

Therefore, treating the entire lifecycle as a single linear sequence of statuses would be unnecessarily restrictive.

I propose separating two dimensions.

## Lifecycle Status

The lifecycle status describes the position of the GAM within the engineering process.

Status & Meaning:

- **Proposed** - A potential transformation has been identified.
- **Defined** - Its purpose and scope have been established.
- **Analysed** - Its impact and dependencies have been investigated.
- **Authorised** - The proposed engineering intent has been approved.
- **Constructed** - The candidate state has been produced.
- **Reconciled** - The resulting changes have been compared with the authorised intent.
- **Established** - The resulting engineering state has been accepted into the authoritative evolution history.
- **Rejected** - The proposed candidate has been rejected.
- **Abandoned** - The proposed transformation has been discontinued.

These are proposed lifecycle states. Particular workflows may introduce additional intermediate states.

## Verification Outcome

Verification describes the evidence-based assessment of the candidate state. 
The outcome is:

**Ω = {Accept, Reject, Inconclusive}**

The interpretation of ___Accept___, ___Reject___ and ___Inconclusive___ depends on the GAM category and its explicitly defined verification objective. 
Each project must establish the applicable evaluation criteria.

For an Evolutionary Mutant, ___Accept___ means that the candidate has satisfied the applicable requirements and engineering acceptance conditions.

For a Fault Mutant, the outcome establishes whether the intended fault-related objective has been achieved, such as introducing or detecting a specified deviation.

For a Test Mutant, the outcome establishes whether the modified verification specification or artefact satisfies its defined objective.

Consequently, ___Accept___ does not necessarily mean that the mutant should become an authoritative application state. 
It means that the candidate has satisfied the particular objective against which it was evaluated.

This is not merely a minor semantic distinction. Without it, the concept of "acceptance" could be misinterpreted, 
leading one to assume that any accepted mutant is suitable for adoption as the definitive state of the application.

> [!IMPORTANT]
> **The outcome must therefore be interpreted against an explicitly defined verification objective.**

## Engineering Governance

The establishment of a new application state should require more than a successful verification result.

It should also establish that:

- The transformation has an identifiable engineering purpose.
- The relevant changes have been authorised.
- The resulting engineering knowledge is sufficiently complete.
- The implementation is traceable to the applicable knowledge.
- Relevant dependencies and constraints have been considered.
- The required verification evidence is available.
- Outstanding issues and exceptions are explicitly recorded.

The objective is not to require every possible artefact for every change. 
It is to ensure that the resulting engineering state is sufficiently understood and governed for its intended use.

# GAM and the Existing KDSE Engineering Models

GAM complements the engineering foundations established in the preceding KDSE articles.

Its role should be understood in relation to their existing responsibilities.

**OKF provides the engineering knowledge model.**

It establishes how engineering knowledge is represented, identified, related and governed.

GAM uses that knowledge to describe the evolution of an application and the transformations affecting its engineering state.

**Git provides the authoritative repository history.**

It records the evolution of version-controlled engineering artefacts and provides identifiable revisions from which implementation and knowledge states can be reconstructed.

GAM provides the engineering interpretation of the transformations connecting those states, including their intent, scope, consequences and lineage.

**RAM provides the behavioural verification model.**

It evaluates application changes against applicable requirements and behavioural expectations.

The relationship can be summarised as:

```text
KDSE = Engineering\Knowledge +
       Controlled\Evolution +
       Verification
```

With:

OKF -> Knowledge\Representation
GAM -> Evolution\Representation
Git -> Engineering\History
RAM -> Behavioural\Verification

These are complementary responsibilities, not competing methodologies.

- GAM does not replace OKF, Git or RAM. 
- GAM connects their established capabilities through a formal model of application evolution.

![KDSE GAM conceptual model](../Images/KDSE_GAM_conceptual_model.png)

# Implications for AI-Assisted Software Engineering

The importance of GAM becomes particularly apparent in the context of AI-assisted software development.

AI systems can generate code, modify existing implementations, suggest architectural changes, interpret requirements and produce supporting documentation.

However, the ability to generate implementation changes does not automatically establish that those changes are justified or consistent with the existing engineering state.

An AI-generated modification may:

- Implement an inferred rather than authorised requirement.
- Change an existing business rule unintentionally.
- Introduce an architectural dependency.
- Violate an existing interface contract.
- Remove an implementation constraint.
- Introduce changes outside the intended scope.
- Produce documentation that does not correspond to the implementation.

Without an explicit model of engineering evolution, such changes can become difficult to distinguish from authorised application development.
GAM provides a framework for addressing this problem.

An AI-assisted transformation should be associated with an identifiable engineering intent, the relevant knowledge entities, 
the proposed changes and their resulting relationships.

The AI system may propose a transformation and assist in constructing a candidate state.

However, it should not independently establish the authority of new requirements, approve architectural decisions 
or declare the resulting application state acceptable.

These responsibilities remain subject to the applicable engineering governance and verification processes.
In this context, GAM provides a useful boundary between implementation generation 
and the controlled evolution of the application as an engineering artefact.

# Fundamental GAM Principles

The proposed model can be consolidated into the following principles.

Principle → Definition:

- GAM-P1 – **Engineering State** → An application version represents an identifiable engineering state, not merely an implementation revision.
- GAM-P2 – **Transformation** → Every GAM represents a defined transformation originating from an established engineering state.
- GAM-P3 – **Engineering Intent** → Every intended evolution must have an identifiable purpose and justification.
- GAM-P4 – **Knowledge Consistency** → The resulting engineering knowledge and implementation must maintain their applicable relationships.
- GAM-P5 – **Requirement Continuity** → Changes to requirements must preserve their historical relationships and explicitly establish their applicability.
- GAM-P6 – **Impact Awareness** → Changes must consider relevant dependencies and potentially affected engineering entities.
- GAM-P7 – **Provenance** → Every transformation must retain its origin, rationale and relationship with previous engineering states.
- GAM-P8 – **Governance** → A proposed transformation does not become an authoritative engineering state solely because it has been implemented.
- GAM-P9 – **Independent Evaluation** → The engineering purpose, lifecycle status and verification outcome must remain distinguishable.
- GAM-P10 – **Historical Integrity** → Establishing a new engineering state must not destroy the ability to reconstruct and understand previous states.

These principles establish the foundation for a more detailed GAM specification.
They are proposed engineering principles, rather than claims of mathematical proof.

# Conclusion

> Software evolution is more complex than the accumulation of source-code modifications and application releases.

An application is an evolving engineering artefact whose identity, intended behaviour, architecture, 
business rules, constraints and implementation change throughout its lifecycle.

Understanding that evolution requires the ability to establish not only what changed, but also why it changed, 
which engineering knowledge justified the change, which other elements were affected and how the resulting application state relates to its predecessors.

Generalised Application Mutants provide a formal conceptual model for representing these transformations.

By treating application versions as engineering states and modifications as identifiable transformations, 
GAM provides a basis for describing application evolution independently of any particular programming language, architecture, development workflow or implementation technology.

This distinction demonstrates why GAM is more than just a collection of changes within an Engineering Change Set.

Its principal contribution is the connection between engineering intent, knowledge evolution, implementation changes, provenance and governance.

This becomes increasingly important as software development involves more distributed engineering teams, 
complex application dependencies and AI-assisted implementation.

> **The central GAM proposition is that software evolution must be understood as the controlled transformation of an application's engineering state, 
> governed by its evolving engineering knowledge and supported by traceable relationships between successive states.**

An application should therefore not be understood merely by examining its current implementation.

To understand an application fully, we must also understand the engineering knowledge that defines it, 
the decisions that shaped it and the transformations through which it evolved.

> That is the purpose of the Generalised Application Mutant model.


_...to be continued..._

---

# See also

- [Knowledge-Driven Software Engineering (KDSE) - Part 1: A Unified Engineering Methodology](./KDSE_Part_1.md)
- [Knowledge-Driven Software Engineering (KDSE) – Part 2: OKF as the Canonical Engineering Knowledge Model](./KDSE_Part_2.md)
- [Knowledge-Driven Software Engineering (KDSE) - Part 3: Git-Centric Engineering: Beyond Source Code Version Control](./KDSE_Part_3.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)

- [Application Migration - Part 1: Migrating a legacy .NET Framework WinForms application to modern .NET and Blazor](https://www.linkedin.com/pulse/application-migration-part-1-migrating-legacy-net-framework-kubis-ht8se/)
- [Application Migration - Part 2: AI-assisted migration – is it worth it?](https://www.linkedin.com/pulse/application-migration-part-2-ai-assisted-worth-marek-kubis-7g0ae/)
- [Application Migration - Part 3: Controlled Software Modernisation](https://www.linkedin.com/pulse/application-migration-part-3-controlled-software-marek-kubis-qtqqe/)

- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)