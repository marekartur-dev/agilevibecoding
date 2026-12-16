# Mutation Testing – Part 8: A Formal Model for Behavioural Regression Analysis Between Software Versions

<img src="./../Images/Collaborative_Regression_Analysis_of_Mutation_Testing_Workshop.png" 
     alt="Mutation Testing Collaborative regression analysis workshop" 
     width="800" style="float: right; margin-left: 10px;">

_Collaborative regression analysis workshop_

_In Part 7 of this series, I introduced the **Regression Analysis Model (RAM)**,_
_a structured software-assurance method for analysing_
_behavioural differences between two versions of a software system._

_In this article, I develop RAM into a proposed formal engineering model. _
_It is intended to be implementation-independent and applicable to human-written, AI-generated and mixed-source software._

_The objective is to define a systematic approach to behavioural regression analysis,_ 
_including the verification of the mechanisms used to detect and classify regressions._

---

# 1. Scope

RAM defines five principal stages:  
1. **Domain** — what behaviour is relevant;
2. **Test Selection** — which part of that domain is exercised;
3. **Execution and Observation** — how the behaviour of both versions is obtained;
4. **Oracle** — how observed behaviour is evaluated;
5. **Decision** — how the evidence is classified.

RAM explicitly separates **observed difference** from **regression**. 
A difference between two software versions is not, by itself, evidence of a defect because a change may be intentional.

RAM also treats the mechanisms used to establish regression evidence as software that can itself contain defects. 
Consequently, RAM includes two distinct mutation-testing dimensions:  
- **Application mutation testing**, which evaluates the ability of the test suite to detect defects in the application;
- **Oracle mutation testing**, which evaluates the ability of the comparison and decision mechanism to detect defects in the oracle itself.

RAM provides a systematic method for analysing whether a change from software version _n_ to version _n+1_ has introduced unacceptable behavioural changes.

The model is applicable where two executable versions can be subjected to comparable conditions and their externally relevant behaviour can be observed.

Examples include:

- application releases;
- API versions;
- microservices;
- libraries;
- database-related services;
- desktop applications;
- cloud applications;
- AI-generated or AI-assisted software;
- refactoring;
- framework upgrades;
- dependency upgrades;
- infrastructure changes affecting application behaviour.

RAM is concerned primarily with **behavioural regression analysis**.

It does not attempt to establish that the complete software system is correct.

In particular:  
```
No detected regression   not →  No regression exists
```

RAM therefore provides evidence about regression risk rather than mathematical proof of universal correctness.

The model presented here is a proposed engineering framework. 
It is not an ISO/IEC/IEEE standard, nor does its use automatically establish conformity with any existing standard. 
Any future standardisation would require independent technical review, validation and a formal standardisation process.

---

# 2. Fundamental Definitions

## 2.1 Software version

Let: **Pₙ** represent software version _n_,  
and: **Pₙ₊₁** represent the subsequent version.

A software version is treated as a transformation from relevant inputs and initial conditions to observable behaviour.

A simplified model is:  
**P: X → Y**

where:  
- **X** is the input domain;
- **Y** is the observable output domain.

For more realistic systems:

**P: X × E × S → Y × S'**

where:

- **X** = explicit inputs;
- **E** = relevant environmental conditions;
- **S** = initial state;
- **Y** = externally observable output;
- **S'** = resulting state;

This distinction is important for systems whose behaviour depends upon databases, configuration, 
time, external services, files, network conditions, or persistent state.

---

## 2.2 Behaviour

Let: **Bₙ(t)** denote the relevant observable behaviour of version _n_ for test _t_.

Likewise: **Bₙ₊₁(t)** denotes the behaviour of version _n+1_.

A test case is not necessarily just an input value. In a stateful or distributed system, 
it may include an input, environmental conditions, initial state and execution assumptions.

The observation process should remove information that is explicitly defined as irrelevant to behavioural comparison.

For example, a response may contain:

```text
transactionId = 8F21...
timestamp     = 2026-12-02T14:00:01Z
amount        = 100.00
status        = Approved
```

If transaction IDs and timestamps are intentionally nondeterministic and irrelevant to the requirement being tested, the observation function may normalise them.

Formally:  
**Bₙ(t) = _operatorname_ Obs(Pₙ, t)**  

where:  
**_operatorname_ Obs** is the observation function.

---

# 3. RAM Model

The core RAM model is:

**RAM = (D, T, _mathcal_ E, _mathcal_ O, Q)**

where:

| Symbol | Component | Purpose |
|---|---|---|
| **D** | Domain | Defines relevant behavioural space |
| **T** | Test Selection | Selects finite tests from the domain |
| **_mathcal_ E** | Execution/Observation | Produces comparable observations |
| **_mathcal_ O** | Oracle | Determines whether behaviour satisfies the specification |
| **Q** | Decision | Converts evidence into an engineering decision |

Mutation analysis is an additional assurance layer:

**RAM^+ = (D, T, _mathcal_ E, _mathcal_ O, Q, M<sub>P</sub>, M<sub>O</sub>)**

where:  
- **M<sub>P</sub>** = application mutation analysis;
- **M<sub>O</sub>** = oracle mutation analysis.

The distinction is fundamental.

RAM does not merely ask:

> "Did version **n+1** produce the same result?"

It asks:

> "Did version **n+1** preserve all behaviour that the specification requires to remain unchanged, 
> while permitting behaviour that is intentionally changed?"

---

# 4. Principle 1 — Difference Is Not Regression

The first RAM principle is:

```
Behavioural difference ≠ regression
```

Suppose:

**Bₙ(t) ≠ Bₙ₊₁(t)**

This establishes only that the versions behaved differently for **t**.

The difference may be:

1. intentional;
2. required;
3. acceptable;
4. irrelevant;
5. caused by environmental variation;
6. caused by nondeterminism;
7. an actual regression.

Therefore, a comparison engine must not simply implement:

```text
if old != new
    regression
```

Instead, the difference must be evaluated against the relevant specification.

---

# 5. Principle 2 — The Specification Has Priority Over the Implementation

Let:  
**S**  
represent the applicable specification.

The specification may consist of:

- requirements;
- business rules;
- contracts;
- invariants;
- acceptance criteria;
- compatibility requirements;

represent the applicable specification.

The specification may consist of:

- requirements;
- business rules;
- contracts;
- invariants;
- acceptance criteria;
- compatibility requirements;
- API contracts;
- security requirements;
- domain rules.

The fundamental relationship is:

**P ⊨ S**

meaning that implementation **P** satisfies specification **S**.

For intentionally changed behaviour, RAM instead evaluates:

**Pₙ₊₁ ⊨ Sₙ₊₁**

where **Sₙ₊₁** contains the approved new requirements.

The applicable specification should therefore distinguish between:
- requirements that must remain unchanged
- requirements that have intentionally changed
- newly introduced requirements
- requirements that are no longer applicable.

---

# 6. Principle 3 — The Test Domain Is Larger Than the Test Set

Let:  
**D**  
be the relevant behavioural domain.

More precisely, the domain may be defined as a subset of all relevant execution conditions:

**D ⊆  X × E × S**

In real systems, the domain may be extremely large or effectively infinite:

**|D| → ∞**

or is otherwise too large to exhaustively test.

Therefore RAM selects a finite subset:

**T ⊆  D**

where, in the general case: 

**|T| < |D|**

This means that every practical RAM result is subject to the quality of the test-selection mechanism.

A **test suite can** therefore **fail** in two fundamentally different ways:

- **Selection failure** → The relevant behaviour was never tested.
- **Oracle failure** → The relevant behaviour was tested, but the oracle failed to recognise the problem.

This distinction is essential.

---

# 7. Principle 4 — The Oracle Is Part of the Assurance System

A comparison mechanism is itself software.

Let:

**C(Bₙ, Bₙ₊₁)**

be a simple comparison function.

It may determine that two behaviours are:

```text
equal
different
```

However, this is not necessarily sufficient to determine whether a regression exists.

A stronger oracle is:

**_mathcal_ O(S, Bₙ, Bₙ₊₁) → {Accept, Reject, Inconclusive}**

The oracle therefore answers:

> "Given the applicable specification and the observed behaviour of the two versions, is the change acceptable?"

For clarity, the oracle may evaluate a specification containing both unchanged requirements and approved changes. 
We can represent this as:

**S<sub>Δ</sub> = (S<sub>unchanged</sub>, S<sub>changed</sub>, A)**

where ___A___ represents approved change and acceptance criteria.

The oracle must itself be subject to verification.

This leads to the second major RAM principle:

> [!IMPORTANT]
> **The comparison mechanism is not automatically evidence of its own correctness**

---

# 8. Principle 5 — Evidence Independence

Evidence generated from the implementation cannot automatically be regarded as independent evidence of the implementation's correctness.

For example:

```text
AI-generated application
        +
AI-generated tests
        +
AI-generated oracle
```

does not necessarily provide three independent sources of evidence.

All three may contain the same misunderstanding.

RAM therefore recommends recording evidence provenance:

**EVIDENCE = (source, method, independence, version)**

For example:

| Evidence | Source | Method | Independence |
|---|---|---|---|
| Application | AI-assisted | implementation | — |
| Unit tests | AI-assisted | automated tests | low/medium |
| Requirements | human-approved | specification | high |
| Oracle | independently designed | differential comparison | high |
| Mutation testing | automated | fault injection | requires independent expected results |

The objective is not to prohibit AI-generated artefacts.  
**The objective is to avoid counting correlated evidence as independent evidence.**

Independence is a matter of provenance and design, not simply whether different tools or people were involved. 
Two artefacts created independently may still share the same incorrect assumption.

---

# 9. RAM Workflow

The complete RAM workflow is:

```text
        SPECIFICATION
                │
                ▼
        ┌───────────────┐
        │ DOMAIN D      │
        │ What matters? │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ TEST SET T    │
        │ What to test? │
        └───────┬───────┘
                │
        ┌───────┴───────┐
        ▼               ▼
    VERSION n      VERSION n+1
        │               │
        └───────┬───────┘
                ▼
        ┌───────────────┐
        │ EXECUTION     │
        │ & OBSERVATION │
        └───────┬───────┘
                │
            Bₙ(t), Bₙ₊₁(t)
                │
                ▼  SPECIFICATION
        ┌───────────────┐ |
        │ ORACLE Ω      │◄┘ 
        │               │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ DECISION Q    │
        └───────────────┘

    ┌──────────────────────────┐
    │ MUTATION ANALYSIS        │
    │                          │
    │ Application ──► M_P      │
    │ Oracle      ──► M_O      │
    └──────────────────────────┘
```

---

# 10. Stage D — Behavioural Domain

The domain definition identifies the behaviour that is relevant to regression analysis.

A domain should describe:

- inputs
- valid ranges
- invalid ranges
- environmental conditions
- state
- relevant external dependencies
- expected invariants
- behaviour explicitly excluded from comparison.

For example:

```text
Domain:
    Loan amount: £1,000–£2,000,000
    Term: 1–40 years
    Interest rate: 0–20%
    Currency: GBP
    State: new application
    Output: monthly repayment
```

A domain may be divided into equivalence classes:

**D = D₁ ∪  D₂ ∪ ... ∪  Dₙ**

For example:

```text
interest rate < 0
interest rate = 0
0 < interest rate < threshold
interest rate = threshold
interest rate > threshold
```

The domain should not be defined solely by the existing implementation. 
Ideally, it is derived from the specification.

The domain definition should also identify whether the classes are mutually exclusive 
and whether they collectively cover the intended scope. 
Otherwise, a coverage metric based on those classes may be misleading.

---

# 11. Stage T — Test Selection

RAM defines:

**T = f(D, R, C)**

where:

- **D** = domain;
- **R** = risk model;
- **C** = available testing cost/capacity.

A conceptual value function is:

**V(t) = Risk(t) × Impact(t) × DetectionPotential(t)**

The selected test set can then be viewed as an optimisation problem:
```text
T^* = arg maxₜ₍T ⊆ D₎ Σ_{t∈T} V(t)
```

subject to:

**Cost(T) ≤ C**

This is a conceptual model rather than a mandatory optimisation algorithm.
The risk, impact and detection-potential terms need defined assessment scales 
if the expression is to be used quantitatively.

A practical RAM test corpus should normally contain a combination of:

- existing regression tests;
- change-related tests;
- boundary tests;
- equivalence-class representatives;
- historical defect cases;
- property-based tests;
- metamorphic tests;
- adversarial cases;
- generated cases;
- mutation-derived cases.

The selection rationale should be recorded. Merely having a large test suite 
does not demonstrate that the relevant behavioural domain is adequately represented.

---

# 12. Stage E — Execution and Observation

Every selected test is executed against both versions under controlled conditions.

For:

**t ∈ T**

the observation process produce:

**Bₙ(t) = _operatorname_ Obs(Pₙ, t)**

and:

**Bₙ₊₁(t) = _operatorname_ Obs(Pₙ₊₁, t)**

Ideally, the environmental conditions for the two executions are equivalent:

**Eₙ ≈ Eₙ₊₁**

where the approximation means equivalence with respect to the environmental variables relevant to the test. 
It does not necessarily mean that every infrastructure detail must be identical.

Relevant environmental variables may include:

- operating system
- runtime version
- configuration
- database state
- locale
- time zone
- feature flags
- external service responses
- network conditions.

Where exact environmental equivalence is not possible, the differences should be documented and their potential effect on the observations assessed.

The execution record should contain sufficient metadata to reproduce the observations.

Execution failures, unavailable dependencies and incomplete observations must not silently be treated as successful comparisons.

---

# 13. Stage O — Oracle

For each test  
**t ∈ T**  

the oracle evaluates:

**qₜ = _mathcal_ O(S<sub>Δ</sub>, Bₙ(t), Bₙ₊₁(t))**

where:  
**qₜ ∈ {Accept, Reject, Inconclusive}**

A useful classification is:

- **Accept** - The observed behaviour is consistent with the applicable specification.
- **Reject** - The observed behaviour constitutes an unacceptable change.
- **Inconclusive** - The evidence is insufficient to make a reliable decision.

The evidence is insufficient to make a reliable decision.

The third state is important.

A system should not be forced to produce a binary answer merely because the software cannot establish one.

For example, an execution failure caused by an unavailable external dependency may make the comparison inconclusive. 
It should not automatically be classified as either an application regression or an acceptable result.

---

# 14. Stage Q — Decision

The overall decision is:
```text
Q(T)= {
         Reject & ∃ t:qₜ = Reject
         Inconclusive & ∃! Reject ∧ ∃ t:qₜ = Inconclusive
         Accept &  ∀ t:qₜ=Accept
}
```

The test set must be non-empty, and all selected tests must have a valid outcome. 
An incomplete execution must be represented as inconclusive rather than omitted from the decision.

The interpretation of `NoDetectedRegression` must be carefully defined.

The preferred engineering statement is:

> **No regression was detected within the tested domain under the tested conditions.**

It should not be reported as:

> **The software contains no regression.**

The latter would generally exceed the evidence available from finite testing.

---

# 15. Differential Regression

For unchanged behaviour, a simple differential test can be represented as:

**Δ(t) = Bₙ₊₁(t) - Bₙ(t)**

For non-numeric behaviour, the equivalent relation is more general:

**Bₙ(t) ≡  Bₙ₊₁(t)**

However:

**Bₙ(t) ≢ Bₙ₊₁(t)**

means only that a difference exists.

Therefore:

```text
Difference → Oracle → Decision
```

rather than:

```text
Difference → Regression
```

The comparison mechanism identifies differences. The specification-aware oracle determines whether those differences are acceptable.

---

# 16. Intentional Changes

Suppose version ___n___ returns:

```text
10.00
```

and version ___n+1___ returns:

```text
10.50
```

A raw comparator reports:

```text
DIFFERENT
```

But if the requirement for ___n+1___ explicitly changed the calculation, the correct result may be:

```text
EXPECTED CHANGE
```

Therefore RAM should support at least four practical classifications:

| Classification | Meaning |
|---|---|
| Equal | Behaviour unchanged |
| Expected change | Behaviour changed as specified |
| Regression | Behaviour changed incorrectly |
| Inconclusive | Evidence insufficient |


These classifications describe the nature of the observed comparison. They should be distinguished from the oracle's three decision outcomes:

| Oracle outcome | Possible behavioural classification |
|---|---|
| Accept | Equal |
| Accept | Expected change |
| Reject | Regression |
| Inconclusive | Inconclusive |


This distinction resolves an important ambiguity: an approved change and unchanged behaviour are both acceptable outcomes, but they are not the same kind of observation.

---

# 17. Mutation Testing

Mutation testing is incorporated into RAM at two separate levels.

## 17.1 Application Mutation Testing

Let:  
**M<sub>P</sub>**  
be the set of mutants created by deliberately introducing plausible defects into **P**.

The application test suite should detect these defects.

The mutation score is:

**MS<sub>P</sub> = KilledMutants / NonEquivalentMutants**

Equivalent mutants should not normally be included in the denominator because 
they cannot be distinguished from the original program by any test.
Invalid or non-executable mutants should also be reported separately rather than silently counted as surviving mutants.

---

# 18. Oracle Mutation Testing

The comparison mechanism is also mutated.

Let:  
**M<sub>O</sub>**  
be the set of mutants generated by deliberately introducing plausible defects into the oracle.

Examples include:

```csharp
value <= limit
```

changed to:

```csharp
value < limit
```

or:

```csharp
Math.Abs(a - b) <= 0.01
```

changed to:

```csharp
Math.Abs(a - b) <= 0.10
```

Other oracle mutations include:

- removing a field comparison;
- changing `AND` to `OR`;
- changing case sensitivity;
- ignoring an error condition;
- accepting an invalid expected change;
- always returning `true`;
- always returning `false`.

The oracle mutation score is:

**MS<sub>O</sub> = KilledOracleMutants / NonEquivalentOracleMutants**

This produces an important distinction:

**MS<sub>P</sub> ≠ MS<sub>O</sub>**

A strong application test suite does not imply a strong oracle.

---

# 19. Two-Dimensional Mutation Assessment

RAM can therefore report: **(MS<sub>P</sub>, MS<sub>O</sub>)** 
rather than a single mutation score.

For example:

| Application | Oracle | Interpretation |
|---:|---:|---|
| High | High | Strong evidence in both dimensions |
| High | Low | Tests may be strong, but comparison mechanism is weak |
| Low | High | Oracle tests may be effective, but application tests provide weak fault detection |
| Low | Low | Weak evidence overall |

This two-dimensional view is one of the important distinguishing features of RAM.

The scores should be interpreted in the context of the mutation operators, mutant set and test environment. 
A high score does not, by itself, establish correctness.

---

# 20. False Positives and False Negatives

Let:  
**R^*(t)**  
represent the independently established, specification-based regression classification for test (t), and:

**^R(t)**  
represent the binary regression classification produced by the implemented RAM oracle.

A false positive occurs when:

**R^*(t) = 0**

but:

**^R(t) = 1**

A false negative occurs when:

**R^*(t) = 1**

but:

**^R(t) = 0**

False negatives are particularly important in regression analysis.

Conceptually:

**FN = FN<sub>selection</sub> + FN<sub>oracle</sub>**   

This is a conceptual decomposition, not necessarily a statistical additive identity.

A regression may be missed because:

1. the relevant behaviour was not selected for testing;
2. the behaviour was tested but the oracle failed to recognise the regression.

RAM therefore requires both **test-selection assurance** and **oracle assurance**.

---

# 21. Required RAM Artefacts

A production implementation of RAM should produce an auditable evidence package.

At minimum:

### A. Domain specification

```text
domain.json
```

containing:

- domain definition;
- assumptions;
- exclusions;
- equivalence classes;
- relevant requirements.

### B. Test-selection specification

```text
test-selection.json
```

containing:

- selected tests;
- selection rationale;
- risk classification;
- source of each test.

### C. Version metadata

```text
versions.json
```

containing:

- version **n**;
- version **n+1**;
- source commit;
- build identifier;
- runtime;
- environment.

### D. Execution evidence

```text
execution.json
```

containing:

- test identifier;
- inputs;
- environment;
- execution status;
- captured observations.

### E. Oracle decisions

```text
oracle-results.json
```

containing:

- expected behaviour;
- observed behaviour;
- comparison result;
- classification;
- reason.

### F. Mutation results

```text
mutation-results.json
```

containing separate results for:

- application mutants;
- oracle mutants.

### G. Final report

```text
ram-report.json
ram-report.html
```

containing the overall decision and evidence summary.

These artefacts are a proposed minimum structure, not a prescribed file format. 
An implementation may use other formats, provided the evidence remains traceable and reproducible.

---

# 22. Evidence Provenance

Every important result should be traceable.

A useful evidence tuple is:

**e = (source, version, test, environment, method, result)**

For example:

```text
source:
    Git commit 8c31...

version:
    1.4.0

test:
    LOAN-BOUNDARY-017

environment:
    .NET 10 / Windows / UK locale

method:
    differential execution

result:
    Reject

reason:
    repayment differs from approved specification
```

This makes the regression decision auditable rather than merely reporting a final Boolean result.

Evidence provenance should also identify the origin of the requirements, tests, 
oracle rules and approval decisions where these materially affect the result.

---

# 23. RAM Algorithm

A high-level RAM algorithm can be expressed as follows.

```text
RAM(n, n+1, Specification):

    D ← define behavioural domain from Specification

    T ← select tests from D
         using risk, boundaries, history,
         properties, changes and available capacity

    if T is empty:
        return Inconclusive

    for each test t in T:

        Eₙ ← execute n under controlled conditions
        Eₙ₊₁ ← execute n+1 under controlled conditions

        Bₙ ← observe(Eₙ)
        Bₙ₊₁ ← observe(Eₙ₊₁)

        result ← Oracle(
            Specification,
            Bₙ,
            Bₙ₊₁
        )

        record(
            t,
            Bₙ,
            Bₙ₊₁,
            result
        )

    if any result = Reject:
        Decision ← Regression

    else if any result = Inconclusive:
        Decision ← Inconclusive

    else:
        Decision ← NoDetectedRegression

    perform application mutation analysis

    perform oracle mutation analysis

    generate evidence package

    return Decision and Evidence
```

Mutation analysis may be scheduled separately from each individual regression run, 
but its results should be associated with the relevant version of the application, test suite and oracle.

---

# 24. More Formal Algorithm

Let:

**T = {t₁, t₂, ..., tₘ}**

For each: **tᵢ ∈ T** calculate:

**Bₙ(tᵢ) = _operatorname_ Obs(Pₙ, tᵢ)**

and:

**Bₙ₊₁(tᵢ) = _operatorname_ Obs(Pₙ₊₁, tᵢ)**

Then:

**qᵢ = mathcal O(S<sub>Δ</sub>, Bₙ(tᵢ), Bₙ₊₁(tᵢ))**

The overall decision is:
```
Q = {
         Regression ∧ ∃ i:qᵢ = Reject
         Inconclusive ∧ !∃ i:qᵢ = Reject ∧ ∃ i:qᵢ = Inconclusive
         NoDetectedRegression ∧ ∀ i:qᵢ = Accept
}
```

subject to:

**|T| > 0**

and complete execution of the selected test set.

The result is therefore:

**RAM(Pₙ, Pₙ₊₁, S<sub>Δ</sub>, T) → (Q,Evidence)**


rather than merely:

**RAM → Boolean**


---

# 25. Worked C# Example

Consider a simple mortgage repayment component. 
Assume that the annual interest rate is represented as a decimal fraction: for example, 0.05m represents 5%.

Version **n**:

```csharp
public decimal CalculateMonthlyPayment(
    decimal principal,
    decimal annualRate,
    int years)
{
    if (principal <= 0)
        throw new ArgumentOutOfRangeException(nameof(principal));

    if (annualRate < 0)
        throw new ArgumentOutOfRangeException(nameof(annualRate));

    if (years <= 0)
        throw new ArgumentOutOfRangeException(nameof(years));

    var monthlyRate = annualRate / 12m;
    var months = years * 12;

    if (monthlyRate == 0)
        return principal / months;

    var factor = (decimal)Math.Pow(
        (double)(1 + monthlyRate),
        months);

    return principal * monthlyRate * factor
           / (factor - 1);
}
```

Suppose version **n+1** has been modified.

```csharp
public decimal CalculateMonthlyPayment(
    decimal principal,
    decimal annualRate,
    int years)
{
    if (principal <= 0)
        throw new ArgumentOutOfRangeException(nameof(principal));

    if (years <= 0)
        throw new ArgumentOutOfRangeException(nameof(years));

    var monthlyRate = annualRate / 12m;
    var months = years * 12;

    if (annualRate == 0)
        return principal / months;

    var factor = (decimal)Math.Pow(
        (double)(1 + monthlyRate),
        months);

    return principal * monthlyRate * factor
           / (factor - 1);
}
```

At first sight, the change may appear harmless.

The zero-interest condition changed from:

```csharp
monthlyRate == 0
```

to:

```csharp
annualRate == 0
```

For this particular formula those conditions are mathematically equivalent because:
```csharp
monthlyRate = annualRate / 12
```

Consequently, the change to the zero-interest condition should not necessarily constitute a regression.

However, the second implementation has also removed the negative-interest validation.

This demonstrates why a review of a single changed expression, or a simple textual comparison, 
may not be sufficient to establish behavioural equivalence.

---

# 26. A More Interesting Regression

Suppose version ___n+1___ instead contains:

```csharp
if (annualRate < 0)
    return principal / months;
```

and the negative-interest validation has been removed. 
The implementation now behaves differently for negative interest rates.

Assume the specification states:

```text
Negative interest rates are invalid input
and must result in a validation error.
```

A test could be:

```csharp
var result = CalculateMonthlyPayment(
    100_000m,
    -0.01m,
    20);
```

Version ___n___:

```text
ArgumentOutOfRangeException
```

Version ___n+1___:

```text
Approximately £416.67
```

The differential comparison detects:

**Bₙ(t) ≠ Bₙ₊₁(t)**

The oracle then evaluates the difference against the specification:

**_mathcal_ O(S<sub>Δ</sub>, Bₙ(t), Bₙ₊₁(t)) = Reject**

Therefore:

**Q = Regression**


This example illustrates the complete RAM reasoning chain:
1. the negative-interest case belongs to the defined domain
2. the test-selection mechanism includes that case
3. both versions execute under comparable conditions
4. their observations differ
5. the oracle evaluates the difference against the validation requirement
6. the decision identifies an unacceptable behavioural change.

---

# 27. C# Representation of a RAM Result

A simple implementation could represent the result as:

```csharp
public enum RamDecision
{
    Accept,
    Reject,
    Inconclusive
}

public sealed record RamResult(
    string TestId,
    object? VersionNObservation,
    object? VersionN1Observation,
    RamDecision Decision,
    string Reason);
```

The comparison itself should not automatically decide that a difference is a regression.

For example:

```csharp
public RamResult Analyse(
    TestCase test,
    Observation oldObservation,
    Observation newObservation)
{
    if (Equivalent(oldObservation, newObservation))
    {
        return new RamResult(
            test.Id,
            oldObservation,
            newObservation,
            RamDecision.Accept,
            "No relevant behavioural difference.");
    }

    if (IsApprovedChange(test, oldObservation, newObservation))
    {
        return new RamResult(
            test.Id,
            oldObservation,
            newObservation,
            RamDecision.Accept,
            "Behavioural change is explicitly approved.");
    }

    if (IsRegression(test, oldObservation, newObservation))
    {
        return new RamResult(
            test.Id,
            oldObservation,
            newObservation,
            RamDecision.Reject,
            "Observed behaviour violates the applicable specification.");
    }

    return new RamResult(
        test.Id,
        oldObservation,
        newObservation,
        RamDecision.Inconclusive,
        "The available evidence is insufficient.");
}
```

The methods `Equivalent`, `IsApprovedChange` and `IsRegression` are illustrative placeholders. 
In a real implementation, their rules must be derived from explicit specifications 
and acceptance criteria, rather than being treated as self-validating comparison logic.

The important architectural separation is:

```text
Execution
    ↓
Observation
    ↓
Difference detection
    ↓
Specification-aware oracle
    ↓
Decision
```

rather than:

```text
Execution
    ↓
old != new
    ↓
Regression
```

---

# 28. Testing the Oracle

The oracle itself must be tested.

Suppose:

```csharp
bool IsWithinTolerance(
    decimal expected,
    decimal actual)
{
    return Math.Abs(expected - actual) <= 0.01m;
}
```

A mutation operator may change:

```csharp
<=
```

to:

```csharp
<
```

The mutation therefore becomes:

```csharp
return Math.Abs(expected - actual) < 0.01m;
```

A suitable oracle test should contain a boundary case:

```csharp
expected = 100.00m;
actual   = 100.01m;
```

The original oracle returns:

```text
true
```

The mutant returns:

```text
false
```

The test therefore kills the mutant.

This demonstrates a general RAM principle:

> [!IMPORTANT]
> **Boundary tests are important not only for application logic but also for the logic used to judge application behaviour.**

The expected result of the boundary test must itself be independently justified. 
Otherwise, the test may reproduce the same incorrect assumption as the oracle.

---

# 29. Testing the Comparison Mechanism Itself

Consider a deliberately defective comparator:

```csharp
bool Equivalent(
    Observation oldValue,
    Observation newValue)
{
    return true;
}
```

This comparator will report every pair of observations as equivalent.

A naïve regression test suite could fail to detect this if it contains no independently verified cases where a known difference must be rejected.

Mutation testing exposes this weakness.

The mutant:

**C'(x,y) = True**

should be killed by at least one oracle test.

Therefore:

**MS<sub>O</sub> > 0**

provides evidence that the test suite has some ability to detect defects in the comparison mechanism.

However, a non-zero score alone is not sufficient to establish a strong oracle. 
The score must be interpreted alongside the number and nature of the mutants, 
the mutation operators used and the boundary conditions represented in the tests.

---

# 30. RAM Metrics

RAM should not rely on a single metric.

Useful metrics include:

## 30.1 Test Selection Coverage

A conceptual measure of how much of the defined domain is represented:

**DSC = CoveredDomainClasses / DefinedDomainClasses**

This is not equivalent to code coverage.

Its usefulness depends on how domain classes are defined. 
A poorly partitioned domain can produce a misleadingly high result.

## 30.2 Differential Coverage

The proportion of selected tests actually executed against both versions with valid observations:

**DC = TestsExecutedAgainstBothVersions / |T|**

An execution failure or incomplete observation should not count as a successfully executed differential test.

## 30.3 Oracle Determination Rate

**ODR = DeterminateOracleResults / |T|**

where:

**DeterminateOracleResults = Accept + Reject**

A low ODR indicates that the system frequently produces inconclusive results.

## 30.4 Regression Detection Rate

For a validated set of seeded regressions:

**RDR = KnownRegressionsDetected / KnownRegressionsInjected**

This is an empirical metric and should not be confused with a proof of detection completeness.

The seeded regressions must have independently established expected outcomes. 
The result also depends on the representativeness of the seeded fault set.

## 30.5 False-Negative Rate

For a suitably controlled experimental population:

**FNR = FalseNegatives / ActualRegressions**

This metric is meaningful only when the actual regression population is independently established.

## 30.6 Application Mutation Score

**MS<sub>P</sub> = KilledApplicationMutants / NonEquivalentApplicationMutants**


## 30.7 Oracle Mutation Score

**MS<sub>O</sub> = KilledOracleMutants / NonEquivalentOracleMutants**

## 30.8 Evidence Independence

Evidence independence is difficult to reduce to one universal numerical metric.

RAM should therefore initially treat it as a documented attribute rather than pretending 
that a precise numerical value can always be calculated.

For example:

```text
HIGH
MEDIUM
LOW
UNKNOWN
```

This avoids creating a mathematically precise-looking metric without a defensible measurement basis.

# 31. RAM Quality Profile

A RAM implementation can therefore be described by:

**RAM Profile = (DQ, TS, DC, ODR, MS<sub>P</sub>, MS<sub>O</sub>, EI)**

where:

- **DQ** = domain quality;
- **TS** = test-selection quality;
- **DC** = differential coverage;
- **ODR** = oracle determination rate;
- **MS<sub>P</sub>** = application mutation score;
- **MS<sub>O</sub>** = oracle mutation score;
- **EI** = evidence-independence assessment;

The first, second and last elements are qualitative assessments unless a defined measurement rubric is introduced. 
The remaining elements can be measured quantitatively, subject to the definitions and limitations described above.

This is preferable to reporting only:

```text
Regression tests: 98% passed
```

because the latter says little about the quality of the comparison mechanism itself.

---

# 32. AI-Generated Software

RAM does not require different mathematical rules for AI-generated software.

The fundamental model remains:

**Pₙ → Pₙ₊₁**

The difference is in the **risk and evidence profile**.

For AI-assisted development, RAM should explicitly record:

- whether the implementation was AI-generated;
- whether tests were AI-generated;
- whether the oracle was AI-generated;
- whether requirements were independently reviewed;
- whether generated code and tests originated from the same prompt/context;
- whether independent human/domain validation was performed.

For example:

```text
Implementation:
    AI-assisted

Unit tests:
    AI-assisted

Requirements:
    Human-approved

Regression oracle:
    Independently designed

Mutation testing:
    Automated

Acceptance decision:
    Human-approved
```

> [!IMPORTANT]
> The critical principle is:  
> **AI-generated evidence is not automatically independent evidence**

The same principle also applies to non-AI software.

---

# 33. What RAM Does Not Claim

RAM deliberately does **not** claim:

### Claim 1

> "The versions are mathematically proven equivalent."

Ordinary software testing cannot generally establish this over an unlimited domain.

### Claim 2

> "A high mutation score proves correctness."

It does not.

### Claim 3

> "A high code-coverage percentage proves regression safety."

It does not.

### Claim 4

> "A detected difference is a defect."

It is not necessarily.

### Claim 5

> "No detected difference proves that no regression exists."

It does not.

### Claim 6

> "An AI-generated test suite is independent evidence."

Not necessarily.

These limitations are part of the model rather than weaknesses that should be hidden.

---

# 34. Core RAM Axioms and Principles

The proposed model can be condensed into the following principles.

### Axiom 1 — Domain

Regression analysis is performed over a defined behavioural domain: **D**

### Axiom 2 — Selection

A finite test set is selected: **T ⊆ D**

### Axiom 3 — Observation

Both versions must be observed under sufficiently controlled and comparable conditions: **Bₙ(t), Bₙ₊₁(t)**

### Axiom 4 — Difference

A behavioural difference is evidence of change, not automatically evidence of regression:
**Difference ≠ Regression**

### Axiom 5 — Specification

Regression classification requires a specification or explicitly justified acceptance criterion:

**_mathcal_ O(S<sub>Δ</sub>, Bₙ, Bₙ₊₁)**

### Axiom 6 — Decision

The final result must distinguish at least acceptable, unacceptable, and insufficient evidence.

### Axiom 7 — Oracle Assurance

The oracle itself is part of the assurance mechanism and must be tested.

### Axiom 8 — Mutation

Mutation testing may be applied independently to both: **P** and **_mathcal_ O**

### Axiom 9 — Independence

Evidence should be independently justified where practicable.

### Axiom 10 — Epistemic Limitation

A finite test result establishes evidence over the tested domain, not universal correctness.

---

# 35. Minimal RAM Conformance Requirements

An implementation claiming **RAM-conformant regression analysis** should, at minimum:

1. define the behavioural domain;
2. document the selected test set;
3. execute both versions under controlled conditions;
4. capture externally relevant observations;
5. distinguish behavioural differences from regressions;
6. use an explicitly defined oracle;
7. support an inconclusive result;
8. retain evidence linking the decision to individual tests;
9. document the provenance of important evidence;
10. test the oracle/comparison mechanism;
11. report limitations of the tested domain;
12. distinguish "no detected regression" from proof of absence of regression.

A higher-assurance RAM implementation should additionally provide:

13. application mutation testing;
14. oracle mutation testing;
15. boundary and equivalence-class analysis;
16. property-based or metamorphic testing;
17. reproducible execution environments;
18. machine-readable evidence;
19. traceability to requirements;
20. independent review of critical oracle rules.

These are proposed conformance criteria for the RAM model, not requirements taken from an existing ISO/IEC/IEEE standard.

---

# 36. The Complete RAM Model

The complete model can therefore be represented as:

**RAM^+ = (D, T, _mathcal_ E, _mathcal_ O, Q, M<sub>P</sub>, M<sub>O</sub>)**

with:

**T = f(D,R,C)**  
**Bₙ(t) = _operatorname_ Ob(Pₙ, t)**  
**Bₙ₊₁(t) = _operatorname_ Ob(Pₙ₊₁, t)**    
**qₜ = _mathcal_ O(S<sub>Δ</sub>, Bₙ(t), Bₙ₊₁(t))**

and:
```text
Q = {
      Regression ∧ ∃t : qₜ = Reject
      Inconclusive ∧ !∃Reject ∧ ∃t : qₜ = Inconclusive
      NoDetectedRegression ∧ ∀t : qₜ = Accept
}
```

while:  
**MS<sub>P</sub> = KilledApplicationMutants / NonEquivalentApplicationMutants**

and:  
**MS<sub>O</sub> = KilledOracleMutants / NonEquivalentOracleMutants**

provide separate measures of fault-detection capability.

---

# 37. Central RAM Proposition

The central proposition of RAM can be stated succinctly:

> [!IMPORTANT]
> **A regression cannot be established merely by observing that two software versions differ.**
> **It requires a defined behavioural domain, representative test selection, controlled observation of both versions,** 
> **and an explicitly justified oracle capable of distinguishing acceptable change from unacceptable change.** 

> [!IMPORTANT]
> **Because the oracle and test-selection mechanisms are themselves potential sources of error,** 
> **their fault-detection capability must also be evaluated.**

This gives RAM a stronger foundation than a conventional "compare old output with new output" mechanism.

The complete reasoning chain is:

```text
Specification
 → 
Domain
 → 
Test \ Selection
 → 
Execution
 → 
Observation
 → 
Comparison
 → 
Oracle
 → 
Decision
```

with:

```text
Mutation \ Testing
       → 
Application \ Assurance
       +
Oracle \ Assurance
```

and:
```text
Evidence ≠ Proof
```

---

# 38. Engineering Interpretation

RAM should therefore be understood not as a single comparison algorithm, but as an **assurance architecture**.

A conventional regression mechanism asks:

> "Did the output change?"

RAM asks a sequence of increasingly precise questions:

1. **What behaviour matters?**
2. **Which behaviour have we selected to test?**
3. **Did both versions execute under comparable conditions?**
4. **What behaviour did they actually exhibit?**
5. **Is the observed difference relevant?**
6. **Is the difference allowed by the specification?**
7. **Can we trust the mechanism that made that judgement?**
8. **How strong is the evidence that our tests would detect faults in both the application and the oracle?**

This distinction is particularly important for modern software systems in which:

- changes are large;
- dependencies change;
- systems are distributed;
- behaviour is partially nondeterministic;
- tests are automatically generated;
- code is generated or assisted by AI;
- the test oracle itself is implemented as software.

RAM therefore treats regression analysis as a **chain of evidence**, rather than as a simple equality comparison between two outputs.

---

# 39. Proposed RAM Statement

For use as a concise definition in a technical paper:

> Important: **The Regression Analysis Model (RAM) is a specification-driven software-assurance framework for analysing behavioural changes between software versions.**
>
> **RAM defines the relevant behavioural domain, selects a finite and justified test set, executes successive versions under controlled conditions,** 
> **captures their externally relevant behaviour, evaluates observed differences against an explicitly defined oracle, and produces an evidence-qualified decision.**
> **RAM additionally evaluates the fault-detection capability of both the application test suite and the oracle through mutation testing.**
>
> **RAM distinguishes behavioural difference from regression and "no detected regression" from proof of correctness. 
> Its purpose is therefore not to prove that a software version is defect-free, but to provide a structured, traceable
> and empirically assessable basis for determining whether a software change has introduced unacceptable behavioural change within the analysed domain.**

---

# Takeaways

Please remmber that describing RAM as a proposed formal engineering model rather than an established formal standard. 

I hope you will undertake the implementation and experimental evaluation of the RAM model within a C#/.NET environment, 
using a mortgage loan example as a small-scale reference implementation, and a more realistic application as a case study for validation purposes.

## See also

- [Mutation testing – Part 1](./Mutation_testing_Part_1.md)
- [Mutation testing – Part 2](./Mutation_testing_Part_2.md)
- [Mutation testing – Part 3](./Mutation_testing_Part_3.md)
- [Mutation testing – Part 4](./Mutation_testing_Part_4.md)
- [Mutation testing – Part 5](./Mutation_testing_Part_5.md)
- [Mutation testing – Part 6](./Mutation_testing_Part_6.md)
- [Mutation testing – Part 7](./Mutation_testing_Part_7.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)