### 1. Ontology mapping for cell lines used in Encode datasets

* Mapped cell line terms to [Cell Line ontology (CLO)](http://www.ontobee.org/ontology/CLO)
* Mapping results are available on the file [HaibSydhTfbs_ontology_mappings.xlsx](https://github.com/EGO-ontology/EGO/blob/master/ontology/doc/HaibSydhTfbs_ontology_mappings.xlsx)
* All of 40 cell lines used Encode datasets are found mapped terms in CLO. 

### 2. Retrieve subset from CLO using OntoFox

* Ontofox input file for CLO is [CLO_import.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/OntoFox_input/CLO_import.txt).
* Ontofox output OWL file for CLO is [CLO_import.owl](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/imports/CLO_import_org.owl)


3. import to EGO

Need to do:
- Add Encode label to HTF and CLO terms
- Add logical axioms to HTF category, binding domain, contains Secondary structure, 