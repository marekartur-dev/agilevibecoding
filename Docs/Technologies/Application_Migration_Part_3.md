# Application Migration - Part 3: Controlled Software Modernisation

_An engineering methodology for modernising legacy applications with the support of artificial intelligence._

<img src="./../Images/NET_Migration_Legacy_to_Modern.png" 
     alt="NET migration with AI" 
     width="800" style="float: right; margin-left: 10px;">

_In the context of application migration at Part 1 and 2 of Application Migration, our work has primarily focused on_ 
_transitioning legacy .NET Framework WinForms solutions_ 
_to a modern .NET environment and Blazor technology—both with and without the use of artificial intelligence._

_In this section, we will examine a broader methodology for software updating and migration,_ 
_centered on the controlled modernisation of various legacy applications._

_In particular, we would distinguish between migration acceptance and production readiness._ 
_A migrated application can pass functional tests without yet being safe or operationally ready for production._

## Beyond Migration: From Functional Equivalence to Production Readiness

Let's focus on three complementary engineering dimensions:  
1. **Functional equivalence** – RAM, behavioural comparison, test oracles and regression detection.
2. **Security verification** – authentication, authorisation, negative testing, data isolation and threat modelling.
3. **Operational verification** – deployment, configuration, observability, resilience, rollback and production acceptance.

> [!IMPORTANT]
> Successful migration is not the same as production readiness. 
> Functional equivalence demonstrates that an application preserves its intended behaviour. 
> Security verification establishes that it protects its users and data. 
> Operational verification establishes that it can be deployed, monitored, maintained and recovered safely.

## 1. Introduction

Software modernisation is often treated primarily as a technology migration exercise: 
replacing an outdated framework, programming language, application architecture or user interface with a contemporary alternative.

However, successfully translating an existing application into a modern technology stack does not necessarily mean 
that the resulting software is correct, secure or ready for production.

A migrated application may compile successfully, pass its functional tests and demonstrate behaviour equivalent to its predecessor, 
yet still contain security vulnerabilities, configuration weaknesses, deployment problems or operational limitations.

This distinction becomes particularly important when artificial intelligence (AI) is introduced into the migration process.

AI-assisted development can significantly accelerate code analysis, dependency identification, architectural transformation, 
code generation and test creation. However, generating code that compiles and passes selected tests does not establish 
that the resulting application is suitable for production.

A controlled modernisation process must therefore distinguish between two fundamentally different engineering decisions:

- **Migration acceptance**: Has the application been migrated successfully, preserving its required functionality and satisfying the agreed migration scope?
- **Production readiness**: Is the migrated application sufficiently secure, resilient, observable, maintainable and operationally controlled for its intended deployment context?

These decisions are related, but they are not interchangeable.

This article proposes a broader engineering methodology for controlled software modernisation, 
supported by AI but governed by measurable verification criteria, documented evidence and explicit acceptance decisions.

These dimensions provide the verification foundation for two distinct acceptance decisions and a further concept: contextual production readiness.

The objective is not simply to establish whether an application has been migrated successfully, but whether it can be trusted and operated safely within a defined environment and operational scope.

## 2. The three dimensions of controlled modernisation

The proposed methodology considers software modernisation as a multi-dimensional verification process rather than simply a source-code transformation.

Each dimension addresses a different category of engineering risk.

### 2.1 Functional equivalence – does the migrated application behave correctly?

The first dimension concerns the preservation of intended application behaviour.

When replacing a legacy application, the modern implementation should preserve the relevant business rules, calculations, workflows, data transformations and externally observable behaviour.

However, identical source code, internal architecture or implementation details are neither expected nor necessarily desirable.

A modern implementation may use different technologies, architectural patterns, database access strategies or communication mechanisms while still preserving the required business behaviour.

This is where the Regression Analysis Model (RAM), differential testing and behavioural comparison become relevant.

The essential principle is to compare observable outcomes rather than implementation details.

A simplified representation is:

___Pₙ : D → B___  
___Pₙ₊₁ : D → B___

where:  

- **Pₙ** represents the original application.
- **Pₙ₊₁** represents the migrated application.
- **D** represents the defined input and execution domain.
- **B** represents the observable behavioural outcomes.

For equivalent inputs and sufficiently controlled execution conditions, the two implementations should produce 
equivalent outcomes according to an explicitly defined comparison contract.

The comparison process can be expressed as:

___C(Bₙ, Bₙ₊₁) → {Equivalent, Different, Inconclusive}___

An important consideration is that not every observable difference represents a regression.

For example, timestamps, correlation identifiers, temporary filenames, object addresses and infrastructure-specific metadata may legitimately differ.

Conversely, differences in financial calculations, authorisation decisions, transaction outcomes or persisted business data may indicate significant defects.

Consequently, the comparison mechanism requires an explicit test oracle defining:

- Which outputs are significant.
- Which differences are acceptable.
- Which values require exact comparison.
- Which values require normalisation or tolerance.
- Which conditions should produce an inconclusive result.

RAM provides a structured engineering approach to test selection, execution, observation, oracle evaluation and regression decisions.

It also helps distinguish between two independent quality concerns:

- Application test effectiveness: whether the tests exercise the relevant application behaviour.
- Oracle effectiveness: whether the comparison mechanism correctly identifies meaningful differences.

This distinction is particularly important when AI generates both migrated code and its associated tests. 
A test suite generated from the same incomplete assumptions as the implementation may provide misleading confidence.

> [!IMPORTANT]
> **Functional equivalence is therefore a necessary migration acceptance criterion, but it is not sufficient evidence of production readiness.**

### 2.2 Security verification – can the application be trusted?

The second dimension addresses security properties that cannot be established through functional equivalence alone.

A migrated application may reproduce every expected business workflow while introducing vulnerabilities 
through changes in authentication, authorisation, session management, data access or infrastructure configuration.

This risk is particularly relevant when moving from older desktop or server applications to web-based, cloud-hosted or distributed architectures.

For example, migrating a Windows Forms application to Blazor may introduce entirely new security boundaries:

- Browser-to-server communication.
- User authentication and session management.
- Role-based or policy-based authorisation.
- Multi-user data isolation.
- API endpoint protection.
- Cross-site request and input validation concerns.
- Cloud identity and secret management.

A legacy application may have relied on operating-system authentication or a trusted internal network. 
Its modern replacement cannot automatically inherit those security assumptions.

The migration process must explicitly identify and verify the new security model.

The following areas should be considered.

**Authentication**

> Verify that user identities are established through the intended authentication mechanism.

Tests should cover successful authentication, invalid credentials, expired sessions, logout, 
token expiration and other relevant identity lifecycle scenarios.

**Authorisation**

> Authentication establishes who the user is; authorisation determines what that user is permitted to do.

Every protected operation should be evaluated against the applicable security policy.

Testing should include:

- Unauthorised users attempting protected operations.
- Authenticated users attempting operations outside their permissions.
- Direct access to protected URLs and API endpoints.
- Privilege escalation attempts.
- Administrative operations performed by ordinary users.

**Negative security testing**

Security verification must not be restricted to successful workflows.
It should deliberately test conditions that must fail.

Examples include:

- Invalid or manipulated identifiers.
- Missing or expired authentication tokens.
- Requests containing unexpected input.
- Attempts to access restricted resources.
- Attempts to bypass application-level validation.
- Invalid state transitions.

> A successful rejection is an expected security outcome, not an application failure.

**Data isolation**

> Applications supporting multiple users, customers or organisations must demonstrate 
> that one security context cannot access another context's protected information.

This must be verified at the relevant application and data-access boundaries, rather than relying exclusively on user-interface restrictions.

**Threat modelling**

A structured threat assessment should identify:

- Assets requiring protection.
- Trust boundaries.
- Entry points.
- Potential attackers and misuse scenarios.
- Relevant threats and vulnerabilities.
- Existing and required security controls.

Threat modelling should be performed early enough to influence architectural decisions, 
rather than being treated as a final pre-release checklist.

Security verification should also consider dependency vulnerabilities, secure configuration, 
encryption, sensitive-data handling and appropriate security logging.

An important distinction must be maintained between security requirements necessary to accept the migration 
and the wider security assurance necessary for production operation.

For example, if an old desktop application is transformed into a multi-user web application, 
preserving the original business functionality while losing its user-access restrictions cannot constitute successful migration acceptance.

The new security boundaries are part of the migration scope itself.

However, additional production security requirements, such as penetration testing, vulnerability management, 
security monitoring and incident response procedures, may require further evidence before a particular production deployment is authorised.

> [!IMPORTANT]
> **A functionally equivalent application is not necessarily a secure application.**

### 2.3 Operational verification – can the application run reliably?

The third dimension concerns the operational characteristics of the migrated application.

A system may behave correctly during development and testing but fail when deployed into a production environment 
with different configuration, identity permissions, network restrictions, resource limits or external dependencies.

Operational verification therefore evaluates the application as a deployable and maintainable system, not merely as an executable software component.

The following areas are particularly important.

**Deployment verification**

Establish that the application can be built, packaged and deployed through a controlled and repeatable process.

Verification should include:

- Reproducible builds.
- Dependency and runtime compatibility.
- Container or deployment package validation.
- Health checks.
- Database migration procedures.
- Infrastructure compatibility.
- Deployment automation.

A successful deployment command does not necessarily demonstrate a successful application deployment.

The application must also start correctly, initialise its dependencies and demonstrate that its essential services are available.

**Configuration management**

> Production configuration must be explicitly verified.

This includes:

- Environment-specific settings.
- Connection strings.
- Identity and access permissions.
- Secrets and certificates.
- External service endpoints.
- Feature flags.
- Storage and messaging configuration.

A migrated application should not silently depend on developer-machine settings, local files or development credentials.

Configuration validation should identify missing, invalid or inconsistent values before they cause operational failures.

**Observability**

> A production application must provide sufficient information to understand its internal state and diagnose problems.

This requires appropriate:

- Structured logging.
- Metrics.
- Distributed tracing.
- Health and readiness checks.
- Error reporting.
- Dependency monitoring.
- Security auditing.

Logging alone is not sufficient. 
For distributed applications, correlation and trace information should allow engineers to follow a transaction across service boundaries.

**Resilience and failure handling**

> The migrated application must be evaluated under conditions that go beyond normal execution.

Examples include:

- Database unavailability.
- External API timeouts.
- Network interruptions.
- Service restarts.
- Invalid or incomplete responses.
- Resource exhaustion.
- Concurrent operations.
- Message delivery failures.

The objective is to establish whether the application fails safely, recovers appropriately and preserves data integrity.

Retry policies, timeouts, circuit breakers, idempotency and transaction boundaries should be verified where applicable.

**Rollback and recovery**

> A production deployment process must include a realistic recovery strategy.

This may involve:

- Returning to a previous application version.
- Restoring compatible configuration.
- Reversing or managing database schema changes.
- Recovering from unsuccessful deployments.
- Preserving data integrity during recovery.

Rollback cannot simply be assumed to be possible.

For example, a database migration that removes or irreversibly transforms data may prevent a straightforward return to the previous application version.

Consequently, application and database deployment strategies must be considered together.

**Operational acceptance**

> Operational verification should culminate in evidence that the application can be deployed, 
> monitored, maintained and recovered within its intended production environment.

> [!IMPORTANT]
> **Operational correctness is not established by a successful local demonstration or a passing functional test suite.**

Production readiness requires evidence from an appropriately representative deployment environment.

## 3. Migration acceptance versus production readiness

> The distinction between migration acceptance and production readiness is central to the proposed methodology.

These decisions answer different questions and should therefore have separate acceptance criteria.

| Dimension | Migration acceptance | Production readiness |
|---|---|---|
| Functional equivalence | Required behaviour preserved | Critical production workflows validated |
| Test oracles | Comparison contracts validated | Relevant regression controls established |
| Security | Required security behaviour implemented and verified | Production security assurance requirements satisfied |
| Deployment | Application can be built and deployed in the target architecture | Production deployment process verified |
| Configuration | Required configuration identified and validated | Production configuration and secrets controlled |
| Observability | Essential diagnostics available | Monitoring, alerting and tracing operational |
| Resilience | Relevant application failure handling implemented | Recovery and resilience objectives demonstrated |
| Rollback | Migration limitations identified | Recovery and rollback procedures tested |

Migration acceptance establishes that the agreed migration objectives have been achieved.

Production readiness establishes that the application is suitable for controlled release and operation.

These decisions should be recorded separately.

A useful acceptance model is:

**MA = F_A  ∧  S_M  ∧  M_C** 

where:  
**MA** = Migration Acceptance.  
**F_A** = Functional acceptance.  
**S_M** = Security requirements within the migration scope.  
**M_C** = Migration scope and architectural compliance.

Similarly:

**PR(A) = MA  ∧  S_P(A)  ∧  O_P(A)**

where:  
**PR(A)** = Production readiness for deployment context (A).  
**S_P(A)** = Production security requirements for that context.  
**O_P(A)** = Operational requirements for that context.

These expressions represent logical acceptance conditions, not numerical scores.

They also establish an important principle: satisfying the migration acceptance criteria does not automatically satisfy production readiness criteria.

A functionally equivalent application that allows unauthorised access to customer records cannot be accepted for a deployment requiring those records to remain protected.

> [!IMPORTANT]
> Similarly, a secure and functionally correct application that cannot be reliably deployed or recovered is not production-ready.

## 4. Contextual Production Readiness (CPR)

One of the most important extensions to the methodology is recognising that production readiness is not an absolute property of an application.

It is a property of an application evaluated against a defined deployment and operational context.

Consider two deployments of the same migrated application.

The first is an internal pilot, with a limited number of authorised users, synthetic or appropriately protected test data, restricted network access and direct operational supervision.

The second is an unrestricted production deployment, serving external customers, processing sensitive information and depending on multiple external services.

The software may be identical, but the operational risks, exposure and required assurance are different.

Consequently, a single universal production-readiness decision would be misleading.

### 4.1 Defining the deployment context

The proposed Contextual Production Readiness model introduces an explicit deployment context:

___A = (E,U,D,X,O,R)___

where:  
___E___ = Environment and infrastructure.  
___U___ = User population and access model.  
___D___ = Data classification and sensitivity.  
___X___ = External dependencies and integration boundaries.  
___O___ = Operational requirements and service expectations.  
___R___ = Risk profile and applicable controls.

These parameters describe the conditions under which the application is intended to operate.

For example, a deployment context might specify:
- Cloud-hosted Azure Container Apps environment.
- Internal employees with Entra ID authentication.
- Personal and financial information.
- External email and document-storage services.
- Defined availability and recovery objectives.
- Restricted administrative access and monitored security events.

Another deployment context may use the same application but introduce external customer access, 
higher availability requirements and additional regulatory or contractual obligations.

The required verification evidence will consequently differ.

### 4.2 Readiness is relative to the intended deployment

The contextual readiness decision can be expressed as:

**PR(P, A, E_v)**

where:  
**P** = The application and release version.  
**A** = The intended deployment context.  
**E_v** = The available verification evidence.

The decision is therefore based on three elements:
1. What software version is being evaluated?
2. Where and under what conditions will it operate?
3. What evidence demonstrates that the relevant requirements have been satisfied?

This prevents the ambiguous statement that an application is simply production-ready without specifying what production means.

For example:
- Ready for an internal pilot.
- Ready for limited production deployment.
- Ready for unrestricted production deployment.

These are different acceptance decisions and should be recorded as such.

### 4.3 Proposed deployment readiness levels

To make contextual readiness easier to communicate, lets propose introducing four illustrative deployment levels.

| Level | Description | Typical conditions |
|---|---|---|
| L0 – Engineering | Development and verification environment | Controlled engineering access |
| L1 – Pilot | Restricted operational pilot | Limited users, controlled exposure and supervision |
| L2 – Limited production | Defined production scope | Approved users, data, services and operational controls |
| L3 – General production | Full intended production operation | Complete production assurance and operational acceptance |

These levels are not intended to represent a universal industry standard or a substitute for risk assessment.

They provide a practical vocabulary for expressing the intended deployment scope.

Progression between levels requires an explicit assessment against the requirements of the next deployment context.

For example, passing L1 acceptance does not automatically authorise L2 deployment.

An internal pilot may use synthetic data and restricted access. 
A limited production deployment involving real customer information introduces additional security, 
privacy, monitoring and recovery requirements.

The readiness decision must be reassessed accordingly.

### 4.4 Readiness profiles and conditional acceptance

Not every application requires the same operational characteristics.

A small internal reporting tool and a financial transaction platform should not be assessed 
against identical availability, resilience and security expectations.

The methodology should therefore support deployment-specific readiness profiles.

A readiness profile defines the mandatory requirements for a particular application and deployment context.

It may include:
- Required authentication and authorisation controls.
- Data classification and protection requirements.
- Acceptable availability and recovery objectives.
- Monitoring and alerting requirements.
- Backup and restoration requirements.
- Deployment and rollback constraints.
- Incident management and support arrangements.
- Regulatory and contractual obligations.

The profile must be established before final acceptance testing, rather than retrospectively adjusted to accommodate failed verification.

Some requirements may permit formally approved exceptions or compensating controls.

However, exceptions must be documented, justified, assigned to an accountable risk owner and given an appropriate review or expiry date.

A failed mandatory security control cannot simply be offset by a high functional test score.

The methodology therefore treats mandatory acceptance criteria as gates rather than allowing unrelated strengths to compensate for critical weaknesses.

### 4.5 Readiness is not permanent

Another important consequence of contextual readiness is that an acceptance decision is time and version dependent.

An application accepted for production today may cease to satisfy its readiness profile following:
- A new software release.
- A significant infrastructure change.
- A change in authentication or authorisation.
- Introduction of a new external dependency.
- A change in data sensitivity.
- Discovery of a significant vulnerability.
- Changes to operational or regulatory requirements.

Consequently, production readiness should be reassessed whenever material changes affect the assumptions or evidence supporting the original decision.

This makes contextual readiness part of the continuing software lifecycle rather than a one-time migration milestone.

> [!IMPORTANT]
> **Production readiness is not simply a property of the software.**
> **It is a justified acceptance decision concerning a particular software version, deployment context and body of verification evidence.**

## 5. A common verification evidence model

For the three engineering dimensions to operate as a coherent methodology, they should share a common evidence model.

Without this, functional, security and operational verification may produce disconnected reports that are difficult to compare, audit or use for acceptance decisions.

I propose that every significant verification activity produces a structured evidence record.

A conceptual representation is:

**V = (ID,D,R,T,X,O,S,E)**

where:  
**ID** = Unique verification identifier.  
**D** = Engineering dimension.  
**R** = Requirement being verified.  
**T** = Verification method or test.  
**X** = Execution conditions.  
**O** = Observed outcome.  
**S** = Verification status.  
**E** = Supporting evidence.

The status should support at least:
- Pass.
- Fail.
- Inconclusive.
- Not executed.
- Not applicable, with justification.

For example:

| Field | Example |
|-------|---------|
| ID    | SEC-014 |
| Dimension | Security |
| Requirement | Users cannot access another customer's records |
| Verification | Cross-user data-isolation test |
| Execution conditions | Two authenticated customer accounts |
| Expected outcome | Access denied or no protected data disclosed |
| Observed outcome | Access denied |
| Status | Pass |
| Evidence | Test results and security audit log |

The same structure can be applied to functional comparisons and operational verification.
A functional record might reference a RAM test and its comparison oracle.
An operational record might reference a deployment exercise, configuration validation or recovery test.

The resulting evidence should be linked to:
- The migration requirement.
- The application version.
- The deployment context.
- The test or verification specification.
- The execution environment.
- The resulting finding or acceptance decision.

This provides traceability from the original migration requirements through implementation and verification to final release approval.

### Findings and risk management

A failed or inconclusive verification activity should produce a finding where appropriate.

A finding should identify:
- The affected requirement.
- The observed deviation.
- The potential impact.
- The severity and associated risk.
- The responsible owner.
- The required corrective action.
- The resolution evidence.

Not every finding necessarily prevents deployment.
However, mandatory acceptance criteria must be satisfied, and any permitted residual risk must be explicitly accepted by an authorised person.

> The distinction between a technical test result and an organisational risk-acceptance decision is important.

An engineering team can demonstrate that a control is missing. It should not silently decide that the associated business risk is acceptable.

## 6. AI-assisted modernisation: acceleration without transferring responsibility

Artificial intelligence can contribute throughout the modernisation lifecycle. 
However, its role should be defined as engineering assistance rather than independent acceptance authority.

AI can support:

- Legacy source-code analysis.
- Dependency and compatibility discovery.
- Identification of business rules.
- Architectural assessment.
- Migration specification generation.
- Code transformation.
- Test-case generation.
- Test-oracle development assistance.
- Security review and threat identification.
- Infrastructure and configuration analysis.
- Documentation and operational procedure generation.

A structured AI-assisted workflow could follow this sequence:

1. Discover and analyse the existing application.
2. Establish the migration scope and behavioural baseline.
3. Generate a migration specification.
4. Produce the modern implementation.
5. Verify functional equivalence using RAM and appropriate test oracles.
6. Perform security verification.
7. Perform operational verification.
8. Evaluate migration acceptance.
9. Evaluate production readiness.
10. Approve, reject or defer the production release.

An important control is the separation of evidence generation from evidence acceptance.

AI-generated tests, migration specifications and security assessments can provide valuable evidence, 
but they must be reviewed against independently established requirements and acceptance criteria.

Otherwise, the same incorrect assumptions may be propagated through the implementation, tests and verification process.

The engineering team remains responsible for determining whether the evidence is sufficient and whether the residual risks are acceptable.

For example, if AI misunderstands a legacy application's authorisation rules, it might reproduce 
that misunderstanding in the migrated code and generate tests that confirm the same incorrect behaviour.

A passing test suite would then provide false confidence.

The methodology should therefore distinguish between:

**Evidence generation**: AI and engineering tools assist in producing test results, comparisons, security assessments and operational reports.  

**Evidence validation**: Independent checks establish whether the evidence is complete, relevant, reliable and consistent with the approved requirements.  

**Acceptance authority**: An accountable engineering or organisational authority makes the final migration and production acceptance decisions.

AI may assist with all three activities, but it should not independently authorise production release.

## 7. An integrated engineering and acceptance model

The complete methodology can now be represented through three verification dimensions, a common evidence model and two separate acceptance decisions.

| Component | Main responsibility | Output |
|---|---|---|
| Functional verification | Behavioural correctness | RAM and regression evidence |
| Security verification | Security properties and controls | Security assurance evidence |
| Operational verification | Deployment and operational suitability | Operational assurance evidence |
| Evidence management | Traceability and validation | Consolidated verification record |
| Migration acceptance | Achievement of migration objectives | Migration acceptance decision |
| Contextual readiness | Suitability for intended deployment | Deployment-specific readiness decision | 

The three dimensions can be treated as complementary verification streams operating throughout the migration lifecycle.

| Engineering dimension | Primary question | Main verification mechanisms | Expected outcome |
|---|---|---|---|
| Functional | Does it preserve intended behaviour? | RAM, differential testing, test oracles, regression analysis | Functional equivalence evidence |
| Security | Does it enforce the required security properties? | Threat modelling, negative testing, access-control testing, data-isolation testing | Security assurance evidence |
| Operational | Can it be deployed and operated reliably? | Deployment testing, configuration validation, observability, resilience and recovery testing | Operational readiness evidence |

The dimensions should not be treated as completely independent activities.

For example, a change to authentication may affect both functional behaviour and security. 
A database migration may affect functional equivalence, data protection and operational recovery.

Therefore, verification results should be linked to the same migration requirements, architectural decisions and release version.

Each finding should have an identifiable status, severity, evidence source and resolution decision.

The overall process should support at least three outcomes:
- **Accepted**: The relevant acceptance criteria have been satisfied.
- **Rejected**: One or more mandatory criteria have failed.
- **Inconclusive**: Available evidence is insufficient to make a reliable decision.

An inconclusive result must not automatically be interpreted as acceptance.
Similarly, a conditional acceptance must identify its limitations, approved scope and outstanding obligations.

The overall decision process can be represented as:
```
Legacy Application 
     ↓
Modernisation 
     ↓
Three-Dimensional Verification
     ↓
Migration Acceptance
     ↓
Context Definition and Production Assurance
     ↓
Contextual Production Readiness
```

This model allows migration acceptance to be achieved independently of unrestricted production approval.

It also supports controlled deployment progression, with additional evidence required whenever the intended operational scope increases.

## 8. The proposed methodology – conceptual architecture

Let's do a clear visual identity. 
The three dimensions should be represented as parallel engineering assurance streams, rather than as three sequential development phases.

![NET Controlled Software Modernisation](../Images/NET_Controlled_Software_Modernisation.png)

## 9. Review of selected key engineering topics

There are several points we would particularly emphasise before treating this as a formal methodology.

### A. RAM should remain a component, not the entire methodology.

Our RAM already addresses behavioural equivalence, test selection, execution, observation, oracles and regression decisions. 
It should become the foundation of the functional verification dimension.

We should not unnecessarily redefine RAM to cover security and operations. 
Those domains require different verification mechanisms and evidence.

### B. Migration acceptance should not imply that security can be postponed.

There is an important nuance here. Some security requirements are part of the migration acceptance criteria, 
particularly where the migration changes the application's security boundaries.

For example, a desktop application migrated to a multi-user web application cannot be accepted as a successful migration 
if its essential user-access restrictions have disappeared.

The distinction is between satisfying the security requirements of the migration and achieving the wider production security assurance required for release.

### C. Operational readiness needs objective evidence.

For example:

| Area | Example acceptance evidence |
|------|----------------------------|
| Deployment | Successful repeatable deployment |
| Configuration | Validated environment-specific configuration |
| Observability | Logs, metrics, traces and alerts verified |
| Resilience | Controlled dependency-failure tests |
| Recovery | Successful rollback or recovery exercise |
| Data integrity | Verified database migration and recovery strategy |

### D. AI-generated evidence needs independent validation.

This is particularly important. If AI generates the implementation, tests and expected results using the same assumptions, 
the verification process risks becoming circular.

An independent requirements baseline, explicit test contracts and human engineering review help reduce that risk.

### Deployment Context

The most important addition is the distinction between an application's intrinsic characteristics and its deployment context.

![NET Contextual Production Readiness](../Images/NET_Contextual_Production_Readiness.png)

We should make three further distinctions explicit when we turn this into an engineering specification.

**1. Verification versus validation**

- Verification: Have we implemented the specified requirements correctly?
- Validation: Does the resulting application satisfy the actual needs and intended use of its users and organisation?

RAM is primarily concerned with behavioural verification against a defined comparison contract. The wider methodology must also consider whether the migration specification itself is correct and complete.

**2. Readiness versus risk acceptance**

A technical assessment identifies risks and evaluates controls. An authorised person or organisation decides whether residual risks are acceptable.

These must not be confused. A system should not receive an automatic readiness approval simply because someone has assigned a low numerical risk score.

**3. Readiness levels versus mandatory gates**

L0 is an engineering environment. L1, L2 and L3 should not become arbitrary quality scores. 
Each level needs explicit mandatory requirements. 
A critical security failure cannot be compensated for by excellent performance, test coverage or deployment automation.

### Formal Specification

We would now develop a formal specification around the following structure:

| Specification | Proposed content |
|---------------|----------------|
| CMS-01 | Scope, terminology and engineering principles |
| CMS-02 | Migration baseline and requirements specification |
| CMS-03 | Functional verification – integration with RAM |
| CMS-04 | Security verification and threat assessment |
| CMS-05 | Operational verification and recovery |
| CMS-06 | Common verification evidence model |
| CMS-07 | Migration acceptance criteria |
| CMS-08 | Contextual Production Readiness model |
| CMS-09 | AI governance and independent evidence validation |
| CMS-10 | Release decision algorithm and audit artefacts |

Let's retain **Controlled Software Modernisation (CSM)** as the methodology's name, **RAM** as its functional verification component, 
and **Contextual Production Readiness (CPR)** as its deployment acceptance model.

This gives us three clearly identifiable engineering concepts without conflating their responsibilities.

## 10. Conclusion

Software modernisation should not be measured exclusively by whether an application successfully migrates from one technology platform to another.

A modernised application must preserve its intended behaviour, enforce the required security properties and demonstrate that it can be operated reliably.

The proposed methodology therefore establishes three complementary engineering dimensions:
- Functional equivalence establishes behavioural correctness and detects regressions.
- Security verification establishes confidence in identity, authorisation, data protection and security boundaries.
- Operational verification establishes confidence in deployment, configuration, observability, resilience and recovery.

These dimensions provide the foundation for two distinct decisions: migration acceptance and production readiness.

The introduction of Contextual Production Readiness adds an important further distinction.

Production readiness must be evaluated against a defined application version, deployment environment, user population, data classification, operational requirements and risk profile.

An application may therefore be suitable for a controlled pilot without yet being suitable for unrestricted production operation.

This is not a weakness in the methodology. It is a more accurate representation of engineering reality.

Artificial intelligence offers substantial opportunities to accelerate the modernisation process, but it does not eliminate the need for independent verification, explicit acceptance criteria, traceable evidence or engineering accountability.

Ultimately, the objective is not simply to migrate legacy software faster.

It is to modernise software in a controlled, measurable and auditable manner, with sufficient evidence to demonstrate not only that the new application works, but also that it can be trusted and operated safely within its intended environment.

> [!IMPORTANT]
> **Migration demonstrates transformation.**   
> **Functional verification demonstrates behavioural confidence.**  
> **Security verification demonstrates protection. Operational verification demonstrates controllability.**  
> **Contextual acceptance demonstrates readiness.**

---

## See also

- [Application Migration - Part 1](https://www.linkedin.com/pulse/application-migration-part-1-migrating-legacy-net-framework-kubis-ht8se/)
- [Application Migration - Part 2](https://www.linkedin.com/pulse/application-migration-part-2-ai-assisted-worth-marek-kubis-7g0ae/)

- [Underestimated and Annoying, or the "Dirty Dozen" of Programmers – Part 1: The Problem Space](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-marek-kubis-mcfxe/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 2: AI-Generated Software](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-2-marek-kubis-tqkme/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 3: Organizational Problems](https://lnkd.in/eRmy3MGY)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 4: Human Problems](https://lnkd.in/eqJn_kgY)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 5: Process Problems](https://lnkd.in/edhGU4fe)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 6: Architecture Problems](https://lnkd.in/ePfkGgnt)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 7: Validation Problems](https://lnkd.in/eVaRm2bg)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 8: Economic Problems](https://lnkd.in/e2qm_Aay)
 
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)