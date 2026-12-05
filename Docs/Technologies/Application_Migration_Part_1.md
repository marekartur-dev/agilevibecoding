# Application Migration - Part 1: Migrating a legacy .NET Framework WinForms application to modern .NET and Blazor

<!-- ![NET WinForms vs Blazor Comparison](../Images/NET_WinForms_vs_Blazor_Comparison.png) -->
<img src="./../Images/NET_WinForms_vs_Blazor_Comparison.png" 
     alt="NET WinForms vs Blazor Comparison" 
     width="800" style="float: right; margin-left: 10px;">


_Application modernisation is arguably one of the most important tasks currently facing software developers._

_In this article, I will focus on the process of transforming a WinForms application into a Blazor application -_ 
_a common task that might appear straightforward at first glance._ 

_Is it enough for a developer simply to rewrite the existing WinForms code for a Blazor environment?_

_Or perhaps one could use an automated code conversion tool, assuming that the transition from WinForms to Blazor is a simple, direct transformation?_

_Alternatively, why not let AI handle it? Just feed in the old code, and out comes the new, ready-to-use code—problem solved!_

_Personally, I advise against taking such shortcuts. Instead, I recommend approaching this process as a comprehensive application modernisation and architectural migration._

_If anyone would like to better understand why I make this recommendation, I refer you to my series of articles,_ 
_"Underestimated and Annoying: 'The Dirty Dozen' of Programmers" – links can be found at the end._

_This distinction is crucial: WinForms and Blazor rely on fundamentally different code execution models,_ 
_user interface architectures, state management approaches, and deployment models._

_A successful migration should preserve existing business functionality while systematically replacing the presentation layer_ 
_and modernizing the application's architecture._

_In my view, the most appropriate approach is a phased migration strategy, one that allows both the old and new versions of the application_
_to run in parallel until the new solution has been fully verified._

## 1. Understand the architectural differences

Legacy WinForms  
- Windows desktop application
- Event-driven UI
- Forms and controls
- Local execution
- Direct database access is common
- Windows-specific dependencies

Modern Blazor  
- Browser-based application
- Component-driven UI
- Razor components
- Server or WebAssembly execution
- API/service-based architecture
- Cross-platform potential

> [!IMPORTANT]
> **Important:** Do not migrate WinForms event handlers directly into Blazor components.

Instead, separate the application into distinct responsibilities.  
![Recommended target architecture](../Images/NET_migration_recomended_architecture.png)

 This architecture allows us to replace the UI without rewriting the underlying business logic.

 ## 2. Which .NET version should we target?

As of December 2026, Microsoft supports the following versions:

| Version | Support | Recommendation |
|---|---|---|
| .NET 11 | STS, until November 2028 | Latest features |
| .NET 10 | LTS, until November 2028 | Preferred production baseline |

Both are currently supported. 

For an enterprise migration, I would normally select **.NET 10 LTS**, unless there is a specific reason to adopt **.NET 11** immediately. 

For the new web application, use:  
- ASP.NET Core Blazor Web App.
- Razor components (_.razor_).
- C#.
- Entity Framework Core, if appropriate.
- ASP.NET Core dependency injection.
- SQL Server or the existing database.
- Bootstrap or another responsive CSS framework.

> _One terminology clarification:_ **Razor Pages** and **Blazor** are related ASP.NET Core technologies, but **they are not the same thing**. 

For a component-based replacement of WinForms, I would choose **Blazor Web App with Interactive Server rendering** as the initial architecture.

### Why Interactive Server?

Interactive Server provides a relatively straightforward transition from desktop-style interaction:  
- C# executes on the server.
- UI events are handled by server-side components.
- No requirement to expose the database to the browser.
- Centralised authentication and authorisation.
- Minimal client-side JavaScript requirements.
- Components can maintain server-side state.

It does, however, require a persistent _SignalR_ connection and appropriate handling of reconnection, circuit state and server capacity.

Interactive _WebAssembly_ or a hybrid render-mode architecture can be considered later if the application requires it.

## 3. Phase 1 – Analyse the existing WinForms application

Before changing any code, establish exactly what the legacy application does.

I would start by creating an inventory of the application.

| Area | What to investigate |
|---|---|
| Forms | Number of forms, dialogs and user controls |
| Business logic | Validation, calculations and workflows |
| Data access | ADO.NET, Entity Framework, stored procedures |
| Database | Tables, relationships, views and transactions |
| Dependencies | NuGet, third-party DLLs, COM |
| Configuration | App.config, settings, connection strings |
| Security | Windows authentication, users, roles |
| Integration | Files, printers, email, APIs, hardware |
| Reporting | Crystal Reports, RDLC, Excel exports |
| Background processing | Timers, threads, scheduled operations |   

The most important task is to identify dependencies on Windows-specific functionality.

For example:
- _System.Windows.Forms_
- _System.Drawing_
- Registry access
- Windows authentication
- COM components
- Windows services
- File-system access
- Direct printer access
- ActiveX controls

These require different treatment when moving to a web application.

### Establish a functional baseline

Before migration, document the existing behaviour:  
1. What each form does.
2. What happens when the user clicks each important button.
3. What data is read or modified.
4. What business rules are applied.
5. What errors and exceptional situations are handled.
6. What outputs are generated.

This becomes the regression-testing baseline for the new implementation.

I would also create automated tests around the existing business rules wherever possible.

--- 

## 4. Phase 2 – Separate business logic from WinForms

This is probably the most important technical step.

Many older WinForms applications have business logic directly inside form classes.

For example, a legacy implementation might look like this:  
```csharp
private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal amount = decimal.Parse(txtAmount.Text);
    decimal rate = decimal.Parse(txtRate.Text);

    decimal result = amount * rate;

    lblResult.Text = result.ToString("N2");
}
```

This code combines three responsibilities:
- Reading the user interface.
- Executing business calculations.
- Displaying the result.
The first responsibility and the third responsibility belong in the UI. The calculation belongs in the business/application layer.

A better implementation would be:  
```csharp
public class CalculationService
{
    public decimal Calculate(decimal amount, decimal rate)
    {
        return amount * rate;
    }
}
```

The WinForms application can use this service initially, and the new Blazor application can use exactly the same service.  
![NET transitional architecture](../Images/NET_transitional_architecture.png)

The WinForms application remains operational while us progressively migrate its functionality.

### Suggested solution structure

```
MyApplication.sln

/src
    MyApplication.Domain
    MyApplication.Application
    MyApplication.Infrastructure
    MyApplication.Contracts
    MyApplication.WinForms.Legacy
    MyApplication.Web
    MyApplication.Tests
```

| Project | Responsibility|
|---|---|
| Domain | Entities and business rules |
| Application | Use cases and workflows |
| Infrastructure | Database and external services |
| Contracts | DTOs and shared interfaces |
| WinForms.Legacy | Existing desktop UI |
| Web | New Blazor UI |
| Tests | Automated testing |

> [!IMPORTANT]
> **An important qualification**: if the existing WinForms application targets .NET Framework, 
> its assemblies cannot necessarily be referenced directly from modern .NET. 
> We may need to extract and retarget the shared libraries, or temporarily maintain a compatibility boundary.

## 5. Phase 3 – Migrate the data-access layer

The database should normally remain unchanged during the initial migration.

Avoid combining a database redesign with a UI and runtime migration unless there is a compelling reason.

First identify how the existing application accesses data.

| Legacy technology | Modernisation option |
|---|---|
| ADO.NET | Keep initially, encapsulate in repositories/services |
| Entity Framework 6 | Evaluate EF Core migration |
| Typed DataSets | Replace progressively with DTOs and services |
| Stored procedures | Retain where appropriate |
| Direct SQL in forms | Move to infrastructure/data-access services |
| LINQ to SQL | Consider EF Core or explicit SQL |

For example, instead of accessing SQL Server directly from a form:  
```csharp
using (var connection = new SqlConnection(connectionString))
{
    // Execute SQL and populate controls
}
```

Introduce an abstraction:  
```csharp
public interface ICustomerService
{
    Task<CustomerDto?> GetCustomerAsync(int id);
    Task<IReadOnlyList<CustomerDto>> GetCustomersAsync();
    Task SaveCustomerAsync(CustomerDto customer);
}
```

Then implement it using EF Core, ADO.NET or another appropriate technology.

The Blazor component calls the application service, not the database directly.

> [!IMPORTANT]
> **Important:** Blazor Interactive Server does not mean that database operations should be implemented inside Razor components. 
> Keep database access in the infrastructure layer.

## 6. Phase 4 – Build the new Blazor application

Create a new ASP.NET Core Blazor Web App rather than trying to transform the old WinForms project into a web project.

For a .NET 10 implementation, for example:
```powerhell
dotnet new blazor -n MyApplication.Web -f net10.0
```

Choose Interactive Server when configuring the application.

The main application structure will look approximately like this:  
```
MyApplication.Web
│
├── Components
│   ├── Layout
│   │   ├── MainLayout.razor
│   │   └── NavMenu.razor
│   │
│   ├── Pages
│   │   ├── Dashboard.razor
│   │   ├── Customers.razor
│   │   ├── CustomerDetails.razor
│   │   └── Reports.razor
│   │
│   └── Shared
│       ├── CustomerGrid.razor
│       └── ConfirmationDialog.razor
│
├── wwwroot
│   ├── css
│   ├── images
│   └── js
│
├── Program.cs
└── appsettings.json
```

### Translating WinForms concepts into Blazor

This is where most of the UI redevelopment effort will be spent.

| WinForms | Blazor equivalent |
|---|---|
| Form | Razor component/page |
| UserControl | Reusable Razor component |
| Button | HTML button with @onclick |
| TextBox | InputText / input |
| Label | HTML text / span |
| DataGridView | QuickGrid / third-party grid |
| ComboBox | InputSelect |
| CheckBox | InputCheckbox |
| MenuStrip | Navigation/menu component |
| TabControl | Tab component |
| ErrorProvider | Validation messages |
| MessageBox | Modal/dialog component |
| Form validation | EditForm and validation |
| BindingSource | Component state / view model |
| Form_Load | OnInitializedAsync / lifecycle methods |
| BackgroundWorker | Asynchronous services / background processing |

> [!IMPORTANT]
> Note that component lifecycle methods are not direct equivalents of _Form_Load_; Blazor has a different initialisation and rendering lifecycle.

A practical example:

### WinForms:  
```csharp
private void btnSearch_Click(object sender, EventArgs e)
{
    var customer = customerService
        .GetCustomer(int.Parse(txtId.Text));

    txtName.Text = customer.Name;
}
```

### Blazor:  
```razor
@page "/customer-search"
@inject ICustomerService CustomerService

<h3>Customer Search</h3>

<InputNumber @bind-Value="customerId" />

<button @onclick="SearchCustomer">
    Search
</button>

@if (customer != null)
{
    <p>Customer: @customer.Name</p>
}

@code {
    private int customerId;
    private CustomerDto? customer;

    private async Task SearchCustomer()
    {
        customer = await CustomerService
            .GetCustomerAsync(customerId);
    }
}
```

The business logic remains in the application service. The Razor component is responsible for presentation and user interaction.

### What about the existing forms?

I would not attempt to reproduce every WinForms screen exactly.

Instead, classify forms into:  
1. **Data-entry forms** – redesign as responsive web forms.
2. **Search and listing forms** – use tables, filtering, sorting and pagination.
3. **Reporting forms** – consider dedicated report pages and export functionality.
4. **Administrative forms** – combine related screens where sensible.
5. **Complex workflow forms** – redesign as multi-step workflows.
6. **Utility dialogs** – implement reusable components.

This often produces a better application than a literal one-to-one conversion.

--- 

## 7. Phase 5 – Replace desktop-specific functionality

This is an area that deserves particular attention because a web browser cannot simply inherit all the capabilities of a Windows desktop application.

| Existing functionality | Web replacement |
|---|---|
| Local file access | Browser upload/download |
| Printing | Browser printing or PDF generation |
| Windows registry | Server configuration or another supported store |
| Local Windows authentication | ASP.NET Core authentication / Entra ID |
| Windows services | Worker Services / hosted services |
| Timers | BackgroundService or scheduled jobs |
| Windows notifications | Browser notifications where appropriate |
| COM integration | Server-side integration or dedicated agent |
| Direct hardware access | Device APIs or a separate Windows application |
| Crystal Reports | Reporting service / PDF generation |
| Local application settings | Server configuration and user preferences |

There is an important architectural decision here.

If the original application communicates with local devices, printers, scanners, serial ports or other hardware, 
you may need to retain a small Windows client or introduce a separate local agent.

A browser-based application cannot freely access the Windows operating system.

## 8. Phase 6 – Authentication, security and deployment

A WinForms application often relies on the security of the local Windows environment.

A web application introduces additional responsibilities:
- Authentication and session management.
- Role-based authorisation.
- Protection against CSRF and other web attacks.
- Secure configuration and secrets.
- HTTPS.
- Input validation and output encoding.
- Audit logging.
- Protection of sensitive information.

For example, do not rely on hiding an administrative button in Blazor as a security mechanism. Authorisation must also be enforced in the application/service layer.

For deployment, I would favour a straightforward architecture initially:  
![NET deployment architecture](../Images/NET_deployment_architecture.jpg)

For an internal application, Windows Server with IIS is a perfectly reasonable hosting option. 
Containers and cloud hosting can be considered independently of the application migration.

---

## 9. Phase 7 – Testing and gradual replacement

I would not switch off the WinForms application until the corresponding functionality in Blazor has been verified.

Use a feature-by-feature migration strategy.

For example:

| Migration iteration | Functionality |
|---|---|
| 1 | Authentication and application shell |
| 2 | Reference data and lookup screens |
| 3 | Customer search |
| 4 | Customer maintenance |
| 5 | Transaction processing |
| 6 | Reporting |
| 7 | Administrative functionality |
| 8 | Remaining integrations |

For each migrated feature, compare the old and new implementations.

My recommendation is to apply regression testing at several levels:
- Unit tests for business rules.
- Integration tests for database operations.
- Component tests for UI behaviour.
- End-to-end tests for user workflows.
- Security and authorisation tests.
- Performance and concurrency tests.

In particular, verify that both applications produce equivalent business results for the same input and initial data.

This is also a good opportunity to introduce a formal regression-testing approach rather than relying exclusively on manual acceptance testing.

## 10. The most important migration decision: upgrade first or rewrite?

There are actually three possible approaches.

### Option A – Upgrade WinForms first

_Lowest technical risk_

1. Upgrade .NET Framework to modern .NET WinForms.
2. Resolve compatibility issues.
3. Separate business logic from UI.
4. Build Blazor UI progressively.
5. Retire WinForms when ready.

> Best when the existing desktop application must remain operational for a considerable period.

### Option B – Extract business logic and build Blazor

_My preferred approach for a web migration_

1. Analyse and document the legacy application.
2. Extract business logic into reusable libraries.
3. Make shared libraries compatible with both applications.
4. Build the new Blazor application.
5. Move functionality incrementally.
6. Retire the old application.

> Best when the objective is to replace the desktop application with a web application rather than modernise the desktop UI.

### Option C – Complete rewrite

_Highest risk_  

Rebuild the entire application in Blazor, including business logic and data access.

> Best reserved for relatively small applications, or applications whose existing architecture is no longer worth preserving.

For Option B, a useful transitional technique is to create shared libraries targeting _.NET Standard 2.0_. 
These can be referenced by a sufficiently recent .NET Framework application and by modern .NET applications. 
Later, when the desktop application is retired, the libraries can be moved to modern .NET.

Microsoft also provides guidance on upgrading WinForms independently of changing its UI framework. 
Its current migration documentation covers SDK-style projects, dependency assessment and compatibility issues.

## 11. Recommended migration roadmap

Here is how I recommend organising the project professionally.

1. **Assessment and discovery**  
> Inventory forms, dependencies, business logic, database, integrations and risks. Produce a migration specification.

2. **Architecture preparation**  
> Separate business logic, data access, application services and presentation. Establish automated tests.

3. **Compatibility and modernisation**  
> Resolve legacy dependencies, modernise project files and create reusable libraries.

4. **Blazor foundation**
> Create the new application, authentication, navigation, layouts, logging and infrastructure.

5. **Incremental feature migration**  
> Reimplement forms as Razor components and migrate business workflows one by one.

6. **Verification and parallel operation**  
> Compare results, test integrations, validate security and obtain user acceptance.

7. **Production transition**  
> Deploy, monitor, provide rollback capability and retire the legacy application.

## 12. Migration blockers and pitfalls

A migration from .NET Framework 4.8 WinForms to modern .NET and Blazor can look relatively straightforward on paper, 
but there are several technical obstacles that can make the project considerably more difficult than anticipated.

Let's classify blockers into six categories.

### A. .NET Framework compatibility

___Potentially critical___

.NET Framework 4.8 and modern .NET are different runtime platforms.  
Although C# code can often be reused, not every .NET Framework library can be referenced by .NET 10 or .NET 11.

Typical problems include:

| Legacy dependency | Migration problem | Possible solution |
|---|---|---|
| _System.Windows.Forms_ | Not available in Blazor | Replace presentation layer |
| _System.Configuration_ | Different configuration model | IConfiguration, options |
| _System.Web_ | ASP.NET Framework dependency | ASP.NET Core equivalents |
| _BinaryFormatter_ | Disabled/removed in modern .NET | Replace serialization |
| Remoting | Not supported | HTTP APIs, gRPC or messaging |
| WCF client | Compatibility depends on functionality | CoreWCF or supported client packages |
| AppDomains | Different runtime model | Separate processes or AssemblyLoadContext |
| Windows Registry | Windows-specific | Configuration or dedicated service |
| GAC dependencies | No equivalent deployment model | NuGet/private package deployment |
| COM components | Platform and registration constraints | Interop or isolated Windows service |

A particularly important issue is third-party dependencies.

A library may compile against .NET Framework 4.8 but have no modern .NET equivalent.

Examples worth investigating include:  
- Crystal Reports.
- ActiveX controls.
- Older Telerik or DevExpress controls.
- Legacy reporting libraries.
- Proprietary financial or accounting components.
- COM automation libraries.
- Old database drivers.

> **General recommendation:** generate a complete dependency inventory before attempting any conversion.

### B. WinForms UI and business logic coupling

___High risk in our case___

This is probably the most significant architectural blocker for our application.

Consider a typical legacy form:  
```csharp
public partial class InvoiceForm : Form
{
    private void btnSave_Click(
        object sender,
        EventArgs e)
    {
        decimal total = 0;

        foreach (DataGridViewRow row in
                 dgvItems.Rows)
        {
            total += Convert.ToDecimal(
                row.Cells["Amount"].Value);
        }

        using (var db = new SqlConnection(
            connectionString))
        {
            // Execute SQL
            // Save invoice
        }

        MessageBox.Show("Invoice saved");
    }
}
```

This single event handler contains:  
- UI interaction.
- Data extraction.
- Business calculations.
- Database access.
- Transaction management.
- User notification.

**A simple UI conversion tool cannot safely determine the intended boundaries between these responsibilities.**

> We need to extract the business functionality before implementing the new UI.

There is also a subtler issue: **WinForms applications frequently rely on implicit UI state**, 
such as the current selected row, control values, enabled/disabled buttons and event ordering.

**Blazor has a different component lifecycle and state-management model**. These behaviours need deliberate redesign.

### C. Database and data-access compatibility

___Medium–high risk___

SQL Server itself is unlikely to be the biggest obstacle.

The problems are more likely to be in the way the application accesses it.

Investigate:  
- Direct SQL embedded in forms.
- Shared static SqlConnection objects.
- Long-running transactions.
- SQL Server authentication assumptions.
- DataSets and DataTables.
- Typed DataSets.
- Stored procedures with unusual result sets.
- Distributed transactions.
- SQL dependencies and notifications.
- Database access from background threads.

For Blazor Interactive Server, there is another important consideration.

> [!IMPORTANT]
> **Do not keep database connections or EF Core DbContext instances alive for the entire Blazor circuit.**

Use short-lived operations and appropriate dependency-injection lifetimes. 
For EF Core, _IDbContextFactory<TContext>_ is often useful in Interactive Server applications.

Also, if the old application has multiple users editing the same records, explicitly implement concurrency handling, 
for example using SQL Server _rowversion_.

### D. Windows-specific functionality

___Potentially critical___

Some desktop functionality cannot be directly reproduced in a browser.

| Functionality | Blocker | Alternative |
|---|---|---|
| Direct printer access | Browser restrictions | Browser printing / PDF |
| Serial port communication | Browser restrictions | Local agent |
| Windows file system | Browser sandbox | Upload/download |
| Windows services | Not available in browser | Worker Service |
| COM automation | Browser cannot instantiate COM | Server-side integration |
| Local Excel automation | Requires desktop environment | Server-side document generation |
| USB hardware | Limited browser support | Device integration or local agent |
| Local Windows authentication | Different security model | Entra ID / ASP.NET Core authentication |

This distinction is essential when deciding whether to replace the entire desktop application or retain a small Windows client for hardware integration.

### E. UI controls and third-party components

___Medium–high risk___

This is frequently underestimated.

A WinForms application may depend on controls that have no direct Blazor equivalent.

For example:

| WinForms component | Possible Blazor replacement |
|---|---|
| DataGridView | QuickGrid, Telerik Grid, DevExpress Grid |
| DevExpress GridControl | DevExpress Blazor Grid |
| Telerik RadGridView | Telerik Blazor Grid |
| Crystal Reports Viewer | Reporting service or PDF viewer |
| Chart controls | Chart.js, Syncfusion, Telerik |
| TreeView | Blazor TreeView component |
| PropertyGrid | Custom component |
| Ribbon controls | Custom navigation or toolbar |
| Docking panels | Blazor layout components |

There is no universal one-to-one mapping.

Even if we use the same vendor for WinForms and Blazor, the component APIs, event models and data-binding mechanisms will be different.

It is advisable to select the target component library early, particularly if the existing application makes extensive use of third-party controls.

### F. Operational and security blockers

___Often overlooked___

Moving from a desktop application to Blazor Interactive Server changes the operational environment.

Some examples:

**1. Session state**

A WinForms application generally has a local process and a relatively predictable application lifetime.

Blazor Interactive Server uses circuits, which maintain interactive state on the server.

You need to consider:
- Disconnections.
- Reconnection.
- Session expiry.
- Multiple browser tabs.
- Server restarts.
- Load balancing.
- State persistence.

**2. Concurrency**

A desktop application may have been designed around a single user's actions. A web application can have many simultaneous users modifying the same information.

We need proper concurrency control and transaction boundaries.

**3. Performance**

An application with many interactive controls may generate substantial UI event traffic over SignalR.

Consider:
- Grid virtualisation.
- Pagination.
- Asynchronous database calls.
- Avoiding unnecessarily large component trees.
- Circuit memory consumption.
- Network latency.

**4. Security**

A desktop application may have trusted the Windows environment. 
The new application must enforce authentication and authorisation at the server boundary.

---

## 13. Existing migration tools

There are several tools worth knowing about. However, an important distinction is necessary:  
- Some tools upgrade .NET Framework applications to modern .NET.
- Some analyse compatibility and dependencies.
- Some modernise code.
- Some convert particular UI frameworks.
- Very few can migrate a WinForms UI into a complete Blazor application.

### A. Microsoft tools

**1. GitHub Copilot modernization / upgrade agent**

___Recommended for .NET upgrade___

Microsoft's current AI-assisted .NET modernisation workflow.

It proves:  
- Dependency and API assessment.
- Migration planning.
- Project-file conversion.
- Package upgrades.
- Code changes and build validation.
- Incremental execution and Git commits.

> [!IMPORTANT]
> **Important**: this tool upgrades WinForms applications to modern .NET. 
> It does not automatically transform their user interfaces into Blazor components.

[Upgrade a Windows Forms app to .NET with GitHub Copilot modernization](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/migration/how-to-upgrade-winforms)

[GitHub Copilot upgrade overview](https://learn.microsoft.com/en-us/dotnet/core/porting/github-copilot-upgrade/overview)

**2. .NET Upgrade Assistant**

___Officially deprecated___

Historically a useful tool for converting legacy project structures, identifying API incompatibilities and upgrading projects.

It supports WinForms, WPF, class libraries and other project types.

Microsoft now recommends the Copilot modernisation experience instead. The legacy assistant remains relevant for certain specialised or manual workflows.

[Upgrade Assistant documentation](https://learn.microsoft.com/en-gb/dotnet/core/porting/upgrade-assistant-overview?utm_source=chatgpt.com)


**3. Visual Studio project migration and tooling**

SDK-style project conversion, NuGet management, diagnostics, refactoring and build analysis.

Particularly useful when modernising individual libraries before migrating the UI.

[Windows Forms upgrade guidance](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/migration/)

**4. .NET API Portability Analyzer (ApiPort)**

___Legacy tooling___

Historically used to analyse API compatibility across .NET platforms.

Useful as historical reference, but I would not base a new migration project on it. Prefer current compatibility analysis and the modernisation agent.

### B. Third-party tools

**5. Telerik WinForms Converter / MCP Server**

___Interesting for UI modernisation___

Uses Roslyn-based transformations and AI-agent integration to convert standard WinForms controls into Telerik WinForms controls.

This is useful if you want to modernise the desktop application first, but it does **not** convert WinForms into Blazor.

[Telerik WinForms Converter documentation](https://www.telerik.com/products/winforms/documentation/introduction)

**6. JetBrains ReSharper / Rider**

Excellent for code inspection, dependency analysis, refactoring, finding obsolete APIs, extracting methods and classes, and improving code structure.

It is not a complete WinForms-to-Blazor migration tool.

[ReSharper](https://www.jetbrains.com/resharper/)

**7. Syncfusion**

Provides WinForms and Blazor component suites.

Useful when selecting equivalent controls for the new application, although it does not provide a complete automated migration from WinForms to Blazor.

[Syncfusion Blazor components](https://www.syncfusion.com/blazor-components)

**8. DevExpress**

Offers both WinForms and Blazor component libraries.

Useful for replacing complex grids, reporting, charts and other enterprise controls.

It is a component replacement strategy, not a full application conversion.

[DevExpress Blazor](https://www.devexpress.com/blazor/)

---

## Take away - Comparison of tools

| Tool | .NET upgrade | WinForms UI | Blazor UI |
|---|---|---|---|
| Copilot modernization | Excellent | Retains WinForms | No automatic conversion |
| Upgrade Assistant | Good | Retains WinForms | No |
| Visual Studio tooling | Good | Retains WinForms | Manual |
| ReSharper | Partial | Refactoring | Refactoring |
| Telerik Converter | Not its main purpose | Converts controls | No |
| Syncfusion | No | Component suite | Component suite |
| DevExpress | No | Component suite | Component suite |

> [!IMPORTANT]
> **An important clarification**: Microsoft's Web Forms-to-Blazor migration tooling is for ASP.NET Web Forms applications. 
> It should not be confused with migrating Windows Forms applications to Blazor. The latter is a substantially different task.

Sometimes UI is complex and requires a redesign rather than a literal conversion. 
In such cases, the migration is more of a reimplementation than a direct transformation.
![NET migration before after](../Images/NET_migration_before_after.jpeg)

---
_...to be continued..._

## See also

- [Underestimated and Annoying, or the "Dirty Dozen" of Programmers – Part 1: The Problem Space](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-marek-kubis-mcfxe/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 2: AI-Generated Software](https://www.linkedin.com/pulse/underestimated-annoying-dirty-dozen-programmers-part-2-marek-kubis-tqkme/)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 3: Organizational Problems](https://lnkd.in/eRmy3MGY)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 4: Human Problems](https://lnkd.in/eqJn_kgY)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 5: Process Problems](https://lnkd.in/edhGU4fe)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 6: Architecture Problems](https://lnkd.in/ePfkGgnt)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 7: Validation Problems](https://lnkd.in/eVaRm2bg)
- [Underestimated and Annoying, that is "The Dirty Dozen" of Programmers – Part 8: Economic Problems](https://lnkd.in/e2qm_Aay)
 
- [The reference catalogue](https://www.linkedin.com/pulse/reference-catalogue-marek-kubis-mqgme/)
