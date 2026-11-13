*Engineering field guide · OCF · SmartThings Cloud*

# SmartThings Platform Atlas

How Samsung SmartThings works end to end: the app, the cloud, the hub, the four ways devices connect, and the Open Connectivity Foundation (OCF) protocol that Samsung appliances and TVs speak. Written for an engineer who has to understand the whole system before touching any one part of it.

Compiled 30 October 2026 from public sources only: OCF specifications 2.2.8, developer.smartthings.com, Samsung's open-source SDKs and drivers, Samsung engineering blogs, conference talks and job postings. Nothing here comes from internal Samsung documents.

| Figure | What it measures |
|---|---|
| **430M+** | registered SmartThings users, Dec 2025 `Reported` |
| **~250M/hr** | device, event and user requests in Device Core `Reported` |
| **100s of M** | rule executions per day on a small Swarm cluster `Documented` |
| **100+** | microservices by 2019, up from one monolith `Documented` |

- **Documented:** Stated by Samsung, SmartThings or OCF: official docs, specs, Samsung-published source code, engineering blogs, staff announcements. Solid boxes in diagrams.
- **Reported:** From secondary sources: job postings, conference abstracts, podcasts, DNS data, community reverse engineering. Dashed boxes in diagrams.
- **Inferred:** Reconstructed from industry patterns or from how the public pieces fit together. Treat as a hypothesis. Dotted amber boxes in diagrams.

> **Read this first.** Samsung has never published an end-to-end internal architecture of SmartThings Cloud. The only internal component names disclosed publicly are Hive, Swarm and Drone (the rules engine), HubCore (hub software), Great Gate (the MQTT gateway) and Device Identity. Every other service name in this guide is descriptive, taken from team names in job postings or from the public API, and is labelled accordingly.

## Contents

- [01. What SmartThings is](#01-what-smartthings-is)
- [02. History](#02-history)
- [03. System architecture](#03-system-architecture)
- [04. How devices connect](#04-how-devices-connect)
- [05. Data model](#05-data-model)
- [06. Microservice catalog](#06-microservice-catalog)
- [07. OCF in depth](#07-ocf-in-depth)
- [08. End-to-end flows](#08-end-to-end-flows)
- [09. Low-level design](#09-low-level-design)
- [10. Infrastructure and stack](#10-infrastructure-and-stack)
- [11. Glossary](#11-glossary)
- [12. Gaps and sources](#12-gaps-and-sources)

## 01. What SmartThings is

SmartThings is Samsung's smart-home platform. It has five parts that an engineer has to keep in mind at once:

- **The SmartThings app** on Android, iOS and Samsung TVs. It renders every device from metadata, so a new device type rarely needs app code.
- **SmartThings Cloud**, a set of JVM, Rust and Go microservices on AWS. It holds the device registry, receives every state change, runs cloud automations and serves the public REST API at `api.smartthings.com/v1`.
- **Hubs**: the SmartThings and Aeotec hubs, the SmartThings Station, and hub functions built into TVs, Family Hub fridges and soundbars. Hubs run Zigbee, Z-Wave, Matter and Thread radios, Lua drivers and a local rules engine.
- **Devices**, which reach the cloud by one of four routes: through a hub, directly over MQTT, directly over OCF, or through a partner's cloud.
- **Developer surfaces**: Edge drivers, the SmartThings Schema for cloud-to-cloud integrations, the SmartThings Device SDK (STDK), API Access Apps (formerly SmartApps) and the REST API.

### The one-minute mental model

Everything is a **device** inside a **location**. A device is made of **components**, and each component carries **capabilities** such as `switch` or `temperatureMeasurement`. A capability has **attributes** (state) and **commands** (actions). The rest of the platform follows from that:

- **Commands go down.** The app or an automation sends `switch.on()`. The cloud queues it, routes it by the device's integration type, and a driver, gateway or partner cloud turns it into Zigbee frames, an MQTT message, an OCF resource update or a partner API call.
- **Events come up.** The device reports `switch = on`. The cloud validates it against the capability schema, updates the last known state, records history and fans it out to the app, automations and subscribers.
- **Automations run as close to the device as possible.** If every device in a rule is hub-connected, the rule runs on the hub. Otherwise it runs in the cloud. Both places use the same Rust engine.

OCF is one of the device-facing protocols, not the whole platform. Samsung appliances and TVs are OCF devices, and the OCF data model left visible fingerprints in the SmartThings API (`ocfDeviceType`, `mnmn`, `vid`). Third-party Wi-Fi devices built on the STDK use MQTT instead. Hub devices use Zigbee, Z-Wave or Matter.

## 02. History

The platform's shape today is a result of three mergers and two rewrites. Knowing the order explains why the API carries both OCF and SmartThings vocabulary.

- **Pre-2014** · Physical Graph Corp. builds SmartThings and patents "device-type handlers" that normalize device messages into events for apps. `Documented`
- **Jul 2014** · Samsung, Intel, Dell, Broadcom, Atmel and Wind River found the Open Interconnect Consortium (OIC), which becomes OCF. Its reference implementation, IoTivity, is hosted at the Linux Foundation. `Documented`
- **Aug 2014** · Samsung acquires SmartThings (reported price about $200M). The platform is a Groovy/Grails monolith with per-region shards such as `graph-na04-useast2`. `Documented` `Reported`
- **2015–2017** · The monolith is decomposed into microservices. Data moves from MySQL to Cassandra and Aurora with zero downtime. `Reported`
- **Sep 2017** · Samsung is first to certify TVs, Family Hub fridges and air conditioners under OCF. `Documented`
- **Oct 2017** · SmartThings, Samsung Connect and ARTIK merge into one "SmartThings Cloud" with one API across all products. `Documented`
- **2019** · The architect describes the journey from one monolith and three services to more than 100 microservices, worldwide. New services standardize on Micronaut. ARTIK Cloud shuts down in May. `Documented` `Reported`
- **Oct 2020** · The Classic app is retired. Event history is limited to events that match the new capability schema. Hub device monitoring moves onto the hub. `Documented`
- **2021** · SmartThings Edge launches: Lua drivers run on the hub instead of Groovy handlers in a cloud sandbox. The Rust rules engine (Hive) is published. `Documented`
- **Dec 2022 – Q1 2023** · Groovy execution ends and the Graph IDE is retired. Remaining custom devices fall back to a generic driver. `Documented`
- **Jun 2024** · OCF announces an OCF–Matter bridge so each ecosystem can onboard the other's devices. `Documented`
- **Oct 2025** · Thread 1.4 network unification ships on Aeotec hubs (firmware 0.58). `Documented`
- **Jun 2026** · SmartApps are renamed API Access Apps under "Service Integrations"; SSE and API Access Apps move to paid developer plans. `Documented`

## 03. System architecture

The high-level design in one picture. Read it left to right: who connects, where they enter, what the core does, and where data lands.

![hld](07_SmartThings_Platform_Atlas_diagrams/hld.svg)

***High-level design.** Five device and client types enter through five protocol-specific gateways plus a hub connection tier. All of them converge on Device Core, which emits every state change onto the event pipeline. Rules, Apps & Behaviors, history and notifications consume it. History, health and notification consumers are drawn without arrows to keep the figure readable.*

### Ingress: one front door per kind of client

SmartThings does not put every device behind the same endpoint. Each integration type has its own gateway, shaped for its protocol:

- **REST API** (`api.smartthings.com/v1`) for the app and third-party API Access Apps. OAuth 2.0 bearer tokens or personal access tokens. `Documented`
- **Event delivery** pushes events out to integrations as signed webhooks (HTTP Signatures, RSA-SHA256) or Server-Sent Events streams. `Documented`
- **Schema gateway** at `c2c-us`, `c2c-eu` and `c2c-ap.smartthings.com` calls partner clouds and receives their callbacks. `Documented`
- **Great Gate**, the MQTT broker that direct-connected STDK devices log in to over TLS with a signed token. `Documented`
- **An OCF cloud endpoint** for Samsung OCF devices. Its existence is documented ("Samsung appliances … using OCF", "POST commands to OCF connect"); its internal design is not. `Documented` `Inferred`
- **A hub connection tier** at `*.connect.smartthings.com`, sharded by region (for example `dc2-na04-useast2`), with a redirector named `usher`. The hub-to-cloud protocol is not public. `Reported`

### Core: devices, events, automations

The centre of gravity is **Device Core**, the team and services that own "the core APIs that all devices on the SmartThings platform use to be controlled, onboarded, listed, and reacted to": devices, their last known state and their events, at around 250 million requests an hour. A sibling team, **Components & Device Actions (CODA)**, owns core device and location services. Everything downstream hangs off the **event pipeline**, which an engineering posting calls the platform's "nervous system". The rules engine, SmartApp execution, history and notifications all consume it. `Reported`

### Data and operations

Cassandra has been a core store since the monolith split (identity replicated across Asia, Europe and North America; event data; distributed state). DynamoDB holds device state and mappings such as device-to-location for Great Gate. Aurora MySQL holds relational data. Redis and Memcached cache. The platform runs in AWS North America (us-east-1 and us-east-2), Europe (eu-west-1) and Seoul (ap-northeast-2), on a mix of EC2 fleets and EKS. `Documented` `Reported`

## 04. How devices connect

The official architecture page names four device types (hub-connected, direct-connected, cloud-connected, mobile-connected). Direct-connected splits into two very different protocols, so this guide treats it as two paths. All five converge on the same device record.

![paths](07_SmartThings_Platform_Atlas_diagrams/paths.svg)

***Five integration paths, one device record.** Each path has its own protocol and gateway, but after ingress every device is the same object: components, capabilities and events. The OCF endpoint is dotted because its internal design is not public.*

| Path | Typical devices | Wire protocol to cloud | Where the device logic runs | Identity and onboarding | Evidence |
|---|---|---|---|---|---|
| Hub-connected | Zigbee sensors, Z-Wave locks, Matter and Thread devices, LAN devices (Hue, Sonos) | Radio to hub; hub to cloud over a persistent link (protocol not public) | Edge driver in Lua on the hub | Radio join; fingerprint match picks a driver | `Documented` |
| Direct-connected (MQTT) | Third-party Wi-Fi devices built on ESP32, Realtek and similar MCUs | MQTT over TLS to Great Gate, JSON or CBOR | Device firmware using the C SDK (STDK) | ED25519 key pair, serial number, BLE onboarding, JWT login | `Documented` |
| Direct-connected (OCF) | Samsung washers, fridges, air conditioners, TVs | OCF over CoAP, TCP and TLS (OCF Device-to-Cloud spec) | Device firmware with an OCF stack (IoTivity lineage) | Manufacturer certificate; OCF onboarding and cloud sign-up | `Documented` `Inferred` |
| Cloud-connected | Brands with their own cloud: cameras, thermostats, robot vacuums | HTTPS JSON between SmartThings and the partner's Schema connector | Partner cloud; SmartThings sees normalized capabilities | OAuth 2.0 account linking, reciprocal callback tokens | `Documented` |
| Mobile-connected | Galaxy Buds and Watch, SmartThings Find tags | BLE to a Galaxy phone; the app talks to the cloud | Phone | Paired with the phone; cannot be used in automations | `Documented` |

The `DeviceIntegrationType` enum in the official SDK is the precise list: `BLE`, `BLE_D2D`, `DTH`, `ENDPOINT_APP`, `GROUP`, `HUB`, `IR`, `IR_OCF`, `LAN`, `MATTER`, `MOBILE`, `MQTT`, `OCF`, `PENGYOU`, `SHP`, `VIDEO`, `VIPER`, `VIRTUAL`, `WATCH`, `ZIGBEE`, `ZWAVE`, `EDGE_CHILD`. `ENDPOINT_APP` covers Schema and SmartApp-created devices; `VIPER` is used in the community for Samsung-built cloud integrations. `Documented` `Inferred`

## 05. Data model

The data model is what makes SmartThings a platform rather than a list of integrations. Every protocol is mapped onto the same tree, and the app draws its UI from metadata attached to that tree.

![model](07_SmartThings_Platform_Atlas_diagrams/model.svg)

***The data model.** Solid arrows are containment with their limits (10 locations per user, 10 components per device, 20 capabilities per component). Dotted arrows are metadata links: the profile defines the structure and the presentation, selected by `vid` + `mnmn`, tells the app how to draw it.*

#### Ownership and grouping

- **Samsung Account** is mandatory. A user can own up to 10 locations.
- **Location**: one owner plus members, a country, timezone and temperature scale. Hubs, devices, rooms, modes, scenes and automations belong to the location, not to a user.
- **Room**: a subgroup of a location. Devices are assigned to at most one room.
- **Mode**: a user-defined location state (Home, Away, Night) that rules can read and set.

#### Device anatomy

- **Component**: a functional part of a device. Every device has `main`. A 3-gang switch has three components because a capability can appear only once per component. Limits: 10 components per device, 20 capabilities per component.
- **Capability**: a versioned schema of attributes and commands, standard (implicit `smartthings` namespace) or custom (`namespace.name`). Values outside the schema are rejected.
- **Device profile**: which components and capabilities a device has, plus metadata (`vid`, `mnmn`, `ocfDeviceType`).
- **Presentation**: how the app draws it. Identified by `vid` + `mnmn`, generated from a device configuration.

**A capability definition (custom capability, abridged)**

```json
{
  "id": "acmeco.fanSpeed",
  "version": 1,
  "status": "proposed",
  "attributes": {
    "speed": {
      "schema": {
        "type": "object",
        "properties": { "value": { "type": "integer", "minimum": 0, "maximum": 4 } },
        "required": ["value"]
      },
      "setter": "setSpeed"
    }
  },
  "commands": {
    "setSpeed": { "arguments": [ { "name": "speed", "schema": { "type": "integer", "minimum": 0, "maximum": 4 } } ] }
  }
}
```

**A device record, as returned by GET /v1/devices/{deviceId} (abridged)**

```json
{
  "deviceId": "6f5ea629-4c05-4a90-a244-cc129b0a80c3",
  "name": "Samsung-Washer",
  "label": "Laundry room washer",
  "manufacturerName": "Samsung Electronics",
  "presentationId": "DA-WM-WM-000001",
  "locationId": "…", "roomId": "…",
  "components": [
    { "id": "main", "capabilities": [
        { "id": "switch", "version": 1 },
        { "id": "washerOperatingState", "version": 1 },
        { "id": "powerConsumptionReport", "version": 1 } ] }
  ],
  "type": "OCF",
  "ocf": {
    "ocfDeviceType": "oic.d.washer",
    "specVersion": "core.1.1.0",
    "manufacturerName": "Samsung Electronics",
    "modelNumber": "…", "firmwareVersion": "…",
    "vendorId": "DA-WM-WM-000001",
    "lastSignupTime": "2026-05-12T08:31:22Z"
  }
}
```

The field names are from the public API; the values are illustrative. Notice that `presentationId` and `vendorId` carry the same value: the OCF `vid` on the device becomes the key that selects the app's UI for it. `Documented` `Inferred`

**A command and the event that confirms it**

```
POST /v1/devices/{deviceId}/commands
{ "commands": [ { "component": "main", "capability": "switch", "command": "on", "arguments": [] } ] }

200 OK
{ "results": [ { "id": "…", "status": "ACCEPTED" } ] }     ← queued, not executed

# later, delivered to subscribers as a DEVICE_EVENT
{ "eventId": "…", "locationId": "…", "deviceId": "…", "componentId": "main",
  "capability": "switch", "attribute": "switch", "value": "on",
  "valueType": "string", "stateChange": true, "subscriptionName": "switch_sub" }
```

## 06. Microservice catalog

This is every backend component for which public evidence exists, grouped by responsibility. "Name" is the public name when one exists and a descriptive name otherwise. More than 100 services existed by 2019, so this catalog is a map of responsibilities, not a complete list of deployables.

### Named components Samsung has disclosed

| Name | What it is | Runs where | Evidence |
|---|---|---|---|
| Hive | Core rule-evaluation library written in Rust. Parent services feed it device state and modes. | Embedded in Swarm and Drone | `Documented` |
| Swarm | Cloud host for Hive. Consumes the event pipeline, reads state with GET and sends commands with POST to the Device API. A small cluster runs hundreds of millions of rules a day. | Cloud | `Documented` |
| Drone | Hub host for Hive, shipped in hub firmware. Calls HubCore's Rust API (`sendDeviceCommand()`). | Hub | `Documented` |
| HubCore | Hub runtime, mostly Rust and C. Owns the radios and hosts the Lua driver sandbox. | Hub | `Documented` |
| Great Gate | MQTT gateway for direct-connected STDK devices. Validates device tokens and the device-to-location mapping. | Cloud edge | `Documented` |
| Device Identity | Validates device tokens for Great Gate (`POST /v2/identity/permission`). | Cloud | `Documented` |

### Edge and ingress

| Service | Responsibility | Known technology and data | Evidence |
|---|---|---|---|
| Public REST API | Routes `/v1/*` for devices, locations, rooms, modes, scenes, rules, subscriptions, capabilities, profiles, presentations, apps, schema, drivers, channels, history. Enforces OAuth scopes and rate limits. | `api.smartthings.com`; AWS API Gateway listed in postings; CloudFront CDN | `Documented` `Reported` |
| Event delivery (webhooks and SSE) | Delivers subscribed events to API Access Apps. Signs webhooks with HTTP Signatures; retries and eventually disables failing subscriptions. Serves `text/event-stream` for SSE subscriptions. | Public keys at `key.smartthings.com` | `Documented` |
| SmartApp invoker | Calls webhook or AWS Lambda SmartApps with lifecycle messages (PING, CONFIGURATION, INSTALL, UPDATE, EVENT, UNINSTALL, CONFIRMATION). | Invokes Lambda from AWS account 906037444270 | `Documented` |
| Schema gateway | Calls partner connectors (discovery, stateRefresh, command, grantCallbackAccess, integrationDeleted) and accepts their callbacks. | `c2c-{us,eu,ap}.smartthings.com`; Lambda invoker account 148790070172 in us-east-1, eu-west-1, ap-northeast-1 | `Documented` |
| Great Gate (MQTT broker) | Terminates TLS and MQTT for STDK devices; maps topics `/v1/deviceEvents/{id}` and `/v1/commands/{id}` to the platform. | deviceId↔locationId mapping in DynamoDB; token audience `mqtts://greatgate.smartthings.com` | `Documented` |
| OCF cloud endpoint | Terminates OCF CoAP-over-TCP sessions from Samsung appliances: account sign-up, session sign-in, token refresh, resource publish, command forwarding, observe. | Design not public; the OCF D2C spec defines what it must do (section 09) | `Documented` `Inferred` |
| Hub connection tier | Keeps the persistent hub links; forwards commands to hubs and receives hub events. | `usher.connect.smartthings.com`, region shards like `dc2-na04-useast2`; team named Hub Cloud Services | `Reported` |

### Identity and security

| Service | Responsibility | Known technology and data | Evidence |
|---|---|---|---|
| Samsung Account | User identity for every SmartThings user. | Samsung-wide service | `Documented` |
| SmartThings auth / OAuth server | Issues and refreshes OAuth tokens for API Access Apps (`/v1/oauth/authorize`, `/v1/oauth/token`); personal access tokens; scopes like `r:devices:*`. | Identity and auth data in Cassandra, replicated across three continents; refresh tokens stored with TTLs and time-window compaction | `Documented` `Reported` |
| Device Identity | Validates device-signed tokens (ED25519 JWT or CWT) for MQTT devices; WWST L3 devices use X.509 certificates from the Samsung IoT Device CA. | `/v2/identity/permission` | `Documented` |

### Device platform

| Service | Responsibility | Known technology and data | Evidence |
|---|---|---|---|
| Device Core | Device registry, last known state, device events; the APIs used to control, onboard, list and react to devices. About 250M requests per hour. | Java and Kotlin; Micronaut, Spring Boot, WebFlux; DynamoDB; Kafka | `Reported` |
| Components & Device Actions (CODA) | Core device and location cloud services; defining and interacting with device components and events. | Not public | `Reported` |
| Locations, rooms, modes | Location tree, membership, current mode. | `/v1/locations/*`; rooms rate-limited to 50 requests per hour | `Documented` |
| Capability service | Standard and custom capability definitions, versions, namespaces, i18n. | `/v1/capabilities/*` | `Documented` |
| Device profile service | Profiles, components, categories, metadata (`vid`, `mnmn`, `ocfDeviceType`); 100 profiles per user. | `/v1/deviceprofiles` | `Documented` |
| Presentation service | Generates device presentations from device configurations; serves dashboard, detail and automation views to the app. | `/v1/presentation`, `/v1/presentation/deviceconfig` | `Documented` |
| Health service | Device health (ONLINE, UNHEALTHY, OFFLINE) and hub health (CONNECTED, DISCONNECTED after 60 s). A disconnected hub marks all its devices offline. | `/devices/{id}/health`, `/installed-hubs/{id}/health` | `Documented` |
| Driver and channel distribution | Edge driver packages, channels, invitations, enrolling hubs, installing drivers on hubs, fingerprint matching. | `/v1/drivers`, `/v1/distchannels`, `/v1/hubdevices/{hubId}` | `Documented` |
| Virtual devices | Software-only devices created through the API. | `/v1/virtualdevices` | `Documented` |

### Events and automation

| Service | Responsibility | Known technology and data | Evidence |
|---|---|---|---|
| Event pipeline | Carries every device event to mobile devices, internal systems and external integrations. Keeps per-device order while processing in parallel. | Kafka (preferred), Kinesis, SQS/SNS; Project Reactor with reactive Kafka; Cassandra | `Documented` `Reported` |
| Rules engine (Swarm) | Cloud execution of rules created through the Rules API and app routines. | Rust (Hive) inside Swarm | `Documented` |
| Apps & Behaviors | Platform behind SmartApps, Rules and Automations: installed apps, configuration, subscriptions (40 per app), schedules (6 per app, Quartz cron). | Java, Kotlin, Groovy; Dropwizard and Ratpack; Rust for shared logic; Kinesis, SQS, SNS; DynamoDB, Aurora MySQL, Redis or Memcached; resilience4j, LaunchDarkly | `Reported` |
| Scenes | Manually run routines (no triggers); `POST /scenes/{id}/execute`. | `/v1/scenes` | `Documented` |
| Device history | Device activity feed limited to events matching the capability schema. | `/v1/history/devices`; store not public (likely time-windowed Cassandra) | `Documented` `Inferred` |
| Scheduler | Timer triggers for rules and SmartApp schedules. | Internal design not public | `Inferred` |
| Notifications and push | Pushes device state and alerts to phones. | Not public (FCM, APNs or a Samsung push service) | `Inferred` |

### Product services

| Service | Responsibility | Known technology and data | Evidence |
|---|---|---|---|
| Video and IoT platform | Camera services: WebRTC, live audio/video streaming, clip recording. | Kotlin, Scala, Python; EC2, Kubernetes, Lambda; DynamoDB, ElastiCache; Kafka, Kinesis, EventBridge | `Reported` |
| SmartThings Find | Locates offline Galaxy devices and tags: a device beacons after 30 minutes offline and opted-in Galaxy phones report its location. | Mobile-connected integration | `Documented` |
| SmartThings Home Monitor | Security arm states (Armed Away, Armed Stay, Disarmed). | Exposed only as `SECURITY_ARM_STATE` subscriptions | `Documented` |
| Energy | Energy usage from `powerMeter`, `energyMeter` and `powerConsumptionReport` capabilities. | No public service API | `Documented` |
| Certification and Console | Works with SmartThings certification, Test Suite, product registration, onboarding QR codes, analytics. | SmartThings Console (formerly Developer Workspace) | `Documented` |

## 07. OCF in depth

The Open Connectivity Foundation publishes an IoT framework: a resource model, a RESTful interaction model over CoAP, a security model, and a device-to-cloud model. It is also an international standard (ISO/IEC 30118). Samsung co-founded it in 2014 as the Open Interconnect Consortium, contributed heavily to IoTivity, and was first to certify TVs, fridges and air conditioners. Everything in this section is from the OCF 2.2.8 specifications (June 2025) and the IoTivity-Lite and plgd source code unless labelled otherwise. `Documented`

### 7.1 Roles and the resource model

- **Server**: a device that exposes resources. **Client**: anything that accesses them. **Intermediary**: both at once, such as a bridge or cloud proxy.
- **Platform**: the physical product. **Device**: a logical OCF entity on it, identified by `di` (equal to `doxm.deviceuuid`). A device also has a permanent `piid`; the platform has `pi`.
- **Resource**: a URI (`href`) with common properties `rt` (resource types), `if` (interfaces), `n`, `id`, plus its own properties.
- **Link**: a pointer to a resource with `anchor` (`ocf://<di>`), `href`, `rt`, `if`, `rel`, `p.bm` (bit 0 discoverable, bit 1 observable) and `eps` (endpoints such as `coaps://[fe80::…]:49152`).
- **Collection** (`oic.wk.col`): a resource whose value is a list of links; the batch interface fans requests out to every linked resource.

| Resource | Type | What it holds |
|---|---|---|
| `/oic/res` | `oic.wk.res` | Discovery: the list of links to every discoverable resource, including `/oic/d`, `/oic/p`, introspection and the security resources. Default interface `oic.if.ll`. |
| `/oic/d` | `oic.wk.d` + `oic.d.*` | Device: `n`, `di`, `icv` (spec version, e.g. `ocf.2.0.5`), `dmv` (data-model versions), `piid`, optional `sv`, `dmn`, `dmno`. |
| `/oic/p` | `oic.wk.p` | Platform: `pi`, `mnmn` (manufacturer, mandatory), `mnmo` (model), `mnfv` (firmware), `mnhw`, `mnos`, `mnpv`, `vid`, and others. |
| Introspection | `oic.wk.introspection` | Points to a CBOR-encoded OpenAPI 2.0 file describing every resource the device implements. URI not fixed; IoTivity-Lite uses `/oc/wk/introspection`. |
| Configuration | `oic.wk.con` | Optional device name, location and locale. URI not fixed; IoTivity uses `/oc/con`. |
| `/oic/mnt` | `oic.wk.mnt` | Maintenance: `fr` (factory reset) and `rb` (reboot). |
| `/oic/rd` | `oic.wk.rd` | Resource directory. Exists only on the cloud; a device on the local network must not expose it. |
| Application resources | `oic.r.*` | The device's actual function, e.g. `oic.r.switch.binary` with property `value` (boolean), interfaces `oic.if.a` and `oic.if.baseline`, observable. |

**GET /oic/res response from a smart plug (CBOR shown as JSON)**

```json
[
  { "anchor": "ocf://9b2b3c0e-5c2d-4b8e-a0a4-6c5f1d7e2f11",
    "href": "/oic/d", "rt": ["oic.wk.d", "oic.d.smartplug"], "if": ["oic.if.r", "oic.if.baseline"],
    "p": { "bm": 1 }, "eps": [ { "ep": "coaps://[fe80::b1d6]:49152" } ] },
  { "anchor": "ocf://9b2b3c0e-5c2d-4b8e-a0a4-6c5f1d7e2f11",
    "href": "/switch/0", "rt": ["oic.r.switch.binary"], "if": ["oic.if.a", "oic.if.baseline"],
    "p": { "bm": 3 }, "eps": [ { "ep": "coaps://[fe80::b1d6]:49152" }, { "ep": "coaps+tcp://[fe80::b1d6]:49153" } ] }
]
```

### 7.2 Interfaces and the interaction model

| Interface | Meaning |
|---|---|
| `oic.if.baseline` | All properties, including common ones. Mandatory on every resource. |
| `oic.if.ll` | Links list. |
| `oic.if.b` | Batch: fan out to linked resources and aggregate. |
| `oic.if.r` / `oic.if.rw` | Read-only / read-write. |
| `oic.if.a` | Actuator: retrieve, update, notify. |
| `oic.if.s` | Sensor: retrieve, notify. |
| `oic.if.create` | Create child resources in a collection. |

| OCF operation | CoAP |
|---|---|
| CREATE | `POST ?if=oic.if.create` |
| RETRIEVE | `GET` |
| UPDATE | `POST` (partial update) |
| DELETE | `DELETE` |
| NOTIFY | `GET` with Observe option (RFC 7641) |
| Payload | `application/vnd.ocf+cbor`, Content-Format 10000 |
| Versioning | CoAP options 2049 (accept version) and 2053 (content version) |

### 7.3 The transport stack

![stack](07_SmartThings_Platform_Atlas_diagrams/stack.svg)

***Three protocol stacks.** The messaging layer (highlighted) is where they differ most. Local OCF and cloud OCF share the resource model and CBOR payloads but swap UDP and DTLS for TCP and TLS. STDK devices skip OCF entirely and speak MQTT with SmartThings-defined topics.*

- **IPv6 is mandatory** as the common network layer. Devices join the All-OCF-Nodes groups `ff02::158`, `ff03::158` and `ff05::158` and listen on UDP 5683. The IPv4 address `224.0.1.187` comes from the CoAP RFC and is only an optional IPv4 build in IoTivity, not part of OCF 2.x.
- **Local**: CoAP over UDP, secured with DTLS. Secure endpoints are advertised per resource in `eps`; 5684 is typical, not mandated.
- **Cloud**: CoAP over TCP and TLS (RFC 8323) with ALPN. The side that opened the connection sends CoAP Ping (7.02); the peer answers Pong. Block-wise transfer (RFC 7959) is mandatory for clients.
- OCF 2.2.8 also defines a CRUDN mapping onto MQTT, but SmartThings' MQTT path (Great Gate) uses its own topic scheme, not the OCF one.

### 7.4 Security: secure virtual resources

OCF security is expressed as resources too. A device's ownership, credentials and access rules live in Secure Virtual Resources (SVRs) under `/oic/sec/`, read and written over DTLS by onboarding and provisioning tools.

| SVR | Purpose | Key properties |
|---|---|---|
| `/oic/sec/doxm` | Device ownership transfer | `oxms` (supported methods), `oxmsel` (selected), `sct`, `owned`, `deviceuuid`, `devowneruuid`, `rowneruuid` |
| `/oic/sec/pstat` | Provisioning state | `dos.s` (0 RESET, 1 RFOTM, 2 RFPRO, 3 RFNOP, 4 SRESET), `isop`, `cm`, `tm`, `om`, `sm` |
| `/oic/sec/cred` | Credentials | `credtype` (1 pair-wise PSK, 2 group, 8 certificate, 16 PIN…), `credusage` (`trustca`, `cert`, `mfgcert`, `mfgtrustca`…), `publicdata`, `privatedata` |
| `/oic/sec/acl2` | Access control | ACEs: `subject` (UUID, role, or `conntype` auth-crypt / anon-clear), `resources` (href or wildcard), `permission` bitmask C=1 R=2 U=4 D=8 N=16, `validity` |
| `/oic/sec/csr` | Certificate signing request | PKCS#10 CSR for certificate provisioning |
| `/oic/sec/roles` | Asserted role certificates | Same schema as cred |
| `/oic/sec/sp` | Security profile | `sp-baseline-v0` (mandatory), `sp-black-v0` (OCF-rooted certificates, AES-128, secure storage), `sp-blue-v0`, `sp-purple` |
| `/oic/sec/sdi` | Security domain | `uuid`, `name`, `priv` |

![states](07_SmartThings_Platform_Atlas_diagrams/states.svg)

***OCF device states** (`/oic/sec/pstat` `dos.s`). Only RFNOP is operational (`isop = true`). In RFOTM the device answers only ownership requests; if the onboarding connection drops before ownership completes it falls back to RESET.*

The tool that takes ownership is the **Onboarding Tool (OBT)**, which combines three services: **DOTS** (Device Ownership Transfer Service), **AMS** (Access Management Service, writes ACLs) and **CMS** (Credential Management Service, writes credentials). In a phone-based setup the phone app plays the OBT; whether the SmartThings app does exactly this for Samsung appliances is not publicly documented. `Inferred`

### 7.5 Ownership transfer methods and cipher suites

| Method (oxmsel) | How the owner proves itself | Mandatory cipher suite | Notes |
|---|---|---|---|
| 0 · Just Works | Nothing; anonymous key exchange | `TLS_ECDH_ANON_WITH_AES_128_CBC_SHA256` (0xFF00) | Open to man-in-the-middle; the spec assumes a "clean-room" network. 0xFF00 is a private code point, so stock TLS libraries need patching. |
| 1 · Random PIN | PIN shown by the device (display or label) and typed by the user | `TLS_ECDHE_PSK_WITH_AES_128_CBC_SHA256` | PSK = PBKDF2(PIN, deviceuuid, 1000 iterations). Hint `oic.sec.doxm.rdp:<uuid>`, identity `oic.sec.doxm.rdp`. |
| 2 · Manufacturer certificate | Device presents a certificate chain from its manufacturer | `TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8` on secp256r1 | The device does not authenticate the OBT (no CertificateRequest). |
| Post-onboarding PSK | Owner PSK derived during onboarding | `TLS_ECDHE_PSK_WITH_AES_128_CBC_SHA256` | Optional `TLS_PSK_WITH_AES_*_CCM` suites. |
| Certificates | Identity certificates provisioned by CMS | `TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8` | 256-bit and non-_8 CCM variants optional. |
| Device to OCF cloud | Device manufacturer certificate; cloud certificate validated against a provisioned trust anchor | `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` | Optional AES-256-GCM / CBC-SHA384 and an RSA suite. |

> **Why this matters in practice.** Constrained devices often ship with a narrow cipher list. If a firmware update changes the suites a device offers, and the server-side selection logic does not match, onboarding fails during the TLS handshake, before any application code or metric sees the request. Monitor handshake failures by device model, not only HTTP-level errors.

**An ACE granting the cloud read, update and observe on two resources**

```
POST /oic/sec/acl2
{ "aclist2": [
    { "aceid": 3,
      "subject": { "uuid": "<OCF cloud UUID, same as coapcloudconf.sid>" },
      "resources": [ { "href": "/switch/0" }, { "href": "/power/0" } ],
      "permission": 22 }          ← R(2) + U(4) + N(16)
  ],
  "rowneruuid": "<OBT UUID>" }
```

### 7.6 Device-to-cloud

The OCF Device-to-Cloud and Cloud Security specifications define how a device that is already onboarded locally registers with a cloud and stays reachable. A **Mediator** (typically the phone app, implemented as part of the OBT) authorises the device, provisions the cloud address, and leaves. After that the device keeps one long-lived TLS connection to the cloud, and every remote request flows through it.

| CoAPCloudConf (`oic.r.coapcloudconf`) |  |
|---|---|
| `cis` | Cloud URL, e.g. `coaps+tcp://…`. Empty string triggers deregistration. |
| `sid` | Cloud UUID, matched against the CN of the cloud certificate and used as the ACE subject. |
| `at` | Access token or OAuth authorization code. Write-only. |
| `apn` | Authorization provider name. |
| `cps` | Status: uninitialized → readytoregister → registering → registered, or failed. |
| `clec` | Last error: 1 cloud error, 2 connect failure, 3 token refresh failure. |

| Cloud resource | Device sends | Cloud returns |
|---|---|---|
| `/oic/sec/account` (sign-up) | `di`, `accesstoken`, `authprovider` | `accesstoken`, `refreshtoken`, `expiresin`, `uid` |
| `/oic/sec/session` (sign-in) | `uid`, `di`, `accesstoken`, `login` | `expiresin` |
| `/oic/sec/tokenrefresh` | `uid`, `di`, `refreshtoken` | new tokens |
| `/oic/rd` (publish) | `di`, `links`, `ttl` | links with `ins` |
| `DELETE /oic/sec/account` | token + `uid` or `di` | deregistered |

- Every published link must be observable; the minimum set is `/oic/d`, `/oic/p` and the device type's mandatory resources.
- For remote clients the directory rewrites each `href` as `/<di>/<href>` and points `eps` at the cloud, so identical paths on different devices stay unique. The cloud strips the prefix before forwarding.
- The device sees every forwarded request as coming from the cloud's UUID, so the cloud itself must stop one user from reaching another user's device. The spec leaves that mechanism to the implementation.
- A **Cloud Proxy** (`oic.d.cloudproxy`) lets devices without cloud support reach the cloud through a neighbour. **Wi-Fi Easy Setup** defines how a Mediator hands Wi-Fi credentials to a new device over soft-AP.

### 7.7 Bridging and Matter

An OCF Bridge (`oic.d.bridge`) exposes each non-OCF device behind it as a **Virtual OCF Device** (`oic.d.virtual`) with its own `di` and security resources, listed in `oic.r.vodlist`. Mapping specs exist for Zigbee, Z-Wave, EnOcean, oneM2M, AllJoyn, and since 2024 Matter, using "derived models". OCF and Matter remain separate standards that interoperate through bridging. SmartThings does not use OCF bridging for its hub devices; the hub runs native Zigbee, Z-Wave and Matter stacks with Edge drivers. `Documented` `Inferred`

### 7.8 Where OCF shows up inside SmartThings

The public device API has an `ocf` object whose fields line up one-to-one with OCF's `/oic/d` and `/oic/p` resources. That strongly suggests Samsung OCF devices register through an OCF device-to-cloud flow and the platform copies their identity resources into the device record. `Documented` fields, `Inferred` mapping.

| SmartThings `ocf` field | OCF source | Example |
|---|---|---|
| `ocfDeviceType` | `/oic/d` `rt` (`oic.d.*`) | `oic.d.washer`, `oic.d.tv`, `x.com.st.d.*` (vendor) |
| `name` | `/oic/d` `n` | Device name |
| `specVersion` | `/oic/d` `icv` | `core.1.1.0` |
| `verticalDomainSpecVersion` | `/oic/d` `dmv` | `res.1.1.0,sh.1.1.0` |
| `manufacturerName` | `/oic/p` `mnmn` | Samsung Electronics |
| `modelNumber`, `platformVersion`, `platformOS`, `hwVersion`, `firmwareVersion` | `/oic/p` `mnmo`, `mnpv`, `mnos`, `mnhw`, `mnfv` | Model and firmware strings |
| `vendorId` | `/oic/p` `vid` | Also the device's `presentationId` |
| `lastSignupTime` | Cloud sign-up (`/oic/sec/account`) | Timestamp of the last registration |

Other public traces: the STDK cloud sequence diagram labels the app's command step "POST commands to OCF connect"; the STDK BLE advertisement carries "OCF info" bits; Tizen documentation (Samsung Connect era) describes OCF resources being published to the cloud; and community reverse engineering of Samsung appliances found an IoTivity-derived stack using CoAP over DTLS locally and a CoAP-over-TCP codec. `Documented` `Reported`

## 08. End-to-end flows

Sequence diagrams for the flows an engineer is most likely to debug. Solid arrows are requests, dashed arrows are responses, shaded bands separate phases. Step numbers match the text below each diagram.

### 8.1 OCF discovery on the local network

![seq_discovery](07_SmartThings_Platform_Atlas_diagrams/seq_discovery.svg)

***Discovery.** One multicast request, unicast replies from every matching device, then targeted reads of identity and introspection.*

Unowned devices (state RFOTM) expose only `/oic/sec/doxm` and `/oic/sec/pstat` on unsecured endpoints, so an onboarding tool usually starts with multicast `GET /oic/sec/doxm?owned=FALSE` instead. `Documented`

### 8.2 OCF onboarding with Just Works

![seq_onboard](07_SmartThings_Platform_Atlas_diagrams/seq_onboard.svg)

***Just Works ownership transfer.** Ownership is established over an anonymous DTLS session, then the tool reconnects with the new owner PSK to provision access rules and move the device to normal operation.*

Order taken from IoTivity-Lite's onboarding tool; the specification fixes the states and resources, not every message. Random PIN differs only in steps 2 and 3: `oxmsel` is 1, the device shows a PIN, and the DTLS handshake uses a PSK derived from it. `Documented`

### 8.3 OCF cloud registration: provision, sign up, sign in, publish

![seq_cloud](07_SmartThings_Platform_Atlas_diagrams/seq_cloud.svg)

***Device-to-cloud registration.** The Mediator obtains a one-time token and writes it to the device with the cloud address; the device then signs up, signs in on its TLS connection and publishes its resources.*

This is the OCF-standard flow. In a SmartThings context the Mediator would be the SmartThings app and the authorization provider the Samsung Account; Samsung has not published its exact implementation. `Documented` spec, `Inferred` SmartThings mapping.

### 8.4 Remote command through an OCF cloud

![seq_remote](07_SmartThings_Platform_Atlas_diagrams/seq_remote.svg)

***Remote access.** The cloud makes every device path unique by prefixing it with the device ID, then forwards the request down the device's own connection. The device only ever sees the cloud as the requester.*

### 8.5 Direct-connected device onboarding (STDK over BLE, then MQTT)

![seq_stdk](07_SmartThings_Platform_Atlas_diagrams/seq_stdk.svg)

***Direct-connected onboarding.** The app hands Wi-Fi credentials and the broker URL to the device over an encrypted BLE session; the device then registers with Great Gate using a token signed by its own key. Step 7 is inferred from the `lookupId` exchange.*

The ED25519 key pair and serial number are generated at the factory (`stdk-keygen.py`) and registered in the SmartThings Console. SDK 2.0 removed soft-AP onboarding in favour of BLE. If Great Gate finds no device-to-location mapping on reconnect, the device must wipe its provisioning data and onboard again. `Documented`

### 8.6 Zigbee device pairing through an Edge driver

![seq_zigbee](07_SmartThings_Platform_Atlas_diagrams/seq_zigbee.svg)

***Hub-connected pairing.** The cloud picks the driver from the device's fingerprint; the driver on the hub then configures reporting and turns Zigbee attribute reports into capability events. Step 2 is inferred; the docs describe the scan from the app's side.*

Manufacturer-specific fingerprints always beat generic ones; among generic matches, the one matching more fields wins. Lifecycle order is fixed: `added` always triggers `init`, and `doConfigure` runs when the platform decides the device needs provisioning. `Documented`

### 8.7 Cloud-to-cloud: SmartThings Schema linking, discovery and command

![seq_schema](07_SmartThings_Platform_Atlas_diagrams/seq_schema.svg)

***Cloud-to-cloud.** Tokens flow both ways: SmartThings holds the partner's token to send requests, and the partner holds a SmartThings token to call back with state changes.*

Recommended partner latencies: discovery 4 s, state refresh 5 s, command 5 s; the app gives up on a command after 25 s. Discovery repeats about every 24 hours. SmartThings access tokens issued to the partner last 24 hours. `Documented`

### 8.8 A command from the app, routed by integration type

![seq_command](07_SmartThings_Platform_Atlas_diagrams/seq_command.svg)

***Command routing.** One API call, four possible delivery paths. The response returns before the device acts.*

The API answers `ACCEPTED` as soon as the command is queued. Execution is confirmed only by the state event that follows (flow 8.9). The internal router is not public; the four branches are what each integration path's documentation describes. `Documented` branches, `Inferred` router.

### 8.9 An event from a device, fanned out

![fanout](07_SmartThings_Platform_Atlas_diagrams/fanout.svg)

***Event fan-out.** Four sources, one validation step, one ordered stream, many consumers. Consumers must tolerate duplicates: webhook delivery retries until it gets a 200.*

If every device and service in a rule is hub-local, the hub's Drone evaluates it before the event reaches the cloud. That is the latency win Edge was built for. `Documented`

## 09. Low-level design

### 9.1 Command path

- **Asynchronous by contract.** `POST /devices/{id}/commands` returns `results[].status = ACCEPTED`. Clients must treat the following `DEVICE_EVENT` as the confirmation. This decouples the API's latency from a sleepy Zigbee device or a slow partner cloud. `Documented`
- **Validation before routing.** The command must match a capability on the named component and the capability's argument schema; up to 10 commands per request. `Documented`
- **Routing key** is the device's integration type and its executing location: a `hubId` and `driverId` for Edge devices, the device's MQTT session for STDK, the partner's connector for Schema, the device's cloud session for OCF. `Inferred`
- **Limits**: 12 commands per minute per device in the guardrails page (another page observes 120 per 60 s); Schema commands time out at 25 s in the app. `Documented`
- **Ordering**: commands and events for one device must stay in order end to end. The public engineering talk on reactive Kafka is specifically about "maintaining parallelism and ordering". The usual design is to key messages by device ID so each device's traffic lands on one partition and one consumer at a time. `Reported` `Inferred`

### 9.2 Event pipeline

- Every device event is validated against the capability schema (wrong values are rejected), applied to the last known state, and published to the pipeline. Events are at most 10 KiB; a device may send up to 50 state events per request. `Documented`
- Consumers include the cloud rules engine (Swarm), subscription delivery (webhooks and SSE), device history and app updates. `Documented` `Inferred` for history and push.
- Throughput is "thousands of records per second" per consumer in the 2024 talk, using Project Reactor with backpressure. `Reported`
- Webhook delivery retries on non-200 and eventually disables the subscription. Consumers should therefore be idempotent, deduplicating on `eventId`. `Documented` `Inferred`

### 9.3 Rules engine

![rules](07_SmartThings_Platform_Atlas_diagrams/rules.svg)

***One engine, two hosts.** Hive is the same Rust library in both places. The placement decision is what moves a rule's latency from a cloud round trip to a local call, and keeps it working when the internet is down.*

**A rule: turn on the porch light when the door opens (abridged)**

```
POST /v1/rules?locationId={locationId}
{ "name": "Porch light on door open",
  "actions": [ { "if": {
      "equals": {
        "left":  { "device": { "devices": ["{doorSensorId}"], "component": "main",
                               "capability": "contactSensor", "attribute": "contact" } },
        "right": { "string": "open" } },
      "then": [ { "command": { "devices": ["{porchLightId}"],
                  "commands": [ { "component": "main", "capability": "switch", "command": "on" } ] } } ] } } ] }
```

Operands can be devices, the location mode, constants or time references; conditions include `equals`, `greaterThan`, `between`, `changes` and `remains`; actions include `if`, `sleep`, `command` and `every`. With `trigger: Auto` (the default) the engine decides which operands trigger evaluation. Routines created in the app are a superset of the Rules API and do not appear in `GET /v1/rules`. `Documented`

### 9.4 Edge driver runtime on the hub

#### Package layout

```
my-driver/
├── config.yaml          name, packageKey, permissions (zigbee | zwave | matter | lan)
├── fingerprints.yaml    which devices this driver claims
├── search-parameters.yaml   mDNS / SSDP pre-scan (LAN only)
├── profiles/
│   └── switch.yaml      components → capabilities
└── src/
    └── init.lua         Driver(...):run()
```

#### Runtime rules

- Lua only, inside a second sandbox layer under HubCore; only Lua libraries.
- Single-threaded per driver, with coroutine-based non-blocking sockets (LuaSocket TCP, TLS, UDP, multicast).
- One driver can serve many device types; distributed through channels a hub enrols in.
- Live logs come straight from the hub: `smartthings edge:drivers:logcat`.

| Lifecycle event | When it fires | Typical work |
|---|---|---|
| `added` | First time a device is assigned to the driver | Set initial state; always followed by `init` |
| `init` | Every time the device object is created (boot, driver restart) | Register timers and handlers |
| `doConfigure` | Platform decides the device needs provisioning | Zigbee bind and reporting configuration; refresh |
| `driverSwitched` | Device moves to this driver | Set `provisioning_state` to PROVISIONED or NONFUNCTIONAL |
| `infoChanged` | Preferences or metadata changed | Compare with `old_st_store` and reconfigure |
| `removed` | Device deleted | Clean up |

```lua
local capabilities = require "st.capabilities"
local ZigbeeDriver = require "st.zigbee"
local defaults = require "st.zigbee.defaults"

local driver = ZigbeeDriver("my-zigbee-switch", {
  supported_capabilities = { capabilities.switch, capabilities.powerMeter },
  lifecycle_handlers = {
    doConfigure = function(drv, device) device:configure() end,   -- bind + ConfigureReporting
  },
})
defaults.register_for_default_handlers(driver, driver.supported_capabilities)
driver:run()
```

### 9.5 Great Gate and the MQTT device protocol

| Direction | Topic | Purpose |
|---|---|---|
| Device → cloud | `/v1/registrations` | First registration, using the serial number as MQTT username |
| Cloud → device | `/v1/registrations/notification/{serial}` | Registration result, including the assigned `deviceId` |
| Device → cloud | `/v1/deviceEvents/{deviceId}` | Capability attribute events |
| Cloud → device | `/v1/commands/{deviceId}` | Capability commands |
| Cloud → device | `/v1/notifications/{deviceId}` | Platform notifications (e.g. device deleted, preferences) |
| Device → cloud | `/v1/health` | Health ping |
| Device → cloud | `/v1/devices/create\|update\|get\|delete`, `/v1/devices/preferences/get`, `/v1/devices/updateStatus` | Device record management |

- Each topic has a `/cbor` variant; payloads are JSON or CBOR.
- TLS is server-authenticated only. The device authenticates at the MQTT layer: username is the serial number before registration and the `deviceId` after; password is a JWT or CWT signed with the device's ED25519 private key, audience `mqtts://greatgate.smartthings.com`.
- The SDK runs two MQTT clients: one for registration and one for normal traffic.
- Device states: INIT → ONBOARDING_READY → ONBOARDING_START → ONBOARDING_NEED_CONFIRM → ONBOARDED → CLOUD_CONNECTED, with CLOUD_DISCONNECTED on loss.
- The broker URL is handed to the device during onboarding and stored in non-volatile memory, not hard-coded, which lets the platform move devices between broker clusters.

`Documented` in the `st-device-sdk-c` repository.

### 9.6 What an OCF cloud gateway has to do

Samsung's OCF gateway is not public, but the OCF specification fixes its responsibilities, and plgd hub (the open-source, cloud-native implementation of the OCF Cloud specification) shows one way to build it. Use this as a reference design, not as a description of SmartThings. `Documented` for plgd.

![plgd](07_SmartThings_Platform_Atlas_diagrams/plgd.svg)

***A reference OCF cloud (plgd hub), not SmartThings.** Commands enter at the client gateway, become events in the resource-aggregate, travel over NATS to the coap-gateway that holds the device's connection, and come back as resource-changed events. Reads come from the resource-directory projection.*

1. **Hold one TLS connection per device.** Authenticate the device by manufacturer certificate; present a certificate whose CN carries the cloud UUID (`sid`). Answer CoAP Ping with Pong.
2. **Implement the cloud security resources.** Sign-up exchanges the one-time `at` (plgd treats it as an OAuth authorization code) for access and refresh tokens; sign-in binds the TCP connection to (`uid`, `di`); token refresh before `expiresin`.
3. **Run a resource directory.** Accept publishes with a TTL, assign `ins`, reject non-observable links, and answer remote discovery with only that user's devices.
4. **Observe what was published.** plgd observes every published resource right after publish, so the cloud always has current state without polling.
5. **Forward commands.** Strip the `/<di>` prefix and send the CoAP request down the device's connection; answer Service Unavailable if the device is offline.
6. **Separate commands and reads.** plgd uses CQRS: the resource-aggregate validates commands and appends events with optimistic concurrency; the resource-directory is an in-memory read model; NATS carries events between them.
7. **Guard against privilege escalation.** The device trusts the cloud's identity, so the cloud must enforce per-user ownership (plgd's identity-store) before forwarding anything.

### 9.7 Public REST API surface

| Area | Main paths (base `https://api.smartthings.com/v1`) |
|---|---|
| Devices | `GET /devices?capability=&locationId=&includeStatus=`, `GET\|PUT\|DELETE /devices/{id}`, `/devices/{id}/status`, `/devices/{id}/components/{c}/capabilities/{cap}/status`, `POST /devices/{id}/commands`, `POST /devices/{id}/events`, `/devices/{id}/health`, `/devices/{id}/preferences` |
| History | `GET /history/devices?locationId=&deviceId=&before=&after=` |
| Locations | `/locations`, `/locations/{id}/rooms`, `/locations/{id}/modes`, `/locations/{id}/modes/current` |
| Automation | `/rules?locationId=`, `POST /rules/execute/{id}`, `/scenes`, `POST /scenes/{id}/execute` |
| Apps | `/apps`, `/apps/{id}/oauth`, `/installedapps/{id}`, `/installedapps/{id}/subscriptions`, `/installedapps/{id}/schedules`, `/sse/subscriptions` |
| Device metadata | `/capabilities`, `/capabilities/namespaces`, `/deviceprofiles`, `/presentation`, `/presentation/deviceconfig` |
| Integrations | `/schema/apps`, `/drivers`, `/distchannels`, `/hubdevices/{hubId}`, `/virtualdevices` |

### 9.8 Authentication and authorization

| Mechanism | Used by | Details |
|---|---|---|
| Personal access token | Developers, CLI | From `account.smartthings.com/tokens`. Tokens created after 30 Dec 2024 expire in 24 hours. |
| OAuth 2.0 authorization code | API Access Apps | `/v1/oauth/authorize` → `/v1/oauth/token` (Basic client credentials). Access token 24 h; refresh token 30 days and single-use (rotates on every refresh). |
| Scopes | All API clients | `{r\|w\|x}:{resource}:{filter}`, e.g. `r:devices:*`, `x:devices:*` (execute commands), `w:locations:*`, `r:rules:*`, `r:security:locations:*:armstate`, `sse` |
| Webhook signatures | SmartThings → your webhook | HTTP Signatures over `(request-target) digest date`, RSA-SHA256; public key fetched from `key.smartthings.com{keyId}`, cached under 24 h. |
| Short-lived event token | SmartApp EVENT lifecycle | About 5 minutes, disposable. |
| Reciprocal tokens | Schema partners | SmartThings holds the partner's OAuth token; the partner obtains a SmartThings token through `grantCallbackAccess` to call back. |
| Device tokens | STDK devices | ED25519-signed JWT or CWT as the MQTT password; X.509 for certified L3 devices. |
| OCF cloud tokens | OCF devices | One-time `at` from the Mediator, then access and refresh tokens from sign-up. |

### 9.9 Limits and guardrails

| Resource | Limit |
|---|---|
| Device status, commands, created events | 12 requests per minute per device each; 10 commands and 50 events per request |
| Execution lifecycles | 20 per minute per installed app |
| Locations | 100 reads per minute; 20 updates per hour; 10 locations per user |
| Rooms | 50 requests per hour |
| Subscriptions | 40 per installed app; 40 creates per 15 minutes |
| Schedules | 6 per installed app |
| Rules | 100 per user; 50 per installed app |
| Device profiles | 100 per user |
| Components and capabilities | 10 components per device; 20 capabilities per component |
| Event size | 10 KiB |
| Errors | 429 for rate limits, 422 for guardrails; headers `X-RateLimit-Limit`, `-Remaining`, `-Reset` |

Two documentation pages disagree on some limits and on whether the reset header is in seconds or milliseconds. Test against the live API before depending on an exact number. `Documented`

## 10. Infrastructure and stack

| Layer | What is known | Evidence |
|---|---|---|
| Languages | Java, Kotlin, Groovy (legacy), Scala (Typelevel, Akka HTTP), Go (Cassandra and AWS libraries), Rust (rules engine, hub), Lua (Edge drivers), C (device SDK), JavaScript and TypeScript (SDKs) | `Documented` `Reported` |
| JVM frameworks | Grails (original monolith), Ratpack and Dropwizard (many open-source modules), Spring Boot and WebFlux, Micronaut (chosen for new services around 2019), Project Reactor | `Documented` `Reported` |
| Data stores | Cassandra (identity, event data, distributed state; LWT-based locks; time-window compaction), DynamoDB (device state, device↔location mapping, locks), Aurora MySQL with Liquibase, Redis and Memcached / ElastiCache | `Documented` `Reported` |
| Messaging | Kafka (reactive consumers, per-key ordering), Kinesis, SQS, SNS, EventBridge; RabbitMQ historically; MQTT at the device edge; Protocol Buffers internally | `Documented` `Reported` |
| Compute | AWS EC2 fleets managed with Ansible alongside EKS; Lambda; container images in ECR; Netflix-style cluster naming (frigga-go) | `Reported` |
| Regions | us-east-1 and us-east-2 (North America shards), eu-west-1, ap-northeast-2 (Seoul); regional Schema hosts c2c-us, c2c-eu, c2c-ap | `Reported` |
| Delivery | Terraform with Atlantis, AWS CDK, Spinnaker managed delivery, canary rollouts, CircleCI for open-source repos, GitOps | `Reported` |
| Observability | Datadog (metrics, in-process Cassandra reporter), Sumo Logic (logs), Zipkin and Brave (tracing, spans shipped through SQS), OpenTelemetry, Prometheus and Grafana | `Documented` `Reported` |
| Resilience | resilience4j circuit breakers, retries and bulkheads; LaunchDarkly feature flags; zero-downtime data-centre and database migrations; on-call rotations; moving execution to the hub | `Reported` |

Community incident threads tie SmartThings disruptions to AWS us-east-1 outages in June 2023 and October 2025, which suggests us-east-1 is a significant failure domain for North America. No official SmartThings postmortem has been published. `Reported` `Inferred`

## 11. Glossary

| Term | Meaning |
|---|---|
| ACE / ACL2 | Access Control Entry and the OCF resource (`/oic/sec/acl2`) that holds them: who (subject) may do what (CRUDN bitmask) on which resources. |
| AMS | Access Management Service: the OCF role that writes ACLs to a device. |
| anchor | The `ocf://<di>` URI in a link that names which device a resource belongs to. |
| API Access App | The 2026 name for SmartApp-style integrations: webhook, Lambda or API-only apps that use the REST API with OAuth. |
| at / apn / cis / sid | CoAPCloudConf properties: access token, auth provider name, cloud URL, cloud UUID. |
| Capability | A versioned schema of attributes (state) and commands (actions), e.g. `switch`. The unit of interoperability in SmartThings. |
| Capability presentation | How the app draws a capability on the dashboard, detail view and automation editor. |
| CBOR | Concise Binary Object Representation, the binary JSON-like encoding OCF uses (Content-Format 10000). |
| Channel | A distribution channel for Edge drivers; hubs enrol in channels to install drivers from them. |
| CMS | Credential Management Service: the OCF role that writes credentials and certificates. |
| CoAP | Constrained Application Protocol (RFC 7252): REST over UDP for small devices; RFC 8323 runs it over TCP and TLS. |
| CODA | Components & Device Actions, a SmartThings team that owns core device and location services. |
| Component | A functional part of a device (`main`, `outlet1`…); holds capabilities. |
| CRUDN | Create, Retrieve, Update, Delete, Notify: OCF's operations, mapped onto CoAP methods. |
| Device Core | The SmartThings team and services owning the device registry, last known state and device events. |
| Device profile | Defines a device's components, capabilities, categories and metadata. |
| di / piid / pi | OCF device ID, permanent immutable device ID, platform ID. |
| DOC | Device Onboarding Connection: the DTLS session used during ownership transfer. |
| DOTS | Device Ownership Transfer Service: the OCF role that takes ownership of a new device. |
| doxm / pstat | OCF security resources for ownership (`/oic/sec/doxm`) and provisioning state (`/oic/sec/pstat`). |
| Drone | The hub-side host of the Hive rules engine, in hub firmware. |
| DTH | Device Type Handler: the legacy Groovy device code that ran in a cloud sandbox until 2022. |
| DTLS | TLS for UDP; secures local CoAP. |
| Edge driver | A Lua package that runs on the hub and translates a protocol (Zigbee, Z-Wave, Matter, LAN) into capabilities. |
| ED25519 | The signature algorithm STDK devices use for their identity key. |
| Fingerprint | Rules in `fingerprints.yaml` that match a joining device to a driver and profile. |
| Great Gate | SmartThings' MQTT gateway for direct-connected devices. |
| Hive | SmartThings' rule-evaluation library in Rust, shared by cloud and hub. |
| HubCore | The hub's core runtime (Rust and C). |
| icv / dmv | OCF spec version and data-model versions reported in `/oic/d`. |
| Installed app | An instance of an app in a location, with its own configuration, tokens, subscriptions and schedules. |
| Interface (oic.if.*) | An OCF view of a resource that defines allowed operations and representation: baseline, ll, b, r, rw, a, s, create. |
| Introspection | An OCF resource pointing to a CBOR OpenAPI file that describes everything the device implements. |
| Just Works | OCF ownership transfer with anonymous key exchange; no user secret. |
| Location | A home or site: the top-level container for hubs, devices, rooms, modes and automations. |
| Mediator | In OCF cloud provisioning, the app that authorises the device and writes the cloud address to it. |
| mnmn / vid | Manufacturer name and vendor ID. In SmartThings the pair identifies a device presentation. |
| mnId / setupId | STDK onboarding identifiers: 4-character manufacturer ID and 3-digit setup ID, carried in the QR code and BLE advertisement. |
| Mode | A location state such as Home, Away or Night. |
| OBT | Onboarding Tool: combines DOTS, AMS and CMS. |
| Observe | CoAP extension (RFC 7641) for subscribing to a resource's changes; OCF's NOTIFY. |
| OCF | Open Connectivity Foundation and its IoT framework standard (ISO/IEC 30118). |
| OTM / oxmsel | Ownership Transfer Method and the property that selects it: 0 Just Works, 1 Random PIN, 2 manufacturer certificate. |
| PAT | Personal access token for the SmartThings API. |
| Presentation | Device-level UI definition generated from a device configuration; identified by `vid` + `mnmn`. |
| RD | Resource Directory (`/oic/rd`): the cloud's registry of published device resources. |
| RESET / RFOTM / RFPRO / RFNOP / SRESET | OCF device security states: factory, ready for ownership transfer, ready for provisioning, normal operation, soft reset. |
| Rule | An automation created through the Rules API; runs on the hub when every participant is local. |
| Routine | The app's name for automations: automatic routines are rules, manual routines are scenes. |
| Scene | A set of device commands with no trigger, executed on demand. |
| Schema (ST Schema) | The JSON protocol for cloud-to-cloud integrations: discovery, state refresh, command, callbacks. |
| Shard | A regional slice of the classic platform (e.g. NA04 in us-east-2); still visible in hostnames. |
| SmartApp | Legacy name for apps that subscribe to events and control devices; see API Access App. |
| SSE | Server-Sent Events: a streaming alternative to webhooks for receiving events. |
| STDK | SmartThings Device SDK in C for direct-connected Wi-Fi devices. |
| STHM | SmartThings Home Monitor, the built-in security service. |
| SVR | Secure Virtual Resource: OCF security state exposed as resources under `/oic/sec/`. |
| Swarm | The cloud host of the Hive rules engine. |
| Thread Border Router | Routes between a Thread mesh and IP networks; built into recent hubs, the Station, TVs and fridges. |
| VOD | Virtual OCF Device: a non-OCF device exposed through an OCF bridge. |
| WWST | Works with SmartThings: the certification program. |

## 12. Gaps and sources

### Not publicly documented

- Internal names and boundaries of individual services beyond Hive, Swarm, Drone, HubCore, Great Gate and Device Identity.
- The hub-to-cloud wire protocol and the design of the connection tier.
- The design of SmartThings' OCF cloud gateway, and how OCF resources map to capabilities internally.
- How the Samsung Connect, ARTIK and SmartThings backends were merged in 2017–2018.
- The push and notification service, the history store and the scheduler.
- Kafka topology (self-managed or MSK), Cassandra cluster sizes, cell or shard design after 2018, availability targets.
- Any official AWS region list, architecture case study or incident postmortem.

If you work on the platform, these are the places to annotate this guide with internal knowledge, keeping internal details out of anything you share outside Samsung.

### Sources

1. [OCF Core Specification 2.2.8](https://openconnectivity.org/specs/OCF_Core_Specification.pdf)
2. [OCF Security Specification 2.2.8](https://openconnectivity.org/specs/OCF_Security_Specification.pdf)
3. [OCF Device to Cloud Services Specification](https://openconnectivity.org/specs/OCF_Device_To_Cloud_Services_Specification.pdf)
4. [OCF Cloud Security Specification](https://openconnectivity.org/specs/OCF_Cloud_Security_Specification.pdf)
5. [OCF Bridging Specification](https://openconnectivity.org/specs/OCF_Bridging_Specification.pdf)
6. [OCF Device Specification](https://openconnectivity.org/specs/OCF_Device_Specification.pdf)
7. [OCF Resource Type Specification](https://openconnectivity.org/specs/OCF_Resource_Type_Specification.pdf)
8. [OCF Wi-Fi Easy Setup Specification](https://openconnectivity.org/specs/OCF_Wi-Fi_Easy_Setup_Specification.pdf)
9. [IoTivity-Lite source](https://github.com/iotivity/iotivity-lite)
10. [plgd hub source](https://github.com/plgd-dev/hub) and [component overview](https://docs.plgd.dev/docs/architecture/component-overview/)
11. [OCF–Matter bridge announcement (2024)](https://openconnectivity.org/?p=13392)
12. [Architecture of SmartThings](https://developer.smartthings.com/docs/getting-started/architecture-of-smartthings)
13. [Device basics](https://developer.smartthings.com/docs/devices/device-basics)
14. [Device profiles](https://developer.smartthings.com/docs/devices/device-profiles)
15. [Capabilities](https://developer.smartthings.com/docs/devices/capabilities/)
16. [Device presentations](https://developer.smartthings.com/docs/devices/configurations-and-presentations/device-presentations)
17. [Device health](https://developer.smartthings.com/docs/devices/health)
18. [Rate limits and guardrails](https://developer.smartthings.com/docs/getting-started/rate-limits)
19. [OAuth](https://developer.smartthings.com/docs/service-integrations/oauth) and [token management](https://developer.smartthings.com/docs/service-integrations/token-management)
20. [Webhook events](https://developer.smartthings.com/docs/service-integrations/webhook-events)
21. [Subscriptions](https://developer.smartthings.com/docs/service-integrations/subscribe-to-events) and [SSE](https://developer.smartthings.com/docs/service-integrations/sse-subscriptions)
22. [Control devices](https://developer.smartthings.com/docs/service-integrations/control-devices)
23. [Edge architecture](https://developer.smartthings.com/docs/devices/hub-connected/edge-architecture)
24. [Driver components and structure](https://developer.smartthings.com/docs/devices/hub-connected/driver-components-and-structure)
25. [Edge driver reference](https://developer.smartthings.com/docs/edge-device-drivers/driver.html)
26. [Direct-connected security requirements](https://developer.smartthings.com/docs/devices/direct-connected/security-requirements)
27. [Schema interaction types](https://developer.smartthings.com/docs/devices/cloud-connected/interaction-types)
28. [Rules API](https://developer.smartthings.com/docs/automations/rules)
29. [Developer release notes](https://developer.smartthings.com/docs/release-notes)
30. [st-device-sdk-c](https://github.com/SmartThingsCommunity/st-device-sdk-c) (cloud sequence, BLE onboarding, topic definitions)
31. [SmartThingsEdgeDrivers](https://github.com/SmartThingsCommunity/SmartThingsEdgeDrivers)
32. [smartthings-core-sdk](https://github.com/SmartThingsCommunity/smartthings-core-sdk)
33. [smartapp-sdk-nodejs](https://github.com/SmartThingsCommunity/smartapp-sdk-nodejs)
34. [SmartThingsOSS open-source libraries](https://github.com/SmartThingsOSS)
35. [Accelerating home automation with Rule Engine](https://developer.samsung.com/smartthings/blog/en-us/2021/10/21/accelerating-home-automation-at-smartthings-with-rule-engine)
36. [Why we chose Lua for Edge drivers](https://developer.samsung.com/smartthings/blog/en/2021/09/15/why-we-chose-lua-for-smartthings-edge-drivers)
37. [Samsung to acquire SmartThings (2014)](https://news.samsung.com/global/samsung-to-acquire-smartthings-leading-open-platform-for-the-internet-of-things)
38. [SmartThings Cloud (2017)](https://news.samsung.com/global/samsungs-smartthings-cloud-bringing-the-iot-dream-to-life)
39. [Samsung OCF certification at IFA 2017](https://news.samsung.com/global/samsung-showcases-new-iot-services-for-smart-home-at-ifa-2017)
40. [Thread network unification (2025)](https://blog.smartthings.com/smartthings-updates/samsung-smartthings-introduces-two-way-thread-network-unification/)
41. [The end of Groovy](https://community.smartthings.com/t/the-end-of-groovy-has-arrived/246280)
42. [Platform updates (2020)](https://community.smartthings.com/t/updates-to-the-smartthings-platform/200513)
43. [O'Reilly Software Architecture 2019 talk abstract](https://conferences.oreilly.com/software-architecture/sa-ca-2019/public/schedule/detail/74553)
44. [Planet Cassandra: SmartThings](https://planetcassandra.org/usecases/smartthings/263)
45. [Reactive Kafka ordering talk (2024)](https://www.meetup.com/twincities-apache-kafka/events/300621823/)
46. [Device Core job posting](https://freehire.me/jobs/software-engineer-devices-smartthings-j7b2hr6a)
47. [Apps & Behaviors job posting](https://freehire.me/jobs/senior-software-engineer-apps-behaviors-smartthings-c5ey5wsk)
48. [SmartThings 430M users](https://www.sammobile.com/news/smartthings-now-boasts-430-million-users-across-the-globe/)
49. [smartthings-local (appliance protocol reverse engineering)](https://pypi.org/project/smartthings-local/0.1.15/)

*Compiled from public sources on 30 October 2026. Specifications and APIs change; check the linked source before relying on a specific value.*
