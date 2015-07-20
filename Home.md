# Goals
SemGen 3.0 release goals are in __bold__.

## Modular composition
### Stage development

* __Replace the existing Extractor and Merger tools in SemGen with Stage tool__
    - __Separate extractor logic from the tab UI.__

* __Get the Stage working on non-Windows machines__

* __Improve submodel layouts and rendering performance in Stage__

* __Create PhysioMap visualization for models on the Stage__

### Extraction & Merging

* __Support extraction of original models from a merged model__

* __Improve clean-up of merged models, e.g. removing orphaned parts of model__

* Add capability to add glue code to models or otherwise edit the equations being merged.

* Allow a user to see what changes were made to merge two models

* Identify and quantify semantic similarity between physical properties during SemGen merging tasks. This way, SemGen will be able to recognize potential coupling points between related, but not identical, concepts. We have previously referred to this functionality as a “merging wizard.” We have also previously talked about implementing this wizard as a web service so that it is accessible to OpenCOR users. Establishing semantic similarity between properties requires formalizing and stabilizing the OPB semantic model of property classes and relations; a work in progress but nearing completion.

### Searching

* Create a centralized repository of SemSim models (VPRKB?) and allow SemGen users to search and retrieve models from the repository. We will need to maintain a distinction between the uses/goals of a VPRKB and those of a PhysioMap. Perhaps they can be identical, but VPR use-cases (e.g., mappings to gene DBs) and PhysioMap use-cases (e.g., multiscale reasoning beyond CV use-cases) may require separate, but surely compatible, implementations.

## Annotation
* __Recursive processing of CellML units for automated property annotation__

* __Support search and retrieval of composite annotations that have already been applied to SemSim models (currently, Chris plans to make composites accessible via the VPRKB, then we can provide a mechanism for querying the VPRKB in SemGen).__
    - __Set up server for storing RDF triples.__
    - __Create methods for interfacing with server.__
    - __Create logic for interpreting database format.__

* __Support object property statements on custom physical entities such as part_of__

* __Improved support for ionic and molecular states (bound, total, free, etc.)__

* __Determine if UNIPROT, rather than the Protein Ontology is what we should use for protein terms__

* __Determine if Experimental Factor Ontology is suitable for annotating model experimental conditions. (The Ontology for Biomedical Investigations might be an alternative.)__

* __Refine UI for creating composite annotations without attaching them to codewords/submodels.__

* __MathML equation parsing and display__

* Develop additional methods to make property annotation more automated

* Convert all FMA URI's in previously-annotated models to the new scheme

* <strike>Show process participants in annotation panel</strike>

* <strike>Set highlighted text in the code editor as the free text</strike>

* Copy annotations between codewords

* Paper citations

* Ability to hide codewords/submodels

* User settable flags for annotator lists 

* View Paper in Text Display

* Compile CellML and show equations/compartments (Max: Chris can you explain what you mean a bit more here?)

* Display descriptions in ontology term reference selection dialogs

* Mark codewords using custom annotations such as the provenance for a parameter value

## Model-to-model translation
* __Refine CellML-to-SemSim and SemSim-to-CellML converters to support lossless round tripping between these formats.__

* __Develop SemSim-to-MATLAB converter__

* __Refine SBML-to-SemSim converter__

* Develop SemSim-to-SBML converter

* Allow models originating from CellML to be merged with other models from other formats.

## SemSim API
* __Formally defining and possibly renaming SemSim base object properties__

* Public release of the SemSim API

## General
* Recognize basic mathematical equivalencies (ie: x^-y = 1/(x^y))

* Convert to a project (like JSim) based file format

* Integrate PMR search API _Janet_ into SemGen

* JSim-SemGen integration