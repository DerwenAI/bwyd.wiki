# Metadata Application Profile

## Introduction
(**DRAFT**)

The following provides a concise [SKOS-based taxonomy](https://www.w3.org/2004/02/skos/) used for representing the computable semantics of Bwyd-based culinary notes in [RDF](https://www.w3.org/RDF/).

![ ](https://img.shields.io/github/v/tag/DerwenAI/bwyd)

_Namespace:_ <https://github.com/DerwenAI/bwyd/wiki/ns#>  
_Suggested prefix:_ [`bwyd:`](https://prefix.cc/bwyd)  
_Source:_ <https://github.com/DerwenAI/bwyd/blob/main/domain.ttl>  
_Updated:_ 2026-07-10  
_Authors:_ [Paco Nathan](https://github.com/ceteri)

### Purpose of this document

A _metadata application profile_ (MAP) is a specification which describes how metadata standards should be used within a specific application, project, or community context.
This provides a bridge between general-purpose metadata standards and the real-world practices for a given domain.
Instead of inventing an entirely new metadata schema, a **MAP** serves to:

* _select elements from existing metadata standards_ -- e.g., [SKOS](https://www.w3.org/2009/08/skos-reference/skos.html#), [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), [WCO](https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/), etc.
* _refine the meaning of the elements used_ -- e.g., require that `dcterms:creator` must be a person, not an organization.
* _constrain usage_ -- e.g., requiring particular fields, limiting values to controlled vocabularies, etc.
* _extend with local elements as needed_.

---

## Classes
