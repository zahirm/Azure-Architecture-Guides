# Journalisation des applications sur Azure Functions et Azure Logic Apps

Un guide pratique pour concevoir l'observabilité des charges de travail serverless et d'intégration reposant sur **Azure Functions** (applications de fonctions) et **Azure Logic Apps**. Toutes les recommandations s'appuient sur la documentation officielle de Microsoft (liens dans la section [Références](#références)). Dernière validation par rapport à Microsoft Learn le **15 juillet 2026**.

---

## 1. Synthèse

Azure Functions et Azure Logic Apps se branchent sur la même plateforme sous-jacente — **Azure Monitor** — mais exposent la journalisation différemment, et le bon modèle dépend du service et de son mode d'hébergement.

- **Azure Functions** dispose d'une **intégration native à Application Insights** (une fonctionnalité d'Azure Monitor) comme moyen principal de collecter les traces applicatives, les requêtes, les dépendances, les exceptions et la télémétrie personnalisée. Vous réglez ce qui est émis via `host.json` (niveaux de journalisation, catégories, échantillonnage). Vous pouvez *aussi* router les **journaux de ressources** et **métriques** de plateforme vers un espace de travail Log Analytics au moyen des **paramètres de diagnostic**.
- **Azure Logic Apps** fournit gratuitement un **historique des exécutions et des déclencheurs** intégré au portail, ainsi qu'une télémétrie plus riche et interrogeable via les **paramètres de diagnostic** qui envoient les **journaux de ressources** vers un espace de travail Log Analytics, un compte de stockage ou un hub d'événements. Le comportement diffère entre les modèles d'hébergement **Consommation** et **Standard**.

Base de référence recommandée pour un client qui démarre :

| Préoccupation | Azure Functions | Azure Logic Apps |
|---|---|---|
| **Télémétrie applicative principale** | Application Insights (intégré) | Historique des exécutions/déclencheurs + journaux de ressources Azure Monitor |
| **Où atterrissent les journaux** | Application Insights + (option) table `FunctionAppLogs` de Log Analytics | Log Analytics (`LogicAppWorkflowRuntime` pour Standard ; solution Logic Apps Management pour Consommation) |
| **Comment l'activer** | Paramètre d'application `APPLICATIONINSIGHTS_CONNECTION_STRING` (activé en général à la création) | **Paramètres de diagnostic** sur la ressource |
| **Comment régler le volume** | Niveaux de journalisation, catégories, échantillonnage dans `host.json` | Niveau de journalisation via les catégories de diagnostic ; propriétés suivies pour le détail |
| **Langage de requête** | Kusto (KQL) | Kusto (KQL) |

> **Modèle mental clé :** *Application Insights = APM au niveau applicatif (télémétrie centrée sur le code). Paramètres de diagnostic + Log Analytics = journaux et métriques au niveau plateforme/ressource.* Une conception mature utilise généralement **les deux**, unifiés dans un **espace de travail Log Analytics unique** pour corréler entre services avec KQL.

---

## 2. Les fondations : Azure Monitor, Log Analytics et paramètres de diagnostic

Avant de choisir un modèle par service, comprenez les trois briques communes aux deux services :

1. **Azure Monitor** — le service parapluie qui collecte des **métriques** (numériques, quasi temps réel, auto-collectées) et des **journaux** (événements structurés que vous devez router). Application Insights est une fonctionnalité *d'*Azure Monitor.
2. **Espace de travail Log Analytics** — le magasin que vous interrogez avec le **langage de requête Kusto (KQL)**. C'est là que vous corrélez les journaux de nombreuses ressources.
3. **Paramètres de diagnostic** — le mécanisme qui route les **métriques de plateforme** et les **journaux de ressources** d'une ressource vers une ou plusieurs destinations. **Les journaux de ressources ne sont pas collectés tant que vous n'avez pas créé de paramètre de diagnostic.**

Les paramètres de diagnostic peuvent envoyer les données vers quatre types de destinations :

| Destination | À utiliser pour |
|---|---|
| **Espace de travail Log Analytics** | Requêtes KQL interactives, alertes, classeurs, corrélation entre services (choix par défaut). |
| **Compte de stockage Azure** | **Archivage** long terme économique / rétention d'audit. |
| **Azure Event Hubs** | **Diffusion** vers un SIEM (p. ex. Microsoft Sentinel), des outils partenaires/tiers ou Stream Analytics. |
| **Solution partenaire** | Intégrations ISV natives Azure (Datadog, Elastic, etc.). |

> **Réserve sur la fiabilité (selon Microsoft) :** les journaux de ressources Azure Monitor reposent sur une architecture *store-and-forward* et **ne sont pas garantis à 100 % sans perte** ; la livraison peut accuser un retard pouvant atteindre plusieurs dizaines de minutes. Pour une télémétrie applicative garantie et en temps réel, préférez l'instrumentation Application Insights aux journaux de ressources.

```mermaid
flowchart LR
    subgraph Applications
      FA[Application de fonctions]
      LA[Workflow Logic App]
    end
    FA -- SDK / OpenTelemetry --> AI[Application Insights]
    FA -- Paramètres de diagnostic --> LAW[(Espace de travail<br/>Log Analytics)]
    LA -- Paramètres de diagnostic --> LAW
    AI --> LAW
    LAW --> KQL[Requêtes KQL / Classeurs]
    LAW --> ALERT[Alertes Azure Monitor]
    FA -. option .-> STG[(Stockage<br/>archive)]
    LA -. option .-> EH[[Event Hubs<br/>→ SIEM / Sentinel]]
```

---

## 3. Journaliser Azure Functions

### 3.1 Application Insights — la voie principale

Azure Functions offre une **intégration native à Application Insights**, un service extensible de gestion des performances applicatives (APM). L'intégration est normalement activée **à la création de l'application de fonctions** ; le runtime a seulement besoin du paramètre d'application :

- **`APPLICATIONINSIGHTS_CONNECTION_STRING`** — recommandé (obligatoire pour les clouds souverains). L'ancien `APPINSIGHTS_INSTRUMENTATIONKEY` est déconseillé.

Ce que vous obtenez automatiquement :

- **`requests`** — succès/échec de chaque invocation de fonction (catégorie `Host.Results`).
- **`dependencies`** — appels sortants (HTTP, certaines liaisons, bases de données) pour la corrélation et le traçage de bout en bout.
- **`exceptions`** — erreurs journalisées au niveau `Error`.
- **`traces`** — sortie du runtime et de votre propre `ILogger`/journalisation (les journaux utilisateur atterrissent dans `Function.<nom>.User`).
- **`customMetrics` / `customEvents`** — statistiques agrégées d'invocation (`Host.Aggregator`) et votre télémétrie personnalisée.
- **Flux Live Metrics** — vue quasi temps réel d'une application en cours d'exécution.

### 3.2 Régler ce qui est émis avec `host.json`

Le fichier `host.json` contrôle la journalisation **globalement pour toutes les destinations** (Application Insights, la table `FunctionAppLogs` et les journaux fichiers locaux). Toute entrée filtrée ici n'apparaît dans *aucune* d'elles.

Contrôles clés :

- **Niveaux de journalisation par catégorie** (`Trace` → `Critical`, ou `None`). La valeur par défaut suggérée est `Warning` pour éviter le bruit, certaines catégories étant relevées à `Information`.
- **Catégories** — p. ex. `Function`, `Function.<nom>`, `Function.<nom>.User`, `Host.Results` (→ `requests`), `Host.Aggregator` (→ `customMetrics`), `Worker`, `Microsoft`.
- **Échantillonnage** — `applicationInsights.samplingSettings` protège contre les afflux de télémétrie en charge de pointe (par défaut max **20** éléments/s/type en v2+). Vous pouvez exclure des types tels que `Request` et `Exception` pour toujours conserver *toutes* les invocations et erreurs.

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

> **Attention :** régler une catégorie comme `Host.Results` ou `Host.Aggregator` au-dessus d'`Information` empêche la télémétrie correspondante d'atteindre les onglets **Application Insights** et **Function Monitor**. Ne sur-filtrez pas les catégories qui alimentent les tableaux de bord intégrés.

Vous pouvez **surcharger `host.json` à l'exécution** sans redéployer, à l'aide de paramètres d'application de la forme `AzureFunctionsJobHost__logging__logLevel__<catégorie>` (remarque : les paramètres d'application contenant un point ne sont pas pris en charge sous Linux sur les plans Elastic Premium/Dédié).

### 3.3 Métriques de plateforme et journaux de ressources (paramètres de diagnostic)

Indépendamment d'Application Insights, vous pouvez créer un **paramètre de diagnostic** sur l'application de fonctions pour router :

- **Métriques de plateforme** — collectées automatiquement (p. ex. nombres/unités d'exécution utilisés pour l'analyse des coûts ; à noter que les métriques App Service `Microsoft.Web/sites` ne sont pas disponibles pour Linux Consommation).
- **Journaux de ressources** — atterrissent dans la table **`FunctionAppLogs`** (`LogManagement`) de Log Analytics, interrogeable en KQL :

```kusto
FunctionAppLogs
| where ExceptionDetails != ""
| where FunctionName == "<Nom de la fonction>"
| order by TimeGenerated desc
```

### 3.4 OpenTelemetry et télémétrie personnalisée

L'**approche recommandée pour la télémétrie personnalisée** est l'**exportateur OpenTelemetry**, qui prend aussi en charge l'**authentification Microsoft Entra ID dans tous les environnements cloud** (y compris les clouds souverains). Pour .NET isolé, Java, etc., vous pouvez envoyer les journaux directement à Application Insights (`worker → Application Insights`) plutôt qu'en passant par l'hôte.

### 3.5 Autres options de journalisation Functions

- **Diffusion des journaux d'exécution** — flux de journaux en direct via Live Metrics d'Application Insights ou la plateforme App Service.
- **Tableaux de bord Grafana intégrés** — vue de santé/performance prête à l'emploi (**Supervision → Tableaux de bord avec Grafana**), combinant métriques OpenTelemetry et télémétrie Application Insights ; aucune instance Managed Grafana distincte requise.
- **Journaux du contrôleur de mise à l'échelle** (préversion) — définissez `SCALE_CONTROLLER_LOGGING_ENABLED=<AppInsights|Blob>:<verbosité>` pour comprendre les décisions de mise à l'échelle (désactivez ensuite — cela génère des coûts).
- **Désactiver la journalisation intégrée héritée** — supprimez `AzureWebJobsDashboard` ; elle est limitée par le Stockage et non destinée à la production.

### 3.6 Sécuriser la télémétrie Functions

- Utilisez l'**authentification Microsoft Entra ID** vers Application Insights via `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` avec une **identité managée** dotée du rôle **Monitoring Metrics Publisher** ; puis **désactivez l'authentification locale** (par clé) sur la ressource Application Insights.
- Limitez chaque message de journal à **~10 000 caractères** et échappez/​tronquez les charges utiles JSON/XML volumineuses — des lots surdimensionnés peuvent être abandonnés.

---

## 4. Journaliser Azure Logic Apps

Le comportement dépend du mode d'hébergement, à décider en premier :

| | **Consommation** (multilocataire) | **Standard** (monolocataire) |
|---|---|---|
| **Historique d'exécution intégré** | Oui (stocké automatiquement) | Oui pour les workflows **avec état** ; les workflows **sans état** doivent l'activer |
| **Catégorie de journal de diagnostic** | *Workflow runtime diagnostic events* | *Workflow Runtime Logs* |
| **Cible Log Analytics** | Solution **Logic Apps Management** (vue agrégée) | Table **`LogicAppWorkflowRuntime`** |
| **Application Insights** | Non natif | Natif (repose sur le runtime Functions ; catégorie App Insights + *Function Application Logs* activable) |
| **Prérequis supplémentaire** | Installer la solution *Logic Apps Management* dans l'espace de travail | Aucun |

### 4.1 Supervision intégrée (sans configuration)

Chaque workflow expose, dans le portail :

- **Historique des déclencheurs** — chaque tentative de déclenchement avec statut (`Réussi`, `Échec`, `Ignoré`) et entrées/sorties.
- **Historique des exécutions** — chaque exécution et le statut de chaque action (`Réussi`, `Échec`, `Ignoré`, `Réussi après nouvelles tentatives`, `Expiré`, etc.), avec **entrées, sorties et erreurs par étape** — le moyen le plus rapide de déboguer un workflow défaillant.
- **Renvoyer / réexécuter** depuis le début ou depuis une action précise (avec des limites documentées pour les boucles et les branches parallèles).

> Les détails d'exécution sont **chiffrés au repos** et déchiffrés uniquement sur demande. Vous pouvez **masquer les entrées/sorties sécurisées** et contrôler l'accès avec le **RBAC Azure**.

### 4.2 Télémétrie plus riche via les paramètres de diagnostic

Pour des données interrogeables, durables et compatibles alertes, ajoutez un **paramètre de diagnostic** (Supervision → Paramètres de diagnostic → Ajouter) :

- **Consommation :** sélectionnez la catégorie de journal **Workflow runtime diagnostic events** + **AllMetrics**. Activez d'abord Log Analytics (à la création ou en installant la solution **Logic Apps Management**). Les données apparaissent dans la vignette **Logic Apps Management** de l'espace de travail et via KQL.
- **Standard :** sélectionnez la catégorie **Workflow Runtime Logs** + **AllMetrics** ; ajoutez éventuellement **Function Application Logs** pour les événements d'hôte (`Host.Startup`, etc.). Interrogez la table **`LogicAppWorkflowRuntime`** :

```kusto
LogicAppWorkflowRuntime
| where Error != ""
| sort by StartTime desc
```

Les événements émis incluent `WorkflowRunStarted/Completed`, `WorkflowTriggerStarted/Ended` et `WorkflowActionStarted/Completed`.

> **Délai :** après l'activation des diagnostics, les données peuvent mettre jusqu'à **30 minutes** à commencer à circuler, et les événements terminés/propriétés suivies peuvent mettre **10 à 15 minutes** à apparaître.

### 4.3 Corrélation : ID de suivi personnalisé et propriétés suivies

- **ID de suivi personnalisé** — transmettez un en-tête `x-ms-client-tracking-id` (ou définissez la propriété *Custom Tracking Id*) pour corréler les événements d'une exécution **et des workflows enfants imbriqués**. S'il est omis, Azure en génère un automatiquement.
- **Propriétés suivies** — attachez des valeurs d'entrée/sortie précises à la télémétrie d'une action (`trackedProperties` dans le JSON du workflow). Interdites sur les actions avec **entrées/sorties sécurisées**, et chacune ne peut référencer que sa propre action.

### 4.4 Diffusion et archivage

Comme pour Functions, routez les mêmes données de diagnostic vers un **compte de stockage** (archivage/rétention) ou **Event Hubs** (diffusion vers Sentinel/SIEM, Stream Analytics ou tableaux de bord Power BI).

---

## 5. Journalisation applicative personnalisée — émettre vos propres journaux

Les sections précédentes couvrent la télémétrie qu'Azure émet *pour* vous. Cette section porte sur les journaux et la télémétrie que **votre propre code émet** — précisément ce que demande le client.

### 5.1 Écrire des journaux personnalisés depuis le code Azure Functions

Vous écrivez des journaux personnalisés à l'aide de l'**API de journalisation native de votre langage**. Par défaut, ils circulent `worker → hôte Functions → Application Insights` et atterrissent dans la table **`traces`** sous la catégorie **`Function.<NOM_FONCTION>.User`**. Chaque entrée reçoit un **niveau de journalisation** (`Trace` → `Critical`), et les niveaux/échantillonnage globaux du `host.json` de la [section 3.2](#32-régler-ce-qui-est-émis-avec-hostjson) s'appliquent toujours.

| Pile de langage | Comment écrire un journal personnalisé |
|---|---|
| **C# (isolé / in-process)** | Injectez/obtenez `ILogger` et appelez `logger.LogInformation(...)`, `LogWarning(...)`, `LogError(ex, ...)`. |
| **Java** | `context.getLogger().info(...)` / `.warning(...)` / `.severe(...)`. |
| **JavaScript / TypeScript** | `context.log(...)`, `context.error(...)`, `context.warn(...)`. |
| **Python** | Module `logging` standard : `logging.info(...)`, `logging.error(...)`. |
| **PowerShell** | `Write-Information`, `Write-Warning`, `Write-Error` (évitez `Write-Host`). |

```csharp
// Worker C# isolé
public class OrderFunction(ILogger<OrderFunction> logger)
{
    [Function("ProcessOrder")]
    public void Run([QueueTrigger("orders")] string message)
    {
        logger.LogInformation("Traitement de la commande {OrderId}", orderId);   // structuré
        // ...
        logger.LogError(ex, "Échec de validation de la commande {OrderId}", orderId);
    }
}
```

```python
# Python
import logging
def main(req):
    logging.info("Traitement de la commande %s", order_id)   # -> traces / Function.<nom>.User
    logging.error("Échec de validation de la commande %s", order_id)
```

> **Privilégiez la journalisation structurée** (espaces réservés nommés comme `{OrderId}`) plutôt que la concaténation de chaînes — les valeurs deviennent des champs interrogeables dans Application Insights et Log Analytics.

**Où les journaux personnalisés sont contrôlés :** par défaut, l'hôte les régit via `host.json`. Certaines piles (p. ex. .NET isolé, Java) permettent d'envoyer les journaux personnalisés **directement** à Application Insights (`worker → Application Insights`) ; dans ce cas, `host.json` ne contrôle plus ces messages et vous les configurez dans le code.

### 5.2 Télémétrie personnalisée (événements, métriques, dépendances) — utilisez OpenTelemetry

Pour une *télémétrie structurée au-delà des simples traces* — **événements personnalisés**, **métriques personnalisées**, **dépendances personnalisées** et **spans personnalisés** — l'**approche recommandée par Microsoft est l'exportateur Azure Monitor OpenTelemetry** (`telemetryMode: "OpenTelemetry"` dans `host.json` + SDK du langage). Elle fournit une télémétrie normalisée et exportable, avec une meilleure corrélation traces/journaux, et peut envoyer vers Application Insights **et/ou** tout point de terminaison OTLP (Datadog, Grafana, New Relic, etc.).

```json
// host.json — activer la sortie OpenTelemetry depuis l'hôte
{
  "version": "2.0",
  "telemetryMode": "OpenTelemetry"
}
```

```csharp
// Program.cs (.NET isolé) — exporter la télémétrie du worker via OpenTelemetry
builder.Services.AddOpenTelemetry()
    .UseFunctionsWorkerDefaults()
    .UseAzureMonitorExporter();   // ou .UseOtlpExporter()
```

Vous pouvez ensuite créer des **spans/métriques personnalisés** avec les API OpenTelemetry standard de votre langage ; ils se corrèlent automatiquement avec l'invocation.

> **Voie héritée :** les SDK classiques Application Insights spécifiques au langage (C#, JavaScript, Python) fonctionnent encore pour la télémétrie personnalisée, mais ils sont **hérités et ne recevront pas de nouvelles fonctionnalités** — prévoyez la migration vers OpenTelemetry. À noter : OpenTelemetry **n'est pas pris en charge pour les applications C# in-process**.

Points clés sur la télémétrie personnalisée (selon Microsoft) :

- Lorsque `telemetryMode: "OpenTelemetry"` est défini, la section `logging.applicationInsights` du `host.json` ne s'applique plus, et la **diffusion des journaux dans le portail n'est pas prise en charge**.
- Le filtrage hôte vs worker diffère : `host.json` filtre uniquement les journaux de l'**hôte** ; utilisez les paramètres OpenTelemetry spécifiques au langage pour filtrer les journaux du **worker** (votre code).
- **N'écrivez pas dans `stdout`/`stderr` et n'ajoutez pas de ConsoleExporter en production** — l'hôte capture déjà la sortie console, ce qui produirait des entrées **en double**.

### 5.3 Émettre des données personnalisées depuis les workflows Logic Apps

Logic Apps est low-code : la « journalisation personnalisée » consiste donc à enrichir la télémétrie d'exécution intégrée plutôt qu'à appeler une API de journalisation. Trois mécanismes :

1. **Propriétés suivies** — attachez des valeurs d'entrée/sortie précises (paires nom/valeur) à la télémétrie émise par une action. Elles apparaissent dans la table `LogicAppWorkflowRuntime` (Standard) ou la solution Logic Apps Management (Consommation). Interdites sur les actions avec **entrées/sorties sécurisées**, et chacune ne peut référencer que sa propre action.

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

2. **ID de suivi personnalisé** — définissez `x-ms-client-tracking-id` (ou la propriété *Custom Tracking Id*) sur une clé métier pour **corréler les événements de l'exécution et de tout workflow enfant imbriqué**.

3. **(Standard uniquement) Application Insights + code inline/personnalisé** — comme Standard repose sur le runtime Azure Functions, vous pouvez **activer Application Insights** sur la logic app et émettre une télémétrie plus riche depuis les actions **Code inline** ou les opérations de **code intégré personnalisé**, et capturer les événements d'hôte via la catégorie de diagnostic **Function Application Logs**.

> Pour rendre les données personnalisées interrogeables, utilisez les **propriétés suivies** (elles deviennent des colonnes) plutôt que d'écrire seulement des valeurs dans une action **Compose** — les sorties Compose sont visibles dans l'historique d'exécution mais ne sont pas des champs de télémétrie de premier ordre.

---

## 6. Alertes — boucler la boucle

Collecter les journaux ne suffit pas ; ajoutez des **alertes Azure Monitor** pour que les problèmes remontent avant que les clients ne les remarquent :

- **Alertes de métriques** — évaluent les métriques de plateforme/personnalisées à intervalles (p. ex. erreurs serveur HTTP 5xx, nombre de connexions pour Functions ; *Triggers Failed* / *Workflow Triggers Failure Rate* pour Logic Apps).
- **Alertes de journal (KQL)** — exécutent une requête Log Analytics selon une planification (p. ex. « plus de 5 exécutions ont échoué en une heure »).
- **Alertes de journal d'activité** — événements au niveau ressource (créer/supprimer/redémarrer/arrêter), plus Resource Health et Service Health.

Les [Azure Monitor Baseline Alerts (AMBA)](https://aka.ms/amba) fournissent un ensemble semi-automatisé d'alertes de plateforme recommandées pour les services de la zone d'atterrissage Azure.

---

## 7. Architecture de référence

```mermaid
flowchart TD
    subgraph Charges_de_travail
      F[Application de fonctions<br/>+ Application Insights]
      LC[Logic App - Consommation]
      LS[Logic App - Standard]
    end

    F -->|Paramètre de diagnostic<br/>FunctionAppLogs + métriques| W[(Espace de travail Log Analytics central)]
    F -->|Télémétrie APM| W
    LC -->|Workflow runtime diagnostic events<br/>+ solution Logic Apps Management| W
    LS -->|Workflow Runtime Logs<br/>+ AllMetrics| W

    W --> WB[Classeurs / Tableaux de bord / Grafana]
    W --> AL[Alertes métriques + journaux → Groupes d'actions]
    W -.archive.-> S[(Compte de stockage)]
    W -.diffusion.-> SN[[Event Hubs → Microsoft Sentinel]]

    subgraph Identité_et_Sécurité
      MI[Identité managée +<br/>Monitoring Metrics Publisher]
    end
    MI -. Auth Entra ID .-> F
```

---

## 8. Impact selon le Well-Architected Framework

| Pilier | Comment cette conception aide | Points de vigilance |
|---|---|---|
| **Fiabilité** | Alertes sur échecs/nouvelles tentatives ; historique d'exécution pour l'analyse rapide des causes ; Live Metrics pour la santé en temps réel. | Les journaux de ressources **ne sont pas garantis sans perte** et peuvent accuser un retard ; utilisez App Insights pour une télémétrie applicative garantie. |
| **Sécurité** | Auth Entra ID + identité managée pour App Insights ; désactivation de l'auth locale ; RBAC + masquage des données d'exécution Logic Apps ; collecte du texte SQL désactivée par défaut. | Évitez de journaliser des secrets/données personnelles (les niveaux Trace/Debug peuvent contenir des données sensibles — jamais en production). |
| **Optimisation des coûts** | Échantillonnage, niveaux de journalisation par défaut raisonnables, plans de table `Basic`/`Analytics` et archivage Stockage maîtrisent le coût d'ingestion. | Journalisation verbeuse, journaux du contrôleur de mise à l'échelle et applications à fort volume non échantillonnées peuvent coûter cher — confirmez la tarification actuelle. |
| **Excellence opérationnelle** | Espace de travail unique + corrélation KQL ; tableaux de bord Classeurs/Grafana ; alertes de base AMBA ; paramètres de diagnostic compatibles IaC. | Tenez compte des délais d'ingestion (jusqu'à ~30 min pour les diagnostics Logic Apps) dans la conception des runbooks. |
| **Efficacité des performances** | Les métriques sont quasi temps réel ; le suivi des dépendances révèle les goulots d'étranglement ; l'échantillonnage protège l'application en charge. | La sur-collecte ajoute de la surcharge ; réglez les catégories sur ce que vous exploitez réellement. |

---

## 9. Liste de contrôle décisionnelle rapide

- **Application de fonctions ?** → Confirmez qu'**Application Insights** est activé (`APPLICATIONINSIGHTS_CONNECTION_STRING`). Réglez `host.json` (défaut `Warning`, gardez `Host.Results`/`Function` à `Information`, activez l'échantillonnage en excluant `Request;Exception`). Ajoutez éventuellement un paramètre de diagnostic pour `FunctionAppLogs`.
- **Logic App (Consommation) ?** → Utilisez l'historique d'exécution intégré pour déboguer ; ajoutez un **paramètre de diagnostic** avec *Workflow runtime diagnostic events* et installez la solution **Logic Apps Management**.
- **Logic App (Standard) ?** → Ajoutez un **paramètre de diagnostic** avec *Workflow Runtime Logs* ; envisagez d'activer **Application Insights** natif ; activez l'historique d'exécution pour les workflows **sans état** à tracer.
- **Les deux ?** → Envoyez tout vers **un seul espace de travail Log Analytics**, ajoutez des **alertes métriques + KQL** (ou AMBA), et utilisez **Event Hubs → Sentinel** pour la supervision de sécurité et le **Stockage** pour l'archivage économique.
- **Sécurité/conformité ?** → Utilisez **identité managée + auth Entra ID**, désactivez l'auth locale, appliquez le **RBAC** et gardez les secrets hors des journaux.

---

## Références (sources officielles Microsoft)

**Azure Functions**
- [Surveiller Azure Functions](https://learn.microsoft.com/fr-fr/azure/azure-functions/monitor-functions)
- [Configurer la surveillance pour Azure Functions](https://learn.microsoft.com/fr-fr/azure/azure-functions/configure-monitoring)
- [Surveiller les exécutions dans Azure Functions](https://learn.microsoft.com/fr-fr/azure/azure-functions/functions-monitoring)
- [Analyser la télémétrie Azure Functions dans Application Insights](https://learn.microsoft.com/fr-fr/azure/azure-functions/analyze-telemetry-data)
- [Utiliser OpenTelemetry avec Azure Functions](https://learn.microsoft.com/fr-fr/azure/azure-functions/opentelemetry-howto)
- [Écrire dans les journaux — Surveiller les exécutions (guides par langage)](https://learn.microsoft.com/fr-fr/azure/azure-functions/functions-monitoring#writing-to-logs)

**Azure Logic Apps**
- [Afficher l'état et l'historique des exécutions d'un workflow](https://learn.microsoft.com/fr-fr/azure/logic-apps/view-workflow-status-run-history)
- [Collecter les données de diagnostic des workflows (journaux Azure Monitor)](https://learn.microsoft.com/fr-fr/azure/logic-apps/monitor-workflows-collect-diagnostic-data)
- [Surveiller les Logic Apps Standard avec Application Insights / journaux Azure Monitor](https://learn.microsoft.com/fr-fr/azure/logic-apps/monitor-logic-apps)

**Fondations Azure Monitor**
- [Vue d'ensemble d'Azure Monitor](https://learn.microsoft.com/fr-fr/azure/azure-monitor/overview)
- [Créer des paramètres de diagnostic dans Azure Monitor](https://learn.microsoft.com/fr-fr/azure/azure-monitor/essentials/create-diagnostic-settings)
- [Journaux de ressources Azure](https://learn.microsoft.com/fr-fr/azure/azure-monitor/essentials/resource-logs)
- [Vue d'ensemble des alertes Azure Monitor](https://learn.microsoft.com/fr-fr/azure/azure-monitor/alerts/alerts-overview)
- [Prise en main des requêtes de journaux (KQL)](https://learn.microsoft.com/fr-fr/azure/azure-monitor/logs/get-started-queries)
- [Facturation / coût d'Application Insights](https://learn.microsoft.com/fr-fr/azure/azure-monitor/logs/cost-logs)
- [Authentification Microsoft Entra pour Application Insights](https://learn.microsoft.com/fr-fr/azure/azure-monitor/app/azure-ad-authentication)
- [Azure Monitor Baseline Alerts (AMBA)](https://aka.ms/amba)

**Well-Architected Framework**
- [Azure Well-Architected Framework](https://learn.microsoft.com/fr-fr/azure/well-architected/)
