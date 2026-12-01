# Mutation Testing – Part 5: Mutation Testing as an Oracle in Regression Testing

<img src="./../Images/Thoughtful_Software_Testing_Workspace.png" alt="Mutation testing and regression testing" width="800"  style="float: right; margin-left: 10px;">

_In previous parts of this series, we explored what mutation testing is, how to make it work in real systems, and how to overcome its challenges._

_We mentioned the importance of regression testing, but didn't discuss it in detail. Regression testing has also been mentioned_ 
_in many other articles in this series, in the context of validation, software building, troubleshooting and diagnostic processes._

_So, in this part, let's combine theory with practice and examine how mutation testing can complement regression testing — and vice versa._

# The terminological trap 1

Regression testing is formally defined, and there is a useful distinction between the formal definition and the engineering practices used to implement it in a C#/.NET application.

The current **ISO/IEC/IEEE 29119-1:2022** standard defines regression testing as testing performed following modifications to a test item or its operational environment, to identify whether failures have occurred in unmodified parts of the test item. It explicitly distinguishes regression testing from retesting (confirmation testing).

In other words:

- **Retesting / confirmation testing:** Did my change or fix work?
- **Regression testing:** Did my change break something that was already working?

This distinction is important.

If we fix a calculation bug and rerun the test that previously failed, that is **retesting**. Running tests for other calculations, workflows, APIs, persistence, etc. to ensure they still work is **regression testing**.

ISO 29119 makes precisely this distinction.

Regression testing is **not a particular test level**. It can be performed through unit, integration, system, API, UI and non-functional tests. The regression aspect describes the purpose and context of executing the tests rather than their technical level.

# So what is a "regression test" in a C# application?

Let's define it this way:

> A regression test is an automated or manual test that verifies that **previously established behaviour remains correct after a change to the application or its operational environment.**

For a .NET application, the regression suite might therefore contain:

```text
     Regression Test Suite
                │
    ┌───────────┼──────────┐
    │           │          │
  Unit    Integration  System/API 
  tests      tests       tests
    │          │           │
 business  database   application
  rules    external    workflows
           services
```

For example, suppose we change:

```csharp
CalculateMortgage(...)
```

The tests specifically checking the new mortgage requirement are **change/feature tests**.

But the regression suite might also check:

- ✓ mortgage calculation
- ✓ repayment calculation
- ✓ affordability calculation
- ✓ document generation
- ✓ customer persistence
- ✓ authentication
- ✓ API responses
- ✓ email notification
- ✓ payment integration
- ✓ existing UI workflow

The purpose is not primarily to prove that the new code is correct. It is to provide evidence that **existing behaviour has not unintentionally changed**.

# Definition of regression testing in terms of best practices

To define best practices, we must distinguish between **standards**, **principles**, and **team conventions**.

> [!IMPORTANT]
> **Standards** provide the formal framework.

For software testing, the important family is [ISO/IEC/IEEE 29119 – Software testing](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html).

The series provides common terminology, test processes, documentation and test-design concepts.

It therefore gives us a formal foundation for saying:

> "Our regression-testing process follows ISO/IEC/IEEE 29119."

But ISO 29119 does not tell us:

> "Every C# method must have exactly three unit tests."

That is an engineering decision.

Microsoft's .NET guidance is consistent with many of the principles discussed here: good unit tests should be fast, isolated, repeatable and self-checking; infrastructure dependencies generally belong in integration tests rather than unit tests; and tests should focus on behaviour rather than implementation.

So, let's establish a test pyramid, with many fast tests at the bottom and progressively fewer expensive tests at the top:

```text
        Application
            │
   ┌────────┴────────┐
   │                 │
Business       Infrastructure
behaviour            |
   │                 │
Unit tests      Integration tests
   │                 │
   └────────┬────────┘
            │
      System/API tests
            │
       UI / E2E tests
```

# The rules of regression testing

> [!IMPORTANT]
> **Test behaviour, not implementation.**

So, let's start with the principle of comparison, even before analysing the outcome:

1. identify what should remain constant
2. identify what has changed
3. define which differences are intentional
4. compare observable behaviour rather than implementation details.

In other words, **avoid tests that protect the implementation**.

For example:

```csharp
Assert.NotNull(service._repository);
Assert.Equal(RepositoryType.Sql, service.Repository.GetType());
```

Instead, do this:

```csharp
var result = service.CalculateMortgage(application);
Assert.Equal(expectedAmount, result.MonthlyPayment);
```

This protects the **observable behaviour**.

> [!IMPORTANT]
> A regression test suite should be resilient to refactoring.

If we replace:

```text
Repository A
      ↓
Service
      ↓
Repository B
```

with:

```text
Service
      ↓
CQRS
      ↓
Repository
```

the tests should continue passing if the externally observable behaviour has not changed.

That is one reason well-written .NET tests are valuable as executable documentation and why testability tends to encourage less-coupled designs.

# A set of regression-testing design principles

## Principle 1 — Test requirements and behaviour

Tests should correspond to:

- business requirements
- acceptance criteria
- externally observable behaviour
- important technical contracts

rather than simply to code coverage.

## Principle 2 — Every important defect becomes a test

If production reveals:

```text
DEFECT-123:
Mortgage calculation incorrect when 
    term = 0
```

then after fixing it:

```text
1. Create a test reproducing DEFECT-123
2. Verify it fails
3. Fix the production code
4. Verify the test passes
5. Keep the test permanently
```

The test has now become part of the **regression protection**.

## Principle 3 — Regression tests must be repeatable

> [!WARNING]
> A test that passes and fails unpredictably is a poor regression test.

Avoid **uncontrolled or non-deterministic dependencies** on:

- current time
- random numbers
- machine-specific paths
- external websites
- production databases
- uncontrolled network services
- mutable shared state

unless the purpose of the test specifically requires those dependencies.

The important distinction is that the **test execution must be sufficiently controlled to make its result meaningful**. This does not mean that the operational environment itself can never change — indeed, ISO 29119 explicitly includes changes to the operational environment within the scope of regression testing.

## Principle 4 — Keep tests independent

Ideally:

```text
Test A ──┐
Test B ──┼──> independent
Test C ──┘
```

rather than:

```text
Test A → Test B → Test C → Test D
```

We should be able to run:

```powershell
dotnet test --filter FullyQualifiedName~TestC
```

and obtain a meaningful result.

When comparing two versions, however, there is another issue: the same test or observation must remain sufficiently comparable between the versions. 
If a test cannot be meaningfully compared because its contract or environment has changed, 
the result should be classified as **inconclusive** rather than forced into "pass" or "fail".

## Principle 5 — Make the regression suite risk-based

We don't necessarily run **every test after every change**.

> [!IMPORTANT]
> By isolating non-comparable or inconclusive results into a separate review list, limitations remain explicit without implying that a test-suite version or application version itself guarantees equivalence.

A sensible model is:

```text
Every commit
    ↓
Unit tests
    ↓
Fast integration tests
    ↓
PR
    ↓
Broader regression suite
    ↓
Release
    ↓
Full regression + system/E2E
```

ISO 29119 explicitly recognises that the adequacy of a set of regression test cases depends on the item under test and the modifications made to it.

Therefore:

> [!IMPORTANT]
> **"Run the entire regression suite every time" is not the definition of good regression testing.**

Impact analysis and risk determine the appropriate scope.

# Code coverage and regression coverage

Suppose we have:

```text
95% line coverage
```

That does not mean:

```text
95% regression protection
```

A test can execute a line without actually verifying meaningful behaviour.

For example:

```csharp
var result = calculator.Calculate(input);
Assert.NotNull(result);
```

may execute 100% of the method while providing almost no protection against an incorrect calculation.

> [!NOTE]
> **Code coverage is not regression coverage.**

A better test establishes:

```text
Given
When
Then
```

and verifies the actual contract.

> Microsoft likewise cautions against treating code coverage as a sufficient measure of code quality.

# A practical definition of a regression suite

For a real C# project, we could define the regression suite as:

> **The controlled collection of repeatable tests retained specifically to detect unintended changes to previously verified behaviour.**

And then maintain metadata around each test:

```text
Test
 ├── Requirement / behaviour
 ├── Risk
 ├── Component
 ├── Test level
 ├── Regression relevance
 ├── Execution time
 └── Automation status
```

That allows us to answer a very useful question after a change:

```text
"Which previously working behaviours could this change have affected?"
```

> [!TIP]
> That is much more valuable than simply asking: "How many tests do we have?"

# Distinguishing tests based on their purpose

```text
Category             Purpose
-----------------------------------------
Feature tests       Prove the new/changed
                    functionality
Confirmation tests  Prove that 
                    a particular defect
                    has been fixed
Regression tests    Detect unintended 
                    change to existing 
                    behaviour
Exploratory/manual  Discover unexpected
tests               behaviour not
                    captured by automated
                    tests
```

In practice, a test created for a new feature or defect can subsequently become part of the regression suite.

> [!IMPORTANT]
> This terminology is consistent with the ISO distinction between confirmation/retesting and regression testing.

# Regression Testing Policy as a C#/.NET engineering policy

> [!IMPORTANT]
✓ All changes to production software shall be evaluated for regression risk.  
✓ Tests shall verify both the intended behaviour of the change and the continued correctness of affected existing behaviour.  
✓ Regression tests shall be repeatable, deterministic where appropriate, maintainable and preferably automated.  
✓ The scope of regression testing shall be determined by change impact, product risk and the criticality of affected functionality.  
✓ Defects identified in released software shall, where practicable, result in a permanent automated regression test.

That is a much stronger **engineering policy** than simply saying:

**"We have unit tests."**

And it gives us a defensible basis for deciding **what to test, why to test it, when to run it, and how to maintain the suite.**

When viewed through the lens of **ISO 9001:2026** and quality management, an additional aspect emerges: these principles can be transformed into a formal **procedure for software testing and regression testing**.

This can encompass defining responsibilities, test levels, entry and exit criteria, selecting regression tests based on risk analysis, gathering evidence, managing defects, and establishing checkpoints or "gates" within the CI/CD process.

ISO 9001:2026 provides a quality-management framework in which risk, process management, continual improvement and quality culture are relevant; 
a controlled, evidence-based software-testing process can therefore form part of an organisation's wider quality-management system.

As a result, a clear distinction is drawn between the mere act of **writing tests** and a genuine, auditable software quality-assurance process.

# The terminological trap 2

> [!NOTE]
> The word **regression** in **regression testing** and regression in **statistical/mathematical regression** have the same historical root but represent two quite different concepts.

## The two meanings of "regression"

In mathematical statistics, regression is essentially:

> Given observations of variables X₁, X₂, ..., Xₙ, construct a model f(X₁, X₂, ..., Xₙ) that predicts an outcome Y.

For example:

**Y = f(X₁, X₂, X₃)**

and perhaps:

**Y = β₀ + β₁X₁ + β₂X₂ + β₃X₃ + ε**

The model learns an expected relationship between inputs and output.

In software testing, however, **regression does not mean prediction**.

It means:

> [!NOTE]
> After a modification, determine whether previously established behaviour has regressed.

So this:

```text
Mathematical regression
       inputs
          ↓
       model f()
          ↓
      predicted Y
```

is fundamentally different from:

```text
Regression testing
       changed software
              ↓
       execute known tests
              ↓
       compare actual behaviour
       with expected behaviour
```

The important question in our proposal is therefore:

> [!IMPORTANT]
> Can we construct a mathematical model of a software system's behaviour and use deviations from that model to detect regression?

**Yes — in principle.**

But it is not the same thing as replacing a conventional regression-test suite with statistical regression.

# A program can be viewed mathematically

Suppose, as a simplified mathematical abstraction, we regard a program as a function:

**P: X → Y**

where:

- **x** = all relevant inputs and environmental conditions
- **y** = observable outputs and state changes.

For a real application, however, state, environment and time may also affect the result, so a more realistic abstraction is:

**P(x, s, e, t) → (y, s')**

where:

- **x** = explicit input
- **s** = application state
- **e** = environment
- **t** = temporal conditions
- **y** = observable result
- **s'** = resulting state.

For example:

**P(customer, income, mortgage, term, rate) → (eligibility, payment, decision)**

A particular version of the program is **P₀**, and after a modification it becomes **P₁**.

> [!IMPORTANT]
> The classical regression-testing question can therefore be expressed as:
>
> **P₀(x) = P₁(x)?**
>
> for those inputs and conditions where the behaviour is supposed to remain unchanged.

That is a useful mathematical formulation of regression testing.

## The fundamental problem

Unfortunately, we cannot normally establish:

**P₀(x) = P₁(x)**

for all possible **x**.

Why?

Because the input space can be enormous or effectively infinite.

Consider:

```csharp
decimal Calculate(decimal income, decimal debt, decimal rate, int term)
```

Even restricting ourselves to valid values gives an enormous number of possible combinations.

And a real application has much more than method parameters:

```text
input data
+ database state
+ configuration
+ time
+ identity
+ permissions
+ network
+ external services
+ files
+ concurrency
+ infrastructure
+ operating environment
```

> [!IMPORTANT]
> This is why **"test every function" is not equivalent to "execute every line of code."**

# Where the mathematical idea becomes useful

Instead of trying to enumerate every possible input, we can attempt to establish a behavioural model.

Suppose we have:

**y = f(X₁, X₂, ..., Xₙ)**

and collect observations:

**D = {(xᵢ, yᵢ) | i = 1 ... N}**

Next we construct an approximation:

**ŷ = f̂(X₁, X₂, ..., Xₙ)**

Now the model describes the behaviour we have observed.

Then we execute the new program:

**P₁(x)**

and compare:

**P₁(x) − f̂(x)**

> [!IMPORTANT]
> If the difference is unexpectedly large, we have an anomaly.

That gives us:

```text
              Existing system
                    │
             observations
                    ↓
             behavioural model
                    │
                    ↓
            ┌──────────────┐
new input → │ new program  │ → actual 
            └──────────────┘   result
                    │
                    ↓
              compare with
              model/expected
                   │
            ┌──────┴───────┐
            │              │
         expected       anomaly
```

This is a legitimate and potentially useful technique.

> [!IMPORTANT]
> But there is a crucial caveat.
>
> **A statistical model alone cannot prove correctness.**

For instance, suppose we construct:

**f̂(x) = 2x + 5**

and obtain:

```text
Input       Expected/model       Program
  1              7                  7
  2              9                  9
  3             11                 11
...
```

Excellent.

But perhaps the program contains:

```csharp
if (x == 1000000)
    return 42;
```

and our statistical model never encounters that condition.

Consequently:

**f̂(x) = P₀(x)**

for all tested observations does not imply:

**f̂(x) = P₁(x)**

for all possible **x**.

This is closely related to the fundamental limitations of finite testing and coverage.

> [!IMPORTANT]
> **A model describes the observed behaviour; it does not automatically establish the complete specification of the program.**

# A much stronger mathematical approach

> [!IMPORTANT]
> Rather than relying solely on **statistical regression**, use a **formal or explicitly defined behavioural specification** wherever practical.

Instead of saying:

> "The program usually behaves approximately like this."

we define:

**P(x) ⊨ S**

meaning:

> The program satisfies specification **S**.

For example:

```text
payment > 0
term > 0
loan <= maximumLoan
```

and perhaps:

```text
totalPayments = payment × numberOfPayments
```

These are invariants or properties.

Now, for all **x** in domain **D**, we want:

**P(x) ⊨ S**

where **D** is the domain of valid inputs.

> [!IMPORTANT]
> That leads directly to **property-based testing**.

# Property-based testing

In conventional unit testing, we might write:

```csharp
[Fact]
public void CalculatesMonthlyPayment()
{
    var result = Calculate(100000, 5, 25);
    Assert.Equal(584.59m, result);
}
```

That's one point:

**f(100000, 5, 25) = 584.59**

But property-based testing instead describes a relationship that should hold over many inputs.

Conceptually:

```csharp
[Property]
public void PaymentIsNeverNegative(
    decimal loan,
    decimal rate,
    int term)
{
    ...
    Assert.True(result.Payment >= 0);
}
```

Now we aren't testing one particular value.

We're testing a **property of the function**.

> ✓ This is mathematically much closer to the idea we are exploring.

# Metamorphic testing

Metamorphic testing goes further and is particularly interesting when a complete test oracle — the exact expected answer for every input — is difficult to construct.

Suppose:

**f(x) = y**

If we double the loan:

**f(2x)**

and, under particular assumptions, expect:

**f(2x) ≈ 2f(x)**

that's a **metamorphic relation**.

So instead of:

```text
input → known expected output
```

we test:

```text
input A → output A

transformation(input A)
       ↓
input B → output B

Does the relationship:
     output A → output B
still hold?
```

> [!IMPORTANT]
> This is particularly powerful when constructing a complete oracle — the exact expected result — is difficult.

# Now apply this to regression testing

Suppose **P₁** is a modified version of **P₀**.

We can execute both:

**P₀(x)**

and

**P₁(x)**

for the same collection of inputs.

Then define:

**Δ(x) = P₁(x) − P₀(x)**

For a scalar or otherwise numerically comparable result we might calculate:

**Δ(x) = P₁(x) − P₀(x)**

For arbitrary software behaviour, however, Δ should be understood more generally as a **domain-specific difference relation**, 
because outputs may be structured, categorical or state-changing rather than numeric.

For unchanged functionality, we normally expect:

**Δ(x) = 0**

or, for legitimate changes:

**Δ(x) ∈ A**

where **A** represents **explicitly permitted changes**.

This is essentially **differential testing**.

And now we have a useful mathematical interpretation of regression testing:

> [!IMPORTANT]
> **Regression testing can be regarded as detecting significant or unacceptable deviations between two versions of a software system under equivalent conditions.**

The deviations may be evaluated:

- exactly
- logically
- within a tolerance
- statistically
- through properties
- through domain-specific comparison rules.

This also explains why snapshot or golden-master testing works.

Suppose an application produces a complex result:

```json
{
  "eligibility": "Eligible",
  "monthlyPayment": 584.59,
  "risk": "Low"
}
```

We save the known-good result.

Then after modifying the application:

```text
Version N
    ↓
known input
    ↓
known output
    ↓
baseline
```

and:

```text
Version N+1
    ↓
same input
    ↓
new output
    ↓
compare
```

That's effectively a **discrete behavioural model**.

Instead of fitting **f̂(x)**, we store:

**f(xᵢ) = yᵢ**

for carefully selected **xᵢ**.

A large collection of such observations can serve as a **regression baseline** or, when used by a comparison mechanism, as part of a **regression oracle**.

# The "all functions" distinction

Suppose our C# program contains:

```text
Application
 ├── Authentication
 ├── CustomerService
 ├── MortgageService
 ├── DocumentService
 ├── EmailService
 ├── PaymentService
 └── ReportingService
```

A mathematical regression model of inputs and outputs cannot necessarily tell us whether:

```csharp
EmailService.Send()
```

was actually exercised.

That is a different question:

> [!WARNING]
> **Was the behaviour exercised?**

This is where structural techniques enter:

- statement coverage
- branch coverage
- condition coverage
- path coverage
- mutation testing
- call/interaction coverage.

> [!IMPORTANT]
> A serious regression strategy therefore needs **both behavioural and structural evidence**.

Now suppose the original program contains:

```csharp
if (amount > limit)
```

A mutation engine changes it to:

```csharp
if (amount >= limit)
```

or:

```csharp
if (amount < limit)
```

Our tests are then executed.

If the tests fail:

```text
mutation killed
```

Good.

If the tests still pass:

```text
mutation survived
```

that means our test suite failed to detect a deliberate change represented by that mutant.

So mutation testing asks a powerful question:

> [!IMPORTANT]
> **Does our test suite detect representative changes to the program's behaviour?**

That is arguably more meaningful than simply asking whether 90% of the code was executed.

However, mutation testing does not prove that all real regressions will be detected. It provides evidence about the **fault-detection capability of the test suite** against the mutation operators and mutants selected.

# Putting all of this together

We would therefore build the concept based on four layers:

```text
               SOFTWARE QUALITY
                      │
            ┌─────────┴─────────┐
            │                   │
       Structural           Behavioural 
        evidence             evidence
            │                   │
        "Did we           "Did it behave 
        exercise it?"        correctly?"
            │                   │
    ┌───────┼───────┐    ┌──────┼──────┐
    │       │       │    │      │      │
coverage mutation paths  │    prope-   │
                         │     rties   │
                      examples         │
                         │         differ-
                         │         ential
                         │
                         │
                    metamorphic tests
```

And above all of that:

```text
        REQUIREMENTS / 
        SPECIFICATION
               │
               ↓
        expected behaviour
               │
      ┌────────┴────────┐
      ↓                 ↓
Version N          Version N+1
      │                 │
      └────────┬────────┘
               ↓
        regression analysis
```

# Regression model of a C# application

> [!IMPORTANT]
> We can therefore build a mathematical representation of application behaviour. But let us not call it a **mathematical regression model** in the statistical sense. Let us call it a **behavioural model of the application** and construct it from several complementary sources.

```text
M = {
    requirements,
    contracts,
    invariants,
    examples,
    properties,
    observations,
    dependencies,
    state transitions
}
```

We can then express the desired relationship as:

**Pnew ⊨ M**

meaning that the new program **satisfies the behavioural specification M**.  
This is a specification-level statement, not something that finite regression testing can normally prove for every possible input.

And also where appropriate express:

**Pnew(x) ≈ Pold(x)**

for behaviour that was not intentionally changed.

This gives us a rigorous bridge between the **ISO meaning of regression testing** and the mathematical concept of modelling relationships between variables.

> [!IMPORTANT]
> But how do we implement systematic comparison of version N with version N+1 to discover unintended behavioural changes?

## Differential analysis problem

The key is not to compare source code directly. The key is compare the **observable behaviour** of the two versions under the same controlled conditions.

# Compare versions

## 1. Formalise the two versions

To compare two versions of a program, we first formalise them.

Represent the applications as:

**Vₙ : X × E → Y**

**Vₙ₊₁ : X × E → Y**

where:

- **X** = inputs
- **E** = relevant environment/state
- **Y** = observable outputs.

For the same **x,e**, execute both:

**yₙ = Vₙ(x,e)**

**yₙ₊₁ = Vₙ₊₁(x,e)**

Then compare the observations.

For a scalar result we might calculate:

**Δy = yₙ₊₁ − yₙ**

For unchanged behaviour we expect equivalence according to the comparison specification.

For intentionally changed behaviour:

**difference ∈ A**

where **A** is the set of explicitly approved changes.

> [!WARNING]
> **A difference is not automatically a regression.**

## 2. Build a controlled experiment

For example:

```text
        Same test input
              │
    ┌─────────┴──────────┐
    │                    │
Version N             Version N+1
    │                    │
    ↓                    ↓
execution             execution
    │                    │
    ↓                    ↓
Observation N         Observation N+1
    │                    │
    └─────────┬──────────┘
              ↓
        comparison
              │
    ┌─────────┴─────────┐
    ↓                   ↓
equivalent           different
    │                   │
   PASS              investigate
```

The difficult engineering work is therefore not the comparison itself.

It is defining:

1. what inputs to use
2. what environment must be controlled
3. what constitutes an observable result
4. which differences are legitimate
5. which differences indicate regression.

## 3. Start with a regression corpus

Prepare a collection of representative inputs:

**X = {x₁, x₂, ..., xₙ}**

For a C# application this could be generated from:

- existing unit tests
- integration tests
- production-like scenarios
- historical defects
- boundary values
- equivalence classes
- randomly generated inputs
- property-based generators
- real anonymised production data.

For example:

```text
X =
{
    normal customer,
    minimum customer,
    maximum customer,
    invalid customer,
    boundary customer,
    previously failed customer,
    ...
}
```

Then **run both versions against the same corpus**.

## 4. Don't compare everything indiscriminately

This is where a naïve differential test becomes problematic.

Suppose our application returns:

```json
{
  "customer": "12345",
  "calculatedAt": "2026-11-14T00:23:51Z",
  "correlationId": "8e...",
  "amount": 584.59
}
```

A literal comparison gives:

```text
customer       equal
amount         equal
calculatedAt   different
correlationId  different
```

We don't necessarily have a regression.
We may simply have **non-deterministic or intentionally variable fields**.

Therefore define an observation function:

**O(Y)**

which extracts the meaningful behaviour.

For example:

**O(Y) = (customer, amount)**

Then compare:

**O(Vₙ(x))**

with:

**O(Vₙ₊₁(x))**

## 5. Compare at several levels

For a .NET application I would not create one giant "application output".

Let us define observations at different levels.

```csharp
var result = service.Calculate(input);
```

### Level 1 — Return values

Compare:

```text
result.Status
result.Amount
result.Decision
```

### Level 2 — State changes

Compare:

```text
database records
files
messages
events
cache state
```

### Level 3 — External interactions

Compare:

```text
HTTP request
HTTP response
message published
email generated
payment request
```

### Level 4 — Performance

Compare:

```text
execution time
memory
CPU
database calls
network calls
```

> [!WARNING]
> Performance normally needs statistical treatment rather than simple equality.

For example, a 5% difference in execution time may be meaningless noise in one environment but significant in another. 
Performance comparisons therefore require controlled conditions, repeated measurements and an appropriate statistical criterion.

## 6. Store the observations

Instead of merely saying:

```text
Test passed
```

capture a **behavioural record**.

For example:

```text
TestId: Mortgage-001
Input:
    Income = 50000
    Loan = 150000
    Term = 25

Version N:
    Decision = Eligible
    Payment = 873.42

Version N+1:
    Decision = Eligible
    Payment = 873.42

Difference:
    None
```

Another:

```text
TestId: Mortgage-037

Version N:
    Decision = Eligible
    Payment = 584.59

Version N+1:
    Decision = Ineligible
    Payment = 584.59

Difference:
    Decision
```

> [!WARNING]
> Now we have a **differential regression dataset**.

## 7. Classify the differences

Don't simply produce:

```text
DIFFERENT
```

Produce:

- `EQUAL`
- `EXPECTED_CHANGE`
- `UNEXPECTED_CHANGE`
- `INCONCLUSIVE`

For example:

```text
Scenario     N        N+1   Classification
-----------  -------  ---------  ---------
Mortgage     584.59   584.59     Equal
calculation
New business Eligible Ineligible Expected 
rule                             change
Existing    Eligible Ineligible Regression
rule
Timestamp    10:31     10:32     Ignore
Random ID    ABC       XYZ       Ignore
Response     A,B,C     B,A,C     Depends
ordering                         on 
                                 contract
```

> [!IMPORTANT]
> This requires a **comparison specification**.

Without such a specification, a differential engine can identify differences, but it cannot reliably determine whether those differences are defects.

# 8. The regression oracle

The **test oracle** is the mechanism or criterion used to determine whether an observed result is acceptable.

There are several possible forms of oracle or comparison criterion.

### Exact oracle

```text
actual == expected
```

Excellent for deterministic calculations.

### Tolerance oracle

```text
abs(actual - expected) < tolerance
```

Useful for floating-point calculations and some performance measurements.

### Property oracle

```text
result >= 0
```

Useful where an exact expected value is not known but a property must hold.

### Metamorphic oracle

```text
f(2*x) ≈ 2*f(x)
```

Useful where relationships are known but exact results are difficult to specify.

### Differential comparison

```text
Vₙ(x) == Vₙ₊₁(x)
```

Useful for behaviour that is expected to remain unchanged.

These are different forms of evidence. No single oracle is appropriate for every type of behaviour.

# 9. Build a "behavioural snapshot" — C# application example

Imagine:

```csharp
public sealed record BehaviourSnapshot(
    string TestId,
    object Input,
    object Output,
    IReadOnlyList<SideEffect> SideEffects,
    Metrics Metrics);
```

Then:

```csharp
var oldSnapshot = Run(versionN, testCase);
var newSnapshot = Run(versionNPlus1, testCase);

var differences =
    Compare(oldSnapshot, newSnapshot);
```

The important point is that **Compare() is domain-aware**.

It doesn't simply perform:

```csharp
Assert.Equal(old, @new);
```

It understands:

```text
Ignore:
    timestamp
    correlation ID

Compare exactly:
    business decision
    calculated amount

Compare as set:
    returned documents

Compare within tolerance:
    execution time
```

That is a genuine **differential regression-analysis framework**.

# 10. Where does "mathematical regression" fit?

Now we can return to the original question.

Suppose we have thousands of executions:

**(xᵢ, yᵢ)**

for version N and:

**(xᵢ, y'ᵢ)**

for version N+1.

We can analyse:

**dᵢ = yᵢ − y'ᵢ**

and investigate the distribution:

**D = {d₁, d₂, ..., dₙ}**

If:

**dᵢ = 0**

for all relevant observations, we have strong evidence of behavioural equivalence **over that corpus**.

If differences occur, we can analyse:

- frequency
- magnitude
- input conditions
- affected functions
- affected business rules
- correlation with particular variables.

For example, we might discover:

**d ≠ 0**

only when:

**income > 100000**

and:

**term > 20**

That is far more informative than:

> "17 tests failed."

We have discovered a **region of the input space in which the versions behave differently**.

# 11. Go further: model the difference

Suppose:

**d = f(x₁, x₂, x₃, ...)**

We can attempt to model the difference itself.

For example:

```text
      Difference
          │
  ┌───────┴─────────┐
  │                 │
d = 0               d ≠ 0
                    │
            ┌───────┴──────┐
            │              │
        term > 20     term ≤ 20
            │
      income > 100k
            │
       investigate
```

This becomes a form of **statistical analysis of the observed differences**: we're analysing the conditions under which version N+1 diverges from version N.

> [!WARNING]
> A statistical model can help discover such patterns, but the final conclusion still needs to be grounded in the application's specification.

A correlation or predictive model can tell us **where differences tend to occur**. It cannot, by itself, tell us whether the difference is a defect.

# 12. One major limitation

For an arbitrary real-world C# application there is no practical way to prove for all **x** that:

**Vₙ(x) = Vₙ₊₁(x)**

So the engineering objective becomes:

> [!IMPORTANT]
> **Maximise meaningful behavioural coverage of the relevant input/state space while minimising false differences, false equivalences and unobserved behaviour.**

That's why I would combine:

- differential testing
- property-based testing
- mutation testing
- structural coverage
- risk-based test selection.

No single technique provides complete assurance.

# 13. The resulting model

I think the cleanest architecture for what we're describing is:

```text
             REQUIREMENTS
                  │
                  ↓
        Behavioural specification
                  │
    ┌─────────────┴─────────────┐
    │                           │
Test corpus                 Properties
    │                           │
    └─────────────┬─────────────┘
                  ↓
          ┌─────────────────┐
          │                 │
      Version N         Version N+1
          │                 │
          ↓                 ↓
   observations      observations
          │                 │
          └────────┬────────┘
                   ↓
          DIFFERENTIAL ENGINE
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
    equal     expected     unexpected
                   │           │
                   │           ↓
                   │       regression
                   │
                   ↓
            approved change
```

# Final takeaway

That, in my view, is the practical way to perform regression analysis between version N and N+1.
```
        STRUCTURAL EVIDENCE
                +
        BEHAVIOURAL EVIDENCE
                +
        DIFFERENTIAL EVIDENCE
                +
        MUTATION EVIDENCE
```

And it reveals something important: **the regression-analysis engine itself doesn't need to know C#.**
It needs a way to:

1. execute both versions
2. provide equivalent inputs and controlled conditions
3. capture observable behaviour
4. normalise non-comparable data
5. compare the observations
6. classify differences
7. produce evidence for investigation.

For a .NET application, that could become a very concrete tool:

> **Build the same test corpus once, execute it against two Docker images (`app:N` and `app:N+1`), capture structured behavioural snapshots, and produce a machine-readable differential report showing exactly where the versions diverge.**

That is a much stronger concept than simply running the existing xUnit suite twice.

> [!IMPORTANT]
> **Statistical model alone cannot establish software correctness.**
>
> But mathematical modelling, property-based testing, metamorphic testing, differential testing, formal contracts, coverage and mutation testing can collectively turn regression testing from "rerun some tests" into a much more rigorous **model-based approach to verifying behavioural preservation**.

And there is a particularly interesting consequence for our question:

> **A strong practical definition of regression testing is not simply "did all the old tests pass?"**
>
> **It is "did the modified system preserve the behaviours that the specification says must remain invariant?"**

The difficulty is then moving from that mathematical statement to a tractable finite test set — which is exactly where test design, equivalence classes, boundary analysis, property-based testing, mutation testing and risk-based selection enter.

## See also

- [Mutation testing – Part 1](./Mutation_testing_Part_1.md)
- [Mutation testing – Part 2](./Mutation_testing_Part_2.md)
- [Mutation testing – Part 3](./Mutation_testing_Part_3.md)
- [Mutation testing – Part 4](./Mutation_testing_Part_4.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)

- [ISO/IEC/IEEE 29119 – Software testing](https://committee.iso.org/sites/jtc1sc7/home/projects/flagship-standards/isoiecieee-29119-series.html)
- [Microsoft’s guidelines for .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)