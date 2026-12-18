<img src="images/ontoaif-logo.png" alt="OntoAIF logo" width="120" align="right">

# OntoAIF — An Ontology for Describing AI Factory Services

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25024830.svg)](https://doi.org/10.5281/zenodo.25024830)
[![w3id](https://img.shields.io/badge/w3id-ontoaif-blue.svg)](https://w3id.org/ontoaif/)
[![OWL](https://img.shields.io/badge/OWL%202-DL-orange)](https://www.w3.org/TR/owl2-overview/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**OntoAIF** is a modular OWL 2 DL ontology for describing the European network of **AI Factories**
and **AI Factory Antennas**, established under the EuroHPC Joint Undertaking, and the **services**
they offer: access to AI-optimised computing infrastructure, data and model services, consulting and
training. It is grounded in **BFO**, **IAO** and **RO**, uses **SKOS** concept schemes for controlled
values, and annotates its terms with the corresponding fields of the **EOSC EU Node** Service record.

OntoAIF provides the semantic foundation of the [SLAIF Semantic Catalogue](https://www.slaif.si/services)
of the Slovenian AI Factory, whose 177 service offerings are included as the first factory module.

| | |
|---|---|
| Ontology IRI | <https://w3id.org/ontoaif/> |
| Documentation | <https://marmit92.github.io/ontoaif/> |
| DOI (all versions) | [10.5281/zenodo.25024830](https://doi.org/10.5281/zenodo.25024830) |
| Current version | 0.2.0 |
| Application | [SLAIF Semantic Catalogue](https://www.slaif.si/services) |
| Contact | Špela Bernardič (spela.bernardic@ijs.si), Martin Mitev (martin.mitev@ijs.si), Teodora Kocevska (teodora.kocevska@ijs.si), Sašo Džeroski (saso.dzeroski@ijs.si), Panče Panov (pance.panov@ijs.si) |

---

## Table of contents

- [Why OntoAIF?](#why-ontoaif)
- [Repository contents](#repository-contents)
- [Quick start](#quick-start)
- [Ontology at a glance](#ontology-at-a-glance)
- [Design and foundations](#design-and-foundations)
- [Structure of the ontology](#structure-of-the-ontology)
- [How a service offering is modelled](#how-a-service-offering-is-modelled)
- [Use cases](#use-cases)
- [Describing another AI Factory](#describing-another-ai-factory)
- [Querying OntoAIF](#querying-ontoaif)
- [Evaluation](#evaluation)
- [Known limitations](#known-limitations)
- [Versioning and contributing](#versioning-and-contributing)
- [Related resources](#related-resources)
- [How to cite](#how-to-cite)
- [Authors and contact](#authors-and-contact)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Why OntoAIF?

The AI Factories present their services in very different ways. One lists computing packages and
expert support as separate catalogue entries, another combines them into predefined packages, a third
proposes a tailored package after an interview with the applicant. This makes it hard to discover
and compare offerings across the network and to integrate them into a common catalogue. Existing
vocabularies cover parts of the problem: GoodRelations and schema.org separate a service from an
offer, and the EOSC profiles describe research services and providers. None of them links an
offering to the provider's role in a consortium and to the computing infrastructure behind it.

OntoAIF addresses this by providing:

- **A distinction between service, service offering and service execution** — the same service can
  be offered by different providers, under different conditions or in different versions, and each
  offering can be executed many times.
- **A model of the AI Factory network** — AI Factories and Antennas, their consortia, member
  organisations and consortium roles, supercomputers, data centres and service catalogues, populated
  with 19 AI Factories, 13 Antennas, 31 consortia and 232 organisations.
- **Shared controlled vocabularies** — nine SKOS concept schemes (71 concepts) for target users,
  access types, service types, application domains, technology readiness levels and course attributes.
- **A modular architecture** — each AI Factory or Antenna describes its own portfolio in its own
  module, while reusing the shared network and service modules.
- **Interoperability** — 47 terms are annotated with the matching field of the EOSC EU Node Service
  record, and correspondences with ORG, EURIO and DCMI Terms are stated with SKOS mapping properties.

---

## Repository contents

| Path | Description |
|------|-------------|
| [`OntoAIF.ttl`](OntoAIF.ttl) | The ontology `https://w3id.org/ontoaif/` (version 0.2.0). Imports the network, service and SLAIF modules. |
| [`core/aif-core.ttl`](core/aif-core.ttl) | Network module (AIF core): AI Factories, Antennas, consortia, roles and infrastructure. |
| [`core/abox/aif-core-abox.ttl`](core/abox/aif-core-abox.ttl) | Network ABox: the AI Factories and Antennas of the EuroHPC network. |
| [`aif-node/aif-node.ttl`](aif-node/aif-node.ttl) | Service module (AIF node): services, offerings, execution, licences and policies. |
| [`aif/slaif/`](aif/slaif/) | SLAIF factory module: [`slaif.ttl`](aif/slaif/slaif.ttl) imports [`slaif-tbox.ttl`](aif/slaif/slaif-tbox.ttl) and [`slaif-abox.ttl`](aif/slaif/slaif-abox.ttl) (177 service offerings). |
| [`vocab/`](vocab/) | Nine SKOS controlled vocabularies. |
| [`external/`](external/) | Terms reused from external ontologies and vocabularies; [`sources/`](external/sources/) holds the IAO release they were extracted from. |
| `catalog-v001.xml` | XML catalogs (in the main folder and in each module folder) that map every module IRI to its local file. |
| [`docs/`](docs/) | HTML documentation (WIDOCO), the merged ontology in Turtle, RDF/XML, JSON-LD and N-Triples, and the module files served through w3id. |
| [`images/`](images/) | The OntoAIF logo (PNG and SVG) and the favicon of the documentation. |
| [`CITATION.cff`](CITATION.cff) | Citation metadata. |
| [`LICENSE`](LICENSE) | CC BY 4.0. |

---

## Quick start

**Open in Protégé**

1. Download [Protégé](https://protege.stanford.edu/) (5.x).
2. *File → Open from URL…* → `https://w3id.org/ontoaif/`
   This loads the complete ontology, with all modules and data merged into one file.
3. To work with the separate modules instead, clone the repository and open `OntoAIF.ttl`. The
   catalog files load all imports from the local folder.
4. Run a reasoner (*Reasoner → HermiT*) to see the inferred hierarchy.

**Browse online**

- Documentation: <https://marmit92.github.io/ontoaif/>

**Load programmatically (Python / rdflib)**

```python
import rdflib

g = rdflib.Graph()
g.parse("https://w3id.org/ontoaif/")       # or "docs/ontology.ttl" from a local clone
print(len(g), "triples")
```

**Content negotiation**

The ontology IRI returns the HTML documentation to a web browser and an RDF serialisation to RDF
clients:

```bash
curl -L -H "Accept: text/turtle"           https://w3id.org/ontoaif/
curl -L -H "Accept: application/rdf+xml"   https://w3id.org/ontoaif/
curl -L -H "Accept: application/ld+json"   https://w3id.org/ontoaif/
curl -L -H "Accept: application/n-triples" https://w3id.org/ontoaif/
```

**Import into your own ontology**

```turtle
<https://example.org/my-ontology> a owl:Ontology ;
    owl:imports <https://w3id.org/ontoaif/node> .   # service module, which imports the network module
```

---

## Ontology at a glance

| | Network | Service | SLAIF | Vocabularies |
|---|---:|---:|---:|---:|
| Classes | 21 | 42 | 0 | – |
| Object properties | 16 | 24 | 0 | – |
| Data properties | 4 | 28 | 0 | – |
| Annotation properties | 0 | 2 | 0 | – |
| Individuals | 682 | – | 576 | 71 |
| Object property assertions | 1,221 | – | 2,170 | – |
| Data property assertions | 716 | – | 2,126 | – |

| Whole ontology (`OntoAIF.ttl` with all imports) | |
|---|---|
| OWL 2 profile | OWL 2 DL (OWL API profile checker) |
| DL expressivity | SROIQ(D) |
| Logical consistency | consistent, no unsatisfiable classes (HermiT) |
| Axioms | 18,897, of which 8,714 logical axioms |
| Triples (merged file) | 20,107 |

*The first table counts the terms and individuals defined in each module. The second table includes
all imported modules. Counts computed from the files in this repository.*

---

## Design and foundations

### Upper-level alignment

OntoAIF is grounded in the **Basic Formal Ontology (BFO)**, the **Information Artifact Ontology
(IAO)** and the **Relation Ontology (RO)**, following OBO Foundry principles. Services are *plan
specifications*, offerings and catalogues are *information content entities*, executions are
*planned processes*, consortium roles are *roles*, and organisations and consortia are *object
aggregates*. Where appropriate, BFO and RO relations are specialised through subproperty axioms
(for example *has member*, *located in*, *realizes*).

Only the external terms that OntoAIF needs are included, in separate modules in [`external/`](external/).

### Modelling choices

- **Class restrictions instead of global domains and ranges.** Properties are constrained where
  they are used (for example, an education service offering *has course format* some *course
  format*), so that they can be reused in other contexts.
- **Controlled values as defined classes.** For each SKOS concept scheme, an OWL class is defined as
  the set of concepts in that scheme (for example, *target user* ≡ *is in scheme* value *target
  users*), so a reasoner classifies the values automatically.
- **Mappings without new axioms.** Correspondences with ORG, EURIO, DCMI Terms and other vocabularies
  are expressed with SKOS mapping properties, so they add no subsumption or equivalence axioms.
- **EOSC alignment.** The annotation property *maps to EOSC term* links 47 terms to the fields of
  the EOSC EU Node Service record, as a basis for exporting service descriptions to the EOSC EU Node.

### Identifiers and naming

- Classes and properties of the network and service modules share the namespace
  `https://w3id.org/ontoaif/` (prefix `ontoaif:`).
- Individuals are in module namespaces, such as `https://w3id.org/ontoaif/core-abox/` and
  `https://w3id.org/ontoaif/slaif/`.
- All identifiers are opaque (`ONTOAIF_nnnnnnn`), so they stay stable when labels or module
  assignments change.
- Every class and property has an English label (`rdfs:label`) and a definition (`IAO:0000115`).

### Modular architecture

The modules separate what is shared across the network from what each AI Factory maintains for
itself.

```mermaid
flowchart BT
    ext["External modules<br/>(IAO/BFO, RO, SKOS, DCMI, ORG, EURIO,<br/>EU authority tables, SPDX)"]
    vocab["Controlled vocabularies<br/>(9 SKOS concept schemes)"]
    core["Network module: AIF core<br/>(TBox)"]
    coreabox["Network ABox<br/>(AI Factories, Antennas, consortia,<br/>organisations, infrastructure)"]
    node["Service module: AIF node<br/>(services, offerings, execution)"]
    slaif["Factory module: SLAIF<br/>(SLAIF offerings, departments, contacts)"]
    other["Other AI Factory modules"]

    ext --> core
    ext --> node
    vocab --> node
    core --> coreabox
    core --> node
    node --> slaif
    coreabox --> slaif
    node -.-> other
    coreabox -.-> other
```

Arrows point from an imported module to the module that imports it.

| Module | Ontology IRI | Version | File |
|---|---|---|---|
| OntoAIF | `https://w3id.org/ontoaif/` | 0.2.0 | [`OntoAIF.ttl`](OntoAIF.ttl) |
| Network module (AIF core) | `https://w3id.org/ontoaif/core` | 0.2.0 | [`core/aif-core.ttl`](core/aif-core.ttl) |
| Network ABox | `https://w3id.org/ontoaif/core-abox` | 0.2.0 | [`core/abox/aif-core-abox.ttl`](core/abox/aif-core-abox.ttl) |
| Service module (AIF node) | `https://w3id.org/ontoaif/node` | 0.1.0 | [`aif-node/aif-node.ttl`](aif-node/aif-node.ttl) |
| SLAIF module | `https://w3id.org/ontoaif/slaif` | 0.1.0 | [`aif/slaif/slaif.ttl`](aif/slaif/slaif.ttl) |
| SLAIF TBox | `https://w3id.org/ontoaif/slaif/tbox` | 0.1.0 | [`aif/slaif/slaif-tbox.ttl`](aif/slaif/slaif-tbox.ttl) |
| SLAIF ABox | `https://w3id.org/ontoaif/slaif/abox` | 0.1.0 | [`aif/slaif/slaif-abox.ttl`](aif/slaif/slaif-abox.ttl) |
| Controlled vocabularies | `https://w3id.org/ontoaif/vocab/{name}` | 0.1.0 | [`vocab/`](vocab/) |
| External modules | `https://w3id.org/ontoaif/ext/{name}` | 0.1.0–0.2.0 | [`external/`](external/) |

Each module has its own version IRI of the form `{module IRI}/{version}`, for example
`https://w3id.org/ontoaif/core/0.2.0`.

---

## Structure of the ontology

Classes of the network and service modules under their BFO and IAO parents:

```
information content entity (IAO)
├── service offering
│   ├── computer service offering
│   ├── consulting service offering
│   ├── data service offering
│   ├── education service offering
│   └── model service offering
├── service catalogue
├── service specification, resource specification, version specification
└── controlled values: access type, availability status, course delivery mode, course format,
    job execution status, knowledge level, language code, service type, target user,
    technology readiness level, vertical application domain
textual entity (IAO)
├── educational service offering specification
└── non-educational service offering specification
plan specification (IAO)
├── service
│   └── computer, consulting, data, education and model service
├── service part
└── program resource
    ├── runtime environment resource
    └── software artifact resource
directive information entity (IAO)
├── licence
└── policy
document (IAO)
└── agreement
    ├── antenna agreement
    └── consortium agreement
planned process (COB)
├── service execution process
├── job
└── project
material entity (BFO)
├── AI factory network node
│   ├── AI factory
│   └── AI factory antenna
└── support facility
object (BFO)
└── AI factory optimised supercomputer, data center, person
object aggregate (BFO)
└── AI factory network, consortium, organization, department
role (BFO)
└── consortium member role
    ├── consortium host role
    └── consortium participant role
        ├── consortium associated partner role
        └── consortium third party role
independent continuant (BFO)
└── infrastructure resource
    └── computer resource, network resource, storage resource
generically dependent continuant (BFO)
└── data resource
site (BFO)
└── country
```

### Controlled vocabularies

| Vocabulary | File |
|---|---|
| Access types | [`vocab/aif-vocab-access-types.ttl`](vocab/aif-vocab-access-types.ttl) |
| Application domains | [`vocab/aif-vocab-domains.ttl`](vocab/aif-vocab-domains.ttl) |
| Course delivery modes | [`vocab/aif-vocab-course-delivery-modes.ttl`](vocab/aif-vocab-course-delivery-modes.ttl) |
| Course formats | [`vocab/aif-vocab-course-formats.ttl`](vocab/aif-vocab-course-formats.ttl) |
| Job statuses | [`vocab/aif-vocab-job-statuses.ttl`](vocab/aif-vocab-job-statuses.ttl) |
| Knowledge levels | [`vocab/aif-vocab-knowledge-levels.ttl`](vocab/aif-vocab-knowledge-levels.ttl) |
| Service types | [`vocab/aif-vocab-service-types.ttl`](vocab/aif-vocab-service-types.ttl) |
| Target users | [`vocab/aif-vocab-target-users.ttl`](vocab/aif-vocab-target-users.ttl) |
| Technology readiness levels | [`vocab/aif-vocab-trl.ttl`](vocab/aif-vocab-trl.ttl) |

For countries, languages and product statuses OntoAIF reuses the EU Vocabularies authority tables,
and for licences the SPDX License List.

### Reused ontologies

| Source | Used for | Module |
|---|---|---|
| [BFO](https://obofoundry.org/ontology/bfo.html), [IAO](https://obofoundry.org/ontology/iao.html) | Upper-level classes and information entities | [`external/ext-iao.ttl`](external/ext-iao.ttl) (terms listed in [`ext-iao-terms.txt`](external/ext-iao-terms.txt)) |
| [RO](https://obofoundry.org/ontology/ro.html) | Relations | [`external/ext-ro.ttl`](external/ext-ro.ttl) |
| [SKOS](https://www.w3.org/TR/skos-reference/) | Concept schemes and mappings | [`external/ext-skos.ttl`](external/ext-skos.ttl) |
| [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) | Metadata and provenance | [`external/ext-dcterms.ttl`](external/ext-dcterms.ttl) |
| [W3C Organization Ontology](https://www.w3.org/TR/vocab-org/) | Mappings for organisations and membership | [`external/ext-org.ttl`](external/ext-org.ttl) |
| [EURIO](https://op.europa.eu/en/web/eu-vocabularies/eurio) | Mappings for projects, funding and roles | [`external/ext-eurio.ttl`](external/ext-eurio.ttl) |
| [EU authority tables](https://op.europa.eu/en/web/eu-vocabularies/authority-tables) | Countries, languages, product statuses | `external/ext-countries.ttl`, `ext-languages.ttl`, `ext-product-status.ttl` |
| [SPDX License List](https://spdx.org/licenses/) | Licences | [`external/ext-spdx.ttl`](external/ext-spdx.ttl) |

### Main object properties

| Property | Use |
|---|---|
| *is provided by* (`ONTOAIF_0000013`) | links a service offering or catalogue to the network node or organisation that provides it |
| *is listed in* (`ONTOAIF_0000012`) | links a service offering to a service catalogue that lists it |
| *is about* (`ONTOAIF_0000011`) | links an offering to its service, and a specification to its offering |
| *has version* / *has previous version* | link an offering or catalogue to its version specification and to its previous version |
| *has target user*, *has application domain*, *has service type*, *has access type*, *has TRL*, *has status* | link an offering to values of the controlled vocabularies |
| *has licence* / *has policy* | link an offering or resource to its licence, and an offering to its access or privacy policy |
| *operates* (`ONTOAIF_0000032`) | links a network node to the supercomputer or facility it operates |
| *has consortium* / *has member* / *has party* | link a node to its consortium, a consortium to its organisations, and an agreement to its parties |
| *has role* / *role of* | link an organisation to its consortium member roles |
| *realizes* | links a project to the consortium member roles realised in it |
| *hosts* / *located in* | link a data center to the supercomputer it hosts, and infrastructure to its location |
| *is concretization of specification* | links a service execution process to the service and offering it carries out |
| *has part*, *has input*, *has output*, *precedes* | describe the jobs of an execution, the resources they use and their order |

---

## How a service offering is modelled

Every service offering is an *information content entity* about a *service*, provided by a network
node and listed in a catalogue (abridged, Manchester syntax):

```
Class: 'service offering'
    SubClassOf: 'information content entity',
                'is about' some service,
                'is provided by' some 'AI factory network node',
                'is listed in' some 'service catalogue',
                'has version' some 'version specification',
                'has status' some 'availability status',
                'has target user' some 'target user',
                'has application domain' some 'vertical application domain',
                'has licence' some licence,
                'has service title' some xsd:string,
                'has previous version' only 'service offering',
                'has policy' only policy, …
```

Each type of offering adds its own attributes. An **education service offering** is about an
education service and has course attributes:

```
Class: 'education service offering'
    SubClassOf: 'service offering',
                'is about' some 'education service',
                'has course format' some 'course format',
                'has delivery type' some 'course delivery mode',
                'has contact hours' some xsd:integer,
                'has independent work hours' some xsd:integer,
                'has ECTS credits' some xsd:integer,
                'has knowledge level' only 'knowledge level'
```

The network nodes are distinguished by the supercomputers they operate, so a reasoner classifies
them:

```
Class: 'AI factory'
    EquivalentTo: 'AI factory network node' and (operates exactly 1 'AI factory optimised supercomputer')
    DisjointWith: 'AI factory antenna'

Class: 'AI factory antenna'
    EquivalentTo: 'AI factory network node' and not (operates some 'AI factory optimised supercomputer')
    SubClassOf: inverse ('has party') some 'antenna agreement'
```

A **service execution process** is a planned process that carries out a service and an offering, and
consists of jobs:

```
Class: 'service execution process'
    SubClassOf: 'planned process',
                'is concretization of specification' some service,
                'is concretization of specification' some 'service offering',
                'has part' some job
```

---

## Use cases

1. **SLAIF Semantic Catalogue.** OntoAIF is the data model of the
   [SLAIF Semantic Catalogue](https://www.slaif.si/services). Consortium partners create and update
   service descriptions in the catalogue. After approval, the backend maps the controlled field
   values to OntoAIF identifiers and updates the RDF description of the offering in an Apache Jena
   Fuseki triple store using SPARQL Update. The catalogue offers free-text search, faceted
   navigation and a JSON-LD export that keeps the ontology identifiers.
2. **Combining offerings with the network.** The ten SLAIF partner organisations are linked with
   `owl:sameAs` to the same organisations in the network ABox. Starting from an offering, one can
   find its provider and the provider's role in the SLAIF consortium; starting from an
   organisation, all offerings it is responsible for.
3. **Export to the EOSC EU Node.** The *maps to EOSC term* annotations are the basis for exporting
   service descriptions to the EOSC EU Node and for finding fields that the catalogue does not yet
   collect.

A further intended application is querying the catalogues of several AI Factories together, for
example to find AI Factories that offer both computing resources and technical consulting to SMEs.

---

## Describing another AI Factory

Each AI Factory or Antenna maintains its own module while reusing the shared network and service
modules:

1. Create a factory module (for example `aif/<factory>/`) with an ontology that imports the
   service module, `https://w3id.org/ontoaif/node`.
2. Describe the factory's service offerings, departments and contact persons in the module's ABox,
   in a namespace of its own (`https://w3id.org/ontoaif/<factory>/`).
3. Link each offering to its provider organisation and to the factory's node and catalogue in the
   network ABox, so that offerings can be queried together with consortium membership.
4. Add factory-specific classes or properties in the module's TBox only where the shared
   terminology is not enough.

Loading several factory modules into one triple store gives a network-wide catalogue of AI Factory
services.

---

## Querying OntoAIF

The queries below run on the merged ontology ([`docs/ontology.ttl`](docs/ontology.ttl)), for example
with rdflib, Apache Jena or GraphDB.

AI Factories and Antennas in the network ABox:

```sparql
PREFIX ontoaif: <https://w3id.org/ontoaif/>
PREFIX rdfs:    <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?label ?typeLabel WHERE {
  VALUES ?type { ontoaif:ONTOAIF_0000019    # AI factory
                 ontoaif:ONTOAIF_0000020 }  # AI factory antenna
  ?node a ?type ;
        rdfs:label ?label .
  ?type rdfs:label ?typeLabel .
}
ORDER BY ?typeLabel ?label
```

Sample output (32 rows):

| label | typeLabel |
|---|---|
| AI Factory Austria | AI factory |
| AI Factory France | AI factory |
| BSC AI Factory | AI factory |
| … | … |
| AI Factories Antenna - Latvia | AI factory antenna |
| … | … |

SLAIF service offerings, their providers and the providers' consortium roles:

```sparql
PREFIX ontoaif: <https://w3id.org/ontoaif/>
PREFIX owl:     <http://www.w3.org/2002/07/owl#>
PREFIX rdfs:    <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?title ?providerLabel ?roleTypeLabel WHERE {
  ?offering ontoaif:ONTOAIF_0000013 ?provider ;          # is provided by
            ontoaif:ONTOAIF_2000088 ?title .             # has service title
  ?provider a ontoaif:ONTOAIF_0000002 ;                  # organization
            rdfs:label ?providerLabel .
  ?provider (owl:sameAs|^owl:sameAs)? ?networkOrg .      # same organisation in the network ABox
  ?networkOrg ontoaif:ONTOAIF_0000010 ?role .            # has role
  ?role a ?roleType .
  ?roleType rdfs:subClassOf* ontoaif:ONTOAIF_0000027 ;   # consortium member role
            rdfs:label ?roleTypeLabel .
  FILTER (?roleType != ontoaif:ONTOAIF_0000027)
  FILTER (lang(?providerLabel) = "en" && lang(?title) = "en")
}
ORDER BY ?providerLabel ?title
```

Sample output (178 rows):

| title | providerLabel | roleTypeLabel |
|---|---|---|
| AI and Language Technologies | Academic and Research Network of Slovenia | consortium participant role |
| Building a Data Culture: Data Collection, Management and Preservation | Academic and Research Network of Slovenia | consortium participant role |
| … | … | … |

---

## Evaluation

- **OWL 2 DL and consistency.** The ontology with all imports conforms to the OWL 2 DL profile
  (OWL API profile checker). HermiT finds it consistent, with no unsatisfiable classes.
- **Competency questions.** Six competency questions were formalised as SPARQL 1.1 queries and run
  on the SLAIF knowledge graph. Two were fully answered (the offerings of a network node; providers
  and their consortium roles), two partially (GPU offerings and their computing systems; providers
  and contact persons) and two remained unanswered, because the data do not record payment
  conditions or knowledge levels.
- **Population coverage.** All 177 SLAIF offerings have a title, a provider and a catalogue entry.
  Coverage of the other attributes depends on what the source forms collected.
- **Modelling pitfalls (OOPS!).** Twelve types of potential pitfalls were reported. Both critical
  ones concern the RO relation *located in*, imported through IAO.
- **FAIRness (FOOPS!).** In file-upload mode, the network module scores 0.834 and the service module
  0.817.

---

## Known limitations

- **Payment conditions.** Charges and payment terms are not yet modelled, so the ontology cannot
  answer which offerings are free of charge.
- **Infrastructure used by an offering.** Offerings are not yet linked directly to the computing
  system used to deliver them; only the provider's infrastructure is known.
- **Gaps in the SLAIF data.** No educational offering has a knowledge level, contact persons are
  recorded only for educational offerings, and only one offering is linked to its underlying service.
- **One factory module.** SLAIF is the only factory module so far; reuse by other AI Factories has
  not yet been evaluated.
- **Language.** Terms have English labels and definitions. The SLAIF data has English and Slovenian
  titles.

Issues and pull requests are welcome.

---

## Versioning and contributing

OntoAIF follows [semantic versioning](https://semver.org/):

- A **major** release introduces backward-incompatible changes.
- A **minor** release adds new terms.
- A **patch** release corrects labels, definitions and annotations.

Each module carries its own version IRI and version number. Deprecated terms keep their identifiers
and are marked with `owl:deprecated` and, where applicable, *term replaced by* (`IAO:0100001`).
Every release is archived on [Zenodo](https://doi.org/10.5281/zenodo.25024830) with a DOI of its
own; the concept DOI always resolves to the latest version.

Please report problems or propose new terms through
[GitHub issues](https://github.com/marmit92/ontoaif/issues). Changes are submitted as pull requests
and are reviewed by a second maintainer before they are merged. Before a release, the modules are
checked for OWL 2 DL conformance, logical consistency (HermiT), modelling pitfalls (OOPS!) and the
competency-question queries.

---

## Related resources

- **SLAIF Semantic Catalogue**: <https://www.slaif.si/services>
- **SLAIF documentation portal**: <https://doc.slaif.si>
- **AI Factories (EuroHPC JU)**: <https://www.eurohpc-ju.europa.eu/ai-factories_en>
- **EOSC Service Profile**: <https://eosc-service-profile.readthedocs.io/en/5.0/>
- **Registration of EOSC Service Catalogues in the EOSC EU Node**: <https://doi.org/10.5281/zenodo.23494460>
- **BFO**, **IAO**, **RO** (OBO Foundry): <https://obofoundry.org/>

---

## How to cite

If you use OntoAIF, please cite it as follows (see also [`CITATION.cff`](CITATION.cff)):

> Bernardič, Š., Mitev, M., Kocevska, T., Džeroski, S., Panov, P. (2026). **OntoAIF: An Ontology
> for Describing AI Factory Services.** Zenodo. <https://doi.org/10.5281/zenodo.25024830>

```bibtex
@misc{ontoaif2026,
  author    = {Bernardi{\v{c}}, {\v{S}}pela and Mitev, Martin and
               Kocevska, Teodora and D{\v{z}}eroski, Sa{\v{s}}o and
               Panov, Pan{\v{c}}e},
  title     = {{OntoAIF}: An Ontology for Describing {AI} Factory Services},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25024830},
  url       = {https://w3id.org/ontoaif/}
}
```

<!-- Add the reference to the OntoAIF paper here once it is published. -->

---

## Authors and contact

- **Špela Bernardič** ([ORCID](https://orcid.org/0009-0007-3437-195X)) — Jožef Stefan Institute, Ljubljana, Slovenia — spela.bernardic@ijs.si
- **Martin Mitev** ([ORCID](https://orcid.org/0009-0004-7697-7536)) — Jožef Stefan Institute, Ljubljana, Slovenia — martin.mitev@ijs.si
- **Teodora Kocevska** ([ORCID](https://orcid.org/0000-0002-9262-1079)) — Jožef Stefan Institute, Ljubljana, Slovenia — teodora.kocevska@ijs.si
- **Sašo Džeroski** ([ORCID](https://orcid.org/0000-0003-2363-712X)) — Jožef Stefan Institute, Ljubljana, Slovenia — saso.dzeroski@ijs.si
- **Panče Panov** ([ORCID](https://orcid.org/0000-0002-7685-9140)) — Jožef Stefan Institute, Ljubljana, Slovenia — pance.panov@ijs.si

Questions and proposals for new terms can be sent to any of the authors by email or submitted as
[GitHub issues](https://github.com/marmit92/ontoaif/issues).

---

## License

OntoAIF is released under the
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (see [`LICENSE`](LICENSE)). The external modules keep the licences of their sources.

---

## Acknowledgements

OntoAIF is developed at the Jožef Stefan Institute within the Slovenian AI Factory
([SLAIF](https://www.slaif.si/)), Task 3.3. SLAIF has received funding from the European High
Performance Computing Joint Undertaking under grant agreement No. 101254461. The project is funded
by the Ministry of Education, Science and Youth of the Republic of Slovenia and by the Horizon Europe
Programme of the European Union.
