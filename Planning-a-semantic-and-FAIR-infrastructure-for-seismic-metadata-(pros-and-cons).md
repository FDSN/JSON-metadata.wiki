# Long-Term Adoption Plan for a Semantic, FAIR Infrastructure for Seismic Metadata

---

(**SP**) 
What I learned from the last WG meeting. 
What I think it should be useful in the long term for a FAIR Infrastructure for Seismic Metadata, and how the JSON format for the Station could help to converge toward it.
What I learned after the meeting. 
What can be reasonably done.


## 1. Background and Motivation

The [StationXML](https://www.fdsn.org/xml/station/) standard effectively supports data exchange but is **syntactic**, not **semantic**.  
Its rigid XML schema complicates integration with other domains and limits FAIR (Findable, Accessible, Interoperable, Reusable) compliance.

The need for a JSON format to describe seismic station metadata has grown within the community, driven by the need for greater readability and compactness.(**JQ**)

A naive JSON translation of StationXML would simplify the syntax, but would lose semantic depth and interoperability. 
It risks becoming another JSON dialect, limited to a specific ecosystem. There is also a growing need for open web APIs, 
interdisciplinary data sharing, and provenance that tracks requests for a new representation that remains machine-readable, extensible, and verifiable. (**SP**)

In recent discussion we focused that desirable features of a station JSON standard are

1. improved human readability compared to StationXML
2. inclusion of external references for compactness 

Another desirable feature is an effective identity of the metadata in sense of integrity and authenticity (**MB**)

All this features can be achieved (and much more) adopting a **Linked Data approach** based on:

1. A shared **ontology** defining concepts and relations.  
2. **JSON-LD** (JSON for Linked Data) for publication.  
3. Multiple JSON-LD **views** (compacted, expanded, framed, normalized).  
4. **Canonicalization and hashing** to ensure data identity and provenance.

The next consideration apply to the EU members of FDSN: 
there is no immediate regulatory obligation, but strategic and financial incentives already favor the adoption of 
ontologies and linked-data representations for scientific metadata. 
Early adoption now provides interoperability readiness, better visibility, and stronger standing in EU-funded initiatives 
once formal interoperability frameworks become mandatory. 

---

## 2. Strategic Vision of a semantic infrastructure

In the long term it should be built a **semantic infrastructure** for seismic metadata that is:

- **Open and interoperable** with W3C standards (RDF, OWL, DCAT, SSN/SOSA, QUDT, PROV-O).  
- **Distributed yet unified**, forming a shared knowledge graph across data centers.  
- **Validatable and trustworthy**, using SHACL and Data Integrity standards.  
- **Extensible and sustainable**, allowing long-term growth and integration.

---

## 3. Core Components of the Infrastructure
A possible infrastructure could be depicted as follows:

### 3.1 Ontology and JSON-LD Context Registry
- OWL ontology defining key classes and properties:  
  `Network`, `Station`, `Channel`, `Sensor`, `Digitizer`, `FilterStage`, `DataProvider`, `DataDistributor`, etc.  
- Published online in both **Turtle** (`.ttl`) and **JSON-LD** forms.  
- Maintained under semantic versioning (`v1.0`, `v1.1`) and documented (using **Widoco**?).  
- Accompanied by a canonical `context.jsonld` that maps compact prefixes (e.g. `fdsn:hasStation`) to full IRIs.  

> Reference:  
> • W3C RDF 1.1 Primer – <https://www.w3.org/TR/rdf11-primer/>  
> • W3C OWL 2 Overview – <https://www.w3.org/TR/owl2-overview/>

---

### 3.2 Public Library of Instrument Definitions (NRL-Equivalent)
A **versioned repository** of instrument models published as JSON-LD:
- **SensorModel**, **DigitizerModel**, **FilterDefinition** classes.  
- Each entry has a stable, dereferenceable IRI (e.g., `https://lib.example.org/instrument/sensor/trillium-120ph/v1`).  
- Metadata include manufacturer, model, sensitivity, bandwidth, and references to filter stages.  
- Larger artifacts (e.g., coefficient files) can be stored externally with SHA-256 checksums and digital proofs.

This library replaces or complements the traditional *Nominal Response Library (NRL)* in a fully machine-readable, linkable form.
The first version could be reasonably built automatically from NRL.

---

### 3.3 Provider Metadata Services
Each data center or network publishes JSON-LD resources, beside the current station service.

These contain compacted JSON-LD documents referencing ontology IRIs and instrument library entries.  
They can be accessed through simple REST endpoints or static files.  
Example query parameters control the JSON-LD view:

```
GET /?net=IV&view=compact
GET /?net=IV&view=expanded
GET /?net=IV&view=framed
GET /?net=IV&view=normalized
```

The **compact** and **expanded** views are standard and managed directly by software libraries

The **framed view** provides nested, human-friendly documents (Network → Station → Channel). It can be tailored using a template to be transformed in the desired form.

The **normalized form** is unique representing the graph content in a single reproducible way, that can be used for hashing and digital signatures.

The different views are the way to give flexibility to the format: humans could prefer to read or edit the framed view, while machines and software can 
consume the compact or expanded more directly. The graph represented remain the same.

---

### 3.4 Validation and Quality Assurance
- Structural and logical rules can be defined as **SHACL shapes**.  
- Validation can be executed both **centrally** (in a continuous integration pipelines) and **locally** by providers before publication.  
- Checks include:
  - presence of mandatory fields,  
  - datatype correctness,  
  - referential integrity (instrument IRIs valid and resolvable),  
  - consistency of sampling rates, decimation factors, and stage order.

Validation reports could be stored and visualized on a **QA dashboard**, providing transparency and soft enforcement.

> Reference:  
> • SHACL Shapes Constraint Language – <https://www.w3.org/TR/shacl/>

---

### 3.5 Triplestore and SPARQL Endpoint

A **triplestore** (e.g., GraphDB, Apache Jena Fuseki) stores all harvested JSON-LD as RDF triples.  
It provides:
- **SPARQL endpoint** for ad-hoc queries and federation,  
- **semantic integration** with external datasets (GNSS, volcanology, environmental sensors),  
- **cross-provider discovery** and analytics.

Although logically a single knowledge graph, the infrastructure remains **physically distributed**:
each provider publishes JSON-LD, and a central harvester could periodically aggregate it into a triplestore cache.

> Reference:  
> • SPARQL 1.1 Query Language – <https://www.w3.org/TR/sparql11-query/>

---

### 3.6 Data Identity and Integrity

To guarantee that metadata are authentic and unaltered:
- JSON-LD datasets are **canonicalized** using the [RDF Dataset Canonicalization (RDFC 1.0)](https://www.w3.org/TR/rdf-canon/) algorithm.  
- The canonical output (N-Quads) is hashed (e.g., SHA-256).  
- The hash may appear:
  - as an HTTP `Content-Digest` header (transport-level integrity), and/or  
  - as a **Data Integrity proof** embedded under a `proof` field in JSON-LD.

This allows **content-addressed identifiers** and verifiable provenance even after re-serialization.
This is already a standard way to insure identity and integrity. 

> Reference:  
> • W3C Verifiable Credentials Data Integrity – <https://www.w3.org/TR/vc-data-integrity/>

---

## 4. Architecture Overview

```
+---------------------------+           +----------------------------+
|  Ontology & Context Repo  |<--------- |  Public Instrument Library |
|  (OWL, context.jsonld)    |           |  (Sensors, Digitizers, etc.)|
+-------------+-------------+           +-------------+--------------+
              |                                         |
              | IRIs, Imports                           | Referenced IRIs
              v                                         v
+-------------+-----------------------------------------+-------------+
|             Distributed Provider Metadata Services (JSON-LD)        |
|  /net/{code}, /station/{id}, /channel/{id}                         |
|  → compacted / expanded / framed / normalized views                 |
+-------------+-----------------------------------------+-------------+
              |                   harvest / QA / validation
              v
       +------+-----------------------+
       | Central Triplestore (RDF DB) |
       | + SPARQL endpoint            |
       +------+-----------------------+
              | aggregated RDF graph
              v
   +----------+------------+
   |  Portals, FAIR APIs,  |
   |  analytics dashboards |
   +-----------------------+
```

---

## 5. Advantages of Adopting the Full Semantic Path

### Interoperability and FAIR Compliance
- Uses open W3C standards (RDF, OWL, JSON-LD, SHACL).  
- Seamlessly connects with cross-domain ontologies (SSN/SOSA, DCAT, PROV-O, QUDT).  
- Enables participation in FAIR data ecosystems and linked open data catalogs.

### Semantic Precision and Extensibility
- Concepts defined independently of syntax or file layout.  
- Stable IRIs guarantee long-term interpretability.  
- New classes or properties can be introduced without schema disruption.

### Quality Control and Transparency
- SHACL validation prevents hidden inconsistencies.  
- Central QA dashboards provide public visibility of metadata quality.  
- Providers can self-validate using the same shared rules.

### Provenance and Reproducibility
- Canonicalized and signed metadata guarantee identity.  
- Provenance chains (using PROV-O) describe data generation, calibration, and publication. (TODO go deep on this point)  


### Efficiency and Automation
- Shared context and ontology simplify data generation across providers.  
- Automated scripts and CI pipelines handle validation, conversion, and documentation.  
- Minimal maintenance once templates and tooling stabilize.

### Sustainability and Ecosystem Growth
- Decentralized model avoids single points of failure.  
- Communities can contribute new instrument definitions to the shared library.  
- The same architecture can later describe waveforms, events, or derived products.

---

## 6. Governance and Distribution Model

| Layer | Centralized | Distributed                                   |
|--------|--------------|-----------------------------------------------|
| Ontology & context | (single authority) |                                               |
| Instrument library | (curated, versioned) | (curated, versioned, only in a first phase) |
| Provider metadata | | (autonomous publication)                    |
| Validation & QA | (central dashboard) | (local pre-checks)                          |
| Data storage | | (harvested to cache)                        |
| Querying | (SPARQL endpoint) | (federated optional)                        |

---

## 7. Phased Roadmap (3–5 Years)
Supposing  a realistic adoption plan it could be an effort that expand for long time and need a support from the community

| Year | Objective | Deliverables |
|------|------------|--------------|
| **1** | Define ontology & context | OWL model, context JSON-LD, example data |
| **2** | Publish pilot instrument library | 20–30 models (sensors, digitizers, filters) |
| **3** | Providers adopt JSON-LD outputs | JSON-LD endpoints for selected networks |
| **4** | Deploy validation & QA dashboard | SHACL profiles, reports, public metrics |
| **5** | Implement canonicalization & signing | Hash-based proofs, verified graph portal |

---

## 8. Cost and Effort Overview

There is no need to quantify the total cost until a minimum of consensus on the feasibility of it.

---

## 9. Soft Adoption Path
Even trying to describe a soft adoption plan, it is a long run effort: 

**Phase 0 – Awareness**: publish context and example JSON-LD; run training workshops.

**Phase 1 – Minimal publication**: providers expose simple JSON-LD views from existing StationXML.  

**Phase 2 – Local ontology and library**: data providers publish their response library. 

**Phase 3 – Shared ontology and library**: publish official ontology and response library; update providers.

**Phase 4 – Automated validation**: deploy SHACL validator and QA dashboard.

**Phase 5 – Data integrity and triplestore**: add normalized form hashing, signatures, and SPARQL endpoint.  


---

## 10. Expected Outcomes and Impact

By following this plan, the seismological data community will achieve:

- **A unified, machine-understandable representation** of metadata across institutions.  
- **Improved data quality and consistency** through validation and shared vocabularies.  
- **Interoperability** with global FAIR data infrastructures.  
- **Reduced duplication of effort** and easier automation of station and instrument management.  
- **Enhanced scientific reproducibility** and trustworthiness via verifiable metadata.  
- **Sustainable growth**: the same model can extend to other data as seismic events.

---

## 11. Conclusion

Adopting the semantic path — ontology-based modeling, JSON-LD publication, validation, and verifiable identity — 
transforms seismic metadata from a collection of XML documents into a **resilient, interoperable knowledge graph**.  
This infrastructure ensures that the scientific meaning of seismic instrumentation is preserved, linked, and verifiable 
for decades, supporting both operational networks and open scientific discovery.

  
## 12. Realistic and alternative path

The execution of such a long term plan, that must be shared and agreed at the FDSN level, can be disjoint from the Station JSON   
format creation if our development of the format adheres to the principles of JSON-LD, at least avoiding reserved words, 
foreseeing the use of a context, and using the features already developed in JSON-LD when available, i.e.: 

1. the reference to resources are IRIs 
2. using the 'proof' field to carry the required hash
3. using the canonical form of the graph to produce unique hashes
4. what else found useful when needed

(**SP**) shall try to create a first draft of the ontology and the related ``frame`` description file to build a ``framed view`` matching one of the proposed (by **PC**) JSON format 

---
