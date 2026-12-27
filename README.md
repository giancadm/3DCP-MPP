# 3DCP-MPP

## Material–Production–Performance Ontology for 3D Concrete Printing

3DCP-MPP is an OWL 2 ontology for representing and connecting material, production and performance knowledge in three-dimensional concrete printing (3DCP). Its organising unit is the **printed specimen as an evidential entity**: material provenance, production conditions, specimen identity, testing processes and measured performance remain connected throughout the quality-assurance record.

This repository supports the general development and application of 3DCP-MPP. The **`BIM-aligned` branch** contains the article-aligned **v0.04** release package: three Turtle ontology files and the accompanying **Ontology Requirements Specification Document (ORSD)**. It is a reproducibility-oriented branch associated with the article *A Material–Production–Performance Ontology for 3D Concrete Printing and Its Alignment with ISO 19650-Based BIM Ontology*. Other branches may contain newer ontology modules, applications and validation assets that are not part of the article release.

## Scope and design principles

The ontology connects three complementary knowledge axes:

- **Material:** printable inks, bespoke and preset formulations, constituent types, reinforcement, fresh-state rheology, stability, workability, printability and buildability.
- **Production:** printing events and the printers, extruders, pumps and mixers mobilised by those events, including device-specific technical attributes.
- **Performance:** fresh and hardened specimens, specimen identifiers and metadata, environmental conditions, testing hardware, testing processes, mechanical performance and the 3DPC Specimen Passport.

The central structure is the cross-axis evidence chain: an ink formulation and its fresh-state characterisation inform a printing event; the event establishes the production context of an identified specimen; subsequent testing associates that specimen with contextualised performance observations; and the Specimen Passport aggregates the resulting evidence.

The ontology deliberately excludes geometric and topological modelling of printed constructs. General information-management concepts—such as projects, teams, actors and common-data-environment workflows—are not duplicated within the fabrication ontology. They are introduced through a separate, non-invasive alignment with the BIM-OIM ontology.

## The `BIM-aligned` branch

This branch preserves the ontology package described in the article. It should be treated as a versioned research artefact rather than as the latest development version of 3DCP-MPP.

The package contains:

| Artefact | Purpose |
| --- | --- |
| `3DCP-MPP_v0.04.ttl` | Standalone Material–Production–Performance core ontology and illustrative ABox. |
| `3DCP-MPP_BIM-OIM_alignment.ttl` | Separate alignment layer containing the integration classes, BIM-OIM mappings and three 3DCP SWRL rules. |
| `3DCP-MPP_v0.04_BIM-aligned.ttl` | Self-contained convenience artefact combining the core, the original BIM-OIM content and the alignment layer. |
| Ontology Requirements Specification Document (ORSD) | Requirements, competency questions, pre-glossary, scope, exclusions and design-level traceability record accompanying the release. |

The ORSD is part of the release documentation. It consolidates the information requirements and design decisions underpinning the ontology; it is not presented as independent practitioner elicitation or as evidence that all competency questions have been executed against populated data.

## Release contents

The article-aligned files have the following entity counts. Counts cover URI-named classes, properties and individuals; the SWRL count also includes blank-node rule representations inherited from BIM-OIM.

| Metric | Core | Alignment | Merged BIM-aligned artefact |
| --- | ---: | ---: | ---: |
| Named classes | 64 | 7 integration classes | 257 |
| Object properties | 35 | — | 111 |
| Datatype properties | 152 | — | 219 |
| Named individuals | 17 | 0 | 34 |
| SWRL rules | 0 | 3 | 22 |
| Class-level BIM-OIM mappings | — | 9 | 9 |
| Property-level BIM-OIM mappings | — | 10 | 10 |

The merged artefact combines 64 core classes and seven integration classes with 186 BIM-OIM classes. Its 22 SWRL rules comprise nineteen inherited BIM-OIM rules or queries and three 3DCP-MPP rules.

## Namespace and serialisation

The canonical 3DCP-MPP namespace is:

```text
http://www.semanticweb.org/giancarlodimarco/ontologies/2026/3/3dcp-mpp#
```

The BIM-OIM namespace is:

```text
http://www.semanticweb.org/adeye/ontologies/2023/7/BIMStandards#
```

The Turtle serialisation uses the prefix `dcp:` for 3DCP-MPP. This differs from the informal `3dcp:` abbreviation used in parts of the article because a legal Turtle prefix cannot begin with a digit. Entity IRIs are unchanged.

All three ontology artefacts are supplied in Turtle (`.ttl`) and can be inspected as RDF/OWL graphs.

## Opening the ontology in Protégé

For immediate inspection, open **`3DCP-MPP_v0.04_BIM-aligned.ttl`** in Protégé. This is the self-contained artefact and is the simplest option for examining the complete class hierarchy, properties, individuals and rules.

The other two files support modular use:

1. Open `3DCP-MPP_v0.04.ttl` to inspect only the core ontology.
2. Keep `3DCP-MPP_v0.04.ttl` and `3DCP-MPP_BIM-OIM_alignment.ttl` in the same directory when opening the alignment file, so that its relative core-ontology import can be resolved.
3. If external imports cannot be resolved in a particular Protégé configuration, use the self-contained BIM-aligned file instead.

Opening an ontology in Protégé displays its SWRL rules but does not, by itself, execute them. Rule execution requires a compatible rule-engine workflow, such as SWRLTab, and is distinct from ordinary description-logic classification.

## BIM-OIM alignment

The alignment is one-directional and non-invasive: 3DCP-MPP classes and properties are declared as subclasses or subproperties of BIM-OIM concepts without redefining either source vocabulary.

The nine class-level mappings establish the following interpretations:

- production and testing hardware as BIM-OIM `Hardware`;
- printing and testing activities as BIM-OIM `Process`;
- the Specimen Passport and ink formulation as BIM-OIM `InformationContainer`;
- a printing commission as a BIM-OIM `Project`;
- a printing crew as a BIM-OIM `TaskTeam`; and
- a testing laboratory as a BIM-OIM `DeliveryTeam`.

The ten property-level mappings connect equipment use to `facilitatedBy`, passport production to `produces`, equipment brand to `hasManufacturer`, and specimen/passport identifier fields to `hasOriginator`, `hasNumber` and `hasEmployerProjectCode`.

Seven integration classes support the bridge: `PrintingProject`, `PrintingTaskTeam`, `TestingLaboratory`, `TestingProcess`, `AuthorisedPassport`, `PrintabilityCompliant` and `IoTEnabledHardware`.

## SWRL rules

The alignment includes three 3DCP-MPP rules.

### A1 passport authorisation

```text
dcp:S_Passport(?s)
∧ bim:hasStatusCode(?s, "A1")
→ dcp:AuthorisedPassport(?s)
```

This rule classifies a Specimen Passport carrying the ISO 19650 status code `A1` as an `AuthorisedPassport`. The status remains a property of the passport; no external authorisation record is created.

### Illustrative printability compliance

```text
dcp:InkR_PrintabilityBuildability(?r)
∧ dcp:hasBuildabilityScore(?r, ?b)
∧ swrlb:greaterThanOrEqual(?b, "0.7"^^xsd:double)
→ dcp:PrintabilityCompliant(?r)
```

The `0.7` threshold is **illustrative, configurable and experimentally uncalibrated**. It demonstrates an operational classification pattern and must not be interpreted as a validated performance standard or as proof of a relationship with hardened-specimen performance.

### IoT-enabled hardware

```text
dcp:hasIoT(?h, "true"^^xsd:boolean)
→ dcp:IoTEnabledHardware(?h)
```

This rule identifies sensor-enabled hardware and provides a semantic connection point for research on closed-loop and adaptive 3DCP.

## Illustrative data and applications

The ABox is illustrative and is not a deployment dataset. It demonstrates how laboratory records can instantiate the ontology, including material types, ink components, a rheological profile and an example Specimen Passport. It does not establish competency-question coverage, empirical validity or community acceptance.

The ontology is intended to support applications such as:

- specimen-level material–production–performance traceability;
- 3DPC Specimen Passport representation and exchange;
- laboratory capability and testing-evidence management;
- semantic queries across ink formulations, production conditions and performance observations;
- information-container governance in ISO 19650-oriented workflows; and
- future connections with adaptive fabrication, digital-twin and external certification infrastructures.

Applications developed on other repository branches may use newer ontology versions. Compatibility with this article-aligned branch should therefore be checked explicitly rather than assumed.

## Validation status

The release has been checked for Turtle parsing, grounded RDF/XML round-trip integrity, identifier punning, mapping counts and SWRL structure. The core and the independently tested bridge passed Pellet consistency and class-satisfiability checks with no unsatisfiable classes. All three 3DCP-MPP SWRL rules produced the expected positive classifications and no classifications for the negative test cases. Temporary rule-test individuals were excluded from the delivered ABox.

Ten inherited datatype restrictions were aligned with their declared property ranges, and ten orphaned duplicate restrictions were removed during preparation of the v0.04 package. These changes address structural conflicts without changing the intended measurements, mappings or rules.

### Inherited BIM-OIM source issue

The original BIM-OIM source contains an independent datatype inconsistency: `bim:IC7` has `bim:hasVolume` value `"4"^^xsd:decimal`, whereas `bim:hasVolume` is declared with range `xsd:string`.

This source axiom is retained unchanged in the self-contained merged artefact to preserve the original third-party content and the non-invasive alignment approach. Consequently, **the complete merged graph must not be described as reasoner-consistent**. The successful consistency and rule results apply to the core and to the independently tested bridge with the required BIM-OIM declarations, not to the unmodified merged source as a whole.

## Evaluation boundaries

Structural integrity, serialisation checks and targeted reasoner tests do not by themselves establish domain adequacy. The following activities remain distinct evaluation tasks:

- executing the competency questions against populated experimental datasets;
- assessing record-completeness requirements and, where appropriate, expressing them through SHACL or another constraint mechanism;
- calibrating operational thresholds against fresh-state and hardened-specimen evidence;
- testing alternative alignment correspondences and unintended logical consequences;
- evaluating conservativity and broader interoperability with other construction vocabularies; and
- undertaking independent expert and practitioner evaluation.

The ORSD documents the requirements and design-level traceability basis for these activities. It should be read alongside the ontology rather than treated as a substitute for empirical evaluation.

## Development and contributions

General ontology development and applications continue on the repository’s other branches. Changes to this `BIM-aligned` branch should be limited to release documentation, reproducibility corrections and explicitly versioned fixes to the article package.

For ongoing development, contributors should:

1. preserve the distinction between core fabrication knowledge, information-management alignment and application-specific data;
2. document new or revised terms against requirements and competency questions;
3. avoid silently renaming established IRIs;
4. keep the BIM-OIM alignment separate and non-invasive;
5. distinguish illustrative values from calibrated or experimentally validated knowledge; and
6. report syntax checks, reasoning results and empirical evaluation separately.

Substantive ontology changes should be released with an explicit version identifier and accompanying change record.

## References

Abanda, F. H., Akintola, A., Tuhaise, V. V., & Tah, J. H. M. (2026). *BIM-OIM ontology for ISO 19650 information management* (Version 01) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.19605035

Di Marco, G., Dounas, T., & Lombardi, D. (2026). Defining a blockchain-verified Specimen Passport for 3DCP standardisation. In *Proceedings of the 2026 European Conference on Computing in Construction*. https://doi.org/10.35490/EC3.2026.452

Di Marco, G. (2026). A digital twin with material characterisation and LLM as high-level orchestrator via few-shot in-context learning for closed-loop control in robotic adaptive 3DCP. *Structural Control and Health Monitoring, 2026*(1), 8514242. https://doi.org/10.1155/stc/8514242

## Attribution and contact

3DCP-MPP is developed within the authors’ research programme on 3D concrete printing standardisation, specimen-level quality assurance and performance-based information management. The BIM-OIM ontology remains a third-party resource; its source and attribution are provided in the references above.

For questions about the ontology, the article-aligned release or related research, contact **Giancarlo Di Marco**, Xi’an Jiaotong-Liverpool University, at **Giancarlo.DiMarco@xjtlu.edu.cn**.
