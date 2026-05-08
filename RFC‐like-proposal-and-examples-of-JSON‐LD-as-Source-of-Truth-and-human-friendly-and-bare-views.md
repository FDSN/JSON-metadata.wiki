# Internal Draft: JSON-LD Views for FDSN Station Metadata

**Status:** Internal working draft  
**Intended audience:** FDSN metadata working group  
**Scope:** Station metadata up to `Network`, `Station`, `Channel`, and interval-aware `ChannelEpoch`; full `Response` metadata is intentionally out of scope for this draft.

---

## 1. Abstract

This document proposes a JSON-LD representation for FDSN station metadata derived from current StationXML metadata and aligned with the FDSN Source Identifier convention used by miniSEED 3.

The central idea is to define a canonical JSON-LD flat graph as the source of truth and derive multiple delivery views from that graph.

The proposed representation supports partial responses at different information levels, including `network`, `station`, and `channel`. At the channel level, time-dependent metadata is represented through interval-aware `ChannelEpoch` nodes. This avoids assigning conflicting properties to the same stable channel identifier when the same channel exists across multiple StationXML epochs.

A `ChannelEpoch` MAY link to an optional `ResponseSummary`, providing a compact description of instrumentation and instrument sensitivity without exposing the full response model.

Full response metadata is intentionally treated as a separate concern. Future profiles MAY either represent responses as graph resources similar to channels or expose them through identifiers that point to versioned web resources, so that clients can retrieve complete response information only when needed.

The proposal also defines traceable and bare exchange profiles, allowing implementations to choose between provenance-preserving metadata exchange and lightweight high-throughput processing.

The proposal presented here is not intended as a definitive specification. Rather, it is a structured working draft meant to make the design assumptions explicit, support technical discussion, and guide subsequent review and refinement.

---

## 2. Motivation

Station metadata is consumed by different audiences and systems.

Some users need lightweight JSON that is easy to inspect, debug, and exchange through APIs. Other workflows require stable identifiers, explicit semantics, provenance, integrity checks, and compatibility with FAIR-oriented linked-data infrastructure.

A single nested JSON structure cannot satisfy all these needs equally well. Deeply nested structures can appear intuitive for simple examples but become less readable and less robust when:

- only partial metadata is requested;
- large station collections are exchanged;
- a station exists across multiple epochs or networks;
- the same channel identifier exists across multiple StationXML epochs;
- different streams require independent identification;
- provenance and integrity need to be recorded;
- future concepts, such as virtual networks, are added.

This proposal separates the canonical semantic representation from the delivery format.

---

## 3. Design Principle

The main design principle is:

```text
One canonical semantic model, multiple derived views.
```

The canonical representation is:

```text
JSON-LD flat @graph
```

Derived representations MAY include:

```text
machine-jsonld-flat
machine-jsonld-bare
human-flat-grouped
human-tree-optional
machine-json-bare
```

The graph carries the formal meaning. Human-readable or high-performance views are projections of the graph.

---

## 4. Simplification Principle

This profile avoids redundant fields when the same information is already encoded in the node identifier.

Therefore:

```text
sourceId      is absorbed by @id
networkCode   is derived from @id
stationCode   is derived from @id
channelCode   is derived from @id
locationCode  is derived from @id
```

For example:

```text
FDSN:IV
  identifies network IV

FDSN:IV_ACER
  identifies station ACER within network IV

FDSN:IV_ACER__B_H_E
  identifies channel BHE with empty location code for station ACER in network IV
```

This reduces payload size and avoids inconsistencies between duplicate fields.

The profile uses compact property names for physical quantities.

The measurement units are part of the profile definition:

```text
elevation   is expressed in meters
sampleRate  is expressed in hertz
depth       is expressed in meters
azimuth     is expressed in degrees
dip         is expressed in degrees
```

---

## 5. Terminology

The keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are used in their common RFC-style normative sense.

### 5.1 Network

A `Network` corresponds to a StationXML `Network` and to an FDSN network code.

A Network node MUST have a stable identifier of the form:

```text
FDSN:<network>
```

Example:

```text
FDSN:IV
```

The network code SHOULD be derived from `@id` and SHOULD NOT be repeated as a separate field in the canonical JSON-LD profile.

### 5.2 Station

A `Station` corresponds to a StationXML `Station` scoped by a network.

A Station node MUST have a stable identifier of the form:

```text
FDSN:<network>_<station>
```

Example:

```text
FDSN:IV_ACER
```

The station code SHOULD be derived from `@id` and SHOULD NOT be repeated as a separate field in the canonical JSON-LD profile.

### 5.3 Channel

A `Channel` identifies a stable FDSN Source Identifier / miniSEED 3 source identifier.

A Channel node MUST have a stable identifier of the form:

```text
FDSN:<network>_<station>_<location>_<band>_<source>_<subsource>
```

Example with non-empty location code:

```text
FDSN:IV_ACER_00_H_H_Z
```

Example with empty location code:

```text
FDSN:MN_AQU__H_H_Z
```

The double underscore is intentional and represents an empty `locationCode`.

The full channel identifier is the authoritative source identifier for the channel. A separate `sourceId` property SHOULD NOT be repeated in the canonical profile.

### 5.4 ChannelEpoch

A `ChannelEpoch` describes interval-dependent metadata for a stable `Channel`.

A ChannelEpoch node SHOULD have an identifier derived from the stable channel identifier and the validity interval:

```text
FDSN:<network>_<station>_<location>_<band>_<source>_<subsource>/interval/<start>-<end>
```

For open intervals, the end component MAY be omitted:

```text
FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z
```

A `ChannelEpoch` MUST link to the stable channel using `describesChannel`.

### 5.5 ResponseSummary

A `ResponseSummary` is an optional compact summary of selected StationXML fields commonly exposed at channel level, especially:

```text
Sensor/Description
DataLogger/Description
Response/InstrumentSensitivity
```

`ResponseSummary` is not a full response representation.

A `ChannelEpoch` MAY link to a `ResponseSummary` using `hasResponseSummary`.

### 5.6 stationName

The property `stationName` is mapped from the StationXML path:

```text
Station/Site/Name
```

Although the value is stored under `Site/Name` in StationXML, this profile interprets it as the operational station name.

---

## 6. Information Levels

The service MAY support multiple levels of response detail.

### 6.1 network

Includes only `Network` nodes.

### 6.2 station

Includes `Station` nodes and MAY include their related `Network` nodes.

A station-only response MAY omit the referenced Network node, provided that `@id` preserves network identity.

### 6.3 channel

Includes `Channel` and `ChannelEpoch` nodes and MAY include their related `Station` and `Network` nodes.

The `channel` level MUST NOT require inclusion of full instrument response metadata.

A `ChannelEpoch` MAY include a `ResponseSummary` node when compact sensitivity information is useful.

### 6.4 response

Reserved for a future extension. This draft does not define complete Response nodes.

---

## 7. Delivery Profiles

### 7.1 machine-jsonld-flat

This is the recommended canonical exchange profile.

It MUST include:

- `@context`;
- `@graph`;
- stable `@id` values;
- explicit `@type` values;
- explicit relationships where they are not recoverable from the identifier or where graph traversal is required;
- at least minimal document provenance unless explicitly disabled.

It SHOULD avoid redundant fields already encoded in `@id`.

### 7.2 machine-jsonld-bare

This profile preserves JSON-LD structure but omits document-level provenance and integrity metadata.

It SHOULD be used only in trusted, high-throughput, or temporary processing contexts.

The client is responsible for tracking provenance, freshness, and integrity.

### 7.3 human-flat-grouped

This is the recommended human-readable profile.

It is generated from the JSON-LD graph by grouping nodes into sections such as:

```text
networks
stations
channels
```

It SHOULD preserve stable identifiers and selected human-facing properties.

It SHOULD NOT repeat fields that can be directly derived from the node identifier.

For example, in a channel identifier such as:

```text
FDSN:IV_ACER_00_H_H_Z
```

the following values are already encoded:

```text
network   = IV
station   = ACER
location  = 00
channel   = HHZ
band      = H
source    = H
subsource = Z
```

Such values MAY still be derived client-side for display, filtering, indexing, or table rendering.

### 7.4 human-tree-optional

This profile MAY be used for UI rendering or small examples.

It MUST NOT be treated as the canonical representation.

### 7.5 machine-json-bare

This profile MAY be used for high-performance multi-node processing.

It is not necessarily JSON-LD. It is a compact JSON projection generated from the graph.

It is intended for performance-oriented exchange, not for archival, citation, certification, or reproducibility-sensitive use cases.

---

## 8. JSON-LD Context Template

The following context is the internal context template and SHOULD be externalized when the proposal becomes a public profile.

In simple terms, externalizing the context means that the JSON-LD `@context` should not be copied in full into every response. Instead, it should be published once as a stable web resource, for example:

```json
"@context": "https://example.org/fdsn/context/station-metadata.jsonld"
```

Clients can then resolve that URL to obtain the shared vocabulary definitions. This keeps responses smaller, avoids inconsistencies between documents, and allows the context to be reviewed, cited, cached, and maintained as a common profile artifact.

```json
{
  "@version": 1.1,

  "fdsn": "https://example.org/fdsn/terms#",
  "FDSN": "https://example.org/fdsn/source/",
  "meta": "https://example.org/fdsn/metadata/",
  "source": "https://example.org/fdsn/source-document/",

  "schema": "https://schema.org/",
  "wgs": "http://www.w3.org/2003/01/geo/wgs84_pos#",
  "xsd": "http://www.w3.org/2001/XMLSchema#",
  "dcterms": "http://purl.org/dc/terms/",
  "prov": "http://www.w3.org/ns/prov#",

  "StationMetadataDocument": "fdsn:StationMetadataDocument",
  "AuthoritativeMetadataSource": "fdsn:AuthoritativeMetadataSource",

  "Network": "fdsn:Network",
  "Station": "fdsn:Station",
  "Channel": "fdsn:Channel",
  "ChannelEpoch": "fdsn:ChannelEpoch",
  "ResponseSummary": "fdsn:ResponseSummary",

  "identifier": "dcterms:identifier",
  "identifiers": "dcterms:identifier",
  "profile": "fdsn:profile",
  "contentLevel": "fdsn:contentLevel",

  "authoritativeSource": {
    "@id": "fdsn:authoritativeSource",
    "@type": "@id"
  },

  "provider": "fdsn:provider",
  "service": "fdsn:service",
  "sourceFormat": "fdsn:sourceFormat",
  "sourceFormatVersion": "fdsn:sourceFormatVersion",

  "generatedAt": {
    "@id": "prov:generatedAtTime",
    "@type": "xsd:dateTime"
  },
  "retrievedAt": {
    "@id": "fdsn:retrievedAt",
    "@type": "xsd:dateTime"
  },
  "contentHash": "fdsn:contentHash",

  "description": "dcterms:description",
  "stationName": "fdsn:stationName",

  "restrictedStatus": "fdsn:restrictedStatus",
  "alternateCode": "fdsn:alternateCode",
  "historicalCode": "fdsn:historicalCode",
  "comments": "fdsn:comments",
  "operators": "fdsn:operators",
  "dataAvailability": "fdsn:dataAvailability",
  "totalStations": {
    "@id": "fdsn:totalStations",
    "@type": "xsd:integer"
  },
  "selectedStations": {
    "@id": "fdsn:selectedStations",
    "@type": "xsd:integer"
  },
  "totalChannels": {
    "@id": "fdsn:totalChannels",
    "@type": "xsd:integer"
  },
  "selectedChannels": {
    "@id": "fdsn:selectedChannels",
    "@type": "xsd:integer"
  },
  "creationDate": {
    "@id": "fdsn:creationDate",
    "@type": "xsd:dateTime"
  },

  "lat": {
    "@id": "wgs:lat",
    "@type": "xsd:decimal"
  },
  "lon": {
    "@id": "wgs:long",
    "@type": "xsd:decimal"
  },
  "elevation": {
    "@id": "fdsn:elevation",
    "@type": "xsd:decimal"
  },
  "depth": {
    "@id": "fdsn:depth",
    "@type": "xsd:decimal"
  },
  "azimuth": {
    "@id": "fdsn:azimuth",
    "@type": "xsd:decimal"
  },
  "dip": {
    "@id": "fdsn:dip",
    "@type": "xsd:decimal"
  },
  "sampleRate": {
    "@id": "fdsn:sampleRate",
    "@type": "xsd:decimal"
  },

  "sensorDescription": "fdsn:sensorDescription",
  "dataLoggerDescription": "fdsn:dataLoggerDescription",
  "instrumentSensitivity": {
    "@id": "fdsn:instrumentSensitivity",
    "@type": "xsd:decimal"
  },
  "instrumentSensitivityFrequency": {
    "@id": "fdsn:instrumentSensitivityFrequency",
    "@type": "xsd:decimal"
  },
  "inputUnits": "fdsn:inputUnits",
  "outputUnits": "fdsn:outputUnits",

  "startDate": {
    "@id": "fdsn:startDate",
    "@type": "xsd:dateTime"
  },
  "endDate": {
    "@id": "fdsn:endDate",
    "@type": "xsd:dateTime"
  },

  "memberOfNetwork": {
    "@id": "fdsn:memberOfNetwork",
    "@type": "@id"
  },
  "memberOfStation": {
    "@id": "fdsn:memberOfStation",
    "@type": "@id"
  },
  "describesChannel": {
    "@id": "fdsn:describesChannel",
    "@type": "@id"
  },
  "hasResponseSummary": {
    "@id": "fdsn:hasResponseSummary",
    "@type": "@id"
  },
  "hasResponse": {
    "@id": "fdsn:hasResponse",
    "@type": "@id"
  },
  "responseReference": {
    "@id": "fdsn:responseReference",
    "@type": "@id"
  }
}
```

---

## 9. Mapping from StationXML

This section defines the compact mapping from StationXML to the JSON-LD flat graph.

The mapping follows two principles:

```text
1. Values encoded in @id SHOULD NOT be repeated as ordinary properties.
2. StationXML information that is not encoded in @id MAY be preserved as explicit JSON-LD properties.
```

In particular, StationXML codes and FDSN source identifiers are primarily used to construct or validate `@id`.

---

### 9.1 Network

A StationXML `Network` element represents the network container. In the JSON-LD flat graph it becomes a `Network` node.

StationXML requires the `code` attribute for `Network`. In this profile, that code is encoded in `@id` and is not repeated as a separate property.

StationXML:

```xml
<Network
    code="IV"
    startDate="1988-01-01T00:00:00Z"
    restrictedStatus="open">
  <Description>Italian Seismic Network</Description>
  <Identifier type="DOI">10.xxxx/example</Identifier>
  <TotalNumberStations>549</TotalNumberStations>
  <SelectedNumberStations>549</SelectedNumberStations>
</Network>
```

JSON-LD:

```json
{
  "@id": "FDSN:IV",
  "@type": "Network",
  "description": "Italian Seismic Network",
  "restrictedStatus": "open",
  "startDate": "1988-01-01T00:00:00Z",
  "identifiers": [
    {
      "type": "DOI",
      "value": "10.xxxx/example"
    }
  ],
  "totalStations": 549,
  "selectedStations": 549
}
```

#### 9.1.1 Network identity

The following StationXML fields contribute to identity:

```text
Network/@code
Network/@sourceID
```

Mapping rule:

```text
Network/@code
  -> @id = FDSN:<network>
```

Example:

```text
Network/@code = IV
  -> @id = FDSN:IV
```

`Network/@sourceID`, when present and equivalent to the FDSN source identifier, SHOULD be used to validate `@id` and SHOULD NOT be repeated.

If `Network/@sourceID` contains a non-equivalent external URI that must be preserved, it MAY be represented as an additional identifier rather than as `sourceId`.

#### 9.1.2 Network temporal validity

StationXML fields:

```text
Network/@startDate
Network/@endDate
```

JSON-LD fields:

```text
startDate
endDate
```

An active network SHOULD omit `endDate`. A distant future `endDate` SHOULD NOT be used to mean active.

#### 9.1.3 Network status and alternate codes

StationXML fields:

```text
Network/@restrictedStatus
Network/@alternateCode
Network/@historicalCode
```

JSON-LD fields:

```text
restrictedStatus
alternateCode
historicalCode
```

`restrictedStatus` SHOULD use the StationXML values:

```text
open
closed
partial
```

#### 9.1.4 Network description

StationXML field:

```text
Network/Description
```

JSON-LD field:

```text
description
```

The `description` field may contain the official network name or other descriptive information.

#### 9.1.5 Network identifiers

StationXML field:

```text
Network/Identifier
```

A StationXML `Identifier` may include an optional `type` attribute, for example `DOI`.

JSON-LD field:

```text
identifiers
```

#### 9.1.6 Network comments

StationXML field:

```text
Network/Comment
```

JSON-LD field:

```text
comments
```

Comments MAY be preserved when they contain operationally relevant information. A compact representation is sufficient in this profile.

#### 9.1.7 Network operators

StationXML field:

```text
Network/Operator
```

JSON-LD field:

```text
operators
```

Operator information MAY be preserved as a compact array. This profile does not require full contact modeling.

#### 9.1.8 Network data availability

StationXML field:

```text
Network/DataAvailability
```

JSON-LD field:

```text
dataAvailability
```

Data availability is request-dependent and may be transient. It MAY be included when useful for clients, but it SHOULD NOT be used as the primary definition of the network itself.

#### 9.1.9 Network station counts

StationXML fields:

```text
Network/TotalNumberStations
Network/SelectedNumberStations
```

JSON-LD fields:

```text
totalStations
selectedStations
```

`totalStations` describes the total number of stations in the network. `selectedStations` describes the number of stations selected by the request that generated the document.

#### 9.1.10 Network station membership

StationXML nests `Station` elements inside `Network`.

In the JSON-LD flat graph, stations SHOULD NOT be nested inside the Network node. Each station is represented as an independent node and linked to the network when explicit graph traversal is needed.

---

### 9.2 Station

A StationXML `Station` element becomes a `Station` node.

The StationXML station code is encoded in `@id` and SHOULD NOT be repeated as a separate property.

StationXML:

```xml
<Station code="ACER" startDate="2007-07-05T12:00:00Z">
  <Latitude>40.7867</Latitude>
  <Longitude>15.9427</Longitude>
  <Elevation>690.0</Elevation>
  <Site>
    <Name>Acerenza</Name>
  </Site>
</Station>
```

JSON-LD:

```json
{
  "@id": "FDSN:IV_ACER",
  "@type": "Station",
  "stationName": "Acerenza",
  "memberOfNetwork": "FDSN:IV",
  "lat": 40.7867,
  "lon": 15.9427,
  "elevation": 690.0,
  "startDate": "2007-07-05T12:00:00Z"
}
```

Mapping rule:

```text
StationXML Station/Site/Name
  -> stationName
```

---

### 9.3 Channel and ChannelEpoch

A StationXML `Channel` element contributes to two possible graph nodes:

```text
Channel
  stable source identifier for the stream

ChannelEpoch
  interval-dependent metadata for a channel epoch
```

The channel source identifier is encoded in the `Channel` `@id`. The following values are derived from `@id` and SHOULD NOT be repeated in the canonical JSON-LD profile:

```text
network
station
location
channel
band
source
subsource
```

StationXML:

```xml
<Channel code="HHZ" locationCode="" startDate="2019-03-01T00:00:00">
  <Latitude>42.354</Latitude>
  <Longitude>13.405</Longitude>
  <Elevation>710.0</Elevation>
  <Depth>0.0</Depth>
  <Azimuth>0.0</Azimuth>
  <Dip>-90.0</Dip>
  <SampleRate>100.0</SampleRate>
</Channel>
```

JSON-LD:

```json
[
  {
    "@id": "FDSN:MN_AQU__H_H_Z",
    "@type": "Channel"
  },
  {
    "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z",
    "@type": "ChannelEpoch",
    "describesChannel": "FDSN:MN_AQU__H_H_Z",
    "lat": 42.354,
    "lon": 13.405,
    "elevation": 710.0,
    "depth": 0.0,
    "azimuth": 0.0,
    "dip": -90.0,
    "sampleRate": 100.0,
    "startDate": "2019-03-01T00:00:00Z"
  }
]
```

If several StationXML `Channel` elements share the same source identifier but have different validity intervals or different metadata, they MUST be represented as distinct `ChannelEpoch` nodes.

---

### 9.4 ResponseSummary

At `level=channel`, the service may expose selected values from the StationXML response block without exposing the full response model.

StationXML fragment:

```xml
<Sensor>
  <Description>STRECKEISEN STS-2-120S</Description>
</Sensor>
<DataLogger>
  <Description>QUANTERRA Q330</Description>
</DataLogger>
<Response>
  <InstrumentSensitivity>
    <Value>629145000</Value>
    <Frequency>0.02</Frequency>
    <InputUnits>
      <Name>m/s</Name>
    </InputUnits>
    <OutputUnits>
      <Name>count</Name>
    </OutputUnits>
  </InstrumentSensitivity>
</Response>
```

JSON-LD:

```json
{
  "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z/response-summary",
  "@type": "ResponseSummary",
  "sensorDescription": "STRECKEISEN STS-2-120S",
  "dataLoggerDescription": "QUANTERRA Q330",
  "instrumentSensitivity": 629145000,
  "instrumentSensitivityFrequency": 0.02,
  "inputUnits": "m/s",
  "outputUnits": "count"
}
```

A `ResponseSummary` SHOULD be linked from the corresponding `ChannelEpoch`, not from the stable `Channel`, when the summary is interval-dependent.

---

## 10. Channel Level and Optional ResponseSummary

The `channel` level contains more information than a channel identifier alone. The core `Channel` node identifies the stream. The interval-dependent metadata SHOULD be placed in `ChannelEpoch` nodes.

The recommended core `ChannelEpoch` fields are:

```text
lat
lon
elevation
depth
azimuth
dip
sampleRate
startDate
endDate
```

Without a compact description of instrumentation and sensitivity, a channel-level response may remain only partially informative. Therefore, this profile defines an optional `ResponseSummary` node.

A `ChannelEpoch` MAY link to a `ResponseSummary` using `hasResponseSummary`.

`ResponseSummary` is not a full response representation. It is a compact summary of selected StationXML fields commonly exposed at `level=channel`, especially `Sensor`, `DataLogger`, and `Response/InstrumentSensitivity`.

`ResponseSummary` MAY include:

```text
sensorDescription
dataLoggerDescription
instrumentSensitivity
instrumentSensitivityFrequency
inputUnits
outputUnits
```

Full response metadata, including response stages, poles and zeros, FIR coefficients, decimation, and complete response provenance, remains out of scope for this draft and SHOULD be represented only at the future `response` level.

---

## 11. Future Response Handling

Full response metadata is not part of the current core profile. The current draft only defines an optional `ResponseSummary`, which is a compact channel-level summary of selected fields such as sensor description, data logger description, and instrument sensitivity.

A future response profile MAY follow one of two complementary approaches.

### 11.1 Response as graph resource

A complete response MAY be represented as one or more JSON-LD graph resources, following the same general approach used for `Network`, `Station`, `Channel`, `ChannelEpoch`, and `ResponseSummary`.

In this approach, a `ChannelEpoch` would link to a complete response resource, for example:

```json
{
  "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z",
  "@type": "ChannelEpoch",
  "hasResponse": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z/response"
}
```

The response resource could then contain response stages, poles and zeros, FIR coefficients, decimation information, instrument sensitivity, units, and validity information.

This approach is useful when response metadata must be queried, reasoned over, validated, or combined with other linked metadata.

### 11.2 Response as external versioned resource

Alternatively, the channel epoch MAY only expose an identifier or URL pointing to a complete response document stored in a versioned repository.

Example:

```json
{
  "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z",
  "@type": "ChannelEpoch",
  "responseReference": "https://example.org/fdsn/responses/MN/AQU/HHZ/2019-03-01"
}
```

In this approach, the JSON-LD channel metadata remains compact, and clients retrieve the full response only when needed.

This is useful when response metadata is large, rarely needed, frequently versioned, or managed by a specialized repository.

Both approaches can coexist:

```text
ResponseSummary
  compact optional summary at channel level

hasResponse
  link to a full response represented in JSON-LD

responseReference
  link to a complete response document in a versioned repository
```

The current profile only defines `ResponseSummary`. Full response modeling is reserved for future work.

---

## 12. Minimal Provenance and Integrity

For authoritative sources, provenance MAY be reduced to essential information.

The canonical traceable profile SHOULD include one document metadata node and one source metadata node.

### 12.1 Document Metadata Node

```json
{
  "@id": "meta:station-metadata/iv-acer/2026-05-08T000000Z",
  "@type": "StationMetadataDocument",
  "identifier": "station-metadata:iv-acer:2026-05-08T000000Z",
  "profile": "machine-jsonld-flat",
  "contentLevel": "channel",
  "authoritativeSource": "source:fdsnws-station/INGV/2026-05-08T000000Z",
  "generatedAt": "2026-05-08T00:00:00Z",
  "contentHash": "sha256:example-placeholder-hash"
}
```

### 12.2 Authoritative Source Node

```json
{
  "@id": "source:fdsnws-station/INGV/2026-05-08T000000Z",
  "@type": "AuthoritativeMetadataSource",
  "provider": "INGV",
  "service": "fdsnws-station",
  "sourceFormat": "StationXML",
  "sourceFormatVersion": "1.2",
  "retrievedAt": "2026-05-08T00:00:00Z"
}
```

### 12.3 Hash and Signature

The `contentHash` field certifies content integrity, not authorship.

Digital signatures MAY be added later either:

- as a detached signature;
- through an external signing mechanism;
- or through a future `signature` property.

---

## 13. Bare Profiles

A bare profile MAY be provided as an optional optimization for trusted, high-throughput, or multi-node processing scenarios.

The bare profile removes document-level provenance, generation metadata, and integrity hashes.

The client becomes responsible for tracking:

- provenance;
- freshness;
- integrity;
- reproducibility;
- archival suitability.

Bare profiles MUST NOT be the default for archival, citation, certification, or reproducibility-sensitive workflows.

When interval-dependent metadata is present, even a bare profile SHOULD preserve `ChannelEpoch` nodes. Removing the interval would make the channel metadata ambiguous.

---

## 14. Generating Human-Readable Views

A human-readable view is generated from the JSON-LD graph by projection.

The projection SHOULD keep the stable identifiers and selected readable properties, while avoiding expansions that simply restate parts of the identifier.

Example projection rules:

```text
Network nodes       -> networks[]
Station nodes       -> stations[]
ChannelEpoch nodes  -> channels[] or channelEpochs[]

@id                 -> id
stationName         -> name
```

For lower levels, the identifier already contains the hierarchy.

```text
FDSN:IV_ACER
  contains network IV and station ACER

FDSN:IV_ACER__B_H_E
  contains network IV, station ACER, empty location code, and channel BHE
```

Therefore, human-readable flat views SHOULD NOT repeat derived fields such as:

```text
network
station
stationCode
location
code
```

These fields MAY be regenerated by clients when a tabular or UI-oriented display requires them.

Human-readable views MAY omit:

- `@context`;
- `@graph`;
- `@type`;
- provenance nodes;
- repeated semantic information;
- relationship expansions already recoverable from `id`.

Human-readable views SHOULD preserve:

- stable identifiers;
- essential labels;
- explicit intervals for interval-dependent metadata;
- selected level-specific properties.

---

## 15. Appendices

# Appendix A - ACER network, station, and one channel with two intervals

This example uses `ACER.xml`.

```json
{
  "@context": "https://example.org/fdsn/context/station-metadata.jsonld",
  "@graph": [
    {
      "@id": "FDSN:IV",
      "@type": "Network",
      "description": "Italian Seismic Network",
      "restrictedStatus": "open",
      "startDate": "1988-01-01T00:00:00Z",
      "identifiers": [
        {
          "type": "DOI",
          "value": "10.13127/sd/x0fxnh7qfy"
        }
      ],
      "totalStations": 554,
      "selectedStations": 1
    },
    {
      "@id": "FDSN:IV_ACER",
      "@type": "Station",
      "stationName": "Acerenza",
      "memberOfNetwork": "FDSN:IV",
      "restrictedStatus": "open",
      "lat": 40.7867,
      "lon": 15.9427,
      "elevation": 690.0,
      "startDate": "2007-07-05T12:00:00Z",
      "creationDate": "2007-07-05T12:00:00Z",
      "totalChannels": 39,
      "selectedChannels": 39
    },
    {
      "@id": "FDSN:IV_ACER__B_H_E",
      "@type": "Channel",
      "memberOfStation": "FDSN:IV_ACER"
    },
    {
      "@id": "FDSN:IV_ACER__B_H_E/interval/20070705T120000Z-20140508T114200Z",
      "@type": "ChannelEpoch",
      "describesChannel": "FDSN:IV_ACER__B_H_E",
      "hasResponseSummary": "FDSN:IV_ACER__B_H_E/interval/20070705T120000Z-20140508T114200Z/response-summary",
      "restrictedStatus": "open",
      "lat": 40.7867,
      "lon": 15.9427,
      "elevation": 690.0,
      "depth": 1.0,
      "azimuth": 90.0,
      "dip": 0.0,
      "sampleRate": 20.0,
      "startDate": "2007-07-05T12:00:00Z",
      "endDate": "2014-05-08T11:42:00Z"
    },
    {
      "@id": "FDSN:IV_ACER__B_H_E/interval/20070705T120000Z-20140508T114200Z/response-summary",
      "@type": "ResponseSummary",
      "sensorDescription": "NANOMETRICS TRILLIUM-40S",
      "dataLoggerDescription": "NANOMETRICS TRIDENT-FS-16-VPP-SG-1",
      "instrumentSensitivity": 1500000000,
      "instrumentSensitivityFrequency": 0.2,
      "inputUnits": "m/s",
      "outputUnits": "count"
    },
    {
      "@id": "FDSN:IV_ACER__B_H_E/interval/20140508T114200Z-20210908T190000Z",
      "@type": "ChannelEpoch",
      "describesChannel": "FDSN:IV_ACER__B_H_E",
      "hasResponseSummary": "FDSN:IV_ACER__B_H_E/interval/20140508T114200Z-20210908T190000Z/response-summary",
      "restrictedStatus": "open",
      "lat": 40.7867,
      "lon": 15.9427,
      "elevation": 690.0,
      "depth": 1.0,
      "azimuth": 90.0,
      "dip": 0.0,
      "sampleRate": 20.0,
      "startDate": "2014-05-08T11:42:00Z",
      "endDate": "2021-09-08T19:00:00Z"
    },
    {
      "@id": "FDSN:IV_ACER__B_H_E/interval/20140508T114200Z-20210908T190000Z/response-summary",
      "@type": "ResponseSummary",
      "sensorDescription": "NANOMETRICS TRILLIUM-40S",
      "dataLoggerDescription": "INGV GAIA2-FS-16-VPP",
      "instrumentSensitivity": 1179650000,
      "instrumentSensitivityFrequency": 0.2,
      "inputUnits": "m/s",
      "outputUnits": "count"
    }
  ]
}
```

---

# Appendix B - AQU represented under two networks

This example uses `IV_AQU.xml` and `MN_AQU.xml`. The same station code `AQU` appears under two networks. These are different station nodes because the network is part of the identifier.

```json
{
  "@context": "https://example.org/fdsn/context/station-metadata.jsonld",
  "@graph": [
    {
      "@id": "FDSN:IV",
      "@type": "Network",
      "description": "Italian Seismic Network",
      "restrictedStatus": "open",
      "startDate": "1988-01-01T00:00:00Z",
      "identifiers": [
        {
          "type": "DOI",
          "value": "10.13127/sd/x0fxnh7qfy"
        }
      ],
      "totalStations": 554,
      "selectedStations": 1
    },
    {
      "@id": "FDSN:IV_AQU",
      "@type": "Station",
      "stationName": "L'Aquila, Italy",
      "memberOfNetwork": "FDSN:IV",
      "restrictedStatus": "open",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0,
      "startDate": "2003-03-01T00:00:00Z",
      "endDate": "2008-10-15T00:00:00Z",
      "creationDate": "1988-08-01T00:00:00Z",
      "totalChannels": 1,
      "selectedChannels": 1
    },
    {
      "@id": "FDSN:IV_AQU__S_H_Z",
      "@type": "Channel",
      "memberOfStation": "FDSN:IV_AQU"
    },
    {
      "@id": "FDSN:IV_AQU__S_H_Z/interval/20030301T000000Z-20081015T000000Z",
      "@type": "ChannelEpoch",
      "describesChannel": "FDSN:IV_AQU__S_H_Z",
      "hasResponseSummary": "FDSN:IV_AQU__S_H_Z/interval/20030301T000000Z-20081015T000000Z/response-summary",
      "restrictedStatus": "open",
      "lat": 42.35388,
      "lon": 13.40193,
      "elevation": 729.0,
      "depth": 0.0,
      "azimuth": 0.0,
      "dip": -90.0,
      "sampleRate": 50.0,
      "startDate": "2003-03-01T00:00:00Z",
      "endDate": "2008-10-15T00:00:00Z"
    },
    {
      "@id": "FDSN:IV_AQU__S_H_Z/interval/20030301T000000Z-20081015T000000Z/response-summary",
      "@type": "ResponseSummary",
      "sensorDescription": "GEOTECH S-13",
      "dataLoggerDescription": "PRESTON PRESYS1000",
      "instrumentSensitivity": 582216000,
      "instrumentSensitivityFrequency": 0.2,
      "inputUnits": "m/s",
      "outputUnits": "count"
    },
    {
      "@id": "FDSN:MN",
      "@type": "Network",
      "description": "Mediterranean Very Broadband Seismographic Network",
      "restrictedStatus": "open",
      "startDate": "1988-01-01T00:00:00Z",
      "identifiers": [
        {
          "type": "DOI",
          "value": "10.13127/sd/fbbbtdtd6q"
        }
      ],
      "totalStations": 36,
      "selectedStations": 1
    },
    {
      "@id": "FDSN:MN_AQU",
      "@type": "Station",
      "stationName": "L'Aquila, Italy",
      "memberOfNetwork": "FDSN:MN",
      "restrictedStatus": "open",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0,
      "startDate": "1988-08-01T00:00:00Z",
      "creationDate": "1988-08-01T00:00:00Z",
      "totalChannels": 151,
      "selectedChannels": 151
    },
    {
      "@id": "FDSN:MN_AQU__H_H_Z",
      "@type": "Channel",
      "memberOfStation": "FDSN:MN_AQU"
    },
    {
      "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z",
      "@type": "ChannelEpoch",
      "describesChannel": "FDSN:MN_AQU__H_H_Z",
      "hasResponseSummary": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z/response-summary",
      "restrictedStatus": "open",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0,
      "depth": 0.0,
      "azimuth": 0.0,
      "dip": -90.0,
      "sampleRate": 100.0,
      "startDate": "2019-03-01T00:00:00Z"
    },
    {
      "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z/response-summary",
      "@type": "ResponseSummary",
      "sensorDescription": "STRECKEISEN STS-2-120S",
      "dataLoggerDescription": "QUANTERRA Q330",
      "instrumentSensitivity": 629145000,
      "instrumentSensitivityFrequency": 0.02,
      "inputUnits": "m/s",
      "outputUnits": "count"
    }
  ]
}
```

---

# Appendix C - Human-readable projection

The human-readable projection MAY collapse `Channel` and `ChannelEpoch` into a compact view, while still keeping the interval explicit.

```json
{
  "view": "human-flat-grouped",
  "level": "channel",
  "source": "generated-from-jsonld-graph",
  "stations": [
    {
      "id": "FDSN:IV_ACER",
      "name": "Acerenza",
      "lat": 40.7867,
      "lon": 15.9427,
      "elevation": 690.0
    },
    {
      "id": "FDSN:IV_AQU",
      "name": "L'Aquila, Italy",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0
    },
    {
      "id": "FDSN:MN_AQU",
      "name": "L'Aquila, Italy",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0
    }
  ],
  "channels": [
    {
      "id": "FDSN:IV_ACER__B_H_E",
      "interval": {
        "start": "2007-07-05T12:00:00Z",
        "end": "2014-05-08T11:42:00Z"
      },
      "depth": 1.0,
      "azimuth": 90.0,
      "dip": 0.0,
      "sampleRate": 20.0,
      "responseSummary": {
        "sensor": "NANOMETRICS TRILLIUM-40S",
        "dataLogger": "NANOMETRICS TRIDENT-FS-16-VPP-SG-1",
        "instrumentSensitivity": 1500000000,
        "frequency": 0.2,
        "inputUnits": "m/s",
        "outputUnits": "count"
      }
    },
    {
      "id": "FDSN:IV_ACER__B_H_E",
      "interval": {
        "start": "2014-05-08T11:42:00Z",
        "end": "2021-09-08T19:00:00Z"
      },
      "depth": 1.0,
      "azimuth": 90.0,
      "dip": 0.0,
      "sampleRate": 20.0,
      "responseSummary": {
        "sensor": "NANOMETRICS TRILLIUM-40S",
        "dataLogger": "INGV GAIA2-FS-16-VPP",
        "instrumentSensitivity": 1179650000,
        "frequency": 0.2,
        "inputUnits": "m/s",
        "outputUnits": "count"
      }
    },
    {
      "id": "FDSN:IV_AQU__S_H_Z",
      "interval": {
        "start": "2003-03-01T00:00:00Z",
        "end": "2008-10-15T00:00:00Z"
      },
      "depth": 0.0,
      "azimuth": 0.0,
      "dip": -90.0,
      "sampleRate": 50.0,
      "responseSummary": {
        "sensor": "GEOTECH S-13",
        "dataLogger": "PRESTON PRESYS1000",
        "instrumentSensitivity": 582216000,
        "frequency": 0.2,
        "inputUnits": "m/s",
        "outputUnits": "count"
      }
    },
    {
      "id": "FDSN:MN_AQU__H_H_Z",
      "interval": {
        "start": "2019-03-01T00:00:00Z"
      },
      "depth": 0.0,
      "azimuth": 0.0,
      "dip": -90.0,
      "sampleRate": 100.0,
      "responseSummary": {
        "sensor": "STRECKEISEN STS-2-120S",
        "dataLogger": "QUANTERRA Q330",
        "instrumentSensitivity": 629145000,
        "frequency": 0.02,
        "inputUnits": "m/s",
        "outputUnits": "count"
      }
    }
  ]
}
```

---

# Appendix D - Bare interval-aware profile

A bare profile may omit provenance and response summaries, but it should still preserve intervals when interval-dependent metadata is present.

```json
{
  "@context": "https://example.org/fdsn/context/station-metadata.jsonld",
  "@graph": [
    {
      "@id": "FDSN:MN_AQU__H_H_Z",
      "@type": "Channel"
    },
    {
      "@id": "FDSN:MN_AQU__H_H_Z/interval/20190301T000000Z",
      "@type": "ChannelEpoch",
      "describesChannel": "FDSN:MN_AQU__H_H_Z",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0,
      "depth": 0.0,
      "azimuth": 0.0,
      "dip": -90.0,
      "sampleRate": 100.0,
      "startDate": "2019-03-01T00:00:00Z"
    }
  ]
}
```

# Appendix E — Example: `human-tree-optional`

The `human-tree-optional` profile is a human-oriented view generated from the JSON-LD graph.

It is not the canonical representation. It is intended for reading, inspection, debugging, documentation, or simple user interfaces.

This view may organize metadata hierarchically as:

```text
Network
  Station
    Channel
      Interval
        ResponseSummary
```

The hierarchy is a presentation choice only. The canonical representation remains the JSON-LD flat graph.

```json
{
  "view": "human-tree-optional",
  "level": "channel",
  "source": "generated-from-jsonld-graph",
  "networks": [
    {
      "id": "FDSN:IV",
      "description": "Italian Seismic Network",
      "stations": [
        {
          "id": "FDSN:IV_AQU",
          "name": "L'Aquila, Italy",
          "lat": 42.354,
          "lon": 13.405,
          "elevation": 710.0,
          "channels": [
            {
              "id": "FDSN:IV_AQU__S_H_Z",
              "intervals": [
                {
                  "startDate": "2003-03-01T00:00:00Z",
                  "endDate": "2008-10-15T00:00:00Z",
                  "lat": 42.35388,
                  "lon": 13.40193,
                  "elevation": 729.0,
                  "depth": 0.0,
                  "azimuth": 0.0,
                  "dip": -90.0,
                  "sampleRate": 50.0,
                  "responseSummary": {
                    "instrumentSensitivity": 582216000,
                    "instrumentSensitivityFrequency": 0.2,
                    "inputUnits": "m/s",
                    "outputUnits": "count"
                  }
                }
              ]
            }
          ]
        }
      ]
    },
    {
      "id": "FDSN:MN",
      "description": "Mediterranean Very Broadband Seismographic Network",
      "stations": [
        {
          "id": "FDSN:MN_AQU",
          "name": "L'Aquila, Italy",
          "lat": 42.354,
          "lon": 13.405,
          "elevation": 710.0,
          "channels": [
            {
              "id": "FDSN:MN_AQU__H_H_Z",
              "intervals": [
                {
                  "startDate": "2019-03-01T00:00:00Z",
                  "lat": 42.354,
                  "lon": 13.405,
                  "elevation": 710.0,
                  "depth": 0.0,
                  "azimuth": 0.0,
                  "dip": -90.0,
                  "sampleRate": 100.0,
                  "responseSummary": {
                    "sensor": "STRECKEISEN STS-2-120S",
                    "dataLogger": "QUANTERRA Q330",
                    "instrumentSensitivity": 629145000,
                    "instrumentSensitivityFrequency": 0.02,
                    "inputUnits": "m/s",
                    "outputUnits": "count"
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

In this view, the nesting makes the document easier to read, but it also hides the graph structure. For this reason, `human-tree-optional` should not be used as the normative interchange format.

---

# Appendix F — Example: `machine-json-bare`

The `machine-json-bare` profile is a compact JSON projection generated from the JSON-LD graph.

It is intended for fast processing, cache exchange, internal pipelines, or trusted multi-node workflows.

This profile omits:

```text
@context
@graph
@type
document provenance
content hash
external vocabulary expansion
```

It preserves:

```text
stable identifiers
explicit intervals
essential physical channel metadata
optional response summaries
```

The client is responsible for provenance, validation, freshness, and interpretation of the profile.

```json
{
  "profile": "machine-json-bare",
  "level": "channel",
  "networks": [
    {
      "id": "FDSN:IV",
      "description": "Italian Seismic Network"
    },
    {
      "id": "FDSN:MN",
      "description": "Mediterranean Very Broadband Seismographic Network"
    }
  ],
  "stations": [
    {
      "id": "FDSN:IV_AQU",
      "name": "L'Aquila, Italy",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0
    },
    {
      "id": "FDSN:MN_AQU",
      "name": "L'Aquila, Italy",
      "lat": 42.354,
      "lon": 13.405,
      "elevation": 710.0
    }
  ],
  "channels": [
    {
      "id": "FDSN:IV_AQU__S_H_Z",
      "station": "FDSN:IV_AQU",
      "intervals": [
        {
          "start": "2003-03-01T00:00:00Z",
          "end": "2008-10-15T00:00:00Z",
          "lat": 42.35388,
          "lon": 13.40193,
          "elevation": 729.0,
          "depth": 0.0,
          "azimuth": 0.0,
          "dip": -90.0,
          "sampleRate": 50.0,
          "responseSummary": {
            "instrumentSensitivity": 582216000,
            "frequency": 0.2,
            "inputUnits": "m/s",
            "outputUnits": "count"
          }
        }
      ]
    },
    {
      "id": "FDSN:MN_AQU__H_H_Z",
      "station": "FDSN:MN_AQU",
      "intervals": [
        {
          "start": "2019-03-01T00:00:00Z",
          "lat": 42.354,
          "lon": 13.405,
          "elevation": 710.0,
          "depth": 0.0,
          "azimuth": 0.0,
          "dip": -90.0,
          "sampleRate": 100.0,
          "responseSummary": {
            "sensor": "STRECKEISEN STS-2-120S",
            "dataLogger": "QUANTERRA Q330",
            "instrumentSensitivity": 629145000,
            "frequency": 0.02,
            "inputUnits": "m/s",
            "outputUnits": "count"
          }
        }
      ]
    }
  ]
}
```

Unlike `human-tree-optional`, this profile is not primarily designed for readability. It is designed to be compact, predictable, and easy to parse.

Unlike `machine-jsonld-flat`, this profile is not self-describing JSON-LD. It should therefore be used only when the client already knows the profile semantics.
---

# Appendix G - Future Extension: Virtual Networks

Virtual networks are intentionally not part of the normative core.

A future extension MAY define virtual network identifiers such as:

```text
vnet:_ALPS2026
```

Virtual networks SHOULD NOT replace the original FDSN source identifiers.

They SHOULD be represented through time-bounded membership records in a future extension.

---

## 16. Non-Goals

This draft does not define:

- full StationXML coverage;
- complete Response metadata;
- response stages;
- instrument sensitivity beyond `ResponseSummary`;
- a formal JSON Schema;
- SHACL shapes;
- digital signature format;
- virtual network semantics.

These may be added in later drafts.

---

## 17. Summary

This internal draft proposes a graph-first JSON-LD representation for FDSN station metadata.

The proposal allows:

- a canonical machine-readable graph;
- lightweight human-readable views;
- partial responses by level;
- compact channel metadata;
- interval-aware channel metadata through `ChannelEpoch`;
- an optional `ResponseSummary` for sensor, data logger, and instrument sensitivity information;
- essential provenance and integrity metadata;
- optional bare profiles for high-performance processing;
- future extension to complete response metadata and virtual networks.

The key architectural point is that the JSON-LD graph is the source of truth, while human-readable and bare formats are derived views.

Full response metadata is intentionally left outside the current core. A future extension MAY either model responses as JSON-LD graph resources or expose stable references to response documents stored in a versioned repository, allowing clients to retrieve detailed response information only when needed.
