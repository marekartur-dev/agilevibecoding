# Knowledge-Driven Software Engineering (KDSE) - Part 2: OKF as the Canonical Engineering Knowledge Model

<img src="./../Images/KDSE_Git-Centric_OKF_Methodology_War_Room.png" 
     alt="The Canonical Engineering Knowledge Model" 
     width="800" style="float: right; margin-left: 10px;">

_OKF should become the foundation that makes the entire KDSE approach coherent, traceable and verifiable._

_This is the subject of the second part of my article series._

# An important distinction

There is an important distinction between KDSE and OKF:
- **KDSE** defines an engineering approach to software development, evolution and verification.
- **OKF** provides a format for representing, organising and exchanging engineering knowledge, making it accessible to engineering processes, tools and AI agents.

Without a common knowledge model, KDSE risks becoming a collection of good practices, tools, test procedures and AI-assisted activities that cannot be consistently connected.

With OKF, these activities can operate against a shared, structured and version-controlled engineering knowledge base.

My proposal is to build upon OKF and extend it into an **Engineering Knowledge Model (EKM) **
that provides the knowledge foundation for the complete software lifecycle.

# Open Knowledge Format - Core Idea

In June 2026, Google introduced the Open Knowledge Format (OKF), an open specification based on `Markdown` and `YAML`.

Google's objective was to establish a vendor-neutral, human- and agent-friendly format for representing metadata, context and curated knowledge required by modern AI systems.

In its original version, OKF v0.1 represented knowledge as a collection of Markdown files with YAML headers (known as YAML frontmatter). 
The specification introduced a small set of conventions to enable knowledge collections created by different authors and tools to be consumed without requiring format conversion.

The basic concept is simple: if software architects, developers and AI agents are going to share knowledge, let them share a well-prepared package called a knowledge bundle.

OKF provides exactly this foundation.

The format consists primarily of:
- **Markdown files** – readable in standard editors, viewable on GitHub and accessible to search and indexing tools.
- **Knowledge bundles** – collections of knowledge files organised in directories, which can be stored in Git repositories, archived or hosted in a file system.
- **YAML frontmatter** – structured metadata describing each knowledge document, including its type and, where applicable, title, description, resource, tags and timestamp.

The specification has evolved since its introduction. 
OKF v0.2 introduced additional trust-related capabilities, while v0.3 further developed conformance, provenance, lifecycle and versioning conventions.

It is important to understand that OKF is deliberately a format rather than a knowledge-management platform. 
It does not prescribe a particular database, cloud provider, AI model or mandatory SDK.

The OKF specification is still evolving, and its current version should be treated as an open, extensible standard rather than a comprehensive engineering methodology.

**Development timeline**
-  12 June 2026	- Google Cloud introduced OKF v0.1.
-  24 July 2026	- OKF v0.2 introduced additional trust-related capabilities.
-  18 November 2026	- OKF v0.3 introduced further conformance, governance and versioning improvements.
-  26 December 2026	- Current specification available as v0.3.

## Why is this important?

Organisational knowledge is distributed across numerous systems and artefacts, including:
- Metadata catalogs
- Wiki-style systems
- Third-party external systems
- Shared disk resources
- Source-code comments
- Documentation strings (docstrings)
- Cells within notebooks
- The knowledge and experience of engineers, scientists and other specialists.

Examples of such knowledge include:
- Database table schemas
- The business meaning of a company metric
- An incident-management runbook
- The relationships and join paths between two systems
- A deprecation notice for an obsolete API

Each knowledge provider may offer its own catalogue, SDK, API and knowledge representation. 
These are not necessarily transferable between different products or organisations.

Consequently, developers of software and knowledge-based systems repeatedly encounter the same problem: 
**how to gather, organise and maintain the context required to perform engineering activities correctly**.

OKF attempts to address this problem by providing a common, portable representation of knowledge. 
Its objective is to prevent knowledge from remaining locked within the system in which it was originally created.

The format also supports maintaining knowledge alongside software source code in version control.

This is particularly important because engineering knowledge must evolve with the systems it describes.

> **Knowledge becomes, in a sense, a living wiki.**

The concept of knowledge functioning like a wiki appears in various forms:
- Knowledge bases integrated with software agents
- Convention-based files such as `AGENTS.md` or `CLAUDE.md`
- Repositories containing files like `index.md`, `log.md`
- `Metadata-as-code` repositories used by data teams

The important contribution of OKF is to establish common conventions for representing and exchanging such knowledge.

The knowledge should be:
- Produced by anyone without requiring a proprietary SDK
- Consumed by different tools and agents without bespoke integrations
- Portable between systems, organisations and tools
- Maintained in version control alongside the code it describes
- Readable by humans and parseable by agents without an additional translation layer

> **By design, OKF provides this format**. 

However, the distinction between the format and the engineering model built upon it is important.

OKF establishes the representation and exchange foundation. The additional engineering semantics, governance rules, 
traceability mechanisms and verification relationships proposed in this article constitute the KDSE Engineering Knowledge Model.

In other words, KDSE does not limit the use of OKF to documenting AI-assisted software development. 
The resulting knowledge is equally important to human engineers, architects and software development teams.

For further information, I recommend the following references:
- [Introducing the Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing)
- [The Open Knowledge Format (OKF), explained](https://witscode.com/open-knowledge-format)
- [LLM Wiki – Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

Here, I will focus on the aspects of OKF that are particularly relevant to the KDSE methodology.

# What constitutes engineering knowledge?

The first question is fundamental: what exactly do we mean by engineering knowledge?

In conventional software development, knowledge is distributed across numerous artefacts:
- Business requirements and user stories
- Functional and non-functional specifications
- Architecture diagrams and design documents
- Source code and configuration
- API definitions and interface contracts
- Database schemas
- Test cases and test results
- Defect reports and change requests
- Architectural decisions and technical discussions
- Operational procedures and deployment configurations

However, these artefacts are not necessarily connected, consistent or maintained together.

For example, a requirement may describe a business rule, an architectural document may explain its implementation, source code may implement it, and a test case may verify its behaviour.

These are different representations of related engineering knowledge.

The problem is that traditional approaches frequently treat them as separate documents rather than interconnected representations of the same engineering system.

## Proposed definition

> [!IMPORTANT]
> **Engineering Knowledge** is the structured, identifiable, versioned and traceable body of information, specifications, constraints, decisions, contracts, 
> observations and evidence that describes, governs or explains the intended and actual behaviour of a software system throughout its lifecycle.

I suggest distinguishing five principal categories:

| Category | Description | Examples |
|----------|------------|---------|
| Requirements knowledge | What the system must achieve | Business rules, functional requirements, NFRs |
| Design knowledge | How the system is intended to work | Architecture, components, data models |
| Contractual knowledge | Conditions that must be satisfied | API contracts, invariants, preconditions |
| Decision knowledge | Why particular engineering choices were made | ADRs, trade-offs, accepted constraints |
| Verification knowledge | What has been observed and established | Tests, oracles, results, regression evidence |

One additional distinction is essential.

> [!IMPORTANT]
> **Intended behaviour is not the same as observed behaviour.**

> [!IMPORTANT]
> A requirement describes what should happen. Source code describes an implementation. 
> A test result provides evidence of what happened under particular conditions.

OKF, as extended by the KDSE knowledge model, must preserve these distinctions rather than merge them into one potentially misleading representation.

# Canonical Representation of Engineering Knowledge Model

_This is arguably the most important technical responsibility of the proposed **KDSE OKF Engineering Knowledge Model**._

If KDSE OKF is to support human engineers, automated tools and AI agents, engineering knowledge needs a canonical representation.

By canonical, I mean a consistent logical structure, terminology and identification mechanism, independent of the original document format or storage technology.

It does not necessarily mean that every artefact must be converted into one physical file format.

For example:
- Requirements might originate in `Markdown` or `Azure DevOps`
- Architecture might be represented using `C4`, `UML` or `diagrams`
- Contracts might be expressed using `OpenAPI`, `JSON Schema` or formal specifications
- Decisions might be stored as `Architecture Decision Records`
- Verification evidence might originate from automated testing systems

OKF should be capable of referencing and connecting these representations without requiring their complete replacement.

## Proposed knowledge dimensions

I suggest defining six principal knowledge domains within the KDSE Engineering Knowledge Model.

```text
KDSE OKF – Engineering Knowledge Model  
---------------------------------

Engineering Knowledge Repository  
Canonical identities, metadata, relationships,
versions, provenance and applicability.

1. Requirements
   - Business needs, functional requirements, quality attributes and constraints.

2. Architecture
   - Systems, components, interfaces, dependencies and deployment topology.

3. Contracts
   - Interfaces, preconditions, postconditions, invariants and behavioural guarantees.

4. Decisions
   - Architectural decisions, rationale, alternatives and accepted trade-offs.

5. Implementation
   - Source code, configuration, schemas and implementation mappings.

6. Verification
   - Tests, observations, oracles, results and engineering evidence.


Traceability and Knowledge Governance  
Relationships · Provenance · Versioning · Authority · Lifecycle status
```

These domains should not be considered independent repositories. They are interconnected views of the same engineering system.

## Canonical knowledge entities

Each significant engineering concept should be represented as an identifiable knowledge entity.

For example:

|Entity|Example identifier|
|---|---|
|Requirement|REQ-001|
|Architecture component|ARC-001|
|Interface contract|CON-001|
|Architectural decision|ADR-001|
|Implementation element|IMP-001|
|Test specification|TST-001|
|Verification evidence|EVD-001|
|Change request|CHG-001|

These identifiers are illustrative. KDSE OKF should define a consistent identification policy rather than prescribe a particular naming convention.

An entity should have a common metadata structure.

I suggest:

___K = (ID, Type, Content, Version, Status, Source, Authority, Relations)___

where:
- ___ID___ – unique, persistent identity
- ___Type___ – category of engineering knowledge
- ___Content___ – canonical representation or reference to the original artefact
- ___Version___ – specific revision
- ___Status___ – lifecycle state
- ___Source___ – origin and provenance
- ___Authority___ – status and ownership of the knowledge
- ___Relations___ – explicit relationships with other entities
- ___Applicability___ – the system, component, version or context to which the knowledge applies

Additional metadata should include timestamps, authorship, applicable system or project, applicable version, approval information and integrity information where appropriate.

> [!IMPORTANT]
> An important design principle: 
> **an entity's identity should survive changes to its content. A new revision should normally retain its logical ID while receiving a new version identifier**.

# Knowledge entities, identifiers and relationships

The real value of KDSE OKF is not simply storing engineering knowledge. It is establishing relationships between knowledge entities.

Consider a simple example.

A mortgage application contains a business requirement:
_The application must calculate the monthly mortgage repayment using the agreed interest rate, loan amount and repayment term._

This requirement is related to:
1. A business rule defining the calculation.
2. An architecture component responsible for the calculation.
3. A calculation contract defining input and output conditions.
4. An implementation containing the calculation algorithm.
5. A test specification defining representative scenarios.
6. A verification oracle determining whether the observed results satisfy the expected behaviour.

These relationships form an engineering knowledge graph.

## Example: Requirement traceability

```text
REQ-001
Mortgage repayment requirement
    ↓
refined by: ARC-001
Mortgage calculation service
    ↓
specified by: CON-001
Calculation contract
    ↓
realised by: IMP-001
Implementation
    ↓
verified through: TST-001 → EVD-001
Test specification and verification evidence
    ↓
produces: EVD-001
Verification evidence
```

The example is deliberately simplified. In a real system, relationships would be many-to-many, and a test could verify multiple contracts or requirements.

## Relationship types

KDSE OKF should define a controlled vocabulary of relationship types.

For example, Relationship → Meaning:

- derives-from → Knowledge originates from another entity 
- refines → Provides a more detailed specification 
- depends-on → Requires another entity 
- implements → Realises an architectural or contractual definition 
- satisfies → Claims to fulfil a requirement 
- verifies → Provides verification of an entity 
- constrains → Restricts permissible implementation 
- supersedes → Replaces an earlier version or decision 
- contradicts → Identifies conflicting knowledge 
- justified-by → Provides supporting rationale or evidence 

These are proposed KDSE relationship semantics, not mandatory relationship types defined by the minimal OKF specification.

Relationships should be identifiable and versioned where their evolution matters.

This is important because an incorrect relationship can be just as damaging as incorrect information.

For example, an implementation may claim to satisfy a requirement without actually satisfying it. 
The knowledge model should record the claim without automatically treating it as verified truth.

> **A declared relationship is not proof that the relationship is valid**.

That distinction will be particularly important in subsequent KDSE verification activities.

# Versioning and Traceability

A knowledge model that does not support historical versions is insufficient for software engineering.

Software evolves. Requirements change, architectural decisions are superseded, contracts are extended and implementations are modified.

Consequently, the KDSE OKF model must preserve not only the current state of engineering knowledge but also its evolution.

I suggest distinguishing three concepts.

**1. Entity versioning**

Each modification to an entity creates a new immutable revision.
For example:

```text
REQ-001
 ├── v1.0 – Initial repayment requirement
 ├── v1.1 – Additional validation rules
 └── v2.0 – Revised repayment calculation rules
```

Previous revisions should remain accessible.
An approved version should not be silently overwritten by a later modification.

Git provides a practical mechanism for maintaining revision history, attribution and change tracking. 
Released engineering baselines should also preserve references to the exact knowledge revisions they contain.

**2. Knowledge baselines**

A baseline is a consistent, identifiable collection of knowledge entity versions representing an agreed engineering state.
For example:

```text
Baseline: RELEASE-1.0

REQ-001  v1.1
ARC-001  v1.0
CON-001  v1.2
ADR-001  v1.0
IMP-001  commit abc123
TST-001  v1.1
```

In a complete implementation, the baseline should also identify relevant configuration, dependencies and verification evidence.

This allows us to establish exactly which requirements, contracts and architectural decisions governed a particular implementation or release.

**3. Change impact and traceability**

When a requirement changes, the knowledge model should allow the engineering team to identify potentially affected entities.
For example:

```text
REQ-001 changed
    |
    +-- ARC-001
    |
    +-- CON-001
    |
    +-- IMP-001
    |
    +-- TST-001
    |
    +-- EVD-001
```

The impact analysis should distinguish between:
- Direct dependencies
- Indirect dependencies
- Potentially affected entities
- Confirmed affected entities
- Entities requiring re-verification

A relationship graph can identify possible impacts, but engineering judgement and verification are still required to establish actual impacts.

> [!IMPORTANT]
> **Traceability must be bidirectional.**

An engineer should be able to navigate:
- From a requirement to its implementation and verification evidence
- From an implementation element back to the requirements and contracts governing it
- From a test result back to the exact knowledge baseline against which it was evaluated

This becomes particularly important when applying RAM (Regression Analysis Model) to compare versions _n_ and _n+1_.

The two versions must be evaluated against identifiable and appropriate knowledge baselines. 
Otherwise, it becomes difficult to distinguish a genuine behavioural regression from an intentional requirement change.

# KDSE OKF support for AI

It's becomes particularly relevant to modern AI-assisted engineering.

AI agents can analyse source code, extract requirements from documents, identify dependencies, propose architectural changes, 
generate tests and identify inconsistencies.

However, they also introduce a significant engineering risk:

> [!WARNING]
> **An AI-generated interpretation can easily be mistaken for an authoritative engineering specification.**

For example, an AI agent analyses an existing mortgage application and identifies a repayment calculation.
It may conclude that:

- The interest rate is fixed
- The repayment term is expressed in months
- The repayment is rounded to two decimal places
- A particular rounding algorithm is used

These **observations may** accurately **describe the current implementation**. 
However, **they do not** necessarily **represent the approved business requirements**.

The implementation could contain defects, historical compromises or undocumented behaviour.

> The KDSE OKF knowledge model must therefore distinguish between knowledge that is authoritative and knowledge that is inferred, proposed or observed.

## Knowledge authority and status

I recommend to maintain three independent attributes:
1. **Epistemic status** – how the knowledge was established.
2. **Authority** – whether it has been formally authorised for engineering use.
3. **Lifecycle status** – its current state within the knowledge lifecycle.

For example:

| Dimension | Possible values |
| --- | --- |
| Epistemic status | Observed, inferred, verified |
| Authority | Approved, unapproved, rejected |
| Lifecycle status | Draft, active, superseded, retired |

These classifications should not be confused.

| Classification | Meaning | Authority |
| --- | --- | --- |
| **Approved** | Formally accepted engineering knowledge | Authoritative within its scope |
| **Established** | Verified fact supported by evidence | Evidentially established |
| **Observed** | Extracted from existing implementation or behaviour | Descriptive, not normative |
| **Inferred** | Derived through analysis or reasoning | Unconfirmed |
| **Proposed** | Suggested by an engineer or AI agent | Requires review |
| **Rejected** | Explicitly declined or invalidated | Not applicable as current authority |

An observed implementation behaviour may be verified as fact without being an approved business requirement.

Similarly, an approved requirement may subsequently become superseded, while an inferred proposal may eventually be reviewed and approved.

This separation is fundamental to preventing AI-generated interpretations from becoming authoritative requirements by default.

## AI-generated knowledge workflow

AI agents should operate through a controlled knowledge lifecycle.
```text
AI-assisted engineering knowledge workflow


Authoritative KDSE OKF knowledge
Approved requirements, contracts, architecture and decisions
    ↓
AI agent analysis
Retrieval, comparison, interpretation and impact analysis
    ↓
Candidate knowledge
Proposed requirements, discovered constraints and identified inconsistencies
    ↓
Engineering review and validation
Source verification, consistency checks and authorised approval
    ↓
Approved KDSE OKF knowledge
Versioned, traceable and available to subsequent KDSE activities
```

The critical principle is that AI agents can propose knowledge, but cannot independently promote their own proposals to authoritative engineering requirements.

Approval must be governed by an explicit authority policy.

This does not necessarily mean that every change requires manual approval. Organisations may define authorised automated approval 
for specific low-risk knowledge categories, provided the rules, evidence and accountability are explicit.

## AI agent access and permissions

KDSE OKF should also define what agents are allowed to do.

<pre><code>
| Operation                           | AI agent      |
| ----------------------------------- | ------------- |
| Read approved knowledge             | Allowed       |
| Analyse relationships               | Allowed       |
| Identify contradictions             | Allowed       |
| Extract implementation observations | Allowed       |
| Generate candidate requirements     | Allowed       |
| Propose knowledge modifications     | Allowed       |
| Change approved requirements        | Controlled    |
| Approve its own proposals           | Not permitted |
| Delete historical knowledge         | Not permitted |
</code></pre>

I propose a solution based on explicit permissions and capabilities rather than relying solely on instructions formulated in natural language.

An agent should receive the minimum access necessary for its assigned task.

Furthermore, every AI-generated contribution should retain provenance, including the agent or model identity, 
relevant input references, execution context, proposed changes and approval history.   

# Knowledge Consistency Model

A structured knowledge repository is useful only if its contents and relationships can be maintained consistently.

The KDSE OKF knowledge model should therefore support validation of:
- Entity structure and required metadata.
- Identifier uniqueness and reference resolution.
- Relationship validity.
- Contradictions between authoritative knowledge entities.
- Unresolved dependencies.
- Obsolete or superseded references.
- Applicability to the relevant software version and context.

This leads to an important observation.
KDSE OKF is not another stage of the software development lifecycle.

> KDSE OKF is a cross-cutting engineering capability that supports all lifecycle stages.

The same knowledge model should be available to requirements engineering, architecture, implementation, 
testing, mutation testing, RAM, regression analysis and release management.

<pre><code>	
KDSE activity             Contribution of KDSE OKF 
----------------------------------------------------------------
Requirements engineering  Canonical requirements and constraints 
Architecture and design   Components, relationships and decisions 
Implementation            Traceability between specifications and code 
Testing                   Test specifications and contractual expectations 
Mutation testing          Knowledge against which behavioural changes are evaluated 
RAM                       Baselines and knowledge for comparing versions 
Regression analysis       Traceability of changes, observations and decisions 
AI-assisted development   Controlled access to authoritative and candidate knowledge 
Release management        Identifiable and reproducible engineering baselines 
</code></pre>

It also provides a way to preserve engineering knowledge when software evolves, developers change, 
technologies are replaced or AI agents participate in development.

# Proposed KDSE OKF engineering principles

I suggest formalising the following principles as the initial foundation of KDSE OKF, ID - Principle - Description:

- OKF-P01 :	Explicit Knowledge	
  - Significant engineering knowledge must be explicitly represented.
- OKF-P02 :	Unique Identity
  - Every knowledge entity must have a persistent identifier.
- OKF-P03 :	Canonical Representation
  - Knowledge must follow consistent representation and metadata rules.
- OKF-P04 :	Explicit Relationships
  - Relationships between knowledge entities must be identifiable and traceable.
- OKF-P05 :	Provenance
  - The origin and history of knowledge must be preserved.
- OKF-P06 :	Version Integrity
  - Historical knowledge revisions must remain identifiable and recoverable.
- OKF-P07 :	Authority Separation
  - Approved, observed, inferred and proposed knowledge must remain distinguishable.
- OKF-P08 :	Bidirectional Traceability
  - Engineering relationships must support navigation in both directions.
- OKF-P09 :	Verifiable Claims
  - Claims of implementation or verification must be supported by appropriate evidence.
- OKF-P10 :	Controlled AI Participation
  - AI agents may analyse and propose knowledge but must respect defined authority and approval boundaries.
- OKF-P11 : Knowledge Consistency
  - Knowledge entities and their relationships must be subject to consistency validation. 
    Contradictions, unresolved dependencies and obsolete references must be identifiable rather than silently ignored.

These principles are particularly important in large and complex systems, where different teams 
may be responsible for maintaining separate parts of the knowledge base.

# KDSE and OKF should be technology-independent

The knowledge model should not depend on a particular product, database or document format.
It should be possible to implement it using:

- Git repositories and structured Markdown/YAML
- JSON or XML-based knowledge representations
- Relational databases
- Graph databases
- Document repositories
- Existing requirements-management and architecture tools

A practical initial implementation could use Git as the version-control and collaboration mechanism, 
with structured YAML or JSON metadata and Markdown for human-readable knowledge.

For example, a requirement might be represented as:
```text
id: REQ-001
type: requirement
title: Mortgage repayment calculation

version: 1.0
status: approved
authority: approved

source:
  type: business-requirement
  reference: BR-001

content:
  statement: >
    The application must calculate the monthly
    mortgage repayment using the agreed loan
    amount, interest rate and repayment term.

relations:
  - type: implemented-by
    target: IMP-001
  - type: verified-by
    target: TST-001

governance:
  owner: business-owner
  approved_by: authorised-engineer
```

This is illustrative rather than a proposed final schema.

The important aspect is that the same logical entity can be represented, validated, versioned and retrieved consistently by different tools.

A future KDSE OKF implementation could provide:
1. A canonical knowledge schema and validation rules
2. A repository and storage abstraction
3. A relationship and traceability engine
4. A version and baseline manager
5. A validation and consistency engine
6. An API for engineering tools and AI agents
7. An access-control and approval mechanism

# Knowledge Integrity

There is one aspect that deserves particular attention.

A knowledge repository can be complete, version-controlled and well-structured while still containing incorrect or contradictory information.

Therefore, we should not equate knowledge management with knowledge integrity.

> **Knowledge Integrity** is the degree to which engineering knowledge is identifiable, consistent, traceable, 
> appropriately authorised, supported by information about its origin, and valid within its specified scope and context.

This introduces several distinct verification questions:
- Is the entity structurally valid?
- Is its source identifiable?
- Is it appropriately authorised?
- Are its relationships valid?
- Does it contradict other authoritative knowledge?
- Is it applicable to the relevant software version?
- Are its claims supported by appropriate evidence?

This is where OKF begins to connect naturally with the subsequent parts of KDSE.

It also provides an important foundation for AI governance: an AI agent should not merely retrieve information; 
it should be able to distinguish the authority, context and evidential status of that information.

---

# Take aways

Engineering knowledge must be treated as a first-class, structured and governed engineering asset rather than 
as a collection of independent documents and implementation artefacts.

The Open Knowledge Format provides a portable representation of this knowledge. The proposed KDSE OKF Engineering Knowledge Model 
builds upon that foundation by connecting requirements, architecture, contracts, decisions, implementation and verification evidence throughout the software lifecycle.

By explicitly separating authoritative knowledge from observations, inferences and proposals, the model enables human engineers 
and AI agents to collaborate against a shared engineering context without allowing generated interpretations to become authoritative requirements by default.

KDSE OKF provides the knowledge representation foundation; the KDSE Engineering Knowledge Model provides the engineering semantics 
and governance needed to use that knowledge throughout the software lifecycle.

The KDSE OKF specification continues to evolve. Its latest developments and tools can be followed through the official specification and the OKF tools ecosystem.

_...to be continued..._

---

# See also

- [Knowledge-Driven Software Engineering (KDSE) - Part 1: A Unified Engineering Methodology](./KDSE_Part_1.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)

## External OKF references

- [OKF Ecosystem Tools](https://okf.md/tools/) 
- [Introducing OKF v0.3 – Google Cloud](https://cloud.google.com/blog/products/data-analytics/introducing-okf-v0-3) 
- [OKF specification](https://okf.md/spec/)