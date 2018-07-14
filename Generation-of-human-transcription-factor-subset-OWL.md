### 1. Ontology mapping for transcription factors used in Encode datasets

* Mapped transcription factor terms to [Human Transcription Factor (HTF)](http://www.ontobee.org/ontology/tfclass_human) [[Ref](http://nar.oxfordjournals.org/content/41/D1/D165.long)] and [Protein ontology (PR)](http://www.ontobee.org/ontology/PR) 
* Mapping results are available on the file [HaibSydhTfbs_ontology_mappings.xlsx](https://github.com/EGO-ontology/EGO/blob/master/ontology/doc/HaibSydhTfbs_ontology_mappings.xlsx)
* A total of 117 transcription factors found mapped terms in HTF. For those cannot find the mapped terms, the parents in HTF were identified.
* Out of 168 transcription factors, 167 found mapped ontology terms in PR.

### 2. Retrieve mapped terms from HTF and PR using Ontofox
* Ontofox input file for HTF is [HTF_input.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoFox_input/HTF_input.txt), the labels used in HTF are extracted as annotationProperty "Label in HTF ontology" of the term.
* Ontofox output OWL file for HTF is [HTF_subset.owl](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoFox_output/HTF_subset.owl)
* Ontofox input file for PR is [PR_input.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoFox_input/PR_input.txt), the extracted PR terms are extracted under the identified HTF categories. For those terms without mapped HTF terms, they are extracted under a placeholder term.
* Ontofox output OWL file for PR is [PR_import.owl](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoFox_output/PR_import.owl)

### 3. Replace HTF IRIs by PR IRIs of terms in the HTF_subset.owl using Ontobull
* The HTF IRIs to PR IRIs mapping file used as Ontobull input file is available on [HTF2PR_mappings.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoBull_input/HTF2PR_mappings.txt)

### 4. Merged extracted HTF and PR subsets
* Remove placeholder term in PR.owl
* Merged HTF_subset.owl and PR.owl
* Notes: The classification of transcription factors are based on HTF but the PR labels and definitions for the transcription factors are used in EGO when they are available.

### 5. Clean up
* Remove unused HTF categories retrieve using Ontofox and clean up term Hierarchy based on ontology principal (e.g. not ontology terms that are classified as "other")
* The initial EGO transcription factors OWL file is [Encode_HTF.owl](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/Encode_HTF.owl)
