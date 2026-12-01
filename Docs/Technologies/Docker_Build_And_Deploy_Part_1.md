# Docker Build & Deploy – Part 1: 200 OK, but the website is broken example

<img src="./../Images/Rube_Goldberg_machine_to_solve_200OK_not_working_issue.png" alt="Rube Goldberg debugging" width="800"  style="float: right; margin-left: 10px">

_Has it ever happened that a website looks "strange" after deployment, even though there were no issues when running it locally?_
_In fact, it gets worse: when inspecting the request on the live site using `F12 → Network → CSS`, we see something like this:_
```
bootstrap.css               200
app.css                     200
myapplication...styles.css  200
bootstrap-icons.min.css     200
```

_This is a frustrating situation because the system reports no obvious errors, yet the pages simply do not look the way they were designed,_
_for example, the layout or background colour is missing._

_An error can have many different causes, even when an HTTP 200 OK response is received._
_On the back end, business-logic problems are often easier to diagnose because exceptions, logs and error responses can point us towards the problem._ 
_The situation can be less straightforward on the front end, where all requested resources may appear to load successfully while the UI is still broken._

_Let us therefore focus on one specific and surprisingly common deployment scenario: a .NET 10 Blazor Web App running in Docker,_
_where the browser receives successful HTTP responses but the CSS is not actually being applied as expected._

## Scenario

- The **.NET 10 Blazor Web App**.
- The website is deployed in a **Docker container**. 
- The **fonts/icons work properly**, but
- **Bootstrap layout/background styling does not**.

Possible explanations include:
- the **Bootstrap CSS file is not actually being served in the production container**;
- the CSS file is loading, but **another stylesheet is overriding it**;
- a CSS-isolation stylesheet is missing;
or the production container contains a **different set of static assets from the application build that generated the HTML**.

## Investigating the problem – let's get started

### In the production browser, manually open:
```
https://myapplication.com/lib/bootstrap/dist/css/bootstrap.css
```

If Bootstrap is correctly deployed and the URL resolves to that asset, the browser should display the CSS text.

If you get:
- `404`
- an HTML page
- an empty response
- another error

then **we have found a problem with the requested asset or its delivery**.

### Assuming our physical project contains:
```
wwwroot
 └── lib
     └── bootstrap
         └── dist
             └── css
                 └── bootstrap.css
```

and we currently have:
```
<link rel="stylesheet"
      href="@Assets["lib/bootstrap/dist/css/bootstrap.css"]" />
```

then this is a valid approach for a Blazor Web App using the static asset pipeline.

> [!IMPORTANT]
> **Important**: `@Assets[...]` can resolve an asset to its fingerprinted production URL. Therefore,
> the URL requested by the browser does not necessarily have to be the same literal filename that appears in the source code.

### Next, check: In `DevTools → Elements`

Select an element that should obviously be affected by Bootstrap

For example, a `<div class="container">` or `<nav class="navbar">`.

In the Styles panel search for: `.container` or: `.navbar`.

If Bootstrap is loaded and its rules apply to the element, we should see rules such as:
```
.container {
    --bs-gutter-x: 1.5rem;
    width: 100%;
    padding-right: calc(var(--bs-gutter-x) * .5);
    padding-left: calc(var(--bs-gutter-x) * .5);
    margin-right: auto;
    margin-left: auto;
}
```

> [!IMPORTANT]
> **Important**: If we don't see any Bootstrap rules, Bootstrap CSS may not be loaded or applied.

> [!IMPORTANT]
> **Important**: If we do see the Bootstrap rules but they are crossed out, Bootstrap is loaded, but another rule is winning in the CSS cascade.

> [!IMPORTANT]
> **Important**: CSS specificity and stylesheet order can both affect which rule wins. 
> However, simply loading Bootstrap Icons after Bootstrap does **not** mean that Bootstrap Icons
> will override Bootstrap layout styles. The selectors involved still determine the outcome.

If order in our application is:
```
bootstrap.css
app.css
myapplication.styles.css
bootstrap-icons.min.css
```

That means:
```
Bootstrap
   ↓
app.css
   ↓
Blazor generated CSS
   ↓
Bootstrap Icons
```

> [!IMPORTANT]
>  👉 Our application CSS can therefore override Bootstrap where its selectors have sufficient precedence.

So we need to establish whether the problem is:

**A** — Bootstrap isn't loading.

**B** — Our application CSS isn't loading.

**C** — Both load, but our CSS is overriding Bootstrap.

**D** — The production Docker image doesn't contain the same `wwwroot` files as the local build.

**E** — The HTML and CSS were generated from different application builds.

### Let's do a very decisive test

In Production `DevTools → Console`, execute:
```
fetch('/lib/bootstrap/dist/css/bootstrap.css')
    .then(r => console.log(r.status, r.headers.get('content-type')))
```

> [!IMPORTANT]
> 📌  We want something equivalent to: `200 text/css`.
> ❌  If we get `404` we've found a problem.
> ❗️  If we get `200 text/html` we also have a problem: the requested CSS URL is returning HTML rather than CSS.
> 👉  If we get `200 text/css` then Bootstrap is reaching the browser, and we can move on to checking whether its rules are actually winning in the cascade.

### In `Elements → <head>` check the actual generated <link>

Check what actually becomes available in production:
```
<link rel="stylesheet"
      href="/lib/bootstrap/dist/css/bootstrap.css">
```

The important point is to inspect the **rendered HTML**, not just the Razor source:
```
[razor]
@Assets["lib/bootstrap/dist/css/bootstrap.css"]
```

With .NET's static asset pipeline, the browser may actually receive a fingerprinted URL.

### **Determine whether the problem is asset publishing, Docker image contents, static-file serving, or CSS precedence**

Suppose production has:
- `https://myapplication.com/app.6emj5x4aug.css → 200`
- `https://myapplication.com/lib/bootstrap/dist/css/bootstrap.zub09dkrxp.css → 200`
- `Bootstrap icons/fonts → working`

but there is no request for the application's CSS-isolation stylesheet, 
such as `myapplication.styles.css` or its fingerprinted equivalent.

Then the problem is probably **not Bootstrap itself**.

In a typical Blazor Web App, `App.razor` contains references such as:
```
[razor]
<link rel="stylesheet"
      href="@Assets["app.css"]" />

<link rel="stylesheet"
      href="@Assets["myapplication.styles.css"]" />
```

The actual browser URLs can be fingerprinted. For example:

```
app.css
    ↓
app.6emj5x4aug.css
```

and:

```
lib/bootstrap/dist/css/bootstrap.css
    ↓
lib/bootstrap/dist/css/bootstrap.zub09dkrxp.css
```

This is normal behaviour for the static asset pipeline.

The important question is therefore not:

> [!WARNING]
> ❗️ "Does the browser request the literal filename `myapplication.styles.css`?"

The important question is:

> [!IMPORTANT]
> "Does the browser receive the CSS-isolation stylesheet corresponding to the application build that generated the HTML?"

Blazor CSS isolation occurs at build time. The framework rewrites the CSS selectors, 
bundles the isolated styles, and exposes the resulting `.styles.css` asset.

For example:
```
MainLayout.razor.css
        ↓
CSS isolation
        ↓
myapplication.styles.css
        ↓
fingerprinted static asset
        ↓
browser
```

### Expected asset state

```
Asset             Production  Result
----------------------------------------------------
Bootstrap         ✅ 200      Bootstrap classes work
Bootstrap Icons   ✅          Icons work
app.css           ✅ 200      Global CSS works
CSS-isolation     ❌ missing  Component styling
stylesheet                    missing
```

> [!WARNING]
> ❌ If the CSS-isolation stylesheet is missing, component-specific styling 
> such as the sidebar can disappear even though Bootstrap itself is working correctly.

### Find out why the **Razor CSS bundle is not being generated or included in the published Docker image**

- In production `DevTools → Network → CSS`, search for `Styles`
- A component such as: `MainLayout.razor.css` is processed by Blazor CSS isolation and contributes to the generated application stylesheet.

After: `dotnet publish -c Release` look under: `bin\Release\net10.0\publish\wwwroot\`.

You should expect to find the application's published static assets, including the CSS-isolation stylesheet.

For example:
```
wwwroot/
    app.<hash>.css
    myapplication.<hash>.styles.css
    lib/
        bootstrap/
            ...
```

Depending on the static asset configuration and fingerprinting, the browser may use a fingerprinted URL rather than this physical filename.

> **Important**: Don't rely on the literal filename myapplication.styles.css when inspecting browser requests. 
> Inspect the generated HTML and the actual Network request.

There is another important point:
```
<link rel="stylesheet"
      href="@Assets["myapplication.styles.css"]" />
```

does **not necessarily mean the browser will request literally**:
`/myapplication.styles.css`

`@Assets[...]` participates in the static asset resolution mechanism and can resolve the asset to its fingerprinted URL.

Therefore, if the browser has no request for the application's CSS-isolation stylesheet, 
we need to determine whether:
1. the bundle **wasn't generated**;
2. it was generated but isn't referenced by the rendered `App.razor`;
3. it **is emitted under a different fingerprinted URL**; or
4. Docker/cloud is publishing or serving an older/different application output.

### Bootstrap Icons and .csproj

If Bootstrap Icons are stored under `wwwroot`, they are normally part of the application's static web assets.

For example:
```
wwwroot
 └── lib
     └── bootstrap
         └── dist
             └── node_modules
                 └── bootstrap-icons
                     └── font
```

If those files are being generated elsewhere, explicitly excluded, or otherwise not included in the publish output, then the project file may need explicit publishing rules.

For example:

```
<ItemGroup>
	<Content Include="wwwroot\lib\bootstrap\dist\node_modules\bootstrap-icons\font\bootstrap-icons.min.css" 
             CopyToPublishDirectory="PreserveNewest" />
	<Content Include="wwwroot\lib\bootstrap\dist\node_modules\bootstrap-icons\font\fonts\bootstrap-icons.woff" 
             CopyToPublishDirectory="PreserveNewest" />
	<Content Include="wwwroot\lib\bootstrap\dist\node_modules\bootstrap-icons\font\fonts\bootstrap-icons.woff2" 
             CopyToPublishDirectory="PreserveNewest" />
</ItemGroup>
```

However, don't add these entries simply because the files are under `wwwroot`. 
**First verify the actual publish output. **

Files under `wwwroot` are normally discovered as static web assets by the build/publish process.

## Inspect CSS isolation in the rendered HTML

If CSS isolation is working, Blazor generates selectors with a scope identifier such as:
```css
.sidebar[b-xxxxxxxxxx] {
    background-image: linear-gradient(...);
}
```

and the rendered HTML contains a corresponding attribute:
```html
<div class="sidebar" b-xxxxxxxxxx>
```

Microsoft documents this `b-{STRING}` scope mechanism for CSS isolation.

On the production site, inspect the sidebar element.

### Case 1
If we see `<div class="sidebar">` with no `b-xxxxxxxxxx` style attribute, 
then the Razor CSS isolation isn't being applied to that component.

### Case 2
If we see `<div class="sidebar" b-xxxxxxxxxx>` but the corresponding CSS rule is not present, 
then the generated stylesheet is missing, incomplete, or not the stylesheet associated with that build.

### Case 3
If we see both `<div class="sidebar" b-xxxxxxxxxx>` and the corresponding CSS rule `.sidebar[b-xxxxxxxxxx] { ... }`, 
but the gradient isn't visible, then we should investigate CSS precedence, specificity, or another rule affecting the element.

## Inspect the actual published web application.

> [!NOTE]
> Check whether `.NET 10` is generating the Razor CSS isolation bundle `MainLayout.razor.css`.

Publish the application locally:
```powershell
dotnet publish -c Release
```

Then inspect the published CSS:
```powershell
Get-ChildItem .\bin\Release\net10.0\publish\wwwroot -Recurse -File |
    Where-Object { $_.Name -match 'styles|css' } |
    Select-Object FullName
```

If the project structure requires a project subdirectory, use the corresponding path, for example:
```powershell
Get-ChildItem .\myapplication\bin\Release\net10.0\publish\wwwroot -Recurse -File |
    Where-Object { $_.Name -match 'styles|MainLayout|NavMenu|css' } |
    Select-Object FullName
```

We expect something resembling:
```
...\publish\wwwroot\app.css
...\publish\wwwroot\app.<hash>.css
...\publish\wwwroot\lib\bootstrap\dist\css\bootstrap.<hash>.css
...\publish\wwwroot\...
```

The exact static-asset representation `myapplication.styles.css` can vary because 
.NET's static asset system maintains generated and fingerprinted asset information.

### Don't look for a file called `MainLayout.razor.css` in `wwwroot`.

Because `MainLayout.razor.css` is an input to CSS isolation, 
we should not expect that literal source filename to appear as the final public stylesheet.

Instead, inspect the generated application stylesheet.

For example:
```
Get-ChildItem .\myapplication\bin\Release\net10.0\publish -Recurse -File |
    Where-Object { 
       $_.Name -like '*styles*' -or 
       $_.Name -like '*scoped*' 
    } |
    Select-Object FullName
```

> [!IMPORTANT]
> 👉 If this returns **nothing**, we have narrowed the problem down considerably: 
> the expected Razor CSS isolation bundle isn't present in the publish output.
 
> [!WARNING]
> ❗️ If a styles bundle exists, the next question is why the running application `App.razor` 
> isn't referencing or serving the expected asset.

For example:
```
wwwroot\app.css
wwwroot\myapplication.styles.css
wwwroot\lib\bootstrap\dist\css\bootstrap.css
```

> [!WARNING]
> ❗️ The problem is therefore **between the published files and what the browser receives/references in the cloud container**.

If the **local publish** contains `myapplication.styles.css`, but **production has no request for the corresponding stylesheet**, 
we need to investigate how the published application is being built, copied into the image, and served.


### In the production environment, check whether an application stylesheet exists

Look in the rendered HTML for something resembling:
```
<link rel="stylesheet" href="...myapplication.styles...">
```

There are two primary possibilities:
**Case 1 — the link is NOT in the production HTML**

  Then the issue is likely related to asset discovery or reference generation in the running application, 
  despite the file existing in the publish directory.

**Case 2 — the link IS in the production HTML**

  Then we check its actual URL and HTTP response. If it is not requested or returns something other than CSS, 
  we'll know where to continue the investigation.

### Prove that the published file contains our .sidebar CSS

Run locally:
```
Select-String `
    -Path ".\myapplication\bin\Release\net10.0\publish\wwwroot\myapplication.styles.css" `
    -Pattern "\.sidebar|\.page|\.top-row"
```

We should get matches containing the isolated CSS selectors.

If we do, we have strong evidence that:
```
MainLayout.razor.css
        ↓
.NET CSS isolation
        ↓
myapplication.styles.css
        ↓
PUBLISH
```

**is working correctly**.

## Now debug the **production HTML/static asset serving layer**.

Suppose our local published output contains:

```
MainLayout.razor.css
        ↓
myapplication.styles.css
        ↓
published successfully
        ↓
contains .sidebar[b-noevx5ei36]
```

> [!IMPORTANT]
> 👉 This demonstrates that CSS isolation is being processed successfully in the local build.

The next question is:
> [!WARNING]
> ❌ **Why does the production page not load** the expected `myapplication.styles.css` **when the published application contains it?**
> And, more importantly: **Why does the production page load a stylesheet containing a different CSS-isolation scope?**

Our published CSS expects: `.sidebar[b-noevx5ei36]`.
Therefore, the production HTML generated from the corresponding build `MainLayout` should contain: `<div class="sidebar" b-noevx5ei36>`.

> [!WARNING]
> ❌ If production instead contains `<div class="sidebar" b-y325kvb1m4>`
> we may be running a **different application build** from the one whose CSS we inspected.

## Compare the production HTML and CSS

In the production `DevTools`:

1. Find the element with `class="sidebar"` and note the CSS-isolation attribute.
2. Inspect the `<head>` and identify the actual stylesheet loaded for the application CSS isolation.
3. Open that stylesheet and inspect the actual `.sidebar` selector.

The production `F12 → Elements`:

### A. `<head>`

```html
<head>
    ...
</head>
```

### B. The sidebar element
```
<div class="sidebar" ...>
    ...
</div>
```

For example:
```
Production HTML:
<div class="sidebar" b-y325kvb1m4>
```

and:
```
Production CSS:
.sidebar[b-noevx5ei36]
```

**These identifiers do not match.**

> [!IMPORTANT]
> 👉 That is a strong indication of a version mismatch between the HTML and CSS assets.

### What does a scope mismatch tell us?

> [!WARNING]
> ❌ Our **production HTML is using a different CSS-isolation scope** from the one in the production CSS bundle we inspected locally.

Suppose we have:
```
HTML:  b-y325kvb1m4
CSS:   b-noevx5ei36   ← from the publish output we inspected
```

Those identifiers should correspond to the same application build.

The problem is therefore unlikely to be the CSS rule itself.

Instead, we should investigate the deployment pipeline:
- Docker build context
- `dotnet publish` output
- Docker `COPY` instructions
- image layers
- container startup
- deployment/revision selection
- CDN or reverse-proxy caching
- static-asset caching
- whether HTML and static assets originate from the same deployment

This is particularly important when the application uses immutable/fingerprinted static assets. 

The .NET static-asset system uses content-based fingerprinting and immutable caching to help prevent stale assets from being reused. 
However, deployment architecture can still introduce inconsistencies if different versions of the application are served together.

> [!IMPORTANT]
> 📌 This is exactly the kind of situation that can occur when a new deployment serves HTML 
> from one application version while static assets originate from another version or source.

And there is another important clue:
- production is loading something like `myapplication.vzjt4f0r92.styles.css`
- while our local publish inspection was of `myapplication.styles.css`

> [!IMPORTANT]
> 👉 The fingerprint itself is normal. .NET generates fingerprints for static assets. The important 
> question is whether the **actual production stylesheet** contains the scope identifier expected by the production HTML.

### Let's assume we have found the problem

Imagine that production contains:
```
HTML:  b-y325kvb1m4
CSS:   b-noevx5ei36
```

while our local publish contains:
```
CSS:   b-noevx5ei36
```

This gives us a strong lead:
- `MainLayout.razor.css` is being processed.
- CSS isolation is being generated.
- The local publish contains the expected CSS.
- The production HTML and CSS use different isolation scopes.
- The problem is unlikely to be the CSS rule itself and `.csproj`.
- Therefore, we should investigate the Docker/cloud deployment rather than immediately changing the CSS.

This is a much more useful conclusion than simply saying:

> "The CSS is broken."

The CSS may be perfectly correct.
The **deployment may be serving incompatible versions of the application**.


## A final decisive test

Open `DevTools → Network → reload` on the production page.

- Find the actual application stylesheet, for example: `myapplication.vzjt4f0r92.styles.css`
- Select it and inspect **Response**.
- Use `Ctrl+F` and search for: `b-y325kvb1m4`
- Then also search for: `.sidebar`

**We are expecting one of two results**

### A. Production CSS contains the matching scope
    
   For example: `.sidebar[b-y325kvb1m4]`

  ❗️ Then the production CSS actually matches the HTML. 
  
  The CSS-isolation build is probably not the problem, and we should move on to CSS cascade, 
  specificity, layout, or another runtime styling issue.

### B. Production CSS contains a different scope
    
   For example: `.sidebar[b-noevx5ei36]` while the HTML contains: `.sidebar[b-y325kvb1m4]`

  ❌ Then we have strong evidence of a mixed-build or otherwise inconsistent asset deployment.


## Diagnosis

For example:
```
Production HTML                         Production CSS
--------------------------------------------------------------
b-y325kvb1m4                            b-noevx5ei36

<div class="sidebar" b-y325kvb1m4="">   .sidebar[b-noevx5ei36]

❌ Does not match                       ❌ Cannot apply
```

This is not primarily a CSS-authoring problem.

- Our source CSS can be correct.
- Our local publish can be correct.
- The production HTML and static CSS can still be inconsistent.
- That means the next investigation should focus on the **Docker build and deployment path**, not on changing the CSS.

### The important question now

Why does the production container have: `HTML scope: b-y325kvb1m4`
but serve a CSS bundle containing: `CSS scope: b-noevx5ei36`?

> [!NOTE]
> 📌 Those two should have been generated from the same application build.

The most likely area to investigate is therefore the deployment chain:
```
Source 
   ↓ 
dotnet build / publish
   ↓ 
Docker image 
   ↓ 
Container 
   ↓ 
Cloud deployment 
   ↓ 
HTML + static assets 
   ↓ 
Browser
```

A problem anywhere in that chain can produce the deceptively simple symptom:
```
HTTP 200 OK
```

while the website is visually broken.

## One thing we now know

If the investigation has established that the CSS-isolation scope in the production 
HTML doesn't match the scope in the production stylesheet, don't immediately change:
- `MainLayout.razor.css`
- `App.razor`
- `.csproj`

First prove which application build is actually running and which static assets it is serving.

That distinction is critical.

> [!IMPORTANT]
> 📌 **A successful HTTP response does not prove that the correct version of the application asset was served.**

And that is the real lesson behind this particular `200 OK` failure.


_..to be continued.._

## See:
- [Docker Build & Deploy – Part 2: Inspect the Dockerfile](https://www.linkedin.com/pulse/docker-build-deploy-part-2-inspect-dockerfile-marek-kubis-job9e/)
- [Docker Build & Deploy – Part 3: Inspect the cloud deployment]()

- [Cloud-agnostic applications – Part 1: How To Do](https://www.linkedin.com/pulse/cloud-agnostic-applications-part-1-how-do-marek-kubis-dt0xe/)
- [Cloud-agnostic applications – Part 2: Design Considerations and Justification Why](https://www.linkedin.com/pulse/cloud-agnostic-applications-part-2-design-why-marek-kubis-th2te/)

- [JavaScript Everywhere – Part 1: Applications for Highly Regulated Industries (e.g., for Lawyers)](https://lnkd.in/eswGJAFa)
- [JavaScript Everywhere – Part 2: Applications for Highly Regulated Industries - Compliance and Governance](https://lnkd.in/e34pbEH5)
- [JavaScript Everywhere – Part 3: Applications for Highly Regulated Industries - Auditability, Testing, CI/CD, Observability](https://lnkd.in/eD5pTKzN)
- [JavaScript Everywhere – Part 4: Applications for Highly Regulated Industries - AI-Assisted Software Development and AI Governance](https://lnkd.in/ez8-xJP4)

- [Availability vs Identity in Distributed C#/.NET Applications - Part 1: The Role of Availability and Identity](https://www.linkedin.com/pulse/availability-vs-identity-distributed-cnet-part-1-role-marek-kubis-xvpze/)
- [Availability vs Identity in Distributed C#/.NET Applications - Part 2: Lock-in on Use Cases and on Cloud](https://www.linkedin.com/pulse/availability-vs-identity-distributed-cnet-part-2-lock-in-kubis-zhmee/)

- [What is managed identities for Azure resources?](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview)
- [IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)
- [Authenticate to Google Cloud APIs from GKE workloads](https://cloud.google.com/kubernetes-engine/docs/how-to/workload-identity)
- [What is Azure role-based access control (Azure RBAC)?](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)

- [Once and Only Once with Examples - Part 1: Is It Obvious?](https://www.linkedin.com/pulse/once-only-examples-part-1-obvious-marek-kubis-nyebe/)
- [Once and Only Once with Examples - Part 2: And AI-generated Code](https://www.linkedin.com/pulse/once-only-examples-part-2-ai-generated-code-marek-kubis-kn9ie/)
- [Once and Only Once with Examples - Part 3: Where Duplication Is Simultaneously Necessary](https://www.linkedin.com/pulse/once-only-examples-part-3-where-duplication-necessary-marek-kubis-vpxce/)

- [Mutation testing - Part 1: is it outdated?](https://lnkd.in/eDbVukCf)
- [Mutation testing - Part 2: Turn into a production-ready tool](https://lnkd.in/eSx9b6pB)
- [Mutation testing - Part 3: Mutation testing limits and how to go beyond it](https://lnkd.in/e3qsTXBy)
- [Mutation testing - Part 4: mutation testing and LLM-written code](https://lnkd.in/eKfvJfbp)

- [Underestimated and Annoying, or the "Dirty Dozen" of Programmers - Part 1: The Problem Space](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-marek-kubis-mcfxe)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 2: AI-Generated Software](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-2-marek-kubis-tqkme/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 3: I. Organizational Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-marek-kubis-h9y3e/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 4: II. Human Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-marek-kubis-mn5ve/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 5: III. Process Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-vibe-coding-part-marek-kubis-83jre/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 6: IV. Architecture Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-marek-kubis-remze/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 7: V. Validation Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-marek-kubis-dqk2e/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers - Part 8: VI. Economic Problems](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-marek-kubis-7bb6e/)

- [Murphy’s law and more in AI time - one by one with examples](https://www.linkedin.com/pulse/murphys-law-more-ai-time-one-examples-marek-kubis-fkaze)
- [The Agile Vibe Coding and Conway's Law](https://www.linkedin.com/pulse/agile-vibe-coding-conways-law-marek-kubis-m0wpe)
- [Using a digital banking solution to prove Conway’s Law in AI-Driven engineering - example 1](https://www.linkedin.com/pulse/using-digital-banking-solution-prove-conways-law-ai-driven-kubis-xqlre/)
- [Using a .NET 10 migration project to prove Conway’s Law in AI-Driven engineering - example 2](https://www.linkedin.com/pulse/using-net-10-migration-project-prove-conways-law-ai-driven-kubis-abqae)

- [Where traditional Agile breaks in AI-driven systems](https://www.linkedin.com/pulse/where-traditional-agile-breaks-ai-driven-systems-marek-kubis-4wq6e/)
- [AI - It seems nobody has it fully figured out yet](https://www.linkedin.com/pulse/ai-nobody-has-figured-out-marek-kubis-bkyge)
- [Internal Development Platform and Agile Vibe Coding](https://www.linkedin.com/pulse/internal-development-platform-agile-vibe-coding-marek-kubis-kyhqe/?trackingId=5w3lWKp%2F0BLUpwNdrSmAcg%3D%3D&lipi=urn%3Ali%3Apage%3Ad_flagship3_pulse_read%3BqH%2FwqbkZRkmo%2Fagtxvqyrw%3D%3D)
- [Everyone will be vibe coders](https://www.linkedin.com/pulse/everyone-vibe-coders-marek-kubis-tlgze)
- [The Structural problems AI introduces into the SDLC](https://www.linkedin.com/pulse/structural-problems-ai-introduces-sdlc-marek-kubis-qyt6e)
- [Signals That Reveal the True Maturity of Organisations Claiming “AI-Driven Development”](https://www.linkedin.com/pulse/signals-reveal-true-maturity-organisations-claiming-ai-driven-kubis-urule)

- [Agile Vibe Coding positioning and if this works, what changes?](https://www.linkedin.com/pulse/agile-vibe-coding-positioning-works-what-changes-marek-kubis-r4ate)
- [Agile Vibe Coding – Ceremony Modes](https://www.linkedin.com/pulse/agile-vibe-coding-ceremony-modes-marek-kubis-meq9e)
- [Agile Vibe Coding ceremonies approach compared to a simple one-prompt-per-task approach](https://www.linkedin.com/pulse/agile-vibe-coding-ceremonies-approach-compared-simple-marek-kubis-ecx5e)
- [Agile Vibe Coding Maturity Model](https://www.linkedin.com/pulse/agile-vibe-coding-maturity-model-marek-kubis-bbtqe)
- [The Agile Vibe Coding - the 4-level adaptive ceremony system](https://www.linkedin.com/pulse/agile-vibe-coding-4-level-adaptive-ceremony-system-marek-kubis-jizke)

- [Agile Vibe Coding Manifesto](https://agilevibecoding.org/)
- [Principles Behind the Agile Vibe Coding Manifesto - extended version](https://github.com/marekartur-dev/agilevibecoding/blob/main/Docs/Home/Principles.md)

- [Agile Vibe Coding](https://www.reddit.com/r/AgileVibeCoding/)
- [Marek Kubis - blog](https://github.com/marekartur-dev/agilevibecoding/tree/main)

## See also:
1. [Open Standards for Government](https://www.gov.uk/government/publications/open-standards-for-government)
2. [Open standards for government data and technology](https://www.gov.uk/government/collections/open-standards-for-government-data-and-technology)
3. [A guide to good practice for digital and data-driven health technologies](https://www.gov.uk/government/publications/code-of-conduct-for-data-driven-health-and-care-technology/initial-code-of-conduct-for-data-driven-health-and-care-technology)
4. [UK Government Publishes Guidelines for Artificial Intelligence Procurement](https://www.bevanbrittan.com/insights/articles/2020/uk-government-publishes-guidelines-for-artificial-intelligence-procurement/)
5. [Dependabot quickstart guide](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/dependabot-quickstart)