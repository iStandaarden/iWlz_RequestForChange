![header](../src/ZinBanner.png "template_header")

# RFC26288 - Notificeren en melden met CloudEvents

*Request for Comment RFC26288 - Notificeren en melden met CloudEvents - versie 0.6 d.d 09-12-2026*

## Samenvatting

### Huidige situatie

De notificaties en meldingen worden op dit moment via GraphQL geregeld zoals beschreven in het [Afsprakenstelsel iWlz > Diensten > Notificeren en Melden](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/applicatie/diensten/notificeren-en-melden/).

### Beoogde situatie

Notificaties en meldingen worden verstuurd als CloudEvent, volgens het NL GOV-profiel voor CloudEvents. Dat is een open standaard voor het beschrijven van events. Deze RFC legt vast hoe dat profiel in het netwerkmodel wordt toegepast: de vulling van de attributen, de eventtypes, de schema's voor de inhoud, het transport via HTTP en de afspraken over response en herhaalde aflevering. Raadplegen blijft via GraphQL lopen.

Een gestandaardiseerd berichtformaat maakt notificeren en melden eenduidiger en beter uitwisselbaar, ook als het netwerkmodel wordt verbreed naar andere (zorg)domeinen zoals de iWmo. Het legt ook de basis voor een abonnementendienst en een eventtypecatalogus, die het netwerkmodel nu nog niet heeft. Hoe en wanneer de overgang van GraphQL naar CloudEvents plaatsvindt, valt buiten deze RFC en wordt uitgewerkt in een wijzigingsverzoek.

### Status RFC

Volg deze link naar issue [#288](https://github.com/iStandaarden/iWlz_RequestForChange/issues/288) om de actuele status van deze RFC te bekijken.

## Inhoudsopgave

- [RFC26288 - Notificeren en melden met CloudEvents](#rfc26288---notificeren-en-melden-met-cloudevents)
  - [Samenvatting](#samenvatting)
    - [Huidige situatie](#huidige-situatie)
    - [Beoogde situatie](#beoogde-situatie)
    - [Status RFC](#status-rfc)
  - [Inhoudsopgave](#inhoudsopgave)
- [1. Inleiding](#1-inleiding)
  - [1.1 Relatie andere RFC](#11-relatie-andere-rfc)
  - [1.2 Waarom overstappen op CloudEvents](#12-waarom-overstappen-op-cloudevents)
    - [1.2.1 Beperkingen van de huidige GraphQL-mutation](#121-beperkingen-van-de-huidige-graphql-mutation)
    - [1.2.2 Wat CloudEvents oplevert](#122-wat-cloudevents-oplevert)
    - [1.2.3 Verbreding naar andere domeinen](#123-verbreding-naar-andere-domeinen)
    - [1.2.4 Basis voor een abonnementendienst en een eventtypecatalogus](#124-basis-voor-een-abonnementendienst-en-een-eventtypecatalogus)
    - [1.2.5 Overwogen alternatieven](#125-overwogen-alternatieven)
    - [1.2.6 Wat de keuze voor CloudEvents niet is](#126-wat-de-keuze-voor-cloudevents-niet-is)
- [2. Huidige situatie GraphQL](#2-huidige-situatie-graphql)
  - [Huidige Situatie](#huidige-situatie-1)
    - [Voorbeeld Notificatie GraphQL](#voorbeeld-notificatie-graphql)
- [3. CloudEvents](#3-cloudevents)
  - [3.1 Introductie](#31-introductie)
  - [3.2 NL-GOV Specificatie](#32-nl-gov-specificatie)
  - [3.3 CloudEvents Netwerkmodel profiel](#33-cloudevents-netwerkmodel-profiel)
    - [3.3.1 Vulling *verplichte* Context Attributes voor iWlz Netwerkmodel](#331-vulling-verplichte-context-attributes-voor-iwlz-netwerkmodel)
      - [3.3.1.1 `id`](#3311-id)
      - [3.3.1.2 `source`](#3312-source)
      - [3.3.1.3 `specversion`](#3313-specversion)
      - [3.3.1.4 `type`](#3314-type)
    - [3.3.2 Vulling *optionele* Context Attributes voor Netwerkmodel](#332-vulling-optionele-context-attributes-voor-netwerkmodel)
      - [3.3.2.1 `datacontenttype`](#3321-datacontenttype)
      - [3.3.2.2 `dataschema`](#3322-dataschema)
      - [3.3.2.3 `time`](#3323-time)
    - [3.3.3 Extension Context Attributes Netwerkmodel](#333-extension-context-attributes-netwerkmodel)
      - [3.3.3.1 `istdreceiver`](#3331-istdreceiver)
      - [3.3.3.2 `istdsubscription`](#3332-istdsubscription)
    - [3.3.4 Event Data](#334-event-data)
      - [3.3.4.1 `data`](#3341-data)
  - [3.4 Schema's](#34-schemas)
- [4. Transport](#4-transport)
  - [4.1 Structured Content Mode](#41-structured-content-mode)
  - [4.2 Content-Type](#42-content-type)
    - [4.2.1 `application/cloudevents+json`](#421-applicationcloudeventsjson)
    - [4.2.2 `application/cloudevents-batch+json`](#422-applicationcloudevents-batchjson)
  - [4.3 Response](#43-response)
    - [4.3.1 Geldige situatie](#431-geldige-situatie)
    - [4.3.2 Ongeldige situatie](#432-ongeldige-situatie)
    - [4.3.3 Herhaalde aflevering en dubbele CloudEvents](#433-herhaalde-aflevering-en-dubbele-cloudevents)
    - [4.3.4 Response bij een batch](#434-response-bij-een-batch)
- [5. Implementatie](#5-implementatie)
  - [5.1 Wat verandert](#51-wat-verandert)
  - [5.2 Uitgangspunten voor de overgang](#52-uitgangspunten-voor-de-overgang)
  - [5.3 Randvoorwaarden](#53-randvoorwaarden)
  - [5.4 Open punten voor het wijzigingsverzoek](#54-open-punten-voor-het-wijzigingsverzoek)
- [6. Mapping `eventType` en `type`](#6-mapping-eventtype-en-type)
  - [6.1 Vanuit Bemiddelingsregister:](#61-vanuit-bemiddelingsregister)
  - [6.2 Vanuit Indicatieregister:](#62-vanuit-indicatieregister)
  - [6.3 Vanuit Leveringsregister:](#63-vanuit-leveringsregister)
  - [6.4 iWlz foutmelding](#64-iwlz-foutmelding)
- [7. Referenties](#7-referenties)


# 1. Inleiding

Het doel van een notificatie is het op de hoogte stellen van een deelnemer door een bron over nieuwe (of gewijzigde) informatie die directe of afgeleide betrekking heeft op die deelnemer en daarmee de deelnemer in staat stelt op basis van die notificatie de nieuwe informatie te raadplegen. Een notificatie verloopt altijd van bronhouder naar deelnemer. De reden voor notificatie is altijd de registratie of wijziging van gegevens in een bronregister. Dit is de notificatie-trigger en beschrijft welk CRUD-event in het register leidt tot een notificatie. Deze werkwijze volgt een Event-Driven Architecture (EDA)

Andersom heeft een foutmelding als doel een bronhouder op de hoogte te stellen van een fout-constatering in de data van de bronhouder door een raadpleger. 

Zowel de notificatie als de foutmelding zijn dus berichten die bedoeld zijn om de ontvanger te informeren over een gebeurtenis. Een nieuwe, gewijzigde of verwijderde registratie of een fout constatering. 

Voor het doorgeven van een gebeurtenis (event) bestaat er CloudEvents waarvoor een CloudEvent-NL profiel bestaat dat geïmplementeerd kan worden voor een uniforme berichtgeving in Nederland.


## 1.1 Relatie andere RFC

| RFC | onderwerp | relatie* | toelichting | issue |
| --- | --- | --- | --- | --- |
| [RFC0008](./RFC0008%20-%20Notificaties.md) | Notificaties | gerelateerd | beschrijft de functionele uitwerking van notificaties | #2 |

> [!caution]
> RFC0008 - Notificaties is inmiddels verwerkt in het Afsprakenstelsel iWlz en daarna is de RFC niet meer bijgehouden. Ga voor een actueel inzicht in Notificeren naar [Afsprakenstelsel iWlz > Applicatie > Diensten > Notificeren en Melden](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/applicatie/diensten/notificeren-en-melden/)

## 1.2 Waarom overstappen op CloudEvents

Notificaties en meldingen zijn gebeurtenissen: ze melden dat er bij de afzender iets is vastgelegd, gewijzigd, verwijderd of geconstateerd. In het huidige netwerkmodel worden ze verstuurd als GraphQL-mutation. Dat werkt binnen de iWlz, maar het is geen toekomstvaste basis voor een netwerkmodel dat groeit naar meer deelnemers, meer eventtypes en andere domeinen.

### 1.2.1 Beperkingen van de huidige GraphQL-mutation

1. **GraphQL is bedoeld voor raadplegen, niet voor gebeurtenissen.**
   In het netwerkmodel wordt GraphQL gebruikt om gegevens bij de bron op te vragen. Een mutation is een verzoek aan de ontvanger om iets te wijzigen. Een notificatie is geen opdracht, maar de mededeling dat er bij de afzender iets is gebeurd. Door beide via GraphQL te laten lopen, lopen twee verschillende patronen door elkaar.

2. **Het contract ligt bij de ontvanger.**
   Elke ontvanger moet een GraphQL-server inrichten met precies hetzelfde schema voor `zendNotificatie` en `zendMelding`. Elke wijziging in dat schema raakt alle deelnemers tegelijk. Bij verbreding naar andere domeinen ontstaat per domein een eigen mutation en een eigen schema, die elke ontvanger die in meerdere domeinen actief is moet ondersteunen.

3. **De identificatie van een bericht ligt bij de ontvanger.**
   De ontvanger kent pas na ontvangst een `notificatieID` toe. De afzender kan een bericht daardoor niet eenduidig identificeren. Bij een time-out weet de afzender niet of het bericht is aangekomen, en een herhaalde aflevering is voor de ontvanger niet te herkennen als duplicaat.

4. **Er is geen standaard beschrijving van een gebeurtenis.**
   Afzender, ontvanger, soort gebeurtenis en tijdstip zijn eigen velden met eigen codes, die alleen binnen de iWlz betekenis hebben. Er is geen aansluiting op bestaande tooling voor events, zoals SDK's, gateways en brokers. Leveranciers bouwen deze afhandeling daardoor specifiek voor het netwerkmodel.

5. **Het `eventType` is niet geschikt om op te filteren.**
   Het huidige `eventType` (bijv. `NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER`) combineert de gebeurtenis met de ontvanger en kent geen opbouw naar domein en register. Daardoor kan er niet op een groep events geselecteerd of geabonneerd worden.

6. **De berichtvorm is gebonden aan het transport.**
   Een GraphQL-mutation is een HTTP-verzoek met een antwoord. Als notificaties in de toekomst via een abonnementendienst, een broker of een landelijke notificatievoorziening lopen, moet de berichtvorm opnieuw worden ontworpen.

7. **Het sluit niet aan op de overheidsstandaard.**
   Het NL GOV profile for CloudEvents staat op de 'Pas toe of leg uit'-lijst van het Forum Standaardisatie. Voor overheidsorganisaties in het netwerkmodel betekent een eigen notificatieformaat dat zij moeten uitleggen waarom zij de standaard niet toepassen.

### 1.2.2 Wat CloudEvents oplevert

| Beperking huidige situatie | Met CloudEvents |
| --- | --- |
| Raadplegen en notificeren lopen via hetzelfde patroon | Raadplegen blijft via GraphQL; notificeren en melden krijgen een eigen, daarvoor bedoelde berichtvorm |
| Contract per ontvanger, per domein | Eén vaste envelop voor alle domeinen; de inhoud krijgt een eigen versie via `dataschema` |
| Identificatie door de ontvanger | De afzender bepaalt het `id`; dubbele berichten zijn herkenbaar en herhaalde aflevering is veilig (zie [4.3.3](#433-herhaalde-aflevering-en-dubbele-cloudevents)) |
| Eigen velden en codes | Gestandaardiseerde attributen (`source`, `type`, `time`) die buiten de iWlz begrepen worden, met bestaande tooling |
| `eventType` zonder structuur | `type` volgens `nl.istandaarden.<domein>.<register>.<event>`, geschikt om op te filteren en te autoriseren |
| Gebonden aan GraphQL over HTTP | Dezelfde berichtvorm werkt over HTTP, een broker of een andere voorziening |
| Eigen formaat | Conform het NL GOV-profiel ('Pas toe of leg uit') |

### 1.2.3 Verbreding naar andere domeinen

Het netwerkmodel wordt verbreed naar andere (zorg)domeinen, zoals de iWmo en de iJw. Met CloudEvents gebruiken alle domeinen dezelfde berichtvorm, dezelfde endpoints en dezelfde afspraken over aflevering, response en herhaling. Alleen het domeinsegment in `type` en de eventtypes verschillen. Een aanbieder of leverancier die in meerdere domeinen actief is, bouwt één ontvangstkant. Een register dat in meerdere domeinen wordt gebruikt, kan events volgens de afspraken van elk domein versturen zonder apart koppelvlak.

Omdat het NL GOV-profiel binnen de overheid breed wordt toegepast, is ook uitwisseling met andere overheidsdomeinen een kwestie van afspraken over de inhoud, en niet van een nieuw koppelvlak.

### 1.2.4 Basis voor een abonnementendienst en een eventtypecatalogus

Nu is per eventType vastgelegd wie een notificatie ontvangt. Bij meer deelnemers en meer eventtypes kan niet elke bronhouder zelf blijven bepalen wie welke notificatie krijgt. Daarvoor zijn twee voorzieningen nodig, die nu nog ontbreken:

- **Een abonnementendienst**, waarmee een deelnemer zelf aangeeft welke events hij wil ontvangen. Abonneren gebeurt op de gestandaardiseerde attributen, bijvoorbeeld op alle iWlz-events over het indicatieregister (`nl.istandaarden.iwlz.indicatie.`). Een abonnement geeft geen recht op gegevens: de PEP toetst altijd of daar een grondslag voor is. Met `istdsubscription` legt deze RFC al vast bij welk abonnement een event hoort.
- **Een eventtypecatalogus**, die op één plek vastlegt welke eventtypes er zijn, wat ze betekenen, welk dataschema erbij hoort en wie ze mag versturen en ontvangen. Dezelfde catalogus is bruikbaar voor de autorisatieregels van de PEP, voor het controleren van abonnementen en voor de documentatie voor leveranciers.

Beide voorzieningen zijn alleen mogelijk als events een vaste, gestandaardiseerde vorm hebben. Deze RFC legt die vorm vast.

### 1.2.5 Overwogen alternatieven

| Alternatief | Waarom niet gekozen |
| --- | --- |
| GraphQL-mutation behouden | Zie de beperkingen in 1.2.1; niet toekomstvast bij verbreding |
| GraphQL subscriptions | Vereist dat de ontvanger een open verbinding met elke bron onderhoudt; niet bedoeld voor aflevering tussen organisaties; geen overheidsstandaard |
| Eigen REST-webhook met eigen berichtformaat | Lost de koppeling aan GraphQL op, maar blijft een eigen formaat zonder aansluiting op tooling en op de overheidsstandaard |

### 1.2.6 Wat de keuze voor CloudEvents niet is

CloudEvents is een standaard berichtformaat, geen architectuur. De keuze maakt het netwerkmodel niet vanzelf schaalbaarder en verandert niets aan het raadplegen van gegevens via GraphQL. Notificaties blijven voorlopig punt-tot-punt over HTTP lopen. De keuze legt het gemeenschappelijke fundament (berichtvorm, eventtypes en afspraken over aflevering) waarop een abonnementendienst en een eventtypecatalogus gebouwd kunnen worden, ook over domeinen heen.

# 2. Huidige situatie GraphQL

## Huidige Situatie

De structuur van de notificatie bevat verschillende gegevens, zoals de tijdstempel, identificatie van de afzender en ontvanger, het type gebeurtenis, en een lijst met onderwerpen die betrekking hebben op de notificatie. Dit stelt de ontvanger in staat om de relevante informatie te raadplegen.

### Voorbeeld Notificatie GraphQL

**Mutation:**

```graphql
mutation zendNotificatie(
  $afzenderID: String!
  $afzenderIDType: IDTypeEnum!
  $eventType: String!
  $ontvangerID: String!
  $ontvangerIDType: IDTypeEnum!
  $timestamp: DateTime!
  $subjectList: [SubjectEntity!]!
) {
  zendNotificatie(
    notificatieInput: {
      afzenderID: $afzenderID
      afzenderIDType: $afzenderIDType
      eventType: $eventType
      ontvangerID: $ontvangerID
      ontvangerIDType: $ontvangerIDType
      timestamp: $timestamp
      subjectList: $subjectList
    }
  ) {
    notificatieID
  }
}
```

**Variabelen:**

```json
{
  "afzenderID": "62253778",
  "afzenderIDType": "KVK",
  "eventType": "NIEUWE_INDICATIE_ZORGKANTOOR",
  "ontvangerID": "5151",
  "ontvangerIDType": "UZOVI",
  "timestamp": "2024-07-02T00:00:00Z",
  "subjectList": [
    {
      "recordID": "WlzIndicatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
      "subject": "WlzIndicatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
    }
  ]
}
```

**Succesvol response:**

```http
HTTP/1.1 200
```

```json
{
  "data": {
    "zendNotificatie": {
      "notificatieID": "e2d8c3c2-7453-4948-95c8-de86688461e5"
    }
  }
}
```
 
# 3. CloudEvents

## 3.1 Introductie

CloudEvents is een specificatie die is ontworpen om de interoperabiliteit van event-gedreven systemen te verbeteren. Het biedt een gestandaardiseerde uniforme structuur om gebeurtenissen (events) te beschrijven die plaatsvinden binnen een systeem of tussen verschillende systemen. Dit is vooral nuttig in cloud-native omgevingen, waar verschillende applicaties en diensten met elkaar moeten communiceren.

**Abonnementendienst en notificatie catalogus**  
In het verlengde daarvan biedt CloudEvents met die uniforme structuur de elementen om een gestandaardiseerde abonnementservice en notificatiecatalogus te specificeren — twee onderdelen die nu nog ontbreken in het netwerkmodel. De context-attributen uit die structuur vormen de basis voor het zoeken en filteren van notificaties enerzijds, en voor het registreren van abonnementen (subscriptions) anderzijds.

Meer over - [CloudEvents.io](https://cloudevents.io/)

## 3.2 NL-GOV Specificatie

Voor gebruik binnen de Nederlandse overheden is er een [NL GOV profile for CloudEvents](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/) opgesteld om de gebeurtenissen en meldingen daarvan aan partijen in te richten en te standaardiseren. 

Deze Request for Comment gaat uit van dat profiel en geeft aan hoe de verschillende attributen uit het CloudEvents schema toepast worden in het Netwerkmodel. Het CloudEvents schema kent zowel **verplichte** als **optionele** attributen die deels conditioneel zijn. 

## 3.3 CloudEvents Netwerkmodel profiel

Hieronder de specificatie van de attributen van het CloudEvents Netwerkmodel profiel.


### 3.3.1 Vulling *verplichte* Context Attributes voor iWlz Netwerkmodel

De CloudEvents specificatie kent de volgende [verplichte attributen](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#required-attributes)

- `id`
- `source`
- `specversion`
- `type`

Hieronder de specificatie voor gebruik binnen het Netwerkmodel.

#### 3.3.1.1 `id`

**Doel**  
Identificeert de gebeurtenis. De combinatie van `source` en `id` is uniek voor elke afzonderlijke gebeurtenis en is daarmee de sleutel om dubbele CloudEvents te herkennen (zie [4.3.3](#433-herhaalde-aflevering-en-dubbele-cloudevents)).

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `id` | `String` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
Een uniek UUID, in de praktijk een UUID versie 4. Bij een herhaalde aflevering van hetzelfde CloudEvent **MOET** hetzelfde `id` worden gebruikt.

**Toelichting**  
Een notificatie of melding bevat een `recordID` en `subject` die gelijk blijven voor elke notificatie of melding op dat record. Geen van beide komt daarom in aanmerking als `id`: in combinatie met `source` identificeren ze het CloudEvent niet uniek.

Het NL GOV profile for CloudEvents vraagt dat bij een random `id` de beperkingen daarvan in het `dataschema` beschreven worden. Het schema waarnaar [`dataschema`](#3322-dataschema) verwijst, licht daarom toe dat het `id` een random waarde is die niet gebruikt kan worden om het desbetreffende record op te vragen (zie [3.4 Schema's](#34-schemas)).

**Voorbeeld**
```json
"id": "e2d8c3c2-7453-4948-95c8-de86688461e5"
```

Zie [NL GOV profile for CloudEvents - §3.3.1 id](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#id)

#### 3.3.1.2 `source`

**Doel**  
Identificeert de context waarin de gebeurtenis is ontstaan: de organisatie die het CloudEvent verstuurt en het register waarin de wijziging plaatsvond, of bij een melding de meldfunctie van de afzender.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `source` | `URI-reference` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
Een URN ([Uniform Resource Name](https://nl.wikipedia.org/wiki/Uniform_resource_name)) met de opbouw `urn:nld:<code organisatie-identifier>:<identificatie>:events:<context>`:

1. Vaste waarde: `nld` (verplicht volgens het NL GOV profile for CloudEvents)
2. Variabele waarde: de code van de organisatie-identifier (zie de tabel hieronder)
3. Variabele waarde: de unieke ID van de organisatie die het CloudEvent verstuurt
4. Vaste waarde: `events`
5. Variabele waarde: de context waarin de gebeurtenis is ontstaan.
   - Bij een **notificatie**: het register waarin de wijziging heeft plaatsgevonden. Deze waarde **MOET** gelijk zijn aan het register in [`type`](#3314-type).
     - `indicatie`
     - `bemiddeling`
     - `levering`
   - Bij een **melding**: de vaste waarde `melding`. Het register waarop de melding betrekking heeft, staat in [`type`](#3314-type).

In het **Netwerkmodel** zijn momenteel de volgende organisatie-identifiers afgesproken:

| Code  | Omschrijving                         | Referentie     | Toepassing                            |
|-------|--------------------------------------|----------------|---------------------------------------|
| agb   | AGB-code                             | AGB-register   | identificatie Zorgaanbieder           |
| kvk   | Kamer van Koophandel                 | KVK-register   | identificatie Ondernemer ( voor CIZ*) |
| oin   | Organisatie Identificatienummer      | OIN-register   | identificatie CIZ (toekomstig*)       |
| uzovi | Unieke ZorgVerzekeraarsIdentificatie | UZOVI-register | identificatie Zorgkantoren            |

(zie: [Afsprakenstelsel iWlz > Notificeren en Melden - §2.2.1 Code afzenderIDtype of ontvangerIDType](https://istandaarden.github.io/Afsprakenstelsel-iWlz/current/applicatie/diensten/notificeren-en-melden/#221-code-afzenderidtype-of-ontvangeridtype) en daar ook de toelichting op huidige identificatie van het CIZ op basis van kvk.)

**Toelichting**  
Een organisatie met meerdere registers gebruikt per notificatie het register waarin de wijziging plaatsvond. De organisatie in `source` moet passen bij de identiteit uit het access token; dat wordt door de PEP gecontroleerd.

**Voorbeeld**

Notificatie vanuit het leveringsregister van een (zorg)aanbieder:
```json
"source": "urn:nld:agb:12345678:events:levering"
```

Melding door een zorgkantoor:
```json
"source": "urn:nld:uzovi:5151:events:melding"
```

Zie [NL GOV profile for CloudEvents - §3.3.2 source](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#source-0)

#### 3.3.1.3 `specversion`

**Doel**  
Geeft aan welke versie van de CloudEvents-specificatie het CloudEvent volgt.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `specversion` | `String` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
Vaste waarde: `1.0`

**Voorbeeld**
```json
"specversion": "1.0"
```

Zie [NL GOV profile for CloudEvents - §3.3.3 specversion](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#specversion)

#### 3.3.1.4 `type`

**Doel**  
Geeft aan om welke soort gebeurtenis het gaat. Het `type` bepaalt hoe de ontvanger het CloudEvent verwerkt, en is de basis voor autorisatie door de PEP en voor het filteren van en abonneren op events.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `type` | `String` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
Opgebouwd volgens het [Reverse domain name notation](https://en.wikipedia.org/wiki/Reverse_domain_name_notation)-principe: `nl.istandaarden.<domein>.<register>.<event>`

1. Vaste waarde: `nl.istandaarden`
2. Variabele waarde: het **domein** waarvan de afspraken gelden. Voor het netwerkmodel iWlz is dit: `iwlz`.
3. Variabele waarde: het **register** waarop het event betrekking heeft. Voor het netwerkmodel:
   - `indicatie`: Indicatieregister
   - `bemiddeling`: Bemiddelingsregister
   - `levering`: Leveringsregister
4. Variabele waarde: het soort **event**, afgeleid van het huidige `eventType` (zie [6. Mapping `eventType` en `type`](#6-mapping-eventtype-en-type)).

**Toelichting**  
Het domein geeft aan volgens welke afspraken (bijv. de iWlz) het event is opgesteld. Het zegt niet wie eigenaar is van het register: een register kan in meerdere domeinen worden gebruikt. Een notificatie over hetzelfde register volgens de afspraken van een ander domein krijgt een eigen domeinwaarde, bijvoorbeeld `nl.istandaarden.iwmo.indicatie.nieuwe-indicatie`.

Deze opbouw maakt het mogelijk om op prefix te filteren, bijvoorbeeld `nl.istandaarden.iwlz.` voor alle events volgens de iWlz-afspraken, of `nl.istandaarden.iwlz.indicatie.` voor alle iWlz-events die betrekking hebben op het indicatieregister.

> [!NOTE]
> 
> De ontvanger hoort niet in de samenstelling van het CloudEvent-`type`, dit is in de specificatie van de huidige notificatie eventType wel het geval. De mapping van `eventType` naar `type` is daardoor niet één-op-één: eventtypen die alleen in ontvanger verschillen krijgen hetzelfde `type`. De ontvanger wordt vastgelegd in [`istdreceiver`](#3331-istdreceiver).

De volledige mapping van de huidige notificatie-`eventType` en het CloudEvents-`type` staat in [hoofdstuk 6](#6-mapping-eventtype-en-type). CloudEvents-type zal als attribuut worden toegevoegd aan de notificatiebeschrijving.

**Voorbeeld**

De huidige eventtypen
```json
"eventType": "NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR",
"eventType": "NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER"
```
krijgen beide het CloudEvents-type:
```json
"type": "nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie"
```

Zie [NL GOV profile for CloudEvents - §3.3.4 type](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#type)

### 3.3.2 Vulling *optionele* Context Attributes voor Netwerkmodel

Naast de verplichte CloudEvents Context Attributes kent de specificatie optionele attributen. Voor het Netwerkmodel is ervoor gekozen een aantal daarvan **VERPLICHT** te stellen. De notificatie en de melding worden in het attribuut `data` meegestuurd. Om die inhoud eenduidig te kunnen verwerken en valideren, en om het tijdstip van aanmaken vast te leggen, zijn de volgende attributen in het Netwerkmodel verplicht.

Het gaat om de volgende attributen:
- `datacontenttype`
- `dataschema`
- `time`

#### 3.3.2.1 `datacontenttype`

**Doel**  
Geeft het formaat aan van de gegevens in `data`.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `datacontenttype` | `String` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel (optioneel in CloudEvents, verplicht in het netwerkmodel) |

**Waarde**  
Vaste waarde: `application/json`. De notificatie en de melding zijn in het **Netwerkmodel** beide opgesteld als JSON.

**Voorbeeld**
```json
"datacontenttype": "application/json"
```

Zie [NL GOV profile for CloudEvents - §3.4.1 datacontenttype](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#datacontenttype)

#### 3.3.2.2 `dataschema`

**Doel**  
Verwijst naar het schema waaraan de gegevens in `data` voldoen, zodat de ontvanger de inhoud kan valideren. Het schema bevat ook de toelichting dat [`id`](#3311-id) een random waarde is zonder documentwaarde, zoals het NL GOV-profiel dat vereist.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `dataschema` | `URI` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel (optioneel in CloudEvents, verplicht in het netwerkmodel) |

**Waarde**  
De URI van het schema voor een notificatie of van het schema voor een melding (zie [3.4 Schema's](#34-schemas)):
- notificatie: `https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json`
- melding: `https://istandaarden.github.io/generiek/cloudevents/v1.0/melding.schema.json`

**Voorbeeld**

Notificatie:
```json
"dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json"
```

Melding:
```json
"dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/melding.schema.json"
```

Zie [NL GOV profile for CloudEvents - §3.4.2 dataschema](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#dataschema)

#### 3.3.2.3 `time`

**Doel**  
Legt vast op welk moment het CloudEvent is aangemaakt.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `time` | `Timestamp` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel (optioneel in CloudEvents, verplicht in het netwerkmodel) |

**Waarde**  
Het moment waarop het CloudEvent is aangemaakt, als tijdstempel volgens RFC 3339. Milliseconden zijn toegestaan als decimale fractie (bijv. `.123`).

**Toelichting**  
In de huidige specificatie van de notificatie en de melding is `timestamp` gedefinieerd als respectievelijk "Tijdstip waarop de notificatie is aangemaakt" en "Tijdstip waarop de melding is aangemaakt". Dit kan anders zijn dan het moment van de gebeurtenis zelf (bijvoorbeeld de registratie van een nieuwe indicatie). Bovendien kan één CloudEvent via `subjectList` betrekking hebben op meerdere records. `time` zegt daarom **niets** over het werkelijke moment van de onderliggende gebeurtenis. Dit sluit aan op het NL GOV-profiel, dat het tijdstip van vastleggen voorschrijft en vraagt de betekenis van `time` te documenteren.

`time` is dus niet bedoeld om een strikte volgorde van de gebeurtenis zelf te garanderen (hiervoor biedt het NL GOV-profiel  het attribuut `sequence`).

**Voorbeeld**
```json
"time": "2026-12-08T08:00:00Z"
```

Zie [NL GOV profile for CloudEvents - §3.4.4 time](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#time)

### 3.3.3 Extension Context Attributes Netwerkmodel

Voor de ondersteuning van de benodigde functionaliteit worden de volgende extensie-attributen toegevoegd aan het profiel.

Zie [NL GOV profile for CloudEvents - §3.4.5 Extension Context Attributes ](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#extension-context-attributes)

#### 3.3.3.1 `istdreceiver`

**Doel**  
Identificeert de organisatie voor wie het CloudEvent bestemd is. Dit wijkt bewust af van het uitgangspunt dat een event geen bestemming noemt: in het netwerkmodel worden events punt-tot-punt afgeleverd, de PEP autoriseert op de combinatie van afzender en ontvanger, één endpoint kan voor meerdere organisaties ontvangen, en de inhoud van `data` is per ontvanger bepaald.

**Attribuut**
| Naam           | Type  | Verplicht                                   |
| -------------- | ----- | ------------------------------------------- |
| `istdreceiver` | `URI` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
URN volgens de onderdelen 1 t/m 3 van [`source`](#3312-source): `urn:nld:<code organisatie-identifier>:<identificatie>`.  
De organisatie-identifier **MOET** een identifier uit de tabel bij `source` zijn.

**Voorbeeld**
```json
"istdreceiver": "urn:nld:agb:12345678"
```

#### 3.3.3.2 `istdsubscription`

**Doel**  
Identificatie van het abonnement op een vrijwillige notificatie die bij het afsluiten van het abonnement is uitgegeven. Het hoort bij de aflevering en niet bij de inhoud. Daarom onderdeel van de header.

**Attribuut**
| Naam               | Type     | Verplicht                                   |
| ------------------ | -------- | ------------------------------------------- |
| `istdsubscription` | `String` | **MOET** gevuld zijn bij een notificatie die voortkomt uit een abonnement (vrijwillige notificatie). In alle andere gevallen **MAG** het **NIET** aanwezig zijn. |

**Waarde**  
De abonnementsID die bij het afsluiten van het abonnement is uitgegeven, in de vorm van een UUID.

**Voorbeeld**
```json
"istdsubscription": "b3e7a2c4-91f0-4d6b-8a2e-5c7f0d9e1a33"
```


### 3.3.4 Event Data

#### 3.3.4.1 `data`

**Doel**  
Bevat de inhoud van de notificatie of melding: de records waarop de gebeurtenis betrekking heeft en, bij een melding, de foutcodes en eventueel de melder.

**Attribuut**
| Naam | Type | Verplicht |
| ---- | ---- | --------- |
| `data` | `JSON-object` | **MOET** aanwezig zijn bij elk CloudEvent binnen het netwerkmodel |

**Waarde**  
Een JSON-object dat voldoet aan het schema waarnaar [`dataschema`](#3322-dataschema) verwijst (zie [3.4 Schema's](#34-schemas)):
- notificatie: `subjectList` met per item een `subject` en `recordID` (verwijzingen naar records);
- melding: `subjectList` met per item een `subject` (foutcode) en `recordID` (het record met de fout), en optioneel `melder`.

**Toelichting**  
In de huidige situatie bestaat de notificatie (of melding) uit het volgende JSON-object.

Huidige notificatie:
```json
{
  "afzenderID": "5050",
  "afzenderIDType": "UZOVI",
  "eventType": "NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER",
  "ontvangerID": "12345678",
  "ontvangerIDType": "AGBCODE",
  "timestamp": "2024-07-02T00:00:00Z",
  "subjectList": [
    {
      "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
      "recordID": "Bemiddelingspecificatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
    }
  ]
}
```

Dit hele JSON-object *kan* in `data` worden geplaatst, maar dan zitten er een aantal redundante gegevens in het `data` object. 

**JSON-object minimaliseren**

Een aantal van de attributen in het huidige notificatie/melding JSON-object zitten ook in de CloudEvent-header en worden vervangen door een CloudEvent-attribuut: 

| Notificatie of Melding attribuut | Vervangen door CloudEvents met |
| :------------------------------ | :---------------------------- |
| `afzenderID`                    | [`source`](#3312-source)      |
| `afzenderIDType`                | [`source`](#3312-source)      |
| `eventType`                     | [`type`](#3314-type)          |
| `ontvangerID`                   | [`istdreceiver`](#3331-istdreceiver) |
| `ontvangerIDType`               | [`istdreceiver`](#3331-istdreceiver)   |
| `ontvangerKenmerk` - vrijwillige notificatie | [`istdsubscription`](#3332-istdsubscription) |
| `ontvangerKenmerk` - melding | `data.melder` |
| `timestamp`                     | [`time`](#3323-time)          |
| `subjectList`                   | `data.subjectList`                     |
| `subject`                       | `data.subject`                     |
| `recordID`                      | `data.recordID`                     |

**Voorbeeld**

Notificatie-data in CloudEvents op basis van het huidige notificatievoorbeeld:
```json
{
  "subjectList": [
    {
      "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
      "recordID": "Bemiddelingspecificatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
    }
  ]
}
```

Voorbeeld CloudEvents met notificatie-data:

```json
{
  "id": "e2d8c3c2-7453-4948-95c8-de86688461e5",
  "source": "urn:nld:uzovi:5050:events:bemiddeling",
  "specversion": "1.0",
  "type": "nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie",
  "istdreceiver": "urn:nld:agb:12345678",
  "datacontenttype": "application/json",
  "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json",
  "time": "2026-12-08T08:00:00Z",
  "data": {
    "subjectList": [
      {
        "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
        "recordID": "Bemiddelingspecificatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
      }
    ]
  }
}
```

Voorbeeld CloudEvents Netwerkmodel voor een vrijwillige notificatie:

```json
{
  "id": "6f1c2a9e-3b7d-4e0a-9c55-2d8f1e4b7a10",
  "source": "urn:nld:kvk:62253778:events:indicatie",
  "specversion": "1.0",
  "type": "nl.istandaarden.iwlz.indicatie.nieuwe-indicatie",
  "istdreceiver": "urn:nld:uzovi:5151",
  "istdsubscription": "b3e7a2c4-91f0-4d6b-8a2e-5c7f0d9e1a33",
  "datacontenttype": "application/json",
  "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json",
  "time": "2026-12-08T08:00:00.123Z",
  "data": {
    "subjectList": [
      {
        "subject": "WlzIndicatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
        "recordID": "WlzIndicatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
      }
    ]
  }
}
```

Voorbeeld CloudEvents Netwerkmodel voor een foutmelding:

```json
{
  "id": "0a4d8e2f-7c13-4b6a-b9d1-8e3f5a2c6d47",
  "source": "urn:nld:uzovi:5151:events:melding",
  "specversion": "1.0",
  "type": "nl.istandaarden.iwlz.indicatie.foutmelding",
  "istdreceiver": "urn:nld:kvk:62253778",
  "datacontenttype": "application/json",
  "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/melding.schema.json",
  "time": "2026-12-08T08:00:00Z",
  "data": {
    "subjectList": [
      {
        "subject": "IRG0012",
        "recordID": "WlzIndicatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
      }
    ]
  }
}
```

Zie [NL GOV profile for CloudEvents - §4 Event Data](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/#event-data)


## 3.4 Schema's

Voor notificeren en melden in het Netwerkmodel zijn vier JSON-schema's gedefinieerd: één schema voor het volledige CloudEvent (de envelop), één met gedeelde definities en twee dataschema's waarnaar het attribuut `dataschema` verwijst.

| Bestand | Wat het doet |
|---|---|
| [`cloudevents.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/cloudevents.schema.json) | Het schema voor de envelop, het volledige CloudEvent. Daarin staan alle attributen en de extensies `istdreceiver` en `istdsubscription`. Aan het `type` ziet het schema of het om een melding of een notificatie gaat, en kiest dan het juiste schema voor `data` en de juiste regels voor `source`. Andere attributen zijn niet toegestaan. |
| [`common.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/common.schema.json) | De gedeelde definities: UUID, de URN van een organisatie, de opbouw van `source` en `type`, een verwijzing naar een record en een foutcode. Hier staat ook de toelichting dat de `id` random is, zoals het NL GOV-profiel vraagt. |
| [`notificatie.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json) | De inhoud van `data` bij een notificatie: alleen `subjectList`, met verwijzingen naar records. |
| [`melding.schema.json`](https://istandaarden.github.io/generiek/cloudevents/v1.0/melding.schema.json) | De inhoud van `data` bij een melding: `subjectList` met foutcodes, en optioneel `melder`. |

De schema's worden gepubliceerd in een versiemap (`v1.0`). Een gepubliceerde versiemap wordt niet meer gewijzigd. Een niet-compatibele wijziging krijgt een nieuwe versiemap en daarmee een nieuwe URI.

Niet alle regels zijn in een schema te controleren. Dat het register in `source` bij een notificatie gelijk is aan het register in `type`, en dat `source` en `istdreceiver` passen bij de identiteit uit het access token, wordt door de PEP gecontroleerd.






# 4. Transport

In het **Netwerkmodel** lopen de huidige notificaties en meldingen als GraphQL over HTTP. De laagdrempeligste keuze voor CloudEvents is daarom ook transport over **HTTP**. De HTTP Protocol Binding is bovendien de aanbevolen binding van het NL GOV profile for CloudEvents.

Binnen het Netwerkmodel geldt:

- CloudEvents **MOETEN** worden verzonden volgens de [HTTP Protocol Binding for CloudEvents 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/http-protocol-binding.md).
- Andere protocol bindings (zoals AMQP, MQTT of Kafka) worden in deze RFC niet gebruikt.
- Een CloudEvent **MOET** worden verzonden als HTTP `POST` naar het endpoint van de ontvanger.

## 4.1 Structured Content Mode

De HTTP Protocol Binding kent twee manieren om een CloudEvent te versturen:

| Content mode | Context attributes | Data |
| --- | --- | --- |
| Binary | In HTTP-headers (`ce-id`, `ce-source`, `ce-type`, …) | In de HTTP-body |
| Structured | Samen met `data` in de HTTP-body, als één JSON-object | In de HTTP-body |

Binnen het Netwerkmodel geldt:

- Een verzender **MOET** CloudEvents versturen in **Structured Content Mode**, met het [JSON Event Format](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/formats/json-format.md) in UTF-8.
- Een verzender **MAG NIET** de **Binary Content Mode** gebruiken.
- Een verzender **MAG GEEN** `ce-`-headers meesturen. De CloudEvents-specificatie staat die in Structured Content Mode toe, maar binnen het Netwerkmodel worden ze vooralsnog uitgesloten. Anders staan de attributen dubbel in het bericht, kunnen ze van elkaar verschillen, en zou ook de PEP de `ce-`-headers moeten kunnen ondersteunen.
- Een ontvanger **MOET** alleen de HTTP-body gebruiken als bron voor de context attributes. Eventuele `ce-`-headers **MOETEN** worden genegeerd.
- Een ontvanger **MOET** een verzoek in Binary Content Mode (herkenbaar aan een `Content-Type` dat niet begint met `application/cloudevents`) weigeren met `415 Unsupported Media Type`.

**Waarom Structured Content Mode**

1. **Eén bericht, één plek.** Het volledige CloudEvent staat in de body. De body kan in zijn geheel worden gevalideerd tegen [`cloudevents.schema.json`](#34-schemas), en kan in zijn geheel worden gelogd, ondertekend en bewaard. Er staat geen informatie in headers die onderweg kan wegvallen of wijzigen.
2. **Eenduidig voor de PEP.** De PEP autoriseert op `source`, `type` en `istdreceiver` (zie [5.3](#53-randvoorwaarden)). In Structured Content Mode staan die altijd op dezelfde plek, ongeacht het gebruikte endpoint of de gebruikte proxy.
3. **Bundelen is mogelijk.** Alleen in Structured Content Mode kunnen meerdere CloudEvents in één HTTP-verzoek worden verstuurd (zie [4.2.2](#422-applicationcloudevents-batchjson)). In Binary Content Mode kan dat niet.
4. **Onafhankelijk van het transport.** Het CloudEvent in de body heeft dezelfde vorm als het later via een broker of een abonnementendienst loopt. Bij Binary Content Mode moet de vertaling van headers per protocol opnieuw worden afgesproken.

Zie [HTTP Protocol Binding - §3.2 Structured Content Mode](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/http-protocol-binding.md#32-structured-content-mode)

## 4.2 Content-Type

De HTTP-header `Content-Type` **MOET** een van de volgende waarden hebben:

| `Content-Type` | Inhoud van de body |
| --- | --- |
| `application/cloudevents+json` | Precies één CloudEvent (JSON-object) |
| `application/cloudevents-batch+json` | Een of meer CloudEvents (JSON-array) |

De parameter `charset=UTF-8` **MAG** worden toegevoegd. Andere waarden van `Content-Type` (zoals `application/json`) **MOETEN** worden geweigerd met `415 Unsupported Media Type`.

Let op: `Content-Type` (HTTP-header, de vorm van het hele bericht) is iets anders dan [`datacontenttype`](#3321-datacontenttype) (attribuut in het CloudEvent, de vorm van `data`, altijd `application/json`).

### 4.2.1 `application/cloudevents+json`

Bij het gebruik van `Content-Type`: `application/cloudevents+json` bevat het CloudEvents één notificatie of melding gebeurtenis (van hetzelfde type) voor één ontvanger. De ontvanger is bijvoorbeeld één zorgkantoor of één (zorg)aanbieder. Dit sluit aan bij de huidige werking van notificeren en melden in het netwerkmodel. Een CloudEvents gaat naar één ontvanger (resource-endpoint). De inhoud van het data attribuut hoort alleen bij die ontvanger. 

Bijvoorbeeld zorgkantoor 5050 stuurt een notificatie aan zorgaanbieder 12345678 over een nieuwe bemiddelingspecificatie voor die zorgaanbieder (niet-normatief): 

```http
POST /webhook HTTP/1.1
Host: resource.end.point.zorgaanbieder12345678
Content-Type: application/cloudevents+json

{
  "id": "e2d8c3c2-7453-4948-95c8-de86688461e5",
  "source": "urn:nld:uzovi:5050:events:bemiddeling",
  "specversion": "1.0",
  "type": "nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie",
  "istdreceiver": "urn:nld:agb:12345678",
  "datacontenttype": "application/json",
  "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json",
  "time": "2026-12-08T08:00:00Z",
  "data": {
    "subjectList": [
      {
        "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
        "recordID": "Bemiddelingspecificatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
      }
    ]
  }
}
```

### 4.2.2 `application/cloudevents-batch+json`

Een voordeel van Structured Content Mode is dat dit het mogelijk maakt om meerdere notificaties (CloudEvents) aan dezelfde ontvanger (endpoint) te bundelen in één HTTP actie. Dit kan een efficiëntie voordeel geven.

Bij bundelen geldt:

- Alle CloudEvents in een batch **MOETEN** dezelfde `istdreceiver` hebben.
- Een lege batch (`[]`) **MAG NIET** worden verstuurd.
- Een ontvanger die bundelen (nog) niet ondersteunt, antwoordt met `415 Unsupported Media Type` (zie [4.3.4](#434-response-bij-een-batch)). Of bundelen in de eerste release wordt ondersteund, is een open punt (zie [5.4](#54-open-punten-voor-het-wijzigingsverzoek)).

Bijvoorbeeld voor een zorgaanbieder registreert het zorgkantoor twee nieuwe bemiddelingspecificaties en wijzigt een bemiddelingspecificatie (onder een andere Bemiddeling). 

Voorbeeld met batch CloudEvent: 
```http
POST /webhook HTTP/1.1
Host: resource.end.point.zorgaanbieder12345678
Content-Type: application/cloudevents-batch+json

[
  {
    "id": "e2d8c3c2-7453-4948-95c8-de86688461e5",
    "source": "urn:nld:uzovi:5050:events:bemiddeling",
    "specversion": "1.0",
    "type": "nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie",
    "istdreceiver": "urn:nld:agb:12345678",
    "datacontenttype": "application/json",
    "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json",
    "time": "2026-12-08T08:00:00Z",
    "data": {
      "subjectList": [
        {
          "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
          "recordID": "Bemiddelingspecificatie/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6"
        },
        {
          "subject": "Bemiddeling/ef88ce35-58fa-4e6d-ac7a-6e298dd211d6",
          "recordID": "Bemiddelingspecificatie/20a2e980-03d4-4225-bfe2-ea301b7a240a"
        }
      ]
    }
  },
  {
    "id": "7c9b1f3e-2a4d-4e8b-9f61-0d5c3a7e2b94",
    "source": "urn:nld:uzovi:5050:events:bemiddeling",
    "specversion": "1.0",
    "type": "nl.istandaarden.iwlz.bemiddeling.gewijzigde-bemiddelingspecificatie",
    "istdreceiver": "urn:nld:agb:12345678",
    "datacontenttype": "application/json",
    "dataschema": "https://istandaarden.github.io/generiek/cloudevents/v1.0/notificatie.schema.json",
    "time": "2026-12-08T08:00:01Z",
    "data": {
      "subjectList": [
        {
          "subject": "Bemiddeling/df24f57e-143f-4e11-ae37-c14ee42ab8bc",
          "recordID": "Bemiddelingspecificatie/6cf0553d-4827-4ed2-86f0-4938d29a1465"
        }
      ]
    }
  }
]
``` 

De zorgaanbieder ontvangt hiermee twee notificaties. Elk CloudEvent in de batch heeft een eigen `id`.


## 4.3 Response

De CloudEvents HTTP-binding specificatie schrijft geen specifieke response methode voor en wijst daarvoor naar de gebruikelijke HTTP-conventies. 

De responses gelden voor beide content-typen. Bij `application/cloudevents-batch+json` geldt één response voor de hele batch; de aanvullende afspraken daarvoor staan in [4.3.4](#434-response-bij-een-batch).

De hier beschreven response geldt voornamelijk voor de resource-server. Het verkeer verloopt altijd via een PEP. De PEP die controleert op de autorisatie kan ook een afzonderlijke HTTP response genereren. Bijvoorbeeld als de verzender niet gerechtigd is het type notificatie te versturen (Bijvoorbeeld het zorgkantoor verstuurt een notificatie met betrekking tot een nieuwe indicatie). De mogelijk HTTP response vanuit de PEP op een CloudEvents zal in een andere RFC met betrekking tot autorisatie en de introductie van AuthZEN worden beschreven.


### 4.3.1 Geldige situatie

Net als bij de GraphQL-mutation levert de succesvolle **AFLEVERING** van een CloudEvents bij het resource-endpoint een geldige situatie. 

De response bij een succesvolle aflevering op het endpoint van de ontvanger is bij voorkeur:

```http
HTTP/1.1 204 No Content
```
Maar **ELKE** `HTTP 2xx` geldt als een bevestiging van de succesvolle ontvangst.


**Huidige implementatie**

De huidige implementatie van notificeren en melden verloopt via GraphQL over HTTP. De response van de aflevering van een notificatie volgt daarmee ook de bijbehorende HTTP-status codes. 

Omdat de  huidige notificatie met een GraphQL mutation is vormgegeven stuurt de ontvangende GraphQL-server naast de HTTP-status code een extra response body in de vorm van een notificatieID. 

Voorbeeld succesvol response op GraphQL notificatie:

```json
"data": {
  "zendNotificatie": {
    "notificatieID": "e2d8c3c2-7453-4948-95c8-de86688461e5"
  }
}
```

In het geval van de op CloudEvents gebaseerde notificatie zit de `notificatieID` al in de POST body als [`id`](#3311-id). De bepaling van de identificatie verschuift daarmee naar de verzender in plaats van de ontvanger.




### 4.3.2 Ongeldige situatie

In het geval dat het CloudEvent niet succesvol is ontvangen of niet kan worden geïnterpreteerd, volgt afhankelijk van de situatie een `4xx`- of `5xx`-statuscode. Enkele responses kunnen afkomstig zijn van de PEP of een andere tussenliggende component in plaats van de resource-server (bijvoorbeeld `401`, `403`, `502` en `504`).

| Response                     | Betekenis                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| `400 Bad Request`            | CloudEvent is ongeldig (bijv. geen geldige JSON of verplicht attribuut ontbreekt)  |
| `401 Unauthorized`           | Authenticatie ontbreekt of is ongeldig (bijv. verlopen access token)               |
| `403 Forbidden`              | Verzender is niet bevoegd dit CloudEvent te versturen                              |
| `404 Not Found`              | Endpoint bestaat niet                                                              |
| `413 Content Too Large`      | Het verzoek is te groot (bijv. een batch met te veel CloudEvents)                  |
| `415 Unsupported Media Type` | Content-Type wordt niet ondersteund (bijv. Binary Content Mode of `application/json`) |
| `429 Too Many Requests`      | Ontvanger krijgt tijdelijk te veel verzoeken                                       |
| `500 Internal Server Error`  | Onverwachte fout bij de ontvanger                                                  |
| `502 Bad Gateway`            | Tussenliggende component kreeg geen geldig antwoord van de ontvanger               |
| `503 Service Unavailable`    | Ontvanger is tijdelijk niet beschikbaar (bijv. onderhoud of overbelasting)         |
| `504 Gateway Timeout`        | Tussenliggende component kreeg niet op tijd antwoord van de ontvanger              |


### 4.3.3 Herhaalde aflevering en dubbele CloudEvents

Een verzender weet niet altijd of een CloudEvent is aangekomen, bijvoorbeeld bij een time-out. De verzender biedt het CloudEvent dan opnieuw aan. Daardoor kan een ontvanger hetzelfde CloudEvent meer dan eens ontvangen. Om dit veilig te laten verlopen gelden in het Netwerkmodel de volgende afspraken.

**Verzender**
- Bij een herhaalde poging **MOET** de verzender exact hetzelfde CloudEvent versturen, met dezelfde `id` en `source`.
- Een nieuwe `id` **MAG ALLEEN** gebruikt worden voor een nieuwe gebeurtenis.

**Ontvanger**
- Een ontvanger **MOET** een CloudEvent met een combinatie van `source` en `id` die al eerder is ontvangen, behandelen als duplicaat.
- Op een duplicaat antwoordt de ontvanger met een succescode (`2xx`), zonder het CloudEvent opnieuw te verwerken.
- De ontvanger **MOET** de ontvangen combinaties van `source` en `id` minimaal [termijn, bijv. 7 dagen] bewaren om duplicaten te herkennen.

**Wanneer opnieuw proberen**

| Response                                         | Opnieuw proberen? |
| ------------------------------------------------ | ----------------- |
| `2xx`                                            | Nee, afgeleverd   |
| Geen response / time-out                         | Ja                |
| `429 Too Many Requests`                          | Ja, na de tijd in de `Retry-After`-header indien aanwezig |
| `500`, `502`, `503`, `504`                       | Ja                |
| `400`, `401`, `403`, `404`                       | Nee, eerst de oorzaak oplossen |
| `413 Content Too Large`                          | Niet als dezelfde batch. Wel opnieuw in kleinere batches of als losse CloudEvents (zie [4.3.4](#434-response-bij-een-batch)) |
| `415 Unsupported Media Type`                     | Nee, eerst de oorzaak oplossen. Uitzondering: een batch die niet wordt ondersteund, wordt opnieuw verstuurd als losse CloudEvents (zie [4.3.4](#434-response-bij-een-batch)) |


Herhaalde pogingen gebeuren met een oplopende wachttijd tussen de pogingen (exponential back-off), tot maximaal [aantal pogingen / periode]. Is het CloudEvent daarna nog niet afgeleverd, dan [vervolgactie, bijv. signalering bij de verzender].

### 4.3.4 Response bij een batch

Bij `application/cloudevents-batch+json` geeft de ontvanger één HTTP-response voor alle CloudEvents in de batch. De CloudEvents HTTP-binding kent geen response per CloudEvent. Binnen het Netwerkmodel geldt daarom **alles-of-niets**:

- Een `2xx` **MOET** betekenen dat **alle** CloudEvents in de batch zijn afgeleverd. Bij voorkeur is dat `204 No Content`, net als bij een los CloudEvent.
- Kan de ontvanger één of meer CloudEvents in de batch niet accepteren, dan **MOET** de ontvanger met een `4xx` of `5xx` antwoorden. De hele batch geldt dan als niet afgeleverd.
- Een ontvanger **MAG GEEN** response per CloudEvent teruggeven (bijv. `207 Multi-Status`).

**Autorisatie door de PEP**

- De PEP **MOET** elk CloudEvent in de batch controleren op `source`, `type` en `istdreceiver`, niet alleen het eerste.
- Is de verzender voor één CloudEvent in de batch niet bevoegd, dan **MOET** de PEP de hele batch weigeren met `403 Forbidden`.

**Opnieuw aanbieden**

- Na een `4xx` (na herstel van de oorzaak) of `5xx` biedt de verzender de batch opnieuw aan, met dezelfde `id` en `source` per CloudEvent (zie [4.3.3](#433-herhaalde-aflevering-en-dubbele-cloudevents)).
- Heeft de ontvanger een deel van de CloudEvents al verwerkt, dan herkent de ontvanger die bij de nieuwe poging als duplicaat. Zo gaat er niets verloren en wordt niets dubbel verwerkt.
- Een verzender **MAG** een batch bij een nieuwe poging opsplitsen in kleinere batches of losse CloudEvents. De `id` en `source` van elk CloudEvent blijven daarbij gelijk.

**Bijzondere responses bij een batch**

| Response | Betekenis bij een batch | Actie verzender |
| --- | --- | --- |
| `413 Content Too Large` | De batch is te groot | Opnieuw versturen in kleinere batches of als losse CloudEvents |
| `415 Unsupported Media Type` | De ontvanger ondersteunt bundelen (nog) niet | Opnieuw versturen als losse CloudEvents met `application/cloudevents+json` |

Het maximale aantal CloudEvents per batch is een open punt (zie [5.4](#54-open-punten-voor-het-wijzigingsverzoek)).

# 5. Implementatie

De implementatiestrategie en de planning van de overgang naar CloudEvents zijn **geen** onderdeel van deze Request for Comment. Die worden uitgewerkt in het wijzigingsverzoek voor de ingebruikname van CloudEvents in het Netwerkmodel. Deze paragraaf legt vast wat er verandert, welke uitgangspunten en randvoorwaarden daarbij gelden, en welke punten het wijzigingsverzoek nog moet invullen.

## 5.1 Wat verandert

1. De GraphQL-mutations `zendNotificatie` en `zendMelding` worden vervangen door een CloudEvent (structured content mode, `application/cloudevents+json` of `application/cloudevents-batch+json`).
2. Het GraphQL-endpoint waarop notificaties en meldingen nu als mutation worden ontvangen, wordt vervangen door een endpoint dat CloudEvents ontvangt via HTTP POST. Het raadplegen van gegevens blijft via GraphQL verlopen.
3. De velden van de huidige notificatie en melding gaan over naar CloudEvents-attributen volgens de mappingtabel in [3.3.4](#334-event-data):
   - `afzenderID`/`afzenderIDType` naar `source`;
   - `ontvangerID`/`ontvangerIDType` naar `istdreceiver`;
   - `ontvangerKenmerk` naar `istdsubscription` (vrijwillige notificatie) of `data.melder` (melding);
   - `eventType` naar `type` (zie [6. Mapping](#6-mapping-eventtype-en-type));
   - `timestamp` naar `time`.
4. De identificatie van een notificatie of melding wordt door de verzender bepaald (`id`) in plaats van door de ontvanger (`notificatieID` of `meldingID`).
5. Verzenders en ontvangers ondersteunen de afspraken over response, herhaalde aflevering en duplicaten uit [4.3](#43-response).

## 5.2 Uitgangspunten voor de overgang

- De overgang **MOET** zo worden ingericht dat er geen notificaties of meldingen verloren gaan of dubbel worden verwerkt.
- Het wijzigingsverzoek kiest tussen één overstapmoment voor het hele netwerk of een overgangsperiode waarin beide formaten naast elkaar worden ondersteund. Bij een overgangsperiode **MOET** voor elke combinatie van verzender en ontvanger eenduidig vastliggen welk formaat wordt gebruikt.
- Silvester, de tijdelijke voorziening voor de overgangsfase, wordt in de overgang meegenomen.
- De eerste versie van de schema's (`v1.0`) wordt gepubliceerd voordat deelnemers overgaan. Latere wijzigingen volgen de afspraken over versiebeheer in [3.4](#34-schemas).

## 5.3 Randvoorwaarden

- De schema's zijn gepubliceerd en bereikbaar op `https://istandaarden.github.io/generiek/cloudevents/v1.0/`.
- De PEP kan de body van een CloudEvent in structured content mode lezen en autoriseert op `source`, `type` en `istdreceiver`.
- De afspraken over autorisatie van CloudEvents zijn afgestemd met de RFC over autorisatie en de introductie van AuthZEN.

## 5.4 Open punten voor het wijzigingsverzoek

- De bewaartermijn voor ontvangen combinaties van `source` en `id`, het maximale aantal herhaalde pogingen en de vervolgactie daarna (zie [4.3.3](#433-herhaalde-aflevering-en-dubbele-cloudevents)).
- Of het bundelen van CloudEvents (`application/cloudevents-batch+json`, zie [4.2.2](#422-applicationcloudevents-batchjson)) in de eerste release wordt ondersteund.
- Het maximale aantal CloudEvents per batch (of de maximale omvang van een batch), waarboven een ontvanger met `413 Content Too Large` antwoordt (zie [4.3.4](#434-response-bij-een-batch)).
- Het moment waarop het CIZ overgaat van `kvk` naar `oin` als organisatie-identifier, en de gevolgen daarvan voor `source`, `istdreceiver` en de autorisatieregels.


# 6. Mapping `eventType` en `type`

Mapping Notificatie `eventtype` : CloudEvents `type` 

## 6.1 Vanuit Bemiddelingsregister:
| Notificatie eventtype                                          | CloudEvents type                                                                    |
| -------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `GEWIJZIGDE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER`             | `nl.istandaarden.iwlz.bemiddeling.gewijzigde-bemiddelingspecificatie`               |
| `GEWIJZIGDE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR`               | `nl.istandaarden.iwlz.bemiddeling.gewijzigde-bemiddelingspecificatie`               |
| `GEWIJZIGDE_OVERDRACHT_ZORGKANTOOR`                            | `nl.istandaarden.iwlz.bemiddeling.gewijzigde-overdracht`                            |
| `GEWIJZIGDE_REGIEHOUDER_ZORGAANBIEDER`                         | `nl.istandaarden.iwlz.bemiddeling.gewijzigde-regiehouder`                           |
| `GEWIJZIGDE_REGIEHOUDER_ZORGKANTOOR`                           | `nl.istandaarden.iwlz.bemiddeling.gewijzigde-regiehouder`                           |
| `INFORMATIEVE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER`           | `nl.istandaarden.iwlz.bemiddeling.informatieve-bemiddelingspecificatie`             |
| `INFORMATIEVE_GEWIJZIGDE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR`  | `nl.istandaarden.iwlz.bemiddeling.informatieve-gewijzigde-bemiddelingspecificatie`  |
| `INFORMATIEVE_NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR`      | `nl.istandaarden.iwlz.bemiddeling.informatieve-nieuwe-bemiddelingspecificatie`      |
| `INFORMATIEVE_VERWIJDERDE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR` | `nl.istandaarden.iwlz.bemiddeling.informatieve-verwijderde-bemiddelingspecificatie` |
| `NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER`                 | `nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie`                   |
| `NIEUWE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR`                   | `nl.istandaarden.iwlz.bemiddeling.nieuwe-bemiddelingspecificatie`                   |
| `NIEUWE_OVERDRACHT_ZORGKANTOOR`                                | `nl.istandaarden.iwlz.bemiddeling.nieuwe-overdracht`                                |
| `NIEUWE_REGIEHOUDER_ZORGAANBIEDER`                             | `nl.istandaarden.iwlz.bemiddeling.nieuwe-regiehouder`                               |
| `NIEUWE_REGIEHOUDER_ZORGKANTOOR`                               | `nl.istandaarden.iwlz.bemiddeling.nieuwe-regiehouder`                               |
| `VERWIJDERDE_BEMIDDELINGSPECIFICATIE_ZORGAANBIEDER`            | `nl.istandaarden.iwlz.bemiddeling.verwijderde-bemiddelingspecificatie`              |
| `VERWIJDERDE_BEMIDDELINGSPECIFICATIE_ZORGKANTOOR`              | `nl.istandaarden.iwlz.bemiddeling.verwijderde-bemiddelingspecificatie`              |
| `VERWIJDERDE_OVERDRACHT_ZORGKANTOOR`                           | `nl.istandaarden.iwlz.bemiddeling.verwijderde-overdracht`                           |
| `VERWIJDERDE_REGIEHOUDER_ZORGAANBIEDER`                        | `nl.istandaarden.iwlz.bemiddeling.verwijderde-regiehouder`                          |
| `VERWIJDERDE_REGIEHOUDER_ZORGKANTOOR`                          | `nl.istandaarden.iwlz.bemiddeling.verwijderde-regiehouder`                          |


## 6.2 Vanuit Indicatieregister:
| Notificatie eventtype                         | CloudEvents type                                                 |
| --------------------------------------------- | ---------------------------------------------------------------- |
| `GEWIJZIGDE_INDICATIE_ZORGKANTOOR`            | `nl.istandaarden.iwlz.indicatie.gewijzigde-indicatie`            |
| `GEWIJZIGDE_VERVALLENGELDIGHEID_ZORGKANTOOR`  | `nl.istandaarden.iwlz.indicatie.gewijzigde-vervallengeldigheid`  |
| `NIEUWE_INDICATIE_ZORGKANTOOR`                | `nl.istandaarden.iwlz.indicatie.nieuwe-indicatie`                |
| `NIEUWE_VERVALLENGELDIGHEID_ZORGKANTOOR`      | `nl.istandaarden.iwlz.indicatie.nieuwe-vervallengeldigheid`      |
| `VERWIJDERDE_INDICATIE_ZORGKANTOOR`           | `nl.istandaarden.iwlz.indicatie.verwijderde-indicatie`           |
| `VERWIJDERDE_VERVALLENGELDIGHEID_ZORGKANTOOR` | `nl.istandaarden.iwlz.indicatie.verwijderde-vervallengeldigheid` |

## 6.3 Vanuit Leveringsregister:
| Notificatie eventtype                        | CloudEvents type                                               |
| -------------------------------------------- | -------------------------------------------------------------- |
| `GEWIJZIGD_AFSTEL_ZORGKANTOOR`               | `nl.istandaarden.iwlz.levering.gewijzigd-afstel`               |
| `GEWIJZIGDE_BEHANDELINGPERIODE_ZORGKANTOOR`  | `nl.istandaarden.iwlz.levering.gewijzigde-behandelingperiode`  |
| `GEWIJZIGDE_LEVERINGPERIODE_ZORGKANTOOR`     | `nl.istandaarden.iwlz.levering.gewijzigde-leveringperiode`     |
| `GEWIJZIGDE_UITSTELPERIODE_ZORGKANTOOR`      | `nl.istandaarden.iwlz.levering.gewijzigde-uitstelperiode`      |
| `NIEUW_AFSTEL_ZORGKANTOOR`                   | `nl.istandaarden.iwlz.levering.nieuw-afstel`                   |
| `NIEUW_VERZOEK_ZORGKANTOOR`                  | `nl.istandaarden.iwlz.levering.nieuw-verzoek`                  |
| `NIEUW_VERZOEKAANBIEDER_AANBIEDER`           | `nl.istandaarden.iwlz.levering.nieuw-verzoekaanbieder`         |
| `NIEUWE_BEHANDELINGPERIODE_ZORGKANTOOR`      | `nl.istandaarden.iwlz.levering.nieuwe-behandelingperiode`      |
| `NIEUWE_LEVERINGPERIODE_ZORGKANTOOR`         | `nl.istandaarden.iwlz.levering.nieuwe-leveringperiode`         |
| `NIEUWE_UITSTELPERIODE_ZORGKANTOOR`          | `nl.istandaarden.iwlz.levering.nieuwe-uitstelperiode`          |
| `VERWIJDERD_AFSTEL_ZORGKANTOOR`              | `nl.istandaarden.iwlz.levering.verwijderd-afstel`              |
| `VERWIJDERDE_BEHANDELINGPERIODE_ZORGKANTOOR` | `nl.istandaarden.iwlz.levering.verwijderde-behandelingperiode` |
| `VERWIJDERDE_LEVERINGPERIODE_ZORGKANTOOR`    | `nl.istandaarden.iwlz.levering.verwijderde-leveringperiode`    |
| `VERWIJDERDE_UITSTELPERIODE_ZORGKANTOOR`     | `nl.istandaarden.iwlz.levering.verwijderde-uitstelperiode`     |

## 6.4 iWlz foutmelding
| Melding eventType | CloudEvents type |
| :--- | :--- |
| `IWLZFOUTMELDING` | `nl.istandaarden.iwlz.indicatie.foutmelding` |
| `IWLZFOUTMELDING` | `nl.istandaarden.iwlz.bemiddeling.foutmelding` |
| `IWLZFOUTMELDING` | `nl.istandaarden.iwlz.levering.foutmelding` |

Een foutmelding gaat van de raadpleger naar de bronhouder van het record waarin de fout is geconstateerd. Het register in `type` is het register van dat record (zie `recordID`). Een foutmelding op een indicatie aan het CIZ krijgt daarmee `nl.istandaarden.iwlz.indicatie.foutmelding`.

# 7. Referenties

- [NL-GOV profile for CloudEvents](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/cloudevents-nl/1.1/)
- [Guidelines for NL-GOV profile CloudEvents 1.0](https://gitdocumentatie.logius.nl/publicatie/notificatieservices/guidelines/)
- [HTTP Protocol Binding for CloudEvents - Version 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/http-protocol-binding.md)
- [CloudEvents.io](https://cloudevents.io/)
- [CloudEvents spec](https://github.com/cloudevents/spec)