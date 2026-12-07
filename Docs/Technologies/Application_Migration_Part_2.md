# Application Migration - Part 2: AI-assisted migration – is it worth it?

_AI-assisted .NET application migration_

<img src="./../Images/NET_migration_with_AI_wer_2.png" 
     alt="NET migration with AI" 
     width="800" style="float: right; margin-left: 10px;">

_In Part 1, we explored migrating a legacy .NET Framework WinForms application to modern .NET and Blazor._

_In Part 2, we continue exploring legacy application migration in the context of AI-written code._

## A few questions to determine the best migration strategy

The precise approach depends considerably on the architecture and age of the existing WinForms application.

It's worth establishing some key details before proposing an implementation plan:

1. What .NET Framework version does the application currently use?  
   - [ ] .NET Framework 2.0–3.5  
   - [ ] .NET Framework 4.0–4.6  
   - [x] .NET Framework 4.7–4.7.2  
   - [ ] .NET Framework 4.8  
   - [ ] Not sure  

2. What programming language is used?  
   - [x] C#  
   - [ ] VB.NET  
   - [ ] Mixed C# and VB.NET  

3. What database does it use?  
   - [x] SQL Server  
   - [ ] Oracle  
   - [ ] MS Access  
   - [ ] Other / multiple databases  

4. Approximately how large is the application?  
   - [ ] Small – fewer than 20 forms  
   - [x] Medium – 20–50 forms  
   - [ ] Large – 50–150 forms  
   - [ ] Very large – more than 150 forms  

5. Where is the business logic currently located?  
   - [x] Mostly inside WinForms forms  
   - [ ] Partially separated into class libraries  
   - [ ] Already separated into business and data layers  

6. What is your intended target?  
   - [x] Blazor Web App – Interactive Server  
   - [ ] Blazor Web App – Interactive WebAssembly  
   - [ ] ASP.NET Core Razor Pages  
   - [ ] Not decided – need architectural recommendation  

Additional information (optional)  
[ _text box_ ]

Ideally, we would design the process so that the existing application continues working throughout the migration, 
without unnecessarily rewriting proven business functionality.

## A. What can AI realistically automate?

AI can substantially reduce the effort involved in this migration, especially when dealing with repetitive WinForms code.

However, there are two fundamentally different AI-assisted activities:
1. **AI-assisted .NET upgrading**: converting existing projects and libraries to modern .NET.
2. **AI-assisted application transformation**: understanding WinForms functionality and implementing equivalent Blazor components.

The first is now supported by dedicated Microsoft tooling. The second requires a more carefully designed AI-assisted engineering workflow.

| Migration activity | AI suitability | Expected benefit |
|---|---|---|
| Analyse project dependencies | Very high | Significant |
| Identify obsolete APIs | Very high | Significant |
| Convert project files | Very high | Significant |
| Upgrade NuGet packages | High | Significant |
| Replace obsolete APIs | High | Significant|
| Extract business logic | High | Significant with verification |
| Identify SQL embedded in forms | Very high | Significant |
| Generate DTOs and interfaces | Very high | Significant |
| Convert forms into Razor components | High | Significant, with review |
| Translate event handlers | High | Significant, with review |
| Reproduce complex UI layouts | Medium | Requires visual validation |
| Migrate reporting | Medium–low | Depends on reporting technology |
| Reproduce hardware integrations | Low–medium | Requires specialist knowledge |
| Validate business equivalence | Medium | Requires independent test oracles |
| Guarantee correctness through AI alone | No | Requires independent engineering verification |

The particularly interesting opportunity is extracting business functionality from legacy forms.

AI can analyse an event handler, identify the business rules, propose an application service, 
generate unit tests and then create a corresponding Blazor component.

This is a much more valuable use of AI than simply asking it to rewrite a .cs file.

## B. Which AI tools would I use?

--- 

### GitHub Copilot – Modernisation Agent

___Primary tool for .NET upgrading___

We would use this first for the .NET Framework 4.8 to .NET 10 upgrade.

The GitHub Copilot modernisation agent provides a dedicated ___assessment → planning → execution___ workflow.

It can analyse the dependency graph, identify incompatibilities, modify project files and validate builds.

It is important to distinguish the modernisation agent from a general-purpose coding assistant. 
It provides a structured upgrade workflow rather than simply generating code from individual instructions.

One qualification: Microsoft's documented WinForms modernization workflow has limitations for VB.NET projects. 
For solutions containing VB.NET or mixed-language projects, the upgrade strategy must account for this, 
using alternative tooling or a separately controlled upgrade process where necessary.

[Official migration tutorial](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/migration/how-to-upgrade-winforms)

### ChatGPT / Codex

___Architectural analysis and transformation___

We would use it for:  
- Analysing individual WinForms forms.
- Identifying business logic and dependencies.
- Designing application services.
- Producing migration specifications.
- Generating Razor components.
- Generating test scenarios.
- Reviewing code for architectural inconsistencies.

Particularly useful for designing repeatable transformation rules.

### Claude Code - Anthropic

Another candidate for repository-wide code analysis, multi-file refactoring and agent-driven development.

Useful as an independent implementation and review assistant.

[Claude Code](https://claude.com/product/claude-code)

### JetBrains AI Assistant

Useful for code explanation, refactoring and development assistance within the JetBrains environment.

[JetBrains AI](https://www.jetbrains.com/air/)

---

It's good to avoid running several autonomous agents against the same working tree simultaneously. 
Use separate branches or worktrees, with one authoritative implementation and controlled reviews.

## C. The AI-assisted migration workflow worth recommending

We would divide the work into seven controlled stages.

![AI-assisted migration pipeline](../Images/NET_AI_pipeline.png)

The key principle is that each stage must produce identifiable and reviewable artefacts.

For example:

| Stage | Expected output |
|---|---|
| 1. Repository analysis | RepositoryInventory.md, DependencyInventory.csv |
| 2. Migration assessment | MigrationAssessment.md, MigrationBlockers.md |
| 3. Architecture extraction | TargetArchitecture.md, FormInventory.md |
| 4  Business logic migration | Application services, DTOs, validators and unit tests |
| 5. Blazor transformation | .razor components, CSS and UI specifications |
| 6. Verification | Test results and regression report |
| 7. Engineering approval | Review records, acceptance decision and controlled integration |

This makes the process auditable and repeatable.

Importantly, the artefacts should be version-controlled, with traceability between 
the original implementation, migration specification, generated code and verification results.

---

## 4. A particularly useful technique: AI-assisted form-by-form transformation

We would not ask an AI agent to migrate all 50 forms in one operation.

Instead, introduce a standard transformation process for every form.

For example, consider _CustomerMaintenanceForm_.

### Input: legacy WinForms form

![Conceptual example of the source UI](../Images/NET_AI_Legacy_Prompt_Input.jpeg)  

### AI analysis

1. Identify all controls and their properties.
2. Identify event handlers.
3. Identify validation rules.
4. Identify database queries.
5. Identify business calculations.
6. Identify dependencies on other forms.
7. Document expected behaviour.
   
### Intermediate output

- `CustomerMaintenance.Specification.md`
- `CustomerService.cs`
- `CustomerDto.cs`
- `CustomerValidator.cs`
- `CustomerServiceTests.cs`
  
### Output: new Blazor implementation
  
![Blazor UI example](../Images/NET_AI_example_Blazor_UI.jpeg)
  
Conceptual example of the target UI – modern customer maintenance interface
- `CustomerMaintenance.razor`
- `CustomerMaintenance.razor.css`

This approach has an important advantage: we can validate the business logic separately from the visual implementation.

It also makes it possible to migrate forms in priority order rather than simply following their original order in the solution.

The migration specification should explicitly document unresolved dependencies and assumptions. 
A form must not be considered ready for transformation merely because its source code has been analysed.

## 5. How to instruct AI – practical migration prompts

The quality of AI-assisted migration depends heavily on the instructions and constraints provided to the agent.

We would establish a set of reusable prompts rather than issuing informal requests such as "convert this form to Blazor".

Here are three examples.

---

### Prompt 1 – Analyse a legacy WinForms form

> **Task: Analyse legacy WinForms functionality**

Analyse the supplied C# WinForms form and its associated _Designer.cs_ file.

Do not modify the source code.

Produce a migration specification containing:  
1. Form purpose and business responsibilities.
2. All UI controls, their properties and relationships.
3. All event handlers and their execution paths.
4. Business rules and calculations.
5. Input validation and error handling.
6. Database queries, stored procedures and transactions.
7. Dependencies on other forms, services and external components.
8. Implicit UI state and event-order dependencies.
9. Windows-specific functionality.
10. Potential migration blockers.

Separate presentation logic, application logic, domain logic and infrastructure concerns.

Identify all assumptions and uncertainties.

Produce a proposed Blazor component specification and a list of required application services.

Do not invent missing business rules. Mark unresolved behaviour explicitly.

---

### Prompt 2 – Extract business logic

> **Task: Extract business logic from WinForms**

Using the previously approved migration specification, extract business functionality from the supplied WinForms source code.

Requirements:  
- Target .NET 10.
- Use C#.
- Do not introduce dependencies on System.Windows.Forms.
- Separate business logic from presentation.
- Introduce appropriate application services and interfaces.
- Use dependency injection.
- Use asynchronous methods for I/O operations.
- Preserve existing business behaviour.
- Preserve SQL transaction semantics.
- Introduce DTOs where appropriate.
- Generate unit tests covering normal, boundary and exceptional cases.

Do not redesign business rules.

Do not silently change existing calculations, rounding, validation or database behaviour.

For every extracted method, document its original source and its new implementation.

Build the project and report unresolved issues.

---

### Prompt 3 – Generate the Blazor implementation

> **Task: Migrate WinForms functionality to Blazor**

Implement the approved functionality as an ASP.NET Core Blazor Web App using Interactive Server rendering and .NET 10.

Requirements:  
1. Use Razor components.
2. Use the existing application services.
3. Do not access SQL Server directly from Razor components.
4. Use asynchronous operations.
5. Implement appropriate form validation.
6. Preserve the existing business rules.
7. Implement appropriate loading and error states.
8. Implement authorisation where required.
9. Create reusable UI components where appropriate.
10. Provide responsive layouts.

Do not introduce unnecessary JavaScript.

Do not recreate desktop-specific functionality that cannot be supported by a browser without an explicit alternative.

Generate component tests and browser-based test scenarios.

Compare the new implementation against the approved migration specification.

Do not declare the migration complete until the solution builds and all required tests pass.

---

These prompts can become the foundation of a repeatable AI migration process.

## 6. How much time could AI save?

It would be misleading to promise a particular percentage without examining the actual codebase.

However, we would distinguish between the following activities:

| Activity | Potential AI contribution |
|----------|--------------------------|
| Dependency inventory | Very high |
| Source-code analysis | Very high |
| Documentation | Very high |
| Mechanical code transformation | High |
| Business logic extraction | High, with verification |
| Razor component generation | High, with verification |
| Visual redesign | Medium |
| Complex integrations | Variable |
| Testing and validation | High assistance, human oversight |

For a 20–50-form application, the savings could be substantial, particularly if many forms share common patterns.

But there is an important distinction between reducing development effort and reducing total project duration. 
Architecture decisions, user acceptance, security testing and difficult integrations can still determine the schedule.

We would run a pilot on three representative forms:  
1. A simple data-entry form.
2. A form containing substantial business logic and SQL.
3. A complex form using third-party controls or external integrations.

Measure the actual effort and defect rate before estimating the entire project.

## 7. Recommended strategy for our application

We would make one additional architectural decision: 
**do not make upgrading the WinForms application to modern .NET a mandatory intermediate step**.

There are two different migrations:  
- **Runtime migration:** .NET Framework 4.8 → modern .NET WinForms.
- **UI migration:** WinForms → Blazor.

The first is supported by Microsoft's Copilot modernisation tooling. The second is a separate application transformation.

We might not need to perform both.

![NET AI recomended route migration](../Images/NET_AI_recomended_route_migration.png)

The existing WinForms application can remain operational while the new application is developed.

However, there is an important compatibility consideration: a .NET Framework application 
cannot directly consume arbitrary libraries targeting modern .NET.

If both applications must consume shared functionality, we should consider:  
- Libraries targeting netstandard2.0, where the required APIs and dependencies are compatible.
- Multi-targeted libraries, for example netstandard2.0;net10.0.
- Separate adapters or service interfaces where direct library sharing is impractical.

The choice should be driven by actual dependencies rather than by a requirement to force every library into a common target framework.

We would target .NET 10 LTS as the initial production baseline. 
.NET 11 is also available, but it follows the shorter STS support lifecycle. 
We would select it only where its features justify that decision.

## 8. One additional consideration: our RAM methodology

There is an interesting connection with the **Regression Analysis Model (RAM)** we have been developing.

AI-generated migration code introduces an additional verification problem.

We cannot assume that:  
- The legacy application is correct.
- The AI-generated implementation is correct.
- A successful build proves behavioural equivalence.
- Passing the same tests proves the absence of regression.

We would explicitly apply RAM to each migrated feature:

> **RAM = (D,T,E,Ω,Q)**

Where:
- **D**: Define the behavioural domain of the original form.
- **T**: Select representative and risk-based test cases.
- **E**: Execute both implementations and observe results.
- **Ω**: Compare results using an independently defined oracle.
- **Q**: Classify the migration as regression, inconclusive or no detected regression.

One particularly important principle:

> **The AI agent must not be responsible for defining the expected result and independently declaring its own implementation correct.**

Use existing business specifications, independently reviewed rules, known-good examples and database invariants to establish the oracle.

Where the legacy implementation itself is defective or its behaviour conflicts with documented business requirements, 
the discrepancy must be resolved explicitly rather than automatically reproduced.

This would make the migration process more rigorous and measurable.

## 9. Final recommendation

___Worth pursuing___

For our particular application, we would select:

| Area | Choice |
|------|-----------|
| Runtime target | .NET 10 LTS |
| Web technology | Blazor Web App |
| Rendering | Interactive Server |
| Initial migration tool | GitHub Copilot modernization |
| AI engineering assistant | ChatGPT/Codex or GitHub Copilot |
| Code analysis | Roslyn / ReSharper |
| Database | Retain SQL Server initially |
| UI components | Select one consistent component library |
| Testing | xUnit + integration tests + Playwright |
| Migration strategy | Incremental, form by form |
| Verification | RAM-inspired behavioural regression testing |

**We would not purchase an expensive migration product before completing the three-form pilot**. 
The Microsoft tooling and an AI coding assistant may already provide most of the assistance required.

> [!IMPORTANT]
> Most important advice: do not automate the migration of code before understanding the behaviour of the application. 
> Automate the analysis, extraction, transformation and testing of that behaviour.

> [!NOTE]
> In response to the question posed in the title: **Yes – strongly recommended, but with engineering supervision**.


## 10. Architecture, Engineering Process and Controlled Verification

> [!IMPORTANT]
> **Generated code is untrusted until it has been independently verified under controlled conditions.**

During testing, we use real-world data, but we also attempt to perform unauthorised operations or manipulate the system using invalid or erroneous data. 

Here, the environments **DEV / QA / STAGING / PROD** introduce an additional dimension to migration. 
They provide different deployment and verification contexts, but the environments themselves are not security controls.

Important considerations include authentication, server-side authorisation, data isolation, input validation, 
protection against unauthorised operations and appropriate handling of sensitive information.

Not only must we verify that the new application behaves correctly, but we must also establish 
that it behaves correctly when exposed to invalid input, unauthorised users, unexpected operations and potentially hostile conditions.

We would therefore design the framework around two complementary objectives:

1. **Functional migration**: Does the new application reproduce the required behaviour of the legacy application?
2. **Security and operational verification**: Does the new application enforce the correct restrictions, even when someone deliberately attempts to bypass them?

These objectives should be addressed independently, with separate verification results.

This is an important additional dimension of the migration framework and will be continued in the next part of this series.

---
_...to be continued..._


## See also

- [Application Migration - Part 1](https://www.linkedin.com/pulse/application-migration-part-1-migrating-legacy-net-framework-kubis-ht8se/)

- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)
