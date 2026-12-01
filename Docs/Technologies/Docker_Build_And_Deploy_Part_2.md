# Docker Build & Deploy – Part 2: Inspect the Dockerfile

<img src="./../Images/Dockerfile_review_meeting.png" alt="Dockerfile review" width="800"  style="float: right; margin-left: 10px">

_In Part 1, we analysed what we already knew for certain about a malfunctioning website returning `200 OK` code._
_We took the investigation to the point where we needed to examine the application image sent to the container more closely._
_Let's do it now._

## Inspect the Dockerfile

A useful starting point is the `Dockerfile` itself.

Suppose the build stage contains something like:
```dockerfile
RUN dotnet publish \
    "myapplication/myapplication.csproj" \
    -c Release \
    -o /app/publish
```

followed by: 
```dockerfile
COPY --from=build /app/publish .
```

At first sight, this looks straightforward.

The important observation is that the final image is not selectively copying one CSS file or one HTML file.

It is copying the published application output.

> [!IMPORTANT]
> 👉 `dotnet publish` produces the deployable application output, 
> and `COPY --from=build /app/publish .` copies that published output into the runtime image.

That gives us an important boundary.

If the application behaves differently in the deployed container, we need to determine **where the difference was introduced**.

The investigation therefore becomes:
```
Source
   ↓
Razor compilation
   ↓
dotnet publish
   ↓
Docker image
   ↓
Container runtime
   ↓
HTTP response
   ↓
Browser
```

The objective is not to guess which stage is broken.

The objective is to establish what is true at each boundary.

## First test: build and run the Docker image locally

If the `Dockerfile` appears reasonable, build the image locally from the current source:
```bash
docker build --no-cache -t myapplication-test .
```

The `--no-cache` option is useful during this investigation because it removes Docker's layer cache as one possible source of confusion.

It does **not**, however, prove that every other input to the build is correct.

It simply gives us a clean Docker build to examine.

Now run it:
```bash
docker run --rm -d -p 8080:8080 --name myapplication-test myapplication-test
```

Check that the container is running:
```bash
docker ps --filter "name=myapplication-test"
```

We should see something similar to:
```
myapplication-test
0.0.0.0:8080->8080/tcp
```

Now open: 
```
http://localhost:8080
```

and inspect the rendered HTML:
```
DevTools → Elements
``` 

Find the sidebar.

For example:
```
  <div class="sidebar" b-noevx5ei36="">
```
or: 
```
<div class="sidebar" b-y325kvb1m4="">
```

These identifiers are important because Blazor CSS isolation associates a component's isolated CSS with a generated scope identifier. The corresponding generated CSS uses the same identifier.

For example:
```
HTML:
<div class="sidebar" b-noevx5ei36="">

CSS:
.sidebar[b-noevx5ei36]
```

is internally consistent.

Whereas:
```
HTML:
<div class="sidebar" b-y325kvb1m4="">

CSS:
.sidebar[b-noevx5ei36]
```

is not.

That is a useful diagnostic observation.

It is **not yet the root cause**.

## What are we actually testing?

Blazor CSS isolation is performed during the build. The framework rewrites isolated CSS selectors and associates 
the component with a generated scope identifier. The generated stylesheet is then published as a static asset.

Therefore, if we observe:
```
HTML: b-noevx5ei36
CSS:  b-noevx5ei36
```

the CSS isolation output is consistent for that component.

If we observe:
```
HTML: b-y325kvb1m4
CSS:  b-noevx5ei36
```

we have evidence of a mismatch between the component markup being rendered and the isolated CSS being served.

The important question becomes:

> **At which build or deployment boundary was the mismatch introduced?**

## Check the CSS loaded by the Docker container

**The browser can show us the rendered DOM, but that DOM may subsequently be affected by client-side rendering.** 
**To remove that variable, inspect the raw HTTP response directly.**

Now we need to check what CSS the same container is serving.

In `DevTools`:
```
F12 → Network → Reload
```

Find the application's generated styles file, for example:
```
myapplication.*.styles.css
```

Open it and search for:
```
.sidebar[
```

We might find:
```
.sidebar[b-noevx5ei36]
```

Now we have two observations from the same running container:
```
<div class="sidebar" b-y325kvb1m4="">
```

and:
```
.sidebar[b-noevx5ei36]
```

If those identifiers differ, the container is serving inconsistent application artefacts.

This is much stronger evidence than simply observing that the production page looks wrong.

## Check the final image directly

We can also inspect the files inside the running container.

For example:
```
docker exec myapplication-test sh -c \
"grep -o 'sidebar\[b-[a-z0-9]*\]' /app/wwwroot/myapplication*.css | head"
```

Then:
```
docker exec myapplication-test sh -c \
"ls -l /app/wwwroot/myapplication*.css"
```

We can also inspect the published application assemblies:
```
docker exec myapplication-test sh -c \
"find /app -maxdepth 2 -type f -name 'myapplication*.dll' -exec ls -l {} \;"
```

The purpose is not to prove that every CSS scope identifier must appear as a literal string in a DLL.

That would be too strong a conclusion.

The purpose is to establish what files are actually present in the final image.

## Check the Docker build context

Now we need to look one step earlier.

A Docker build uses a **build context**. With:
```
docker build .
```

the `.` specifies the directory supplied as the build context.

Instructions such as:
```
COPY . .
```

can copy files from that context, subject to `.dockerignore`. 
Docker processes the context and removes files matching `.dockerignore` patterns before sending the context to the builder.

This makes `.dockerignore` important for **build hygiene**.

A typical .NET repository should normally exclude generated build output:
```
**/bin/
**/obj/
```

For example:
```
**/bin/
**/obj/
.git/
.vs/
```

The exact contents depend on the repository.

> [!IMPORTANT]
> 📌 The absence of `.dockerignore` is a build-hygiene problem, but it is **not proof that `.dockerignore` caused the CSS-isolation mismatch**.

That distinction matters.

It is tempting to see:
```
COPY . .
```

and immediately conclude:

> "Docker copied stale `bin` and `obj` files, so that must be the problem."

That is a hypothesis.

We need evidence before calling it the cause.

## Establish the first useful boundary

At this stage our investigation should look something like:
```
Local source
     ↓
Local publish       → ?
     ↓
Docker build        → ?
     ↓
Docker image        → ?
     ↓
Container runtime   → ?
     ↓
HTTP response       → ?
     ↓
Browser             → ?
```

The next goal is to replace the question marks with observations.

## Check the source and generated build files

First check the working tree:
```
git status --short
```

Then inspect the relevant component:
```
git diff -- Components/Layout/MainLayout.razor
```

and:
```
git diff -- Components/Layout/MainLayout.razor.css
```

If both commands produce no output, that tells us something useful:

> There are no uncommitted changes to those two files.

It does **not** prove that there is only one `MainLayout`, only one layout, or only one source of `.sidebar` CSS.

So check that explicitly.

### Find duplicate layout or CSS definitions

Find all `MainLayout` files:
```
Get-ChildItem -Path . -Recurse -File |
    Where-Object { $_.Name -like "MainLayout*" } |
    Select-Object FullName
```

Find `.sidebar` declarations:
```
Get-ChildItem -Path . -Recurse -File -Include *.razor,*.css |
    Select-String -Pattern "\.sidebar" |
    Select-Object Path, LineNumber, Line
```

We are looking for things such as:
- another `MainLayout.razor`;
- another `MainLayout.razor.css`;
- another layout;
- another `.sidebar` definition;
- another project contributing Razor components or CSS.

If only the expected files exist, we have ruled out one obvious source of duplication.

We have **not** proved that the build is correct.

That comes next.

## Inspect the generated CSS-isolation output

The Razor build generates intermediate CSS-isolation artefacts.

For example, inspect the generated `MainLayout` CSS:
```
Get-Content `
    ".\myapplication\obj\Release\net10.0\scopedcss\Components\Layout\MainLayout.razor.rz.scp.css"
```

Depending on the project structure and SDK version, the exact generated paths can differ. 
The important point is to inspect the actual `obj\Release` CSS-isolation output rather than assuming its location.

Now search the Release intermediate output for both observed identifiers:
```
Get-ChildItem `
    ".\myapplication\obj\Release\net10.0" `
    -Recurse -File |
    Select-String -Pattern "b-y325kvb1m4|b-noevx5ei36" |
    Select-Object Path, LineNumber, Line
```

Suppose the generated CSS contains:
```
b-noevx5ei36
```

but we cannot find:
```
b-y325kvb1m4
```

in the generated CSS.

That tells us the current CSS-isolation pipeline is producing the `b-noevx5ei36` scope.

It does not yet explain why the runtime response contains `b-y325kvb1m4`.

This is an important distinction.

## Do not over-interpret generated C# or DLL searches

It is tempting to search every DLL and generated C# file for:
```
b-y325kvb1m4
```

For example:
```
Get-ChildItem `
    ".\myapplication\obj\Release\net10.0" `
    -Recurse -File -Include *.g.cs |
    Select-String -Pattern "b-y325kvb1m4|b-noevx5ei36" |
    Select-Object Path, LineNumber, Line
```

This can be useful as a diagnostic experiment.

But it has an important limitation.

> [!WARNING]
> ❗ The presence or absence of a scope identifier as a plain text string in generated source or 
> a compiled assembly is **not a reliable proof of how the runtime component metadata is represented or used**.

In other words:
```
"grep did not find b-y325kvb1m4"
```

does not prove:
```
"the runtime cannot possibly render b-y325kvb1m4"
```

Likewise, finding a string does not by itself prove that it is the value responsible for rendering the HTML attribute.

So use these searches as supporting evidence, not as the decisive test.

## Compare the published DLL

We can make a stronger comparison at the publish boundary.

First publish the application locally:
```
dotnet publish `
    ".\myapplication\myapplication.csproj" `
    -c Release `
    -o ".\myapplication\bin\Release\net10.0\publish"
```

Then calculate the hash:
```
Get-FileHash `
    ".\myapplication\bin\Release\net10.0\publish\myapplication.dll" `
    -Algorithm SHA256
```

Now inspect the DLL in the Docker image:
```
docker exec myapplication-test sha256sum /app/myapplication.dll
```

This gives us a comparison. But there is another important caveat.

> [!IMPORTANT]
> 📌 Different SHA-256 hashes do **not automatically prove that Docker built the wrong source**.

Two independently performed builds can differ at the binary level for legitimate reasons.

A matching hash is much stronger evidence that the files are identical.

A different hash only tells us:

> These two files are not byte-for-byte identical.

So the correct interpretation is:
```
Same hash
    ↓
The compared DLLs are byte-for-byte identical

Different hash
    ↓
The compared DLLs are different
    ↓
Determine why before assigning blame
```

That is much more defensible than saying:

> "Different hashes prove Docker compiled the wrong application."

They do not.

## Rebuild the image from a clean context

Now perform a clean Docker build:
```bash
docker build --no-cache -t myapplication-debug .
```

Before changing application code, establish what project files exist in the build context:
```
Get-ChildItem . -Recurse -File -Include *.csproj |
    Select-Object FullName
```

We want to know which project Docker can see and which project the `Dockerfile` actually publishes.

For example:
```
myapplication\myapplication\myapplication.csproj
```

If there is only one web project, we can rule out one obvious class of errors.

Also pay attention to the Docker build output:
```
[internal] load .dockerignore
=> transferring ...
[internal] load build context
=> transferring ...
[build ...] RUN dotnet publish ...
```

A line such as:
```
=> transferring context: 11.00MB
```

tells us the approximate size of the context.

It does not tell us exactly which files were included.

Likewise:
```
=> transferring dockerfile: 2B
```

or a similarly small number refers to the transferred `Dockerfile`-related input, 
not proof that particular application files were included or excluded.

> [!IMPORTANT]
> 📌 The authoritative questions are: **what is the build context, what does `.dockerignore` exclude, 
> and what does the Dockerfile actually copy?**

## Run the newly built image

Now run the new image on a separate port:
```
docker run --rm -d `
  -p 8081:8080 `
  --name myapplication-debug `
  myapplication-debug
```

If the application requires environment variables to start, provide the required values as appropriate for the local test.

Verify:
```
docker ps --filter "name=myapplication-debug"
```

Then inspect:
```
http://localhost:8081
```

We now have a clean test boundary.

> The important thing is to make sure we are actually testing the newly created container.

## Verify the container and image identity

Container tags are mutable labels.

Therefore, when debugging an image, it can be useful to compare the container's image ID with the image ID:
```
docker inspect myapplication-debug --format "ContainerImage={{.Image}}"
```

and:
```
docker image inspect myapplication-debug --format "ImageID={{.Id}} Created={{.Created}}"
```

If the image identifiers correspond, we have eliminated another common source of confusion:
- accidentally testing an older container;
- assuming a tag points to a different image;
- starting a container from an unexpected image.

This does not prove the application itself is correct.

> It proves that we have improved confidence that we are testing the image we intended to test.

## The decisive test: inspect the raw HTTP response

The browser introduces another layer.

It can have cached resources, loaded JavaScript, existing tabs, or client-side state.

So remove the browser from the equation.

From PowerShell:
```
curl.exe -s http://localhost:8081 |
    Select-String -Pattern "sidebar|b-y325kvb1m4|b-noevx5ei36"
```

Now we have two important possibilities.

### Result A — the server renders the expected scope

For example:
```
<div class="sidebar" b-noevx5ei36="">
```

If the CSS also contains:
```
.sidebar[b-noevx5ei36]
```

the server response is internally consistent for this component.

The problem may therefore be elsewhere:
- browser state;
- client-side behaviour;
- another stylesheet;
- CSS precedence;
- another component;
- JavaScript;
- or an asset-loading problem.

### Result B — the server renders the old scope

For example:
```
<div class="sidebar" b-y325kvb1m4="">
```

while the CSS contains:
```
.sidebar[b-noevx5ei36]
```

Now we have something much more interesting.

The mismatch exists in the **raw server response**.

That means browser caching is no longer the primary explanation for this particular mismatch.

We have established:
```
HTTP response → b-y325kvb1m4
CSS bundle    → b-noevx5ei36
```

**If the raw HTTP response contains the mismatched scope, the discrepancy exists before browser-side DOM manipulation.** 
**We can therefore move the investigation upstream toward the application artefacts and rendering pipeline.**

## Check the HTTP status separately

We can also verify the response status and size:
```
curl.exe -s -o NUL -w "HTTP=%{http_code} SIZE=%{size_download}`n" `
    http://localhost:8081
```

For example:
```
HTTP=200 SIZE=10518
```

This gives us another useful observation.

The HTTP request succeeded. But the application may still be wrong.

That distinction was the starting point of Part 1.

> [!IMPORTANT]
> 👉 `HTTP 200` means the HTTP request was successfully handled. It does not mean that the application rendered the correct UI.

## Add an explicit diagnostic marker

At this point, there is a much better test than searching DLLs for generated scope identifiers.

Temporarily add a diagnostic marker to the current `MainLayout.razor`:
```
<div class="page" data-mainlayout="CURRENT-SOURCE">
    <!-- MAINLAYOUT: PAGE START -->

    <div class="sidebar" data-mainlayout-sidebar="CURRENT-SOURCE">
        <!-- MAINLAYOUT: SIDEBAR START -->

        <NavMenu />

        <!-- MAINLAYOUT: SIDEBAR END -->
    </div>

    <main>
        <!-- MAINLAYOUT: MAIN START -->
```

Now rebuild:
```
docker build --no-cache -t myapplication-debug .
```

Run the new image and inspect the raw response:
```
curl.exe -s http://localhost:8081 |
    Select-String -Pattern "MAINLAYOUT|CURRENT-SOURCE"
```

If we receive:
```
MAINLAYOUT: PAGE START
MAINLAYOUT: SIDEBAR START
MAINLAYOUT: SIDEBAR END
MAINLAYOUT: MAIN START
```

we have strong evidence that the running application contains the diagnostic markup from the source currently being built.

If we receive **nothing**, we have evidence that the application being executed does not contain that diagnostic markup.

That points the investigation towards:
- the wrong project;
- the wrong source tree;
- an unexpected build input;
- a different assembly;
- an unexpected deployment artefact;
- or another application instance.

This test is much more useful than assuming that a generated scope identifier will necessarily appear as a plain string inside a DLL.

## What does `.dockerignore` really tell us?

At this point, we can revisit `.dockerignore`.

Check it:
```
Get-Content .dockerignore
```

A reasonable .NET application will generally exclude generated directories such as:
```
**/bin/
**/obj/
```

**Why?**

Because these directories contain generated build output. 
A clean Docker build should ideally work from source and explicitly perform its own restore, build and publish.

**Conceptually**:
```
Clean source
     ↓
Docker build context
     ↓
COPY source
     ↓
dotnet restore
     ↓
dotnet publish
     ↓
Published application
     ↓
Runtime image
```

rather than:
```
Source
   +
local bin/
   +
local obj/
   +
other generated artefacts
        ↓
Docker context
```

However:

> [!WARNING]
> ❗ `.dockerignore` is a preventive build-hygiene measure. Its absence is not, by itself, proof that it caused the observed CSS mismatch.

> [!IMPORTANT]
> **Important**: That distinction is essential in technical troubleshooting.

## What have we actually proved?

Suppose the evidence now looks like this:
```
Component source             Correct
MainLayout.razor.css         b-noevx5ei36
Generated scoped CSS         b-noevx5ei36
Published CSS bundle         b-noevx5ei36
Docker image CSS             b-noevx5ei36
Container/image identity     Correct
Raw HTTP HTML                b-y325kvb1m4
```

We have learned a lot.

We have established that:
- the current source contains the expected component;
- the generated CSS contains one scope identifier;
- the published CSS contains that identifier;
- the Docker image contains that CSS;
- the container is serving that image;
- the HTTP response contains a different identifier.

That is substantially stronger evidence than simply saying:

> "The CSS is broken in Docker."

But we have **not yet proved the root cause**.

That is an important distinction.

## What we can now rule out

Depending on the exact results of the tests, we may have ruled out:
- ❌ browser cache as the primary explanation;
- ❌ an obviously stale container;
- ❌ an obviously wrong image tag;
- ❌ a missing CSS bundle;
- ❌ a simple CSS loading failure;
- ❌ an obviously duplicated `MainLayout.razor`;
- ❌ an obviously duplicated `MainLayout.razor.css`;
- ❌ Docker's normal layer cache;
- ❌ an obviously wrong project in the Docker build context.

But we should **not** claim that these are ruled out merely because we ran a command.

Each conclusion depends on the corresponding evidence.

**That is one of the most important habits in debugging distributed and containerised systems:**

> **Do not convert a diagnostic action into a conclusion unless the result actually supports that conclusion**.

## The remaining question

We have reached a much narrower problem:
```
Source
   ↓
Razor compilation
   ↓
Generated CSS
   ↓
Publish
   ↓
Docker image
   ↓
Runtime rendering
```

The CSS side of the pipeline says:
```
b-noevx5ei36
```

The runtime HTML says:
```
b-y325kvb1m4
```

The next question is therefore not:

> "Is Docker broken?"

It is:

> **Why are the rendered component markup and the published CSS using different CSS-isolation scope identifiers?**

At this point, the investigation needs to move deeper into the Razor build inputs and the actual compiled application being executed.

The important thing is that we now have a reproducible boundary at which to continue.

## The key lesson

This investigation demonstrates something more important than a particular Docker command.

When a containerised web application returns:
```
HTTP 200
```

but the website is visibly broken, we should not immediately conclude:

> "Docker is broken."

Instead, establish the boundaries experimentally:
```
Source
   ↓
Razor compilation
   ↓
dotnet publish
   ↓
Docker build
   ↓
Docker image
   ↓
Container runtime
   ↓
HTTP response
   ↓
Browser
```

At every boundary, ask:

> **What do we know, rather than what do we assume?**

In this example, a seemingly simple CSS problem becomes an investigation involving:
- Razor compilation;
- CSS isolation;
- generated build artefacts;
- Docker build context;
- `.dockerignore`;
- `dotnet publish`;
- compiled assemblies;
- container image identity;
- server-side rendering;
- and raw HTTP responses.

The important lesson is not that Docker is complicated.

It is that **boundaries hide assumptions**.

> And that is precisely why container troubleshooting can become deceptively difficult.

A developer may look at:
```
HTTP 200
```

and conclude:

> "The application is working."

A DevOps engineer may look at:
```
Container: Running
```

and conclude:

> "The deployment is working."

A browser may successfully load:
```
*.styles.css → 200
```

and conclude:

> "The CSS is available."

**All three statements can be true while the application is still visibly broken**.

That is why troubleshooting should proceed by evidence:
```
Availability
     ≠
Correctness
```

and:
```
Container running
     ≠
Application correct
```

and:
```
HTTP 200
     ≠
Website working
```

1. **The application can be available.**
2. **The container can be running.**
3. **The HTTP request can return `200 OK`.**
4. **And the application can still be wrong.**


_To be continued…_

## See:
- [Docker Build & Deploy – Part 1: 200 OK, but the website is broken example](https://www.linkedin.com/pulse/docker-build-deploy-part-1-200-ok-website-broken-example-marek-kubis-wjywe/)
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