# Docker Build & Deploy – Part 3: Inspect the cloud deployment

<img src="./../Images/Collaborative_Kubernetes_Troubleshooting.png" alt="Collaborative Kubernetes Troubleshooting" width="800" style="float: right; margin-left: 10px">

A case study in evidence-led container troubleshooting

*In Parts 1 and 2, we examined the website project structure and the local Docker image build process. We also investigated why a production website could return its HTML successfully while appearing to have lost its intended styling.*

*In this part, we follow the evidence through the application source, generated CSS, running container and cloud deployment.*

*A successful HTTP response does not necessarily mean that the requested resource was delivered correctly. Nor does a stylesheet that loads successfully necessarily contain the right rules or match the HTML it is supposed to style.*

*Our investigation will demonstrate the difference—and show how to avoid drawing conclusions that the available evidence does not support.*

> **📌 Warning:** _The example commands throughout this article series contain URLs and filenames that should be replaced with the actual paths and filenames from your own project._

## 1. Start with the strongest clue: the CSS scope mismatch

The production website displayed its content, but the intended layout and styling were missing. One particularly useful clue was a discrepancy between the scope attribute in the rendered HTML and the scope identifier in the CSS.

In Blazor CSS isolation, component-specific styles are associated with generated scope identifiers. For example, the rendered HTML might contain:

```html
<div class="sidebar" b-noevx5ei36="">

```

The corresponding isolated CSS could contain:

```css
.sidebar[b-noevx5ei36] {
    /* component-specific styles */
}

```

The selector matches because the element has the expected scope attribute.

Now consider a different rendered element:

```html
<div class="sidebar" b-y325kvb1m4="">

```

If the relevant stylesheet contains only:

```css
.sidebar[b-noevx5ei36] {
    /* component-specific styles */
}

```

the selector does not match the element. The browser cannot apply that rule to the element through this selector.

This gives us a concrete discrepancy to investigate.

> **👉 What we observed:** The production HTML contained b-y325kvb1m4, while the inspected production stylesheet contained scoped selectors using b-noevx5ei36.

> **📌 What this supports:** If these are the exact HTML and CSS artifacts used together by the same deployment, the scope mismatch explains why the affected isolated CSS rules do not apply.

> **❗️ What remains unproven:** The discrepancy alone does not establish which build, publish or deployment stage introduced it. Nor does it prove that every missing style has the same cause.

We must first establish exactly which artifacts are being examined.

## 2. Establish what we are actually investigating

A production debugging exercise can easily mix evidence from different environments:

- The source files currently open in the editor.
- Files committed to **Git**.
- Generated CSS in the host's `obj` directory.
- A locally built Docker image.
- A running local container.
- An image pushed to a registry.
- A cloud deployment serving a particular application version.

These are related, but they are not interchangeable.

> ❗️ A file in the working tree is not necessarily in the image. A file in the host's generated output is not necessarily the file published inside Docker. An image tag does not identify a source commit unless build provenance has been recorded.

### 2.1 Check the Git state

From the application repository, run:

```powershell
git status --short
git rev-parse HEAD

```

These commands answer two different questions:

- `git status --short` reports changes in the working tree and index.
- `git rev-parse HEAD` identifies the commit currently checked out.

Neither command identifies the source revision used to build an image that is already running.

To compare the current files with their committed versions, use:

```powershell
git diff HEAD -- myapplication/Components/Layout/MainLayout.razor
git diff HEAD -- myapplication/Components/Layout/MainLayout.razor.css

```

Unlike `git diff -- <file>`, which normally compares working-tree changes against the index, `git diff HEAD -- <file>` includes changes staged or unstaged relative to `HEAD`.

> ❗️ For example, output showing added markup or changed component code confirms that the current source differs from the committed version. It does not establish whether those changes were included in the image or deployment under investigation.

> ❗️ A clean working tree is useful evidence, but it is not proof of build provenance.

### 2.2 Identify the image used by the running container

Inspect the running container:

```powershell
docker inspect myapplication-debug --format 'ContainerID={{.Id}} ImageID={{.Image}} Created={{.Created}}'

```

Then inspect the image currently referenced by the tag:

```powershell
docker image inspect myapplication-debug --format 'ImageID={{.Id}} Created={{.Created}}'

```

The second command assumes that `myapplication-debug` is also a valid image tag. If the image has a different tag, use that tag instead.

> Compare the `ImageID` values.

## 3 Inspect the source and generated CSS

Now investigate the source component and its generated scoped CSS.

### 3.1 Check the relevant files

Calculate hashes of the source files:

```powershell
Get-FileHash .\myapplication\Components\Layout\MainLayout.razor
Get-FileHash .\myapplication\Components\Layout\MainLayout.razor.css

```

Then inspect the generated Release CSS:

```powershell
Get-FileHash .\myapplication\obj\Release\net10.0\scopedcss\Components\Layout\MainLayout.razor.rz.scp.css

```

A hash identifies the contents of an individual file. It is useful when comparing copies of the same artifact, but hashes of different kinds of files cannot establish a source-to-output relationship.

In particular, hashing a .razor file, a .razor.css file and a generated .rz.scp.css file does not prove that the generated CSS was produced from those exact source files.

### 3.2 Inspect the generated selectors

Search the generated CSS for the relevant identifiers and layout rules:

```powershell
Get-Content .\myapplication\obj\Release\net10.0\scopedcss\Components\Layout\MainLayout.razor.rz.scp.css |
    Select-String -Pattern 'b-noevx5ei36|b-y325kvb1m4|\.sidebar|\.page'

```

Suppose the output contains selectors using `b-noevx5ei36` but none using `b-y325kvb1m4`.

We can conclude that **the particular generated CSS file we inspected contains the former scope identifier, not the latter**.

We cannot conclude from that file alone that:

- It was copied into the Docker image.
- It is the stylesheet served by the cloud deployment.
- The running application assembly was built from the same source revision.
- The generated CSS and rendered HTML belong to the same build.

The host's `obj` directory is intermediate build output. It is a useful starting point, not proof of what the deployed application contains.

The next step is to obtain evidence from the running application itself.

## 4. Make the current Razor layout identifiable

A temporary diagnostic marker gives us a direct way to check whether a known source change appears in the returned HTML.

### 4.1 Add a marker to MainLayout.razor

Temporarily add diagnostic attributes to the relevant elements:

```razor
<div class="page" data-mainlayout="CURRENT-SOURCE">
    <div class="sidebar" data-mainlayout-sidebar="CURRENT-SOURCE">
        <NavMenu />
    </div>

    <main>
        <!-- Preserve the existing layout markup here. -->
    </main>
</div>

```

This is an abbreviated example. Adapt it to the existing component without replacing the rest of the layout.

The `data-*` attributes are useful because we can search for them directly in the returned HTML and identify the elements to which they belong. They are more reliable for this purpose than relying only on HTML comments.

### 4.2 Build a new image and recreate the container

A source change will not automatically appear in an image that has already been built.

From the intended Docker build context, run:

```powershell
docker build --no-cache -t myapplication-debug .

```

The final `.` identifies the build context. Make sure you are running the command from the intended directory and that the `Dockerfile` copies and publishes the correct project.

The `.dockerignore` file should exclude unnecessary build output such as `bin` and `obj` where appropriate. 
This reduces the risk of accidentally copying stale host-generated artifacts into the build context. 
It does not, on its own, prove that the `Dockerfile` uses the intended project, source files, or publish output.

Next, recreate the local test container using the new image and the same port mappings and runtime configuration as before. 
If the application is normally exposed on port 8081, ensure that the replacement container, not the previous one, is listening on that port.

The correct sequence is:

- Add the diagnostic marker.
- Build the new image.
- Recreate the container from that image.
- Capture the HTTP response.
- Record the evidence before rebuilding again.

### 4.3 Check the returned HTTP

If the application's home route is `/en`, test that route rather than assuming `/` returns the same page.

```powershell
curl.exe -sS http://localhost:8081/en |
    Select-String -Pattern 'CURRENT-SOURCE|data-mainlayout'

```

A response containing the marker confirms that the returned HTML contains the diagnostic markup.

The scope identifier must be read from the actual response; it is generated and should not be assumed in advance.

If the marker is absent, possible explanations include:

- The request reached a different container or application instance.
- The container was not recreated from the intended image.
- The request reached a route or layout that does not use the modified component.
- The source change was not included in the build or published output.
- The response was not the HTML document we expected.

The absence of the marker establishes a discrepancy between the expected and actual response. It does not, by itself, identify the root cause.

To capture basic HTTP evidence, run:

```powershell
curl.exe -sS -o NUL -w "HTTP=%{http_code}`nContent-Type=%{content_type}`nSize=%{size_download}`n" http://localhost:8081/en

```

For example:

```text
HTTP=200
Content-Type=text/html; charset=utf-8
Size=10518

```

This confirms that the request returned `HTTP 200` and an HTML response of the reported size. 
It does not prove that the intended application version or layout was returned.

Now inspect the relevant attributes:

```powershell
curl.exe -sS http://localhost:8081/en |
    Select-String -Pattern 'class="page"|sidebar|b-y325kvb1m4|b-noevx5ei36'

```

If the response contains the expected layout but its scope attribute differs from the selector in the stylesheet being examined, 
we have evidence of a mismatch. We must still verify that the stylesheet belongs to the same running application.

## 5. Check the contents of the running container

We can now investigate whether the container contains the expected application files.

### 5.1 Inspect the published assemblies

Run:

```powershell
docker exec myapplication-debug sh -c "ls -lh /app/*.dll /app/*.pdb 2>/dev/null"

```

Adjust the assembly names and directory if the application is published somewhere other than `/app`.

This lists matching assemblies and symbol files in the container. It helps establish what files are present, but it does not prove which source revision produced them.

Similarly, `dotnet --info` reports information about the installed .NET environment. It does not reveal which Razor source was compiled into the application.

### 5.2 Search for diagnostic strings—cautiously

As a supplementary check, search the assemblies for the temporary marker:

```powershell
docker exec myapplication-debug sh -c "grep -a -o 'CURRENT-SOURCE' /app/*.dll /app/*.pdb 2>/dev/null || true"

```

You can also search for the scope identifiers:

```powershell
docker exec myapplication-debug sh -c "grep -a -o 'b-y325kvb1m4' /app/*.dll /app/*.pdb 2>/dev/null || true"

docker exec myapplication-debug sh -c "grep -a -o 'b-noevx5ei36' /app/*.dll /app/*.pdb 2>/dev/null || true"

```

Interpret these results cautiously.

- If a string is found, that is evidence that it occurs in at least one searched file.
- If a string is not found, that does not prove the corresponding source or markup was omitted. Compiled code and component metadata do not guarantee that every source string will be available to a simple binary string search.
- Finding a scope identifier does not establish that it belongs to the layout currently being rendered.

These searches are supplementary clues, not authoritative tests of the application's runtime behaviour.

### 5.3 Verify the build context

On the host, confirm that the source file contains the marker:

```powershell
Get-Content .\myapplication\Components\Layout\MainLayout.razor |
    Select-String -Pattern 'CURRENT-SOURCE'

```

This verifies the contents of the file currently on disk. It does not establish that Docker copied that file or that the published application uses it.

If necessary, inspect the Docker build steps and published output to establish which files were copied and compiled. Do not treat the host's generated files as proof of what exists inside the image.

The objective is not to collect every possible diagnostic output. It is to find the earliest point where the evidence diverges from what we expected.

## 6. Compare Debug and Release output only when useful

If we suspect a build-configuration difference, inspect the Debug output as well:

```powershell
Get-Content .\myapplication\obj\Debug\net10.0\scopedcss\Components\Layout\MainLayout.razor.rz.scp.css |
    Select-String -Pattern 'b-noevx5ei36|b-y325kvb1m4|\.sidebar|\.page'

```

If the inspected Debug and Release files both contain `b-noevx5ei36`, that establishes that those two files use the same scope identifier.

It does not prove that the cloud deployment uses either file. Both files could be unrelated to the artifact that was ultimately published.

A Debug/Release comparison is therefore useful only when it tests a specific hypothesis. It should not distract from the more direct test: compare the HTML and CSS actually served by the environment exhibiting the problem.

## 7. Inspect what the browser receives and applies

The browser can provide direct evidence about both the markup and the CSS rules used to render it.

Open the application and press **F12** to open Developer Tools.

### 7.1 Inspect the sidebar element

In **Elements**:

1. Find the element with class="sidebar".
2. Inspect its generated scope attribute.
3. Select the **Styles** pane.
4. Filter for `sidebar`.
5. Check whether the relevant CSS selector is present and whether its declarations apply or are overridden.

For example, if the element contains:

```html
<div class="sidebar" b-y325kvb1m4="">

```

but the stylesheet contains only:

```css
.sidebar[b-noevx5ei36] {
    /* styles */
}

```

the selector does not match the element.

If the expected selector is absent from the **Styles** pane, further investigation is needed. The rule may be missing from the delivered stylesheet, the stylesheet may not have loaded as expected, or the markup may differ from the version we assumed.

### 7.2 Inspect computed styles

In the browser's Developer Tools **Console**, run:

```javascript
getComputedStyle(document.querySelector('.sidebar')).backgroundImage
getComputedStyle(document.querySelector('.sidebar')).width
getComputedStyle(document.querySelector('.page')).display

```

For example, the browser might report:

```text
"none"
"auto"
"block"

```

These are the computed values for the selected elements. They are clues, not proof of a particular cause.

If the sidebar is expected to have a gradient and a width of 250px, but the computed values are none and auto, investigate the rules that should provide those values.

If the expected gradient, width and layout values are present, those particular styles are applying. Look elsewhere for the visual discrepancy rather than continuing to assume that CSS isolation is broken.

### 7.3 Inspect the Network responses

In **Network**, reload the page and filter for CSS files. Inspect the application stylesheets and record:

- The exact requested URL.
- The HTTP status.
- The response content type.
- The response body.
- Whether the expected selectors are present.

A hard refresh with `Ctrl+F5` can help bypass the browser cache, but it is not proof that caching or an upstream cache is never involved.

The key is to inspect the actual response, not infer its contents from a filename or a successful request.

## 8. Compare the stylesheet URLs advertised by the application

Before testing CSS delivery, obtain the stylesheet URLs from the HTML returned by the application.

For the local container:

```powershell
curl.exe -sS http://localhost:8081/en |
    Select-String -Pattern '<link.*stylesheet|styles\.css'

```

During the investigation, the local HTML contained references similar to:

```html
<link rel="stylesheet" href="lib/bootstrap/dist/css/bootstrap.zub09dkrxp.css" />
<link rel="stylesheet" href="app.xacnancke0.css" />
<link rel="stylesheet" href="myapplication.rgxtn2g84i.styles.css" />
<link rel="stylesheet" href="lib/bootstrap/dist/node_modules/bootstrap-icons/font/bootstrap-icons.min.zqltuijmmh.css" />

```

These are the observed local filenames from this investigation. Use the exact paths returned by your own application.

Generated filenames can change between builds. Therefore, requesting a filename copied from an earlier build may not test the resource that the current application is using.

This distinction proved important in the cloud investigation.

## 9. Investigate the HTTP 200 diagnostic trap

The production deployment returned different results for different stylesheet URLs.

Requests to the old, locally observed application CSS filenames returned:

```text
HTTP 200
Content-Type: text/html; charset=utf-8

```

By contrast, the tested Bootstrap stylesheet returned:

```text
HTTP 200
Content-Type: text/css
Size: 293102

```

The Bootstrap Icons stylesheet returned:

```text
HTTP 200
Content-Type: text/css
Size: 87008

```

> **Important:** These results show why an HTTP status code must be interpreted in context.

### 9.1 Inspect the body, not just the status code

Request the old application CSS paths directly:

```powershell
curl.exe -sS https://myapplication.np727z6as95rm.eu-west-2.cs.amazonlightsail.com/myapplication.rgxtn2g84i.styles.css |
    Select-Object -First 20

curl.exe -sS https://myapplication.np727z6as95rm.eu-west-2.cs.amazonlightsail.com/app.xacnancke0.css |
    Select-Object -First 20

```

Replace the example hostname with the actual service URL if it differs.

If the response begins with:

```html
<!DOCTYPE html>
<html>

```

we have direct evidence that the body is HTML rather than the requested CSS.

An application or hosting fallback is one plausible explanation for this behaviour. Inspecting the body confirms the response mismatch, but the precise fallback mechanism should not be claimed without further evidence.

**The important lesson:** HTTP 200 means that the request received a successful HTTP response. It does not mean that the response body is the resource the client expected.

A browser cannot apply an HTML document as a stylesheet merely because it was returned with status 200.

### 9.2 Compare local and production filenames

The production HTML in this investigation advertised different application stylesheet names:

```html
<link rel="stylesheet" href="app.6emj5x4aug.css" />
<link rel="stylesheet" href="myapplication.vzjt4f0r92.styles.css" />

```

The local HTML had advertised:

```text
app.xacnancke0.css
myapplication.rgxtn2g84i.styles.css

```

These are different URLs.

The difference is consistent with different generated asset sets. It does not, by itself, establish which source revision was deployed or whether either build was correct.

The mistake would be to test the old local filename against production, observe HTML with status 200, and conclude that the production application cannot serve its CSS.

The correct test is to request the exact stylesheet URLs advertised by the production HTML.

For example:

```powershell
curl.exe -sS -o NUL -w "HTTP=%{http_code}`nContent-Type=%{content_type}`nSize=%{size_download}`n" https://myapplication.np727z6as95rm.eu-west-2.cs.amazonlightsail.com/app.6emj5x4aug.css

curl.exe -sS -o NUL -w "HTTP=%{http_code}`nContent-Type=%{content_type}`nSize=%{size_download}`n" https://myapplication.np727z6as95rm.eu-west-2.cs.amazonlightsail.com/myapplication.vzjt4f0r92.styles.css

```

In the observed cloud deployment, the actual production stylesheet URLs returned `HTTP 200` with `Content-Type: text/css`. 
Let us assume that the recorded response values ​​were:
```
| **Production resource**               | **Observed Size** |
| ------------------------------------- | ----------------: |
| `app.6emj5x4aug.css`                  |       6,431 bytes |
| `myapplication.vzjt4f0r92.styles.css` |       4,079 bytes |
| Bootstrap CSS                         |     293,102 bytes |
| Bootstrap Icons CSS                   |      87,008 bytes |
```

These values document the responses observed during this investigation. They are not expected to remain unchanged after subsequent builds or deployments.

> **👉 What this establishes:** The tested production URLs advertised by the page were being served as CSS.

> **❗️ What it does not establish:** That the application CSS contains every expected rule, that the selectors match the rendered HTML, or that the browser applies the intended layout styles.

Successful asset delivery is only one part of correct rendering.

## 10. Inspect the actual production CSS

We can now move beyond the status codes and filenames to the most significant evidence.

The production stylesheet inspected during this investigation was approximately 4,079 bytes. It contained general layout selectors, including `.page`, `.sidebar` and `.top-row`.

However, the scoped selectors used `b-noevx5ei36`, while the rendered production HTML contained `b-y325kvb1m4`.

This is more informative than simply observing that the website looks wrong.

We have two concrete observations:

1. The production HTML contains the scope attribute `b-y325kvb1m4`.
2. The inspected production stylesheet contains scoped selectors using `b-noevx5ei36`.

If these refer to the exact HTML and stylesheet served by the same deployment, the mismatch explains why a selector such as:

```css
.sidebar[b-noevx5ei36]

```

does not match:

```html
<div class="sidebar" b-y325kvb1m4="">

```

That is strong evidence of an inconsistency between the rendered markup and the scoped CSS.

It does not yet establish precisely where the inconsistency entered the pipeline. 
Possible explanations include inconsistent generated artifacts, a build or publishing problem, 
or deployment of application files that do not belong together.

### 10.1 Verify the exact stylesheet response

Request the actual production stylesheet and search its contents:

```powershell
curl.exe -sS https://myapplication.np727z6as95rm.eu-west-2.cs.amazonlightsail.com/myapplication.vzjt4f0r92.styles.css |
    Select-String -Pattern 'b-y325kvb1m4|b-noevx5ei36|\.sidebar|\.page|\.top-row|navbar-toggler'

```

The CSS may be minified into a single line, but `Select-String` can still search for the requested patterns.

Repeat the check against the CSS actually served by the local container. Do not rely solely on the host's `obj` directory.

This gives us a direct comparison between the artifacts delivered to the browser, rather than a comparison between source files, intermediate build output and an assumed deployed version.

### 10.2 Connect the response to the browser's behaviour

Finally, inspect the same production page in Developer Tools.

Confirm that:

- The HTML contains `b-y325kvb1m4`.
- The production stylesheet contains the selectors using `b-noevx5ei36`.
- The stylesheet response is CSS rather than HTML.
- The affected rule does not match the rendered element.
- The computed style reflects the missing or ineffective rule.

| Question                                                          | Evidence or observation                                         | Conclusion                                                                                            |
| ----------------------------------------------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Does the local source contain the diagnostic marker?              | Check the current source file                                   | Establishes the contents of the host file, not what was deployed                                      |
| Does the local generated CSS use `b-noevx5ei36`?                  | Inspected generated scoped CSS                                  | Establishes the scope in that particular file                                                         |
| Does the running local container return the marker?               | HTTP response from the test container                           | Establishes the markup returned by that request                                                       |
| Is the running container using the inspected image?               | Compare container and image IDs                                 | Establishes image identity, not source provenance                                                     |
| Do the old/local CSS URLs return CSS in the cloud?                | They returned HTTP 200 with `text/html`                         | No: those particular responses were HTML, not CSS                                                     |
| Does production advertise different CSS filenames?                | Production HTML                                                 | Yes: its URLs differed from the local examples                                                        |
| Do the production-advertised CSS URLs return CSS?                 | HTTP 200 and `text/css` for the tested URLs                     | The tested resources are being served as CSS                                                          |
| Does the production stylesheet contain the expected layout rules? | Inspect the actual response body                                | The inspected file contained general layout rules                                                     |
| Do the production CSS scope selectors match the production HTML?  | HTML contained `b-y325kvb1m4`; CSS used `b-noevx5ei36`          | If taken from the same deployment and the relevant element/rule, this is a concrete selector mismatch |
| Which build or deployment stage caused the mismatch?              | Not established by HTTP status, filenames or scope values alone | Requires further build/publish provenance evidence                                                    |

This combination of evidence is much stronger than any one observation in isolation.

If the selectors match and the expected styles are present, investigate the cascade, specificity, media queries and other stylesheets. A scope mismatch should not become a default explanation for every visual problem.

## 11. Evidence summary: what can we conclude?

The investigation becomes clearer when we separate observations from the conclusions they support.
```
Observation                        Supported conclusion               Still unproven
------------------------------------------------------------------------------------
The application returns HTTP 200.  The request received a successful  That the correct resource or 
                                   HTTP response.                     application version was returned.

An old local CSS URL returns HTML. That URL did not return            The exact fallback mechanism or 
                                   the expected CSS representation.   whether production's current CSS 
                                                                      URLs are broken.

The production HTML advertises     Local and production responses     Which source revision produced 
different CSS filenames.           refer to different generated       the deployed application.
                                   asset names.

The advertised production CSS      Those tested URLs are serving      That the files contain the expected
URLs return text/css.              CSS responses.                     rules or that the browser 
                                                                      applies them.

The inspected production CSS       The inspected file contains a      That this rule matches the
contains `.sidebar[b-noevx5ei36]`. selector targeting that scope      production element.
                                   identifier.

The production sidebar has         The rendered element has a         Where the mismatch entered the 
`b-y325kvb1m4`.                    different scope identifier.        build and deployment pipeline.

The production HTML and CSS above  The scoped selector does not       The precise build, publish or 
are verified to come from the      match the element because their    deployment step responsible.
same deployment.                   identifiers differ.

A running container's image ID     The container uses the image       Which source revision, project or 
matches the image tag's ID.        currently identified by that tag.  build context produced the image.
```


This table captures the central principle of evidence-led debugging: **a valid observation does not automatically justify every plausible explanation for it**.

## 12. A more reliable investigation sequence

For similar incidents, I recommend the following workflow.

1. **Capture the actual HTML.** Record the layout's scope attributes and the stylesheet URLs advertised by the environment under investigation.
2. **Request the exact CSS URLs.** Record the status, content type, response size and response body. Do not rely on filenames copied from a different build.
3. **Inspect the CSS content.** Confirm that the intended layout rules exist and that their scope selectors match the rendered HTML.
4. **Use browser Developer Tools.** Verify the actual DOM, stylesheet responses, matching rules and computed styles.
5. **Compare local and production artifacts.** Compare the content served by each environment rather than assuming that files in the host's obj directory are identical to deployed files.
6. **Verify image identity.** Establish which image the container runs, then investigate its build provenance.
7. **Trace the first divergence.** Find the earliest point where the actual evidence differs from the expected result. Avoid repeatedly rebuilding before recording the contents of the current image and deployment.

> **⚠️ Warning:** Do not manually rename generated CSS files or edit the generated scope identifiers to force a match. 
> These are build outputs; changing them manually risks concealing the inconsistency rather than correcting it.

## Conclusion: Debug the artifact, not the assumption

The investigation began with a website that returned its content but lacked its intended styling. The HTTP status appeared reassuring, yet the rendered result was wrong.

The evidence revealed three distinct issues that must not be confused:

- Requests to old local CSS filenames could return HTML while still reporting `HTTP 200`.
- The production HTML advertised different generated stylesheet filenames, and those actual URLs returned CSS.
- The inspected production HTML and scoped stylesheet used different scope identifiers, providing a concrete explanation for why the affected isolated rules did not match.

The last finding is the strongest technical clue. The remaining work is to trace the mismatch to the build, 
publishing or deployment stage using direct evidence, not to infer the root cause from status codes, timestamps, filenames or image tags alone.

Follow these general guidelines:

> **✅ Matching IDs**: The running container was created from the image currently identified by that tag.

> **❗️ Different IDs**: The tag now identifies a different image from the one used to create the running container.

This rule helps detect a common diagnostic trap: rebuilding an image does not automatically replace a container that was created from an earlier image.

However, matching image IDs establish image identity, not source provenance. They do not tell us which Git commit, build context or project produced the image.

For stronger provenance, record the source commit and image digest during the build and carry that information into the deployment process.

The broader lesson applies well beyond Blazor and Docker:

> **📌 A successful request is not proof of a correct resource. A correct resource is not proof of a correct rendering. And a plausible explanation is not a proven root cause.**

Debug the artifact that is actually running, inspect the response that is actually being served, and keep observations, interpretations and hypotheses separate until the evidence connects them.

## Related reading:

- [Docker Build & Deploy – Part 1: 200 OK, but the website is broken example](https://www.linkedin.com/pulse/docker-build-deploy-part-1-200-ok-website-broken-example-marek-kubis-wjywe/)
- [Docker Build & Deploy – Part 2: Inspect the Dockerfile](https://www.linkedin.com/pulse/docker-build-deploy-part-2-inspect-dockerfile-marek-kubis-job9e/)
- [Docker Build & Deploy](https://www.linkedin.com/posts/marek-kubis-236ab211_docker-build-deploy-part-1-200-ok-but-share-7515059884418121729-kkGs/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAJ50coBftmEofSByamAvnvGT91B1RrlchE)
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)