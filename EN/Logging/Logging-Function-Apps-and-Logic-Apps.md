# Logging Applications on Azure Functions and Azure Logic Apps

A practical guide to designing observability for serverless and integration workloads built on **Azure Functions** (function apps) and **Azure Logic Apps**. All guidance is grounded in official Microsoft documentation (links in the [References](#references) section). Last validated against Microsoft Learn on **July 15, 2026**.

---

## 1. Executive summary

Both Azure Functions and Azure Logic Apps plug into the same underlying platform — **Azure Monitor** — but they expose logging in different ways, and the right pattern depends on the service and its hosting model.

- **Azure Functions** has **built-in Application Insights integration** (a feature of Azure Monitor) as the primary way to collect application traces, requests, dependencies, exceptions, and custom telemetry. You tune what is emitted through `host.json` (log levels, categories, sampling). You can *also* route platform-level **resource logs** and **metrics** to a Log Analytics workspace via **diagnostic settings**.
- **Azure Logic Apps** gives you **built-in run history and trigger history** in the portal for free, and richer, queryable telemetry through **diagnostic settings** that send **resource logs** to a Log Analytics workspace, a storage account, or an event hub. Behavior differs between the **Consumption** and **Standard** hosting models.

The recommended baseline for a customer starting out:

| Concern | Azure Functions | Azure Logic Apps |
|---|---|---|
| **Primary app telemetry** | Application Insights (built-in) | Portal run/trigger history + Azure Monitor resource logs |
| **Where logs land** | Application Insights + (optional) Log Analytics `FunctionAppLogs` | Log Analytics (`LogicAppWorkflowRuntime` for Standard; Logic Apps Management solution for Consumption) |
| **How you turn it on** | App setting `APPLICATIONINSIGHTS_CONNECTION_STRING` (usually enabled at creation) | **Diagnostic settings** on the resource |
| **How you tune volume** | `host.json` log levels, categories, sampling | Log level via diagnostic categories; tracked properties for detail |
| **Query language** | Kusto (KQL) | Kusto (KQL) |

> **Key mental model:** *Application Insights = application-level APM (code-centric telemetry). Diagnostic settings + Log Analytics = platform/resource-level logs and metrics.* A mature design usually uses **both**, unified in a **single Log Analytics workspace** so you can correlate across services with KQL.

---

## 2. The foundation: Azure Monitor, Log Analytics, and diagnostic settings

Before choosing a per-service pattern, understand the three building blocks that both services share:

1. **Azure Monitor** — the umbrella service that collects **metrics** (numeric, near-real-time, auto-collected) and **logs** (structured events you must route). Application Insights is a feature *of* Azure Monitor.
2. **Log Analytics workspace** — the store you query with **Kusto Query Language (KQL)**. This is where you correlate logs from many resources.
3. **Diagnostic settings** — the mechanism that routes a resource's **platform metrics** and **resource logs** to one or more destinations. **Resource logs are not collected until you create a diagnostic setting.**

Diagnostic settings can send data to up to four destination types:

| Destination | Use it for |
|---|---|
| **Log Analytics workspace** | Interactive KQL queries, alerting, workbooks, cross-service correlation (the default choice). |
| **Azure Storage account** | Cheap long-term **archival** / audit retention. |
| **Azure Event Hubs** | **Streaming** to a SIEM (e.g., Microsoft Sentinel), third-party/partner tools, or Stream Analytics. |
| **Partner solution** | Azure-native ISV integrations (Datadog, Elastic, etc.). |

> **Reliability caveat (from Microsoft):** Azure Monitor resource logs use a *store-and-forward* architecture and are **not 100% lossless**; delivery can lag by up to tens of minutes. For guaranteed, real-time application telemetry, prefer Application Insights instrumentation over resource logs.

```mermaid
flowchart LR
    subgraph Apps
      FA[Function App]
      LA[Logic App workflow]
    end
    FA -- SDK / OpenTelemetry --> AI[Application Insights]
    FA -- Diagnostic settings --> LAW[(Log Analytics<br/>workspace)]
    LA -- Diagnostic settings --> LAW
    AI --> LAW
    LAW --> KQL[KQL queries / Workbooks]
    LAW --> ALERT[Azure Monitor alerts]
    FA -. optional .-> STG[(Storage<br/>archive)]
    LA -. optional .-> EH[[Event Hubs<br/>→ SIEM / Sentinel]]
```

---

## 3. Logging Azure Functions

### 3.1 Application Insights — the primary path

Azure Functions has **built-in integration with Application Insights**, an extensible Application Performance Management (APM) service. Integration is normally enabled **when the function app is created**; the runtime just needs the app setting:

- **`APPLICATIONINSIGHTS_CONNECTION_STRING`** — recommended (required for sovereign clouds). The older `APPINSIGHTS_INSTRUMENTATIONKEY` is deprecated.

What you get automatically:

- **`requests`** — success/failure of each function invocation (from the `Host.Results` category).
- **`dependencies`** — outbound calls (HTTP, some bindings, databases) for correlation and end-to-end tracing.
- **`exceptions`** — errors logged at `Error` level.
- **`traces`** — runtime and your own `ILogger`/`logging` output (user logs land in `Function.<name>.User`).
- **`customMetrics` / `customEvents`** — aggregated invocation stats (`Host.Aggregator`) and your custom telemetry.
- **Live Metrics Stream** — near-real-time view of a running app.

### 3.2 Tuning what gets emitted with `host.json`

The `host.json` file controls logging **globally across all destinations** (Application Insights, the `FunctionAppLogs` table, and local file logs). Any entry filtered out here appears in *none* of them.

Key controls:

- **Log levels per category** (`Trace` → `Critical`, or `None`). The suggested default is `Warning` to avoid noise, with specific categories raised to `Information`.
- **Categories** — e.g., `Function`, `Function.<name>`, `Function.<name>.User`, `Host.Results` (→ `requests`), `Host.Aggregator` (→ `customMetrics`), `Worker`, `Microsoft`.
- **Sampling** — `applicationInsights.samplingSettings` protects against telemetry floods at peak load (default max **20** items/sec/type in v2+). You can exclude types such as `Request` and `Exception` so *all* invocations and errors are always kept.

```json
{
  "version": "2.0",
  "logging": {
    "logLevel": {
      "default": "Warning",
      "Host.Results": "Information",
      "Function": "Information"
    },
    "applicationInsights": {
      "samplingSettings": {
        "isEnabled": true,
        "maxTelemetryItemsPerSecond": 20,
        "excludedTypes": "Request;Exception"
      }
    }
  }
}
```

> **Caution:** Setting a category such as `Host.Results` or `Host.Aggregator` above `Information` stops the corresponding telemetry from reaching the **Application Insights** and **Function Monitor** tabs. Don't over-filter the categories that power the built-in dashboards.

You can **override `host.json` at runtime** without redeploying by using app settings of the form `AzureFunctionsJobHost__logging__logLevel__<category>` (note: app settings with a period aren't supported on Linux Elastic Premium/Dedicated plans).

### 3.3 Platform metrics and resource logs (diagnostic settings)

Independently of Application Insights, you can create a **diagnostic setting** on the function app to route:

- **Platform metrics** — collected automatically (e.g., execution counts/units used for cost analysis; note App Service `Microsoft.Web/sites` metrics aren't available for Linux Consumption).
- **Resource logs** — land in the **`FunctionAppLogs`** table (`LogManagement`) in Log Analytics, queryable with KQL:

```kusto
FunctionAppLogs
| where ExceptionDetails != ""
| where FunctionName == "<Function name>"
| order by TimeGenerated desc
```

### 3.4 OpenTelemetry and custom telemetry

The **recommended approach for custom telemetry** is the **OpenTelemetry exporter**, which also supports **Microsoft Entra ID authentication across all cloud environments** (including sovereign clouds). For .NET isolated, Java, etc., you can send logs directly to Application Insights (`worker → Application Insights`) instead of through the host.

### 3.5 Other Functions logging options

- **Streaming execution logs** — live log stream via Application Insights Live Metrics or the App Service platform.
- **Built-in Grafana dashboards** — a prebuilt health/performance view (**Monitoring → Dashboards with Grafana**), combining OpenTelemetry metrics and Application Insights telemetry; no separate Managed Grafana instance required.
- **Scale controller logs** (preview) — set `SCALE_CONTROLLER_LOGGING_ENABLED=<AppInsights|Blob>:<verbosity>` to understand scaling decisions (disable when done — it adds cost).
- **Disable legacy built-in logging** — remove `AzureWebJobsDashboard`; it's throttled by Storage and not for production.

### 3.6 Securing Functions telemetry

- Use **Microsoft Entra ID authentication** to Application Insights via `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` with a **managed identity** assigned the **Monitoring Metrics Publisher** role; then **disable local (key-based) authentication** on the Application Insights resource.
- Limit individual log messages to **~10,000 characters** and escape/​truncate large JSON/XML payloads — oversized batches can be dropped.

---

## 4. Logging Azure Logic Apps

Logic Apps behavior depends on the hosting model, so decide this first:

| | **Consumption** (multitenant) | **Standard** (single-tenant) |
|---|---|---|
| **Built-in run history** | Yes (stored automatically) | Yes for **stateful** workflows; **stateless** must opt in |
| **Diagnostic log category** | *Workflow runtime diagnostic events* | *Workflow Runtime Logs* |
| **Log Analytics target** | **Logic Apps Management** solution (aggregated view) | **`LogicAppWorkflowRuntime`** table |
| **Application Insights** | Not native | Native (runs on the Functions runtime; can enable App Insights + *Function Application Logs* category) |
| **Extra prerequisite** | Install *Logic Apps Management* solution in the workspace | None |

### 4.1 Built-in monitoring (no configuration)

Every workflow exposes, in the portal:

- **Trigger history** — each trigger attempt with status (`Succeeded`, `Failed`, `Skipped`) plus inputs/outputs.
- **Run history** — each run and every action's status (`Succeeded`, `Failed`, `Skipped`, `Succeeded with retries`, `Timed out`, etc.), with **inputs, outputs, and errors per step** — the fastest way to debug a failing workflow.
- **Resubmit / rerun** from the start or from a specific action (with documented limitations for loops and parallel branches).

> Run details are **encrypted at rest** and decrypted only on request. You can **obfuscate secure inputs/outputs** and control access with **Azure RBAC**.

### 4.2 Richer telemetry via diagnostic settings

For queryable, long-lived, alertable data, add a **diagnostic setting** (Monitoring → Diagnostic settings → Add):

- **Consumption:** select the **Workflow runtime diagnostic events** log category + **AllMetrics**. First enable Log Analytics (at creation or by installing the **Logic Apps Management** solution). Data surfaces in the workspace's **Logic Apps Management** tile and via KQL.
- **Standard:** select the **Workflow Runtime Logs** category + **AllMetrics**; optionally add **Function Application Logs** for host events (`Host.Startup`, etc.). Query the **`LogicAppWorkflowRuntime`** table:

```kusto
LogicAppWorkflowRuntime
| where Error != ""
| sort by StartTime desc
```

Emitted events include `WorkflowRunStarted/Completed`, `WorkflowTriggerStarted/Ended`, and `WorkflowActionStarted/Completed`.

> **Delay:** after enabling diagnostics, data can take up to **30 minutes** to start flowing, and completed events/tracked properties may take **10–15 minutes** to appear.

### 4.3 Correlation: custom tracking ID and tracked properties

- **Custom tracking ID** — pass an `x-ms-client-tracking-id` header (or set the *Custom Tracking Id* property) to correlate events across a run **and nested child workflows**. If omitted, Azure generates one automatically.
- **Tracked properties** — attach specific input/output values to an action's telemetry (`trackedProperties` in the workflow JSON). Not allowed on actions with **secure inputs/outputs**, and each can reference only its own action.

### 4.4 Streaming and archival

Just like Functions, route the same diagnostic data to a **storage account** (archive/retention) or **Event Hubs** (stream to Sentinel/SIEM, Stream Analytics, or Power BI dashboards).

---

## 5. Custom application logging — emitting your own logs

The previous sections cover the telemetry Azure emits *for* you. This section focuses on the logs and telemetry **your own code emits** — the part the customer is asking about.

### 5.1 Writing custom logs from Azure Functions code

You write custom logs using the **native logging API of your language stack**. By default these flow `worker → Functions host → Application Insights`, landing in the **`traces`** table under the **`Function.<FUNCTION_NAME>.User`** category. Every entry is assigned a **log level** (`Trace` → `Critical`), and the global `host.json` levels/sampling from [section 3.2](#32-tuning-what-gets-emitted-with-hostjson) still apply.

| Language stack | How you write a custom log |
|---|---|
| **C# (isolated / in-process)** | Inject/obtain `ILogger` and call `logger.LogInformation(...)`, `LogWarning(...)`, `LogError(ex, ...)`. |
| **Java** | `context.getLogger().info(...)` / `.warning(...)` / `.severe(...)`. |
| **JavaScript / TypeScript** | `context.log(...)`, `context.error(...)`, `context.warn(...)`. |
| **Python** | Standard `logging` module: `logging.info(...)`, `logging.error(...)`. |
| **PowerShell** | `Write-Information`, `Write-Warning`, `Write-Error` (avoid `Write-Host`). |

```csharp
// C# isolated worker
public class OrderFunction(ILogger<OrderFunction> logger)
{
    [Function("ProcessOrder")]
    public void Run([QueueTrigger("orders")] string message)
    {
        logger.LogInformation("Processing order {OrderId}", orderId);   // structured
        // ...
        logger.LogError(ex, "Order {OrderId} failed validation", orderId);
    }
}
```

```python
# Python
import logging
def main(req):
    logging.info("Processing order %s", order_id)   # -> traces / Function.<name>.User
    logging.error("Order %s failed validation", order_id)
```

> **Prefer structured logging** (named placeholders like `{OrderId}`) over string concatenation — the values become queryable fields in Application Insights and Log Analytics.

**Where custom logs are controlled:** by default the host governs them via `host.json`. Some stacks (e.g., .NET isolated, Java) let you send custom logs **directly** to Application Insights (`worker → Application Insights`); in that case `host.json` no longer controls those messages and you configure them in code instead.

### 5.2 Custom telemetry (events, metrics, dependencies) — use OpenTelemetry

For *structured telemetry beyond plain traces* — **custom events**, **custom metrics**, **custom dependencies**, and **custom spans** — Microsoft's **recommended approach is the Azure Monitor OpenTelemetry exporter** (`telemetryMode: "OpenTelemetry"` in `host.json` + language SDK). It gives standards-based, exportable telemetry with better trace/log correlation, and can send to Application Insights **and/or** any OTLP endpoint (Datadog, Grafana, New Relic, etc.).

```json
// host.json — turn on OpenTelemetry output from the host
{
  "version": "2.0",
  "telemetryMode": "OpenTelemetry"
}
```

```csharp
// Program.cs (.NET isolated) — export worker telemetry via OpenTelemetry
builder.Services.AddOpenTelemetry()
    .UseFunctionsWorkerDefaults()
    .UseAzureMonitorExporter();   // or .UseOtlpExporter()
```

You can then create **custom spans/metrics** with the standard OpenTelemetry APIs for your language and they correlate automatically with the invocation.

> **Legacy path:** the classic language-specific Application Insights SDKs (C#, JavaScript, Python) still work for custom telemetry, but they are **legacy and won't get new features** — plan to migrate to OpenTelemetry. Note OpenTelemetry **isn't supported for C# in-process** apps.

Key custom-telemetry considerations (from Microsoft):

- When `telemetryMode: "OpenTelemetry"` is set, the `logging.applicationInsights` section of `host.json` no longer applies, and portal **log streaming isn't supported**.
- Host vs. worker filtering differs: `host.json` filters only **host** logs; use language-specific OpenTelemetry settings to filter **worker** (your code) logs.
- **Don't write to `stdout`/`stderr` or add a ConsoleExporter in production** — the host already captures console output, so you'd get **duplicate** entries.

### 5.3 Emitting custom data from Logic Apps workflows

Logic Apps is low-code, so "custom logging" means enriching the built-in run telemetry rather than calling a logging API. Three mechanisms:

1. **Tracked properties** — attach specific input/output values (name/value pairs) to an action's emitted telemetry. They surface in the `LogicAppWorkflowRuntime` table (Standard) or the Logic Apps Management solution (Consumption). Not allowed on actions with **secure inputs/outputs**, and each can reference only its own action.

   ```json
   "Http": {
     "type": "Http",
     "inputs": { "method": "GET", "uri": "https://api.contoso.com/orders" },
     "runAfter": {},
     "trackedProperties": {
       "orderId": "@triggerBody()?['orderId']",
       "responseCode": "@action().outputs.statusCode"
     }
   }
   ```

2. **Custom tracking ID** — set `x-ms-client-tracking-id` (or the *Custom Tracking Id* property) to a business key so you can **correlate events across the run and any nested child workflows**.

3. **(Standard only) Application Insights + inline/custom code** — because Standard runs on the Azure Functions runtime, you can **enable Application Insights** on the logic app and emit richer telemetry from **Inline Code** actions or **custom built-in code** operations, plus capture host events via the **Function Application Logs** diagnostic category.

> To make custom data queryable, use **tracked properties** (they become columns) rather than only writing values into a **Compose** action — Compose outputs are visible in run history but aren't first-class telemetry fields.

---

## 6. Alerts — closing the loop

Collecting logs isn't enough; add **Azure Monitor alerts** so issues surface before customers notice:

- **Metric alerts** — evaluate platform/custom metrics at intervals (e.g., HTTP 5xx server errors, connection counts for Functions; *Triggers Failed* / *Workflow Triggers Failure Rate* for Logic Apps).
- **Log (KQL) alerts** — run a Log Analytics query on a schedule (e.g., "more than 5 runs failed in an hour").
- **Activity log alerts** — resource-level events (create/delete/restart/stop), plus Resource Health and Service Health.

The [Azure Monitor Baseline Alerts (AMBA)](https://aka.ms/amba) provide a semi-automated set of recommended platform alerts for Azure Landing Zone services.

---

## 7. Reference architecture

```mermaid
flowchart TD
    subgraph Workloads
      F[Function App<br/>+ Application Insights]
      LC[Logic App - Consumption]
      LS[Logic App - Standard]
    end

    F -->|Diagnostic setting<br/>FunctionAppLogs + metrics| W[(Central Log Analytics workspace)]
    F -->|APM telemetry| W
    LC -->|Workflow runtime diagnostic events<br/>+ Logic Apps Management solution| W
    LS -->|Workflow Runtime Logs<br/>+ AllMetrics| W

    W --> WB[Workbooks / Dashboards / Grafana]
    W --> AL[Metric + Log alerts → Action Groups]
    W -.archive.-> S[(Storage account)]
    W -.stream.-> SN[[Event Hubs → Microsoft Sentinel]]

    subgraph Identity_and_Security
      MI[Managed identity +<br/>Monitoring Metrics Publisher]
    end
    MI -. Entra ID auth .-> F
```

---

## 8. Well-Architected Framework impact

| Pillar | How this design helps | Watch-outs |
|---|---|---|
| **Reliability** | Alerts on failures/retries; run history for fast root-cause; Live Metrics for real-time health. | Resource logs are **not 100% lossless** and can lag; use App Insights for guaranteed app telemetry. |
| **Security** | Entra ID auth + managed identity for App Insights; disable local auth; RBAC + obfuscation on Logic Apps run data; SQL text collection off by default. | Avoid logging secrets/PII (Trace/Debug levels can contain sensitive data — never enable in prod). |
| **Cost Optimization** | Sampling, sensible default log levels, `Basic`/`Analytics` table plans, and Storage archival control ingestion cost. | Verbose logging, scale-controller logging, and un-sampled high-volume apps can be expensive — confirm current pricing. |
| **Operational Excellence** | Single workspace + KQL correlation; Workbooks/Grafana dashboards; AMBA baseline alerts; IaC-friendly diagnostic settings. | Account for ingestion delays (up to ~30 min for Logic Apps diagnostics) when designing runbooks. |
| **Performance Efficiency** | Metrics are near-real-time; dependency tracking reveals bottlenecks; sampling protects the app under load. | Over-collection adds overhead; tune categories to what you actually operate on. |

---

## 9. Quick decision checklist

- **Function app?** → Confirm **Application Insights** is enabled (`APPLICATIONINSIGHTS_CONNECTION_STRING`). Tune `host.json` (default `Warning`, keep `Host.Results`/`Function` at `Information`, enable sampling excluding `Request;Exception`). Optionally add a diagnostic setting for `FunctionAppLogs`.
- **Logic App (Consumption)?** → Use built-in run history for debugging; add a **diagnostic setting** with *Workflow runtime diagnostic events* and install the **Logic Apps Management** solution.
- **Logic App (Standard)?** → Add a **diagnostic setting** with *Workflow Runtime Logs*; consider enabling native **Application Insights**; enable run history for any **stateless** workflows you need to trace.
- **Both?** → Send everything to **one Log Analytics workspace**, add **metric + KQL alerts** (or AMBA), and use **Event Hubs → Sentinel** for security monitoring and **Storage** for cheap archival.
- **Security/compliance?** → Use **managed identity + Entra ID auth**, disable local auth, apply **RBAC**, and keep secrets out of logs.

---

## References (official Microsoft sources)

**Azure Functions**
- [Monitor Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/monitor-functions)
- [Configure monitoring for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/configure-monitoring)
- [Monitor executions in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring)
- [Analyze Azure Functions telemetry in Application Insights](https://learn.microsoft.com/en-us/azure/azure-functions/analyze-telemetry-data)
- [Use OpenTelemetry with Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/opentelemetry-howto)
- [Writing to logs — Monitor executions (per-language guides)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring#writing-to-logs)

**Azure Logic Apps**
- [View workflow status and run history](https://learn.microsoft.com/en-us/azure/logic-apps/view-workflow-status-run-history)
- [Collect diagnostic data for workflows (Azure Monitor Logs)](https://learn.microsoft.com/en-us/azure/logic-apps/monitor-workflows-collect-diagnostic-data)
- [Monitor Standard logic apps with Application Insights / Azure Monitor Logs](https://learn.microsoft.com/en-us/azure/logic-apps/monitor-logic-apps)

**Azure Monitor foundation**
- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)
- [Create diagnostic settings in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/create-diagnostic-settings)
- [Azure resource logs](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/resource-logs)
- [Azure Monitor alerts overview](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
- [Get started with log queries (KQL)](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/get-started-queries)
- [Application Insights billing / cost](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/cost-logs)
- [Microsoft Entra authentication for Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/azure-ad-authentication)
- [Azure Monitor Baseline Alerts (AMBA)](https://aka.ms/amba)

**Well-Architected Framework**
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)
