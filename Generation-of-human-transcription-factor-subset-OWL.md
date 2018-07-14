### 1. Ontology mapping 

* Mapped transcription factor terms to [Human Transcription Factor (HTF)](http://www.ontobee.org/ontology/tfclass_human) [[Ref](http://nar.oxfordjournals.org/content/41/D1/D165.long)] and [Protein ontology (PR)](http://www.ontobee.org/ontology/PR) 
* Mapping results are available on the file [HaibSydhTfbs_ontology_mappings.xlsx](https://github.com/EGO-ontology/EGO/blob/master/ontology/doc/HaibSydhTfbs_ontology_mappings.xlsx)
* A total of 117 transcription factors found mapped terms in HTF. For those cannot find the mapped terms, the parents in HTF were identified.
* Out of 168 transcription factors, 167 found mapped ontology terms in PR.

### 1. Retrieve mapped terms from HTF and PR using Ontofox
* Ontofox input file for HTF is [HTF_input.txt](https://github.com/EGO-ontology/EGO/blob/master/ontology/src/Encode_HTF/OntoFox_input/HTF_input.txt)
* 

3. Replace HTF IRI by PR IRI using Ontobull, using PR labels and definitions of mapped PR terms

4. Remove unused HTF terms and clean up terms under other category

5. Assign EGO terms to those HTF term IRIs, using Ontobull (IRI replacement), and reuse HTF labels when no mapped PR terms, need to improve in future.

6. integrate to EGO 

Make CLO subset
1. Ontology mapping (mapped to CLO)

2. Retrieve subset from CLO using OntoFox, merged to EGO CLO Ontofox input file

3. import to EGO

Need to do:
- Add Encode label to HTF and CLO terms
- Add logical axioms to HTF category, binding domain, contains Secondary structure, 