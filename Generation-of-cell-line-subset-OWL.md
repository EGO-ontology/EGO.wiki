### 1. Ontology mapping for cell lines used in Encode datasets

* Mapped cell line terms to [Cell Line Ontology (CLO)](http://www.ontobee.org/ontology/CLO)
* Mapping results are available on the file [HaibSydhTfbs_ontology_mappings.xlsx](https://github.com/EGO-ontology/EGO/blob/master/ontology/doc/HaibSydhTfbs_ontology_mappings.xlsx)
* All of 40 cell lines used in the Encode datasets are found mapped terms in CLO. 

### 2. Retrieve subset from CLO using OntoFox

* Ontofox input file for CLO is [CLO_import.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/OntoFox_input/CLO_import.txt).
* Ontofox output OWL file for CLO is [CLO_import_org.owl](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/imports/CLO_import_org.owl)

### 3. Clean up

* Following ObjectProperty terms are defined as both AnnotationProperty and ObjectProperty
  * http://purl.obolibrary.org/obo/BFO_0000062 preceded by
  * http://purl.obolibrary.org/obo/BFO_0000063 precedes
  * http://purl.obolibrary.org/obo/RO_0002091 starts during
  * http://purl.obolibrary.org/obo/RO_0002222 temporally related to
  * http://purl.obolibrary.org/obo/RO_0000087 has role

* Following terms no labels after extraction
  * http://purl.obolibrary.org/obo/RO_0002161 never in taxon
  * http://purl.obolibrary.org/obo/RO_0002422 logical macro assertion on an object property

* Multiple ontology terms used for same annotation, most are OBO or EFO specific annotations, such as definition.

