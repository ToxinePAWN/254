# Workshop SDK Momentus (Ungerboeck) v25.4 - Analyse de faisabilité detaillée

## Contexte

Analyse croisée des 5 blocs de besoins PM vs les 243 endpoints du SDK Momentus (Ungerboeck API v25.4, SDK C# .NET Standard 2.0). Chaque besoin est évalué avec les endpoints, propriétés de modèles, et exemples de code associés. Les points bloquants sont expliqués techniquement.

### Légende faisabilité

| Niveau | Signification |
|--------|--------------|
| **SDK NATIF** | Réalisable directement avec les endpoints du SDK, données et logique disponibles |
| **SDK + LOGIQUE APP** | Données disponibles via SDK, mais logique métier/orchestration à construire côté applicatif |
| **SDK DATA + OUTIL TIERS** | SDK fournit les données, mais un outil externe est nécessaire |
| **HORS SDK** | Indépendant du SDK (frontend, design, UX) |

---

## BESOIN 1 : Interface interactive pour proposer et faire évoluer une offre

---

### 1.1 Afficher une ou plusieurs offres issues de Momentus (déroulé, espaces, capacités, fonctions, référents)

**Faisabilité : SDK NATIF**

Le SDK expose la totalité des données d'une offre/événement. Voici le flux de récupération complet :

**Étape 1 - Récupérer l'événement/offre :**
```csharp
// Endpoint: Events.Get (fichier: Endpoints/Events.cs)
EventsModel event = apiClient.Endpoints.Events.Get("10", eventID);
// Propriétés disponibles :
//   event.Description          → Nom de l'événement
//   event.Account              → Code client (ex: "ACME")
//   event.StartDate / EndDate  → Dates de l'événement
//   event.StartTime / EndTime  → Heures
//   event.Status               → Statut ("25"=tentative, "30"=firm, "80"=cancelled)
//   event.Coordinator          → Référent principal (code account)
//   event.SecondCoordinator    → 2ème référent
//   event.ThirdCoordinator     → 3ème référent
//   event.FourthCoordinator    → 4ème référent
//   event.ForecastAttendance   → Nb participants prévisionnel
//   event.ActualAttendance     → Nb participants réel
//   event.PriceList            → Code liste de prix (ex: "2001-STD")
//   event.Category / Class / Type → Classification
//   event.AnchorVenue          → Code venue principal (ex: "HALL-A")
//   event.ForecastRevenue / ActualRevenue / ForecastCost / ActualCost → Données financières
```

**Étape 2 - Récupérer le déroulé (fonctions) :**
```csharp
// Endpoint: Functions.Search (fichier: Endpoints/Functions.cs)
SearchResponse<FunctionsModel> deroulé = apiClient.Endpoints.Functions.Search("10", $"EventID eq {eventID}");
// Chaque FunctionsModel contient :
//   function.Description           → Nom de la session/activité
//   function.StartDate / EndDate   → Dates
//   function.StartTime / EndTime   → Heures
//   function.Space                 → Code espace associé (ex: "HALL-A")
//   function.Coordinator           → Référent de la fonction
//   function.Contact               → Contact associé
//   function.ForecastAttendance    → Nb participants prévisionnel
//   function.ActualAttendance      → Nb participants réel
//   function.StatusCode            → Statut (ex: "25")
//   function.Department            → Département responsable
//   function.Requirements          → Besoins/exigences texte
//   function.SessionDetails        → Détails de session
//   function.Location              → Lieu
//   function.Usage                 → Type d'utilisation (ex: "100")
//   function.AlternateDescription  → Descriptions alternatives (1 à 5)
//   function.BackgroundColor       → Couleur visuelle (valeur OLE)
//   function.TrackID               → Track/parcours (int)
// Les fonctions sont hiérarchiques : InsertAfter() et InsertIndented() dans l'API
```

**Étape 3 - Récupérer les réservations d'espaces (bookings) :**
```csharp
// Endpoint: Bookings.Search (fichier: Endpoints/Bookings.cs)
SearchResponse<BookingsModel> bookings = apiClient.Endpoints.Bookings.Search("10", $"Event eq {eventID}");
// Chaque BookingsModel contient :
//   booking.Space               → Code espace réservé
//   booking.StartDate / EndDate → Dates de réservation
//   booking.StartTime / EndTime → Heures
//   booking.Description         → Description
//   booking.Status              → Statut
//   booking.Billable            → Facturable (Y/N)
//   booking.UsageType           → Type de tarif (réf vers PriceList)
//   booking.Usage               → Code utilisation
//   booking.Units               → Nombre d'unités
//   booking.UnitofTime          → Unité de temps (ex: "day")
//   booking.RequestedSetup      → Configuration demandée (ex: "dub-real")
//   booking.UseSeasonalDiscount → Remise saisonnière (Y/N)
//   booking.LeadHours           → Heures de mise en place
```

**Étape 4 - Récupérer les détails d'un espace :**
```csharp
// Endpoint: Spaces.Get (fichier: Endpoints/Spaces.cs)
SpacesModel space = apiClient.Endpoints.Spaces.Get("10", "HALL-A");
//   space.SpaceDescription       → Description
//   space.Venue                  → ID venue
//   space.Level1SpaceHierarchy   → Hiérarchie niveau 1
//   space.Level2SpaceHierarchy   → Hiérarchie niveau 2
//   space.SpaceClasses           → Classes d'espace

// Endpoint: SpaceFeatures (fichier: Endpoints/SpaceFeatures.cs) → Équipements
// Endpoint: SpaceSetups (fichier: Endpoints/SpaceSetups.cs) → Configurations possibles
// Endpoint: SpaceComponents (fichier: Endpoints/SpaceComponents.cs) → Sous-parties
```

**Conclusion : Toutes les données sont accessibles. Le frontend doit les assembler visuellement.**

---

### 1.2 Consulter les prix et rabais associés aux offres

**Faisabilité : SDK NATIF**

**Flux de récupération des prix :**

```csharp
// 1. Récupérer la liste de prix de l'événement
EventsModel event = apiClient.Endpoints.Events.Get("10", eventID);
string priceListCode = event.PriceList; // ex: "2001-STD"

// 2. Récupérer la liste de prix
PriceListModel priceList = apiClient.Endpoints.PriceList.Get("10", priceListCode);
//   priceList.Code           → Code liste (ex: "2001-STD")
//   priceList.Description    → Description
//   priceList.Currency       → Devise (ex: "***" = default, "EUR", "USD")
//   priceList.StartDate      → Date début validité
//   priceList.EndDate        → Date fin validité
//   priceList.AdvancePrice   → Prix anticipé (Y/N)
//   priceList.LatePrice      → Prix tardif (Y/N)
//   priceList.TaxInclusive   → TTC (Y/N)
//   priceList.PriceClass     → Classe de prix

// 3. Récupérer les items de la liste de prix
SearchResponse<PriceListItemsModel> items = apiClient.Endpoints.PriceListItems.Search("10", $"PriceList eq '{priceListCode}'");
// Chaque PriceListItemsModel contient :
//   item.PriceList          → Code liste parent
//   item.Sequence           → Numéro séquence
//   item.Form               → Code formulaire associé
//   item.Type               → Code type de ressource
//   item.Description        → Description de l'élément tarifé
//   item.UnitofMeasure      → Unité de mesure (ex: "EA")
//   item.UseTieredPricing   → Tarification par paliers (Y/N)
//   item.UseTieredCosts     → Coûts par paliers (Y/N)
//   item.ShowRate            → Afficher le tarif (Y/N)
//   item.ShowUnits           → Afficher les unités (Y/N)
//   item.ShowExtendedCharge  → Afficher le montant total (Y/N)

// 4. Sur les ServiceOrderItems, les rabais sont disponibles :
SearchResponse<ServiceOrderItemsModel> orderItems = apiClient.Endpoints.ServiceOrderItems.Search("10", $"OrderNumber eq {orderNumber}");
//   orderItem.UnitCharge       → Prix unitaire (surcharge possible du prix par défaut)
//   orderItem.BaseRate         → Tarif de base
//   orderItem.OriginalRate     → Tarif original avant modification
//   orderItem.DiscountPercent  → % de remise (0-100)
//   orderItem.SurchargePercent → % de surcharge
//   orderItem.ExtendedCharge   → Montant total calculé (read-only, calculé serveur)
//   orderItem.UseSeasonal      → Tarif saisonnier (Y/N)
//   orderItem.Multiplier       → Multiplicateur
//   orderItem.MaximumCharge    → Plafond
//   orderItem.MinimumCharge    → Plancher
```

**Conclusion : Les prix, remises et tarifs sont entièrement accessibles. Le SDK expose les tarifs unitaires, les pourcentages de remise, les surcharges et les montants calculés.**

---

### 1.3 Associer des éléments additionnels à l'offre (PDF/PPT/plan 3D/hyperlinks)

**Faisabilité : SDK NATIF**

```csharp
// Endpoint: Documents.Add (fichier: Endpoints/Documents.cs)
// Les documents peuvent être attachés à : Events, Opportunities, Accounts, Orders, Activities, Contracts, etc.

// 1. Upload d'un PDF sur une offre (Event)
byte[] fileBytes = File.ReadAllBytes("proposition-3D.pdf");
string base64Data = Ungerboeck.Api.Sdk.Helpers.Documents.GetEncodedStringForDocuments(fileBytes);

var document = new DocumentsModel
{
    Organization = "10",
    Type = "EV",                    // Type doc (mappé au type de fichier dans Ungerboeck)
    NewFileName = "plan-3D.pdf",    // Nom du fichier
    NewDocumentData = base64Data,   // Contenu en base64
    Description = "Plan 3D de l'espace",
    Event = eventID,                // Rattaché à l'événement
    Account = "ACME"                // Rattaché au client
};
apiClient.Endpoints.Documents.Add(document);

// 2. Rattacher à une opportunité
var docOpportunity = new DocumentsModel
{
    Organization = "10",
    Type = "OP",
    NewFileName = "presentation.pptx",
    NewDocumentData = base64Data,
    Description = "Présentation commerciale",
    Opportunity = opportunityId,
    Account = "ACME"
};
apiClient.Endpoints.Documents.Add(docOpportunity);

// 3. Télécharger un document existant
string downloadedBase64 = apiClient.Endpoints.Documents.Download("10", "EV", sequenceNumber);
byte[] downloadedBytes = Ungerboeck.Api.Sdk.Helpers.Documents.DecodeStringForDocuments(downloadedBase64);

// Propriétés de contrôle d'accès sur les documents :
//   document.Publish              → Publier (Y/N)
//   document.DocumentIsAccessibleTo → "O"=Only Me, "E"=Everyone, "U"=Users With Roles
//   document.UsersAndRoles        → Liste de rôles/users si accessibleTo="U"
//   document.Status               → "CI"=Checked In, "CO"=Checked Out
//   document.Category             → Code catégorie
```

**Pour les hyperlinks :** Pas de champ "hyperlink" natif sur les documents, mais on peut utiliser les champs `UserText` ou `UserDefinedFields` sur l'événement, ou stocker un document HTML/texte contenant les liens. L'`EventsModel.WebAddress` stocke aussi un lien web.

---

### 1.4 Accès, sécurité et gestion des droits

#### Interface accessible uniquement aux utilisateurs authentifiés

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// Le SDK fournit l'authentification JWT (fichier: AuthUtil.cs)
var auth = new Ungerboeck.Api.Models.Authorization.Jwt
{
    APIUserID = "API_USER",           // ID utilisateur API
    Secret = "guid-secret-here",      // GUID secret
    Key = "guid-key-here",            // GUID clé
    UngerboeckURI = "https://instance.ungerboeck.com",
    AutoRefresh = new AutoRefresh()   // Renouvellement automatique
};
var client = new ApiClient(auth);

// Proxy user : un utilisateur API peut agir au nom d'un autre
auth.ProxiedUserID = "CLIENT_USER";  // L'API agit comme CLIENT_USER
```

**CE QUI MANQUE / BLOQUE :**
Le SDK authentifie les appels API (machine-to-machine via JWT), mais ne fournit PAS :
- Un système de login utilisateur final (email/password côté prospect)
- Un système de session web (cookies, JWT côté browser)
- Un portail de connexion

**Solution :** Construire une couche d'authentification frontend (ex: Auth0, Identity Server, ou custom) qui mappe les clients/prospects aux comptes Momentus (`Accounts`). Utiliser ensuite l'API avec le ProxiedUserID ou un filtrage OData pour restreindre les données.

#### Chaque utilisateur n'accède qu'à ses offres

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// Le filtrage OData permet de restreindre par client :
var offresClient = apiClient.Endpoints.Events.Search("10", $"Account eq '{clientAccountCode}'");
// ou par opportunité :
var opps = apiClient.Endpoints.EventOpportunities.Search("10", $"Account eq '{clientAccountCode}'");
```

**CE QUI MANQUE / BLOQUE :**
Le SDK filtre les données mais ne gère pas l'autorisation elle-même. La vérification "ce client A a-t-il le droit de voir cette offre X" n'existe pas nativement. Le SDK retourne tout ce qui correspond au filtre - il n'y a pas de couche de permission par offre.

**Solution :** Implémenter un middleware d'autorisation côté application :
1. Authentifier l'utilisateur (couche frontend)
2. Résoudre son `Account` Momentus
3. Filtrer via OData (`Account eq 'xxx'`)
4. Maintenir une table de mapping custom pour les partages multi-clients

#### Accès rattachés à un client (espace client)

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// Le modèle Account de Momentus représente les clients :
AllAccountsModel client = apiClient.Endpoints.Accounts.Get("10", "ACME");
//   client.AccountCode       → Code client unique
//   client.Name              → Nom société
//   client.Class             → "Account" ou "Contact"
//   client.Email             → Email
//   client.EventSalesStatus  → Statut commercial ("A"=actif)

// Rechercher toutes les offres d'un client :
var events = apiClient.Endpoints.Events.Search("10", $"Account eq 'ACME'");
var opportunities = apiClient.Endpoints.EventOpportunities.Search("10", $"Account eq 'ACME'");
var documents = apiClient.Endpoints.Documents.Search("10", $"Account eq 'ACME'");
```

**CE QUI MANQUE / BLOQUE :**
Momentus n'a pas de concept "espace client" ou "portail client" dans le SDK. Le modèle `Account` existe mais la notion d'un espace regroupant toutes les ressources (offres, documents, historique) d'un client est à construire.

#### Offre partagée avec plusieurs clients avec différents niveaux d'accès

**Faisabilité : SDK + LOGIQUE APP**

**CE QUI MANQUE / BLOQUE :**
Dans Momentus, un événement (`Event`) ou une opportunité (`EventOpportunity`) est rattaché à **un seul** `Account`. Il n'y a pas de concept natif de partage multi-clients avec niveaux d'accès (lecture, validation, modification).

Les documents ont 3 niveaux d'accès :
```csharp
document.DocumentIsAccessibleTo = "O";  // Only Me
document.DocumentIsAccessibleTo = "E";  // Everyone
document.DocumentIsAccessibleTo = "U";  // Users With Roles → document.UsersAndRoles = "ROLE1,USER2"
```

Mais ces niveaux s'appliquent aux utilisateurs Ungerboeck, pas aux prospects/clients externes.

**Solution :** Construire une table de mapping custom :
- `OfferSharing(OfferId, AccountCode, AccessLevel)` avec AccessLevel = ReadOnly, Validate, Edit
- La logique d'accès est gérée côté middleware applicatif

---

### 1.5 Cycle de vie et suivi des offres

#### Suivre le statut d'une offre

**Faisabilité : SDK NATIF (partiel)**

```csharp
// Les statuts natifs de Momentus sur EventOpportunities :
var opp = apiClient.Endpoints.EventOpportunities.Get("10", meetingSeq);
//   opp.Status → Codes standards :
//     "10"-"29" = Tentative (pas encore confirmé)
//     "30"-"79" = Firm/Definite (confirmé)
//     "80"-"89" = Cancelled
//     "90"-"99" = Archived

// Changer le statut :
opp.Status = "30"; // Passage en "confirmé"
apiClient.Endpoints.EventOpportunities.Update(opp);

// Les statuts personnalisés sont configurables dans Momentus :
SearchResponse<OpportunityStatusesModel> statuses = apiClient.Endpoints.OpportunityStatuses.Search("10", "");
// EventStatuses pour les événements :
SearchResponse<EventStatusesModel> eventStatuses = apiClient.Endpoints.EventStatuses.Search("10", "");
```

**CE QUI MANQUE / BLOQUE pour les statuts "vue" et "modifiée" :**
Le SDK ne trace PAS automatiquement quand un prospect consulte une offre. Il n'y a pas de champ `LastViewedDate`, `ViewCount`, ou `ModifiedByClient` natif sur `EventOpportunitiesModel`. Les champs de tracking natifs sont :
```csharp
opp.EnteredOn    // Date de création (auto)
opp.ChangedOn    // Date de dernière modification (auto, mais côté Momentus, pas côté portail)
opp.FirstIssued  // Date de première émission
opp.Booked       // Date de réservation
```

**Solutions :**
1. Utiliser les `UserDefinedFields` de l'événement pour stocker des statuts custom (UserText01 = "vu", UserDate01 = lastViewDate)
2. Utiliser les `Webhooks` pour tracker les modifications :
```csharp
var webhook = new WebhooksModel
{
    Description = "Track offer changes",
    Status = "A",
    TriggerAction = (int)USISDKConstants.Webhooks.TriggerActions.AccountUpdated,
    WebServiceURL = "https://myapp.com/webhook/offer-changed",
    IsAsynchronous = "Y",
    Timeout = 50,
    SecretKey = "my-secret-key"
};
apiClient.Endpoints.Webhooks.Add(webhook);
```
3. Tracker les consultations côté application (middleware) et stocker dans une table custom

#### Offre expirée non accessible après délai

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// Dates disponibles sur EventOpportunities :
opp.BidDue             // Date limite de réponse
opp.ExpectedCloseDate  // Date de clôture attendue
opp.DecisionDate       // Date de décision
opp.TentativeDate      // Date tentative
opp.CancelledLostDate  // Date d'annulation
```

**CE QUI MANQUE / BLOQUE :**
Il n'y a PAS de mécanisme d'expiration automatique dans le SDK. Le SDK est une API REST CRUD - il ne s'exécute pas en background. Il n'y a pas de timer, scheduler, ou trigger automatique pour :
- Changer le statut quand `BidDue` est passé
- Bloquer l'accès quand `ExpectedCloseDate` est dépassé

**Solution :** Implémenter un scheduler côté application (ex: cron job, Azure Function, Hangfire) qui :
1. Recherche les opportunités avec `BidDue lt '{today}'`
2. Met à jour le statut vers "expired" : `opp.Status = "85";`
3. Bloque l'accès côté middleware

---

### 1.6 Expérience prospect & UX

#### Prospect renseigne variables (nb participants) et sélectionne options

**Faisabilité : SDK NATIF**

```csharp
// Modifier le nombre de participants :
var event = apiClient.Endpoints.Events.Get("10", eventID);
event.ForecastAttendance = 150;  // Nouveau nombre
apiClient.Endpoints.Events.Update(event);

// Sur chaque fonction du déroulé :
var function = apiClient.Endpoints.Functions.Get("10", eventID, functionID);
function.ForecastAttendance = 150;
apiClient.Endpoints.Functions.Update(function);

// Ajouter une option/prestation (ex: fleurs, café) :
// 1. Créer un ServiceOrder sur la fonction appropriée
var order = new ServiceOrdersModel
{
    OrganizationCode = "10",
    Event = eventID,
    OrderStatus = "A",          // Statut actif
    Account = "ACME",
    Function = functionID,       // Fonction associée
    BillToAccount = "ACME",
    PriceList = "2001-STD"       // Liste de prix
};
var createdOrder = apiClient.Endpoints.ServiceOrders.Add(order);

// 2. Ajouter un item de commande (l'option sélectionnée)
var item = new ServiceOrderItemsModel
{
    OrganizationCode = "10",
    OrderNumber = createdOrder.OrderNumber,
    Units = 150,                            // Quantité = nb participants
    PriceListDetailSeqNbr = 42              // Réf vers l'item dans la PriceList
};
var createdItem = apiClient.Endpoints.ServiceOrderItems.Add(item);
//   createdItem.UnitCharge     → Prix unitaire (calculé par Momentus)
//   createdItem.ExtendedCharge → Total = Units × UnitCharge (calculé serveur)
```

#### Prix recalculé dynamiquement selon variables et options

**Faisabilité : SDK + LOGIQUE APP**

**CE QUI EST POSSIBLE :**
```csharp
// Option A (recommandée) : Soumettre les modifications à Momentus qui recalcule
var item = apiClient.Endpoints.ServiceOrderItems.Get("10", orderNumber, lineNumber);
item.Units = 200;  // Changer la quantité
var updated = apiClient.Endpoints.ServiceOrderItems.Update(item);
// Momentus recalcule côté serveur :
//   updated.ExtendedCharge → nouveau total calculé
//   updated.UnitCharge     → tarif unitaire (peut changer si tarification par paliers)

// Appliquer une remise :
item.DiscountPercent = 10;  // 10% de remise
updated = apiClient.Endpoints.ServiceOrderItems.Update(item);
```

**CE QUI MANQUE / BLOQUE :**
Le SDK ne fournit PAS de méthode `CalculatePrice(units, options)` qui retourne un prix sans créer/modifier un enregistrement. Chaque modification nécessite un appel API Update qui modifie la donnée en base.

**Conséquences :**
1. **Latence** : Chaque modification de variable = appel API (round-trip réseau)
2. **Effets de bord** : Un `Update` modifie réellement les données. Pour un "aperçu" sans engagement, il faudrait soit :
   - Créer une offre temporaire/brouillon (statut spécifique)
   - Implémenter le calcul côté application en répliquant la logique PriceList

**Solution recommandée :** Utiliser une offre en statut "brouillon" (`Status = "10"`) pour les simulations, et ne passer en "définitif" qu'à la validation.

---

### 1.7 Comparaison et multi-offres

#### Présenter plusieurs offres alternatives

**Faisabilité : SDK NATIF**

```csharp
// Créer plusieurs opportunités pour la même demande :
var opp1 = new EventOpportunitiesModel
{
    Description = "Option A - Grand Hall",
    Account = "ACME",
    Organization = "10",
    PreferredStartDate = DateTime.Parse("2026-06-01"),
    PreferredEndDate = DateTime.Parse("2026-06-03"),
    Status = "10"  // Tentative
};
var created1 = apiClient.Endpoints.EventOpportunities.Add(opp1);

var opp2 = new EventOpportunitiesModel
{
    Description = "Option B - 3 Business Rooms + Verrière",
    Account = "ACME",
    Organization = "10",
    PreferredStartDate = DateTime.Parse("2026-06-01"),
    PreferredEndDate = DateTime.Parse("2026-06-03"),
    Status = "10"
};
var created2 = apiClient.Endpoints.EventOpportunities.Add(opp2);

// Dates alternatives sur une même opportunité :
opp1.AlternateStart = DateTime.Parse("2026-07-01");
opp1.AlternateEnd = DateTime.Parse("2026-07-03");
apiClient.Endpoints.EventOpportunities.Update(opp1);

// Espaces proposés pour chaque opportunité :
// 1. Créer un besoin espace
var spaceReq = new EventOpportunitySpaceRequirementsModel
{
    OrganizationCode = "10",
    EventOpportunity = created1.MeetingSequence,
    Description = "Salle principale",
    PreferredStartDate = DateTime.Parse("2026-06-01"),
    PreferredEndDate = DateTime.Parse("2026-06-03")
};
var createdReq = apiClient.Endpoints.EventOpportunitySpaceRequirements.Add(spaceReq);

// 2. Proposer des espaces sur ce besoin
var proposedSpace = new EventOpportunitySpaceRequirementsProposedSpacesModel
{
    OrganizationCode = "10",
    EventOpportunitySpaceRequirement = createdReq.ID,
    Space = "HALL-A"  // Code espace
};
apiClient.Endpoints.EventOpportunitySpaceRequirementsProposedSpaces.Add(proposedSpace);

// Revenue prévisionnel par offre :
var revenue = new EventOpportunityRevenueModel
{
    OrganizationCode = "10",
    EventOpportunity = created1.MeetingSequence,
    Category = "VENUE",
    Forecast = 25000,    // Revenue prévu
    Minimum = 15000,     // Minimum garanti
    Contracted = true    // Contractualisé
};
apiClient.Endpoints.EventOpportunityRevenue.Add(revenue);
```

**Pour la comparaison côte-à-côte :** Le SDK ne fournit pas de comparateur. Les données de chaque offre sont récupérées indépendamment et la comparaison est rendue côté frontend.

---

### 1.8 Validation, devis et contractualisation

#### Valider une offre depuis l'interface

**Faisabilité : SDK NATIF**

```csharp
// Changer le statut de l'opportunité vers "validé/definite"
var opp = apiClient.Endpoints.EventOpportunities.Get("10", meetingSeq);
opp.Status = "30";  // Definite/Firm (30-79)
opp.Definite = DateTime.Now;
opp.DecisionDate = DateTime.Now;
apiClient.Endpoints.EventOpportunities.Update(opp);
```

#### Générer le devis Momentus après validation

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// 1. Créer un événement depuis l'opportunité validée :
EventsModel newEvent = apiClient.Endpoints.EventOpportunities.CreateEvent("10", meetingSeq);
// → Momentus crée l'événement avec toutes les données de l'opportunité

// 2. Générer un rapport (devis) via l'endpoint Reports :
var reportRequest = new ReportRequestModel
{
    ExportType = USISDKConstants.ReportConstants.ExportType.PDF  // ou "Word"
};
// Ajouter les paramètres du rapport
var param = new ParameterValues { ParameterName = "Event ID" };
param.Values.Add(newEvent.EventID.ToString());
reportRequest.Parameters.Add(param);

var reportResult = apiClient.Endpoints.Reports.RunReport("10", reportSequenceNbr, reportRequest);
// → Le rapport est généré côté serveur et retourné

// 3. Ou utiliser HtmlTemplates pour un rendu HTML :
var templateRequest = new HtmlTemplateRequestModel
{
    Organization = "10",
    TemplateSequence = 125  // ID du template de devis
};
templateRequest.Parameters.Add(new HtmlTemplateParameterValues("@EVENT", eventID.ToString()));
var rendered = apiClient.Endpoints.HtmlTemplates.ResolveTemplate(templateRequest);
// → rendered.ResolvedHtml contient le HTML du devis
// → rendered.Attachments contient les pièces jointes
```

**CE QUI MANQUE / BLOQUE :**
L'endpoint `Reports.RunReport` peut générer des PDF/Word mais il faut que le rapport soit pré-configuré dans Momentus (back-office). Le SDK ne crée pas de templates de rapport - il les exécute seulement. La mise en forme du devis (charte graphique, mise en page custom) doit être faite dans Momentus ou via un outil tiers.

---

### 1.9 Gestion documents

**Faisabilité : SDK NATIF**

```csharp
// CRUD complet sur les documents
// Upload : Documents.Add (voir 1.3 ci-dessus)
// Download : Documents.Download("10", type, sequenceNbr) → retourne base64
// Update : Documents.Update(model) → MAJ métadonnées et/ou contenu
// Delete : Documents.Delete("10", type, sequenceNbr)

// Rechercher les documents d'un événement :
var docs = apiClient.Endpoints.Documents.Search("10", $"Event eq {eventID}");
// Rechercher les documents d'un client :
var docs = apiClient.Endpoints.Documents.Search("10", $"Account eq 'ACME'");
// Rechercher les documents d'une opportunité :
var docs = apiClient.Endpoints.Documents.Search("10", $"Opportunity eq {oppId}");

// Les documents sont rattachables à :
// Event, Opportunity, Account, Order, Activity, Contract, Meeting, Exhibitor, Space/Resource, Invoice
```

---

## BESOIN 2 : Génération PDF/Word automatique

---

### 2.1 Générer un document Word à partir d'une offre Momentus

**Faisabilité : SDK DATA + OUTIL TIERS**

**CE QUI EST POSSIBLE via le SDK (récupération des données) :**

```csharp
// === TOUTES les données pour alimenter le Word sont accessibles ===

// 1. Données de l'offre/opportunité
var opp = apiClient.Endpoints.EventOpportunities.Get("10", meetingSeq);
//   opp.Description        → Titre de l'offre
//   opp.MeetingSequence    → Numéro d'offre
//   opp.Account            → Code client → Accounts.Get pour nom complet
//   opp.Contact            → Code contact
//   opp.Status             → Statut
//   opp.PreferredStartDate → Date début
//   opp.PreferredEndDate   → Date fin
//   opp.BidDue             → Date validité de l'offre
//   opp.ExpectedCloseDate  → Date clôture prévue
//   opp.Salesperson        → Commercial

// 2. Détails du contact
var account = apiClient.Endpoints.Accounts.Get("10", opp.Account);
//   account.Name / FirstName / LastName → Nom
//   account.Email                       → Email
//   account.City, PostalCode            → Adresse

// 3. Déroulé complet (jours, espaces, participants, planning)
var functions = apiClient.Endpoints.Functions.Search("10", $"EventID eq {eventID}");
// Pour chaque jour, pour chaque espace, avec participants et horaires

// 4. Prix et remises
var orderItems = apiClient.Endpoints.ServiceOrderItems.Search("10", $"Event eq {eventID}");
//   item.Description, Units, UnitCharge, DiscountPercent, ExtendedCharge

// 5. Images des espaces
var spaceImages = apiClient.Endpoints.SpaceImages.Search("10", $"Space eq 'HALL-A'");
//   spaceImage.MainImage         → byte[] de l'image principale
//   spaceImage.ThumbnailImage    → byte[] de la miniature
//   spaceImage.AltTextMain       → Texte alternatif
//   spaceImage.Description       → Description de l'image
//   spaceImage.Sequence          → Ordre d'affichage
```

**CE QUI MANQUE / BLOQUE :**
Le SDK ne génère PAS de fichier Word (.docx). Il n'y a pas d'endpoint `GenerateWord()` ou `ExportToWord()`. L'endpoint `Reports.RunReport` peut exporter en Word (`ExportType = "Word"`) mais uniquement pour des rapports pré-configurés dans Momentus (Crystal Reports ou équivalent).

**Pour une génération Word sur mesure :**
- **Open XML SDK** (gratuit, Microsoft) : Génère des .docx programmatiquement en C#
- **Aspose.Words** (payant) : Moteur de template Word avec placeholders
- **DocX** (open source) : Bibliothèque simplifiée pour .docx
- **Scriban/Razor** : Moteurs de template pour générer du HTML puis convertir en Word

### 2.2 Récupérer le déroulé détaillé de l'événement

**Faisabilité : SDK NATIF**

```csharp
// Le déroulé est structuré via les Functions (sous-éléments hiérarchiques d'un événement)
var functions = apiClient.Endpoints.Functions.Search("10", $"EventID eq {eventID}");

foreach (var func in functions.Results)
{
    // Jour : func.StartDate
    // Horaire : func.StartTime → func.EndTime
    // Espace : func.Space → Spaces.Get("10", func.Space) pour les détails
    // Participants : func.ForecastAttendance
    // Description : func.Description
    // Sous-détails : func.SessionDetails
    // Besoins : func.Requirements
    // Département : func.Department
    // Coordinateur : func.Coordinator
    // Couleur (pour affichage planning) : func.BackgroundColor / func.TextColor
}

// Les bookings donnent les créneaux d'occupation des espaces :
var bookings = apiClient.Endpoints.Bookings.Search("10", $"Event eq {eventID}");
foreach (var booking in bookings.Results)
{
    // booking.Space → espace réservé
    // booking.StartDate/EndDate, StartTime/EndTime → créneau
    // booking.Description → description
    // booking.Status → statut réservation
}
```

### 2.3 Contenus visuels liés au déroulé

**Faisabilité : SDK NATIF (données) + OUTIL TIERS (assemblage)**

```csharp
// Images liées aux espaces :
var images = apiClient.Endpoints.SpaceImages.Search("10", $"Space eq '{spaceCode}'");
foreach (var img in images.Results)
{
    byte[] mainImage = img.MainImage;           // Image principale en bytes
    byte[] thumbnail = img.ThumbnailImage;      // Miniature en bytes
    string altText = img.AltTextMain;           // Texte alt
    int sequence = img.Sequence;                // Ordre
    string description = img.Description;       // Description
}

// Logo de l'événement :
string logoBase64 = apiClient.Endpoints.Events.GetLogo("10", eventID);
```

**CE QUI MANQUE / BLOQUE :**
Le SDK ne fournit pas de mapping automatique "pour cet espace + cette fonction → utiliser ces slides/images types". Le concept de "pages types" ou "slides standards" à insérer automatiquement n'existe pas dans Momentus. Les `SpaceImages` sont les images de l'espace (photos de la salle), pas des slides de présentation.

**Solution :**
1. Stocker les templates de slides en tant que `Documents` dans Momentus, associés à chaque espace
2. Côté application, récupérer les documents par espace et les insérer dans le Word généré
3. Utiliser les `HtmlTemplates` de Momentus pour les contenus standards (info générales, avis clients)

### 2.4 Personnalisation post-génération

**Faisabilité : NATIF FORMAT**

Pas de contrainte SDK. Un fichier .docx est nativement modifiable dans Word. Le choix du format Word (vs PDF) garantit cette personnalisation.

### 2.5 Offres alternatives dans le document

**Faisabilité : SDK NATIF (données)**

```csharp
// Événements alternatifs :
var event = apiClient.Endpoints.Events.Get("10", eventID);
int alternateEventID = event.AlternateEvent;  // ID de l'événement alternatif
if (alternateEventID > 0)
{
    var altEvent = apiClient.Endpoints.Events.Get("10", alternateEventID);
    // Récupérer les données de l'offre alternative
}

// Opportunités multiples pour le même client :
var opps = apiClient.Endpoints.EventOpportunities.Search("10", $"Account eq 'ACME'");
// Filtrer par dates similaires pour trouver les alternatives
```

### 2.6 Pricing dans le document

**Faisabilité : SDK NATIF (données)**

```csharp
// Récupérer tous les items de commande avec prix et remises :
var items = apiClient.Endpoints.ServiceOrderItems.Search("10", $"Event eq {eventID}");
foreach (var item in items.Results)
{
    // item.Description       → Libellé
    // item.Units             → Quantité
    // item.UnitCharge        → Prix unitaire
    // item.DiscountPercent   → % remise
    // item.SurchargePercent  → % surcharge
    // item.ExtendedCharge    → Montant total (calculé serveur)
    // item.BaseRate          → Tarif de base
    // item.OriginalRate      → Tarif original
    // item.MaximumCharge     → Plafond
    // item.MinimumCharge     → Plancher
    // item.Billable          → Facturable (Y/N)
}

// Revenue global de l'opportunité :
var revenue = apiClient.Endpoints.EventOpportunityRevenue.Search("", $"EventOpportunity eq {meetingSeq}");
//   rev.Forecast   → Montant prévu
//   rev.Minimum    → Minimum garanti
//   rev.Contracted → Contractualisé (bool)
//   rev.Category   → Catégorie de revenu
```

### 2.7 Ajustement des quantités et recalcul

**Faisabilité : SDK + LOGIQUE APP**

```csharp
// Modifier les quantités :
var item = apiClient.Endpoints.ServiceOrderItems.Get("10", orderNumber, lineNumber);
item.Units = 200;  // Nouvelle quantité
var updated = apiClient.Endpoints.ServiceOrderItems.Update(item);
// → Momentus recalcule automatiquement ExtendedCharge côté serveur

// Modifier le nombre de participants :
var event = apiClient.Endpoints.Events.Get("10", eventID);
event.ForecastAttendance = 200;
apiClient.Endpoints.Events.Update(event);
```

**ATTENTION :** Chaque modification via `Update` est persistée en base. Pour un document Word "prévisualisé" avec quantités ajustées sans impacter Momentus, il faut calculer côté application :
```
// Calcul local = item.UnitCharge × newUnits × (1 - item.DiscountPercent/100)
```

---

## BESOIN 3 : Parcours UX site web

**Faisabilité globale : HORS SDK**

| Besoin | SDK concerné | Explication |
|--------|-------------|-------------|
| Tunnel de vente | Non | 100% frontend/UX design. Aucun endpoint SDK impliqué. |
| Réorganiser les éléments du site | Non | Architecture d'information, pure refonte UI. |
| Revoir parcours et liens de redirection | Non | Navigation, routing frontend. |
| Bouton "être recontacté" | **Optionnel** | Le bouton et le mail sont frontend. Optionnellement, on peut enregistrer la demande dans Momentus : |

```csharp
// Optionnel : Créer une activité dans Momentus pour tracer la demande de rappel
var activity = new ActivitiesModel
{
    Organization = "10",
    Account = "PROSPECT_CODE",     // Si le prospect est connu
    // Propriétés : type d'activité, date, description, etc.
};
apiClient.Endpoints.Activities.Add(activity);

// Ou créer une communication :
// apiClient.Endpoints.Communications.Add(...)
```

---

## BESOIN 4 : Questionnaires site web

### Revoir contenu/design des formulaires

**Faisabilité : HORS SDK** - Travail frontend/design pur.

### Formulaire en cascade pour identifier les éléments de base à l'offre

**Faisabilité : SDK + LOGIQUE APP**

Le SDK peut alimenter les données des choix en cascade :

```csharp
// Étape 1 du formulaire : Type d'événement → Lister les types
// Les types d'espaces :
var spaceTypes = apiClient.Endpoints.SpaceTypes.Search("10", "");
// Les classes d'espaces :
var spaceClasses = apiClient.Endpoints.SpaceClasses.Search("10", "");

// Étape 2 : Sélection d'espace → Lister les espaces disponibles
var spaces = apiClient.Endpoints.Spaces.Search("10", $"SpaceClasses eq 'CONF'");

// Étape 3 : Vérifier la disponibilité
var availRequest = new RequestModel
{
    Start = DateTime.Parse("2026-06-01"),
    End = DateTime.Parse("2026-06-03"),
    Frequency = 1,
    SearchDays = new List<DayOfWeek> { DayOfWeek.Monday, DayOfWeek.Tuesday, DayOfWeek.Wednesday },
    RecurrenceFactor = 1,
    OrganizationCode = "10",
    Spaces = new List<string> { "HALL-A", "HALL-B", "CONF-1" }
};
var availability = await apiClient.Endpoints.BookingsAvailabilitySearch.AvailabilitySearchAsync(availRequest);
// → Liste des créneaux disponibles par espace

// Étape 4 : Options → Lister les produits/services
var products = apiClient.Endpoints.ProductsAndServices.Search("10", "");

// Custom Field Sets pour structurer les réponses :
// apiClient.Endpoints.CustomFieldSets.Search("10", "")
// apiClient.Endpoints.UserDefinedFields.Search("10", "")
```

**CE QUI MANQUE / BLOQUE :**
Le SDK ne gère pas la logique de cascade (si choix A → afficher options B). C'est du frontend pur. Le SDK sert uniquement de source de données pour alimenter les choix.

---

## BESOIN 5 : Création d'une offre sur Momentus depuis un formulaire

---

### Création automatique d'un événement "offre de conférence"

**Faisabilité : SDK NATIF**

```csharp
// Option A : Création directe depuis les données du formulaire
var newEvent = new EventsModel
{
    Organization = "10",
    Description = "Conférence - Demande via site web",
    Account = clientAccountCode,      // Code client (existant ou nouveau)
    StartDate = requestedStartDate,
    EndDate = requestedEndDate,
    StartTime = requestedStartTime,
    EndTime = requestedEndTime,
    Status = "10",                    // Tentative (offre)
    Category = "CO",                  // Conférence
    Class = "CONF",                   // Classe conférence
    Type = "CONF",                    // Type conférence
    PriceList = "2001-STD",           // Liste de prix par défaut
    ForecastAttendance = nbParticipants,
    Coordinator = "EVENT_TEAM"        // Référent équipe events
};
var createdEvent = apiClient.Endpoints.Events.Add(newEvent);

// Option B (recommandée) : Depuis un profil/template pré-configuré
var profileModel = new AddFromEventProfileModel
{
    OrganizationCode = "10",
    ProfileID = 42,                   // ID du profil "Offre de conférence"
    CopyToDate = requestedStartDate,
    Account = clientAccountCode,
    Description = "Conférence " + clientName,
    CopyBookings = "Y",              // Copier les réservations du profil
    CopyDocuments = "Y",             // Copier les documents standards
    CopyServices = "Y",             // Copier les services par défaut
    IncludeFunctions = "Y",           // Copier le déroulé type
    IncludeOrders = "Y",             // Copier les commandes types
    RepriceOrders = "EVENT"          // Recalculer les prix selon l'événement
};
var createdEvent = apiClient.Endpoints.Events.AddFromProfile(profileModel);

// Créer aussi une opportunité commerciale :
var opp = new EventOpportunitiesModel
{
    Description = "Offre conférence - " + clientName,
    Account = clientAccountCode,
    Organization = "10",
    PreferredStartDate = requestedStartDate,
    PreferredEndDate = requestedEndDate,
    Status = "10",                    // Tentative
    TotalAttend = nbParticipants
};
var createdOpp = apiClient.Endpoints.EventOpportunities.Add(opp);

// Associer les User Defined Fields avec les données du formulaire :
var eventWithUDFs = new EventsModel
{
    Organization = "10",
    Description = "Conférence via formulaire",
    Account = clientAccountCode,
    StartDate = requestedStartDate,
    EndDate = requestedEndDate,
    EventUserFieldSets = new List<UserFields>
    {
        new UserFields
        {
            Type = "WEB",  // Type personnalisé pour demandes web
            UserText01 = "Centre de conférence",    // Type d'espace demandé
            UserText02 = commentaireClient,          // Message du client
            UserNumber01 = nbParticipants,           // Nb participants
            UserDateTime01 = DateTime.Now            // Date de la demande
        }
    }
};
apiClient.Endpoints.Events.Add(eventWithUDFs);
```

### Accéder à la disponibilité après finalisation de la demande

**Faisabilité : SDK NATIF**

```csharp
// Recherche de disponibilité native
var searchRequest = new RequestModel
{
    Start = requestedStartDate,
    End = requestedEndDate,
    Frequency = 1,                    // Tous les jours
    SearchDays = new List<DayOfWeek>  // Jours à vérifier
    {
        DayOfWeek.Monday, DayOfWeek.Tuesday, DayOfWeek.Wednesday,
        DayOfWeek.Thursday, DayOfWeek.Friday
    },
    RecurrenceFactor = 1,
    OrganizationCode = "10",
    Spaces = new List<string> { "CONF-1", "CONF-2", "HALL-A", "BUSINESS-1" }
};

// Avec durée spécifique :
searchRequest.Duration = new DurationModel
{
    // Propriétés de durée (heures, jours)
};

// Avec jours consécutifs :
searchRequest.ConsecutiveDays = 3;  // Besoin de 3 jours consécutifs

List<ResponseModel> results = await apiClient.Endpoints.BookingsAvailabilitySearch
    .AvailabilitySearchAsync(searchRequest);

// Les résultats contiennent les créneaux disponibles par espace
foreach (var result in results)
{
    // result contient les informations de disponibilité
    // par espace et par créneau horaire
}
```

### Accéder directement au prix

**Faisabilité : SDK NATIF**

```csharp
// Récupérer les tarifs pour les espaces/services sélectionnés :
var priceList = apiClient.Endpoints.PriceList.Get("10", "2001-STD");
var priceItems = apiClient.Endpoints.PriceListItems.Search("10", $"PriceList eq '2001-STD'");

foreach (var item in priceItems.Results)
{
    // item.Type             → Type de ressource (espace, service, équipement)
    // item.Description      → Description tarifaire
    // item.UnitofMeasure    → Unité de mesure
    // item.UseTieredPricing → Tarification par paliers (Y/N)
    // item.ShowRate         → Afficher le tarif (Y/N)
}

// Ou récupérer les tarifs liés à un événement spécifique :
var eventPrices = apiClient.Endpoints.EventsPriceList.Search("10", $"EventID eq {eventID}");
```

---

## Synthèse détaillée

### Couverture SDK par besoin

| # | Besoin | Couverture | Endpoints clés | Gaps principaux |
|---|--------|-----------|---------------|-----------------|
| **1.1** | Affichage offres | **SDK NATIF** | Events, Functions, Bookings, Spaces | Assemblage frontend |
| **1.2** | Prix et rabais | **SDK NATIF** | PriceList, PriceListItems, ServiceOrderItems | - |
| **1.3** | Documents additionnels | **SDK NATIF** | Documents (CRUD + Download) | Pas de champ hyperlink natif |
| **1.4** | Auth & droits | **SDK + APP** | AuthUtil (JWT), Users, UserRoles, Accounts | Pas de login prospect, pas de partage multi-niveaux |
| **1.5** | Cycle de vie | **SDK + APP** | EventOpportunities.Status, OpportunityStatuses | Pas de tracking "vue", pas d'expiration auto |
| **1.6** | Variables & options | **SDK NATIF** | Events/Functions.ForecastAttendance, ServiceOrderItems | Calcul dynamique = round-trip API |
| **1.7** | Multi-offres | **SDK NATIF** | EventOpportunities (×N), SpaceRequirements, ProposedSpaces | Comparateur = frontend |
| **1.8** | Validation & devis | **SDK NATIF** | EventOpportunities.CreateEvent(), Reports.RunReport() | Template devis pré-configuré requis |
| **1.9** | Documents | **SDK NATIF** | Documents (CRUD complet), base64 helpers | - |
| **2.1** | Génération Word | **OUTIL TIERS** | Données via Events/Functions/Bookings/PriceList | **Pas de génération Word native** |
| **2.2** | Déroulé | **SDK NATIF** | Functions.Search(EventID), Bookings.Search(Event) | - |
| **2.3** | Visuels | **SDK + TIERS** | SpaceImages, Events.GetLogo | Pas de slides types auto |
| **2.4** | Post-génération | **NATIF FORMAT** | N/A (.docx modifiable par nature) | - |
| **2.5** | Offres alt dans doc | **SDK NATIF** | Events.AlternateEvent, EventOpportunities (×N) | - |
| **2.6** | Prix dans doc | **SDK NATIF** | ServiceOrderItems.ExtendedCharge/DiscountPercent | - |
| **2.7** | Ajustement qty | **SDK + APP** | ServiceOrderItems.Update(Units), Events.Update | Update = persisté en base |
| **3** | Parcours UX web | **HORS SDK** | N/A | 100% frontend |
| **4.1** | Design formulaires | **HORS SDK** | N/A | 100% frontend |
| **4.2** | Formulaire cascade | **SDK + APP** | SpaceTypes, Spaces, Products, BookingsAvailability | Logique cascade = frontend |
| **5.1** | Création event auto | **SDK NATIF** | Events.Add / AddFromProfile, EventOpportunities.Add | - |
| **5.2** | Disponibilité | **SDK NATIF** | BookingsAvailabilitySearch.AvailabilitySearchAsync | - |
| **5.3** | Accès prix | **SDK NATIF** | PriceList, PriceListItems, EventsPriceList | - |

### Les 5 points bloquants majeurs

1. **Pas de génération de documents (Word/PDF)** dans le SDK. Il fournit les données brutes. Un outil tiers (Open XML SDK, Aspose, DocX) est indispensable pour le besoin 2.

2. **Pas de moteur de calcul de prix dynamique** sans persistance. Chaque `Update` modifie les données en base. Pour un "aperçu" de prix, il faut soit une offre brouillon, soit un calcul côté application.

3. **Pas de système d'authentification prospect** (login/password pour clients externes). Le JWT du SDK est pour l'authentification machine-to-machine. Un IdP externe (Auth0, Azure AD B2C, etc.) est nécessaire.

4. **Pas de concept "espace client" ni de partage multi-niveaux** natif. Un Event/Opportunity est lié à un seul Account. Le partage avec plusieurs clients à différents niveaux d'accès est entièrement custom.

5. **Pas de tracking de consultation** (offre "vue") ni d'expiration automatique. Le SDK est stateless - il ne déclenche pas d'actions temporelles. Un scheduler applicatif est nécessaire.
