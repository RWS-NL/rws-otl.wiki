## Ontologies published on GitHub
- GO Ontology 
   - [GitHub repository](https://github.com/geneontology/go-ontology)
   - [Ontology Editors Daily Workflow](http://wiki.geneontology.org/index.php/Ontology_Editors_Daily_Workflow)
   - [Editing the Ontology](http://wiki.geneontology.org/index.php/Ontology_Development#Editing_the_Ontology), [Protégé 5.5 setup](http://wiki.geneontology.org/index.php/Protege5_5_setup_for_GO_Eds#Installing_plugins)
- EDAM 
   - [GitHub repository](https://github.com/edamontology/edamontology)
   - [developers guide](https://edamontologydocs.readthedocs.io/en/latest/developers_guide.html)
- Envo 
   - [GitHub repository](https://github.com/EnvironmentOntology/envo)
   - [wik](https://github.com/EnvironmentOntology/envo/wiki) 
- MobiVoc, [GitHub repository](https://github.com/vocol/mobivoc)
- Music ontology, [GitHub repository](https://github.com/motools/musicontology)


## Git4Voc: Git-based versioning for collaborative vocabulary development [[ref]](https://arxiv.org/pdf/1601.02433.pdf)
- Paper presenting guidlines on how Git can be adopted for vocabulary development 
- Tool independece problems are avoided by using Turtle format
- Modularity:
> **The complete vocabulary is contained in one single file** 
When the vocabulary is small (e.g. contains less than 300 lines of code) and represents a domain which cannot be divided in sub domains, it should be saved within one single file. If the number of contributors is relatively small and the domain of the vocabulary is very focused, organizing it into one single file might be possible, even if it exceeds 300 lines of code. \
**The vocabulary is split in multiple files** If the vocabulary contains more than 300 lines of code or covers a complex domain, it should be organized into different sub domains or modules. In this regard, we mapped sub domains with modules. When the sub domains themselves are small enough they should be represented by different files within the parent folder. There exists patterns for vocabulary modularization. \
**Vocabulary modules are stored in files and folders** For huge vocabularies that comprises complex domains, splitting it into files is not sufficient. This would lead to a large amount of files within a single folder. Therefore, if the sub domains are large enough to be split into files they should be represented by folders. Each folder contains files which represents modules. In this case, the folder and file structure should reflect the complex hierarchy of the overall domain.

Requirements of collaborative vocabulary development and how these are supported by Git (from [[ref]](https://arxiv.org/pdf/1601.02433.pdf)): 
| Requirement | Supported by plain Git | Means |
| --- | --- | --- |
| Communication support | + | Issues tracking system offered by hosting platforms GitHub, GitLab, BitBucket |
| Provenance of information | + | Git log and git diff functionality |
| Different roles | + | Further extension by a combination of branching and hooks |
| Workflow independence | + | Git, branching and merging strategies |
| Quality assurance | - | Extended by a combination of hooks and tools like: Rapper, JenaRiot |
| Documentation generation | - | Extended by a combination of hooks, documentation generation tools like: SchemaOrg, Widoco |
| Deltas among releases | - | Extended by a combination of Owl2VCS as an external tool and hooks |
| Editor agnostic | + | Git base functionality |
| Modularity | + | Hierarchy organization of vocabularies where modules are represented by files|
| Multilinguality | + | Hierarchy organization of vocabularies where dedicated files are used for multilinguality |
| Labeling versions | + | Git tag functionality |




