# Ontology Process

The process used to define the computable semantics of this domain uses the following steps:

01. Articulate a `bwyd:CompetencyQuestion` to define the need for any new custom term, in both the wiki and the `domain.ttl` file.
02. Research the possible existing controlled vocabularies from which the new term can inherit.
03. Define the term, its preferred title/label in both English and Français, plus its description.
04. Link bidirectionally with the competency questions.
05. Add `dc:identifier` references to both FoodOn and Wikidata.
06. Publish the new definition in the `domain.ttl` file.
07. Define a SHACL shape in the `shapes.ttl` file to constrain the new term and its usage.
08. Populate the knowledge graph from linked data using the ontology defined above.
09. Perform validations of the computable semantics using RDFS, SHACL, etc.
10. Run queries, algorithmic traversals, and GraphRAG questions to substantiate the competency questions.
11. Does anything appear to be incorrectly described, not linked sufficiently, or over-determined?

---
This is based on:

[_The Ontology Pipeline®_](https://lccn.loc.gov/2026945272)  
**Jessica Talisman**  
Technics Publications (2026)