# Mutation Testing – Part 6: Test-Oracle Problem

<img src="./../Images/Collaborative_Mutation_Testing_Workshop.png" alt="Collaborative mutation testing" width="800" style="float: right; margin-left: 10px;">

_When discussing mutation testing and regression testing, we essentially encounter the test-oracle problem._

_But, if the comparison engine says: **version n and n+1 are equivalent**,_
_then how do we know that the comparison engine itself is correct?_
_And let's ask the same question if it says: there is a regression._

_So now identify the central weakness of our differential testing approach._
_How do we know that this isn't a **false positive**?_

## The comparison function as a part of the system under test

Suppose we define:

**C(Oₙ, Oₙ₊₁) → {equal, different}**

where **C** is our comparison function.

We then have:

```text
Version N ───┐
             ├─> Comparison C ─> PASS/FAIL
Version N+1 ─┘
```

> But now: **Who tests C?**

If **C** is wrong, we can get:

**C(Oₙ, Oₙ₊₁) → equal**

when the applications actually differ in an important way.

- That is a **false negative**.

Conversely:

**C(Oₙ, Oₙ₊₁) → different**

when the difference is harmless.

- That is a **false positive**.

> [!NOTE]
> So yes: **a regression framework can itself introduce bad results**.

## The Classic Oracle Problem

Imagine many comparison engines:

```text
Application
   ↓
Comparison engine A
   ↓
Comparison engine B
   ↓
Comparison engine C
```

Can this guarantee correctness of the comparison engines? Of course not.
We haven't eliminated the problem and still have the same dilemma:
do we know that the comparison engine itself is correct?
We have simply moved it.

**Who verifies C?**

And we cannot solve this simply by adding another comparison layer.

> Ultimately, some trusted source of correctness is required.

> [!IMPORTANT]
> The solution is not one oracle — it is multiple independent sources of evidence.

For software, we would deliberately avoid making one comparison mechanism the sole authority.

Instead:  
**confidence = f(specification, tests, properties, differential comparison, mutation, review)**

For example:

```text
          Expected behaviour
                  │
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
Unit tests    Properties    Differential
    │             │             │
    └─────────────┼─────────────┘
                  ↓
          Regression evidence
```

> The important word is **evidence**, rather than absolute proof.

## Testing of the comparison rules themselves

There is a very practical technique here: test the comparator with deliberately constructed pairs of results.
Suppose the comparator says:

```text
Compare(oldResult, newResult)
```

We don't need the actual application to test it.
Create known pairs:

```text
Old              New             Expected
------------------------------------------
584.59           584.59          Equal
584.59           584.60          Different
Eligible         Eligible        Equal
Eligible         Ineligible      Different
2026-11-23 10:00 10:01           Equal
ABC correlation  XYZ correlation Equal
```

These are tests of the oracle itself.

> [!IMPORTANT]
> But there is still a weakness:  
> **How do we know that those expected answers are correct?**

- For simple rules, human inspection is sufficient.
- For complicated rules, we need stronger techniques.

## Mutation testing as a powerful technique for testing the comparator

Suppose our comparison rule is:

```csharp
return Math.Abs(oldValue - newValue) <= 0.01m;
```

We can deliberately mutate it:

```csharp
return Math.Abs(oldValue - newValue) < 0.01m;
```

or:

```csharp
return Math.Abs(oldValue - newValue) <= 0.10m;
```

or even:

```csharp
return true;
```

Our comparator tests should detect these mutations.

If:

```text
Original comparator → tests pass
Mutated comparator  → tests fail
```

then our comparator test suite has demonstrated that it can detect meaningful defects in the comparator.

This is **mutation testing applied to the test infrastructure itself**.

And that is a very strong idea.

## A deeper problem

Suppose the application produces:

```json
{
  "amount": 584.59,
  "status": "Eligible"
}
```

Our comparison rule says:

```text
amount → compare
status → compare
timestamp → ignore
correlationId → ignore
```

What if someone accidentally changes the rule to:

```text
amount → compare
status → IGNORE
timestamp → ignore
correlationId → ignore
```

The comparator can now completely miss a regression in status.
This is much more dangerous than an incorrectly implemented comparison operator.

We've accidentally changed the **definition of what constitutes observable behaviour**.

> [!IMPORTANT]
> Therefore, **the comparison specification itself must be independently controlled**.

Let's separate three things:

**A. Application**

```text
P
```

**B. Observation**

```text
Obs(P)
```

What aspects of the application are observed?

**C. Oracle**

```text
Ω(Obs(Pₙ), Obs(Pₙ₊₁)) → {equal, different}
```

How do we decide whether the observations are equivalent?

So:

```text
P → Obs → Ω
```

Each layer can introduce an error.

> [!IMPORTANT]
> This is why contracts are so important.

Instead of allowing the comparator to invent the rules, derive the comparison rules from a contract.

For example:

```text
MortgageCalculation
-------------------
MonthlyPayment:
   MUST remain unchanged

Eligibility:
   MUST remain unchanged

Timestamp:
   MAY change

CorrelationId:
   MAY change

Calculation:
   tolerance = £0.01
```

Now **the comparator** isn't deciding what matters.

It **is implementing an externally defined contract**.

```text
        Requirement
            ↓
         Contract
            ↓
     Comparison rules
            ↓
        Comparator
```

This greatly reduces the danger of circular reasoning.

## Something even more fundamental

There is a potential circularity:

> The tests say the application is correct because the oracle says it is correct, and the oracle is correct because its tests say so.

We **cannot escape this through software alone**.

At some point **we need a trusted reference**.

That reference can be:  
- a formally defined requirement
- a mathematical specification
- a business rule
- a manually verified expected result
- an independently implemented algorithm
- a trusted previous implementation
- a domain expert
- a formal proof

The stronger the required assurance, the stronger that reference needs to be.

### An independent implementation

Suppose the production implementation is:

```csharp
decimal CalculatePayment(...)
{
    // complicated production implementation
}
```

Instead of testing it against itself, create an independent reference implementation.

For example:  
```text
Production implementation
         │
         ├───────────────┐
         ↓               ↓
      result A        result B
                         ↑
                  Reference model
```

Then:  
```text
P(x) = R(x)
```

for the test domain.

The important word is **independent**.

If we copy the production algorithm into the test project, we haven't created an independent oracle.
We have simply duplicated the same potential mistake.

> [!NOTE]
> This is where our original mathematical idea becomes powerful.

For a mathematical function, we can sometimes define the specification independently.

For example:

```text
y = ax + b
```

Then the C# implementation can be tested against the mathematical specification.

For more complicated systems, we might define invariants:

```text
x > 0
f(x) >= 0
```

or relationships:

```text
f(2x) = 2f(x)
```

under specified assumptions.

Now the oracle is not:

> "Version _n_ produced this."

It is:

> "The result must satisfy this independently defined property."

That's much stronger.

## The three kinds of regression comparison

### Type 1 — Historical comparison

**Pₙ₊₁(x) ?= Pₙ(x)**

Good for detecting unexpected changes.  
But it assumes version `n` is a trustworthy reference.

### Type 2 — Specification comparison

**Pₙ₊₁(x) ?⊨ S**

where `S` is an independent specification.  
This is stronger.

### Type 3 — Metamorphic/property comparison

**Pₙ₊₁(T(x)) ?= R(Pₙ₊₁(x))**

where `T` is an input transformation and `R` defines the expected relationship.

This is useful when exact expected outputs are difficult to specify.

## Does it make sense to add bad results?

> The direct answer is **Yes**.

A regression-analysis system can produce both:

### False negative

```text
Actual regression
      ↓
bad comparison rule
      ↓
"PASS"
```

This is the dangerous case.

### False positive

```text
Legitimate change
      ↓
overly strict comparison
      ↓
"REGRESSION"
```

This wastes engineering effort but is generally easier to detect.

Therefore:

> **A regression comparator must itself be treated as software requiring verification.**

And now apply exactly the same principles to it:

- unit tests;
- boundary tests;
- property-based tests;
- mutation testing;
- independent reference cases;
- code review;
- controlled versioning of comparison rules.

## The conclusion

We shouldn't say:

> **Regression analysis determines whether version n+1 is correct.**

That's too strong.

A more rigorous statement is:

> [!IMPORTANT]
> **Regression analysis compares the observable behaviour of version n+1 with a defined reference and identifies deviations according to explicitly defined comparison rules.**

Then:

> **Difference ≠ Defect**

and:

> **No detected difference ≠ Proof of correctness**

Those two statements seem to be the key to reconciling the mathematical concept with the ISO concept.

And there is a particularly interesting next step:

> **we can formulate the entire _n → n+1_ regression process mathematically, including the test oracle, false positives/negatives, test selection and mutation testing.**

That gives us a rigorous model of _regression analysis of software versions_, rather than borrowing the statistical word "regression" loosely.

## More rigorous definition of regression analysis

Let's separate four things that are often mixed together:

1. the behaviour of version _n_;
2. the behaviour of version _n+1_;
3. the specification/oracle that says what behaviour is acceptable;
4. the finite set of tests used to observe the two versions.

Then the whole regression process becomes a problem of **detecting unacceptable behavioural differences under incomplete observation**.

![The statistical regression visualisation](../Images/_mt_ex1_intercept_residuals.png)

The visualisation above is about statistical regression rather than software regression.

The distinction is important: **our software model below is not a least-squares model**.

We can generate new data points by running the software with different inputs, but we cannot generate new data points by extrapolating a fitted curve.

### How to read the first chart

The first chart shows a standard linear regression with an estimated intercept:

**ŷ = 8.99 − 0.60x**

with **R² = 0.80**.

The blue points are the observed data. The green line is the fitted regression line. 
The vertical segments represent the **residuals**: 
the differences between the observed response and the value predicted by the fitted line.

For example, where an observed point lies above the green line, the residual is positive; where it lies below the line, the residual is negative.

The value **R² = 0.80** indicates that this fitted linear model accounts for approximately 80% of the variation in the observed response in this dataset.

This does **not** mean that the model is "80% correct". It is a measure of goodness of fit for this statistical model.

![The statistical through-origin residuals visualisation](../Images/_mt_ex1_through-origin_residuals.png)

The second chart fits the same data with the additional constraint that the line must pass through the origin:

**ŷ = 0.00 + 0.81x**

with **R² = 0.52**.

Here the fitted line explains substantially less of the observed variation than the first model.

The residuals also show a more pronounced systematic pattern: 
the fitted values are generally too low for smaller `x` values and too high for larger `x` values.

> This illustrates an important modelling principle: **imposing a mathematical constraint can produce a poorer representation of the observed data 
> when that constraint is not justified by the underlying problem**.

The two charts therefore illustrate statistical model fitting and residual analysis. They do **not** compare software versions `n` and `n+1`, 
and they do not by themselves identify a software regression.

We are modelling software behaviour and comparing two versions. Analysing charts can help explain the general idea of modelling and residuals, 
but the software model below is fundamentally different from a least-squares statistical regression model.

### 1. Model the application

Let a software version be a function:

```text
Pₙ : X × E × S → Y × S'
```

where:  
- **X** = explicit inputs;
- **E** = relevant environment/configuration;
- **S** = initial application state;
- **Y** = observable outputs;
- **S'** = resulting state.

So version **n** is not merely:

```text
x → y
```

but potentially:

```text
(x, e, s) → (y, s')
```

This matters for a real C# application because a function may affect a database, 
publish an event, write a file, call an API, etc.

### 2. Define observable behaviour

We usually don't want to compare every implementation detail.

Define an observation function:

```text
Obs(P, x, e, s)
```

which extracts the behaviour relevant to regression.

For example:

```text
Obs = {return value, database changes, events, HTTP response}
```

while deliberately excluding things such as:  
- correlation IDs;
- timestamps;
- memory addresses;
- internal object identities.

Thus:

```text
Bₙ(x,e,s) = Obs(Pₙ,x,e,s)
```

and:

```text
Bₙ₊₁(x,e,s) = Obs(Pₙ₊₁,x,e,s)
```

are the **observable behaviours** of the two versions.

### 3. Define the test domain

The complete input space is normally enormous:

```text
D = X × E × S
```

We cannot test every element of **D**.

Therefore we select a finite test set:

```text
T = {t₁, t₂, ..., tₘ} ⊆ D
```

This is the test-selection problem.

For every `tᵢ`:

```text
Bₙ(tᵢ)
```

and:

```text
Bₙ₊₁(tᵢ)
```

are observed.

### 4. The naïve regression rule

The simplest possible comparator is:

```text
C(Bₙ,Bₙ₊₁) = {
   0  if Bₙ = Bₙ₊₁
   1  if Bₙ ≠ Bₙ₊₁
}
```

Then:

```text
R(T) = ∃ (t ∈ T) : C(Bₙ(t),Bₙ₊₁(t)) = 1
```

If `R(T)=1`, at least one difference has been detected.

> But this is **not yet a regression detector**.  
> It is merely a **difference detector**.

Why? Because **some differences are intentional**.

### 5. Introduce the specification

Let `S` be the specification of acceptable behaviour.

We can define:

```text
Eqₛ(Bₙ,Bₙ₊₁)
```

as:

> Are the two observed behaviours equivalent according to the specification?

Then the regression decision becomes:

```text
R(T) = ∃ (t ∈ T) : ¬Eqₛ(Bₙ(t),Bₙ₊₁(t))
```

where **Eqₛ** means **equivalent according to the specification**, not necessarily byte-for-byte identical.
That is a much better mathematical definition.

## Example

Suppose:

```text
Version n

Payment = £584.59
Status  = Eligible
Timestamp = 10:00
```

and:

```text
Version n+1

Payment = £584.59
Status  = Eligible
Timestamp = 10:03
```

The raw outputs differ:

```text
Bₙ ≠ Bₙ₊₁
```

but the specification says:

```text
Timestamp is non-functional
```

Therefore:

```text
Bₙ ≡ₛ Bₙ₊₁
```

and:

```text
R(t) = 0
```

No regression.

### The Oracle

> [!NOTE]
> The oracle is the mechanism that implements the specification's decision.

Define:

```text
Ω(S,t,Bₙ,Bₙ₊₁) → {acceptable, regression}
```

This is the comparison engine we discussed earlier.

> [!IMPORTANT]
> The critical point is **Ω ≠ Pₙ** and preferably **Ω is independently justified**.
>
> **Otherwise we risk circular reasoning.**

Let the true specification-based decision be:

**R\*(t)**

but our implemented oracle produces:

**R̂(t)**

Then there are four possibilities.

```text
Reality        Oracle         Result
No regression  No regression  True negative
Regression     Regression     True positive
Regression     No regression  False negative
No regression  Regression     False positive
```

So, **the oracle itself can be wrong**.

Mathematically:

- False negative:

  **R\*(t) = 1, R̂(t) = 0**

- False positive:

  **R\*(t) = 0, R̂(t) = 1**

This is important because **test-system quality is not identical to application-test pass rate**.

### Another error

Even a perfect oracle cannot detect a regression if we never exercise the relevant behaviour.

Suppose the complete domain is **D**, but we test only **T ⊆ D**, and there is a regression at:

**x\* ∈ D / T**

Then:

**Pₙ(x\*) ≠ Pₙ₊₁(x\*)**

but:

**R(T) = 0**

because **x\*** wasn't tested.

This is a **test-selection false negative**.

> Conceptually, therefore, there are two distinct sources of false-negative results—even 
> if we do not assume that they are statistically independent:  
> **FN_selection** and **FN_oracle**

## The complete process

**D ─→ selection ─→ T ─→ Pₙ,Pₙ₊₁ ─→ Bₙ,Bₙ₊₁ ─→ oracle ─→ R̂(T)**

or graphically:

```text
       Finite test set T
               │
   ┌───────────┴───────────┐
   │                       │
   ▼                       ▼
Version n               Version n+1
   │                       │
   ▼                       ▼
 Bₙ(t)                  Bₙ₊₁(t)
   │                       │
   └───────────┬───────────┘
               │
               ▼
           Oracle Ω
               │
   ┌───────────┴───────────┐
   ▼                       ▼
equivalent             different
   │                       │
   ▼                       ▼
  OK                   investigate
```

### Add mutation testing

This is where our original concern about testing the comparison mechanism becomes particularly interesting.

Let **Ω** be our oracle and let **M(Ω)** be a set of mutants of the oracle.

**M(Ω) = {Ω'₁, Ω'₂, ..., Ω'ₖ}**

Each mutation deliberately introduces a plausible defect.

For example:

```csharp
// Correct
return Math.Abs(a - b) <= 0.01m;
```

Mutation:

```csharp
// Mutant
return Math.Abs(a - b) < 0.01m;
```

Another:

```csharp
// Mutant
return Math.Abs(a - b) <= 0.10m;
```

Another:

```csharp
// Mutant
return true;
```

Now run the **oracle's test suite** against these mutants.

- If the test suite detects the mutation, the **mutant is killed**.
- If not, the **mutant survives**.

### The mutation score

Let:

- **K** = number of killed mutants;
- **M** = total number of non-equivalent mutants.

Then:

**MS = K / M**

For example:

**M = 100, K = 93**

gives:

**MS = 93%**

> [!NOTE]
> This doesn't prove the oracle is correct.
>
> But it gives evidence that the tests are capable of detecting deliberately introduced defects.
>
> And this is exactly why mutation testing is more informative than simply counting tests.

### An interesting problem

Some mutants are **equivalent**.  
Suppose the original code is:

```text
if (x > 10)
```

and the mutant is:

```text
if (!(x <= 10))
```

They are logically equivalent for the relevant domain.
No test can distinguish them.

Therefore, the mutant is **equivalent to the original implementation** 
and should not be counted as a failure of the test suite.

This means even mutation analysis has an oracle problem.
There is no escaping the hierarchy:

```text
Specification
     ↓
Oracle
     ↓
Tests of oracle
     ↓
Mutation tests
```

At the top, we eventually need something independently trusted.

## Formalise test selection

We can assign every possible test `t` a value: **V(t)**
representing its expected ability to detect important regressions.

For example:

**V(t) = Risk(t) × ChangeImpact(t) × DetectionProbability(t)**

Then select:

**T\* = arg maxₜ ∑ V(t)**

subject to:

**Cost(T) ≤ C**

This gives a mathematical representation of **risk-based regression-test selection**.  
In practice, this might mean:

```text
Every commit:
   high-impact + fast tests

Pull request:
   affected component + dependencies

Release:
   broad regression suite

Nightly:
   expensive full-system tests
```

## Formalise test coverage

Let:

- **Dᵣ ⊆ D** — be the part of the behavioural domain relevant to a particular risk;
- **T ⊆ D** — be the tested region.

Then an intuitive behavioural coverage measure is:

**Coverageᵣ = |T ∩ Dᵣ| / |Dᵣ|**

In real applications **Dᵣ** is rarely enumerable, so this isn't normally calculated literally.

Instead we approximate it through:  
- requirements coverage
- branch coverage
- condition coverage
- state coverage
- API coverage
- equivalence classes
- boundary coverage
- mutation score.

## Detection vs Correctness

We can now separate two questions.

> **Question A:** Did version _n+1_ change?
>
> Differential testing answers this:
>
> **Bₙ(t) ≠ Bₙ₊₁(t)**

> **Question B:** Is that change wrong?
>
> The oracle/specification answers this:
>
> **Bₙ(t) ≢ₛ Bₙ₊₁(t)**

Therefore:

> **Difference detection ≠ Regression determination**

This is, I think, the most important mathematical distinction in the entire model.

## Final takeaway

### The complete formulation

We can now define the regression process as:

- **Software versions**  
  **Pₙ, Pₙ₊₁**

- **Behaviour domain**  
  **D**

- **Test-selection function**  
  **T(D,Pₙ,Pₙ₊₁,RISK) → T**

- **Observation function**  
  **Obs(P,t) → B**

- **Oracle**  
  **Ω(S,Bₙ,Bₙ₊₁) → {0,1}**  
  where **1** means **"unacceptable regression"**.

- **Regression detector**  
  **R̂(T) = ∃ (t ∈ T) : Ω(S, Bₙ(t), Bₙ₊₁(t)) = 1**

> That is the mathematical core.

### Quantifying confidence

The result isn't:

> "The application is correct."

It is:

> "No regression was detected within the tested domain, using this specification and this oracle."

Formally:

**∀t ∈ T : Ω(S, Bₙ(t), Bₙ₊₁(t)) = 0**

This means:

> **No unacceptable behavioural** difference was detected for the selected test set.

It does **not** imply:

**∀t ∈ D : Pₙ(t) ≡ₛ Pₙ₊₁(t)**

unless you have some much stronger formal proof that **T** adequately represents **D**.

### A complete quality model

Let's summarise the whole approach as:

> **Regression Assurance = Specification +**  
> **Test Selection +**  
> **Differential Observation +**  
> **Oracle Verification +**  
> **Mutation Testing**

with the understanding that these provide **increasing evidence**, not automatic mathematical proof.

The really interesting insight is that **the comparison engine is not outside the regression-testing problem**.
It is itself part of the assurance system and must be tested.

So we effectively have two related regression problems:

- **Test the application**, and
- **Test the mechanism that decides whether the application has regressed**.

The second regression problem is often overlooked.

_...to be continued..._

## See also

- [Mutation testing – Part 1](./Mutation_testing_Part_1.md)
- [Mutation testing – Part 2](./Mutation_testing_Part_2.md)
- [Mutation testing – Part 3](./Mutation_testing_Part_3.md)
- [Mutation testing – Part 4](./Mutation_testing_Part_4.md)
- [Mutation testing – Part 5](./Mutation_testing_Part_5.md)

- [Mutation testing](https://www.linkedin.com/posts/marek-kubis-236ab211_will-mutation-testing-gain-new-life-thanks-share-7456359161153486848-6Afr/)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)
