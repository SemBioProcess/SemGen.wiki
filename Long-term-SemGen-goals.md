# Goals
SemGen 3.0 release goals are in __bold__.

## Modular composition
### Stage development

* Replace the existing Extractor and Merger tools in SemGen with Stage tool
    - Separate extractor logic from the tab UI.

* <strike>__Get the Stage working on non-Windows machines__</strike>

* <strike>__Improve submodel layouts and rendering performance in Stage__</strike>

* <strike>__Create PhysioMap visualization for models on the Stage__</strike>

### Extraction & Merging

* Support extraction of original models from a merged model

* <strike>__Improve clean-up of merged models, e.g. removing orphaned parts of model__</strike>

* Add capability to add glue code to models or otherwise edit the equations being merged.

* Allow a user to see what changes were made to merge two models

* Identify and quantify semantic similarity between physical properties during SemGen merging tasks. This way, SemGen will be able to recognize potential coupling points between related, but not identical, concepts. We have previously referred to this functionality as a “merging wizard.” We have also previously talked about implementing this wizard as a web service so that it is accessible to OpenCOR users. Establishing semantic similarity between properties requires formalizing and stabilizing the OPB semantic model of property classes and relations; a work in progress but nearing completion.

### Searching

* Create a centralized repository of SemSim models (VPRKB?) and allow SemGen users to search and retrieve models from the repository. We will need to maintain a distinction between the uses/goals of a VPRKB and those of a PhysioMap. Perhaps they can be identical, but VPR use-cases (e.g., mappings to gene DBs) and PhysioMap use-cases (e.g., multiscale reasoning beyond CV use-cases) may require separate, but surely compatible, implementations.

## Annotation
* <strike>__Recursive processing of CellML units for automated property annotation__</strike>

* Support search and retrieval of composite annotations that have already been applied to SemSim models (currently, Chris plans to make composites accessible via the VPRKB, then we can provide a mechanism for querying the VPRKB in SemGen).
    - Set up server for storing RDF triples.
    - Create methods for interfacing with server.
    - Create logic for interpreting database format.

* <strike>__Support object property statements on custom physical entities such as part_of__</strike>

* Improved support for ionic and molecular states (bound, total, free, etc.)

* <strike>__Determine if UNIPROT, rather than the Protein Ontology is what we should use for protein terms__</strike>

* <strike>__Determine if Experimental Factor Ontology is suitable for annotating model experimental conditions. (The Ontology for Biomedical Investigations might be an alternative.)__</strike>

* <strike>__Refine UI for creating composite annotations without attaching them to codewords/submodels.__</strike>

* MathML equation parsing and display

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
* Create unified interchange format for representing models in SemSim which allows lossless conversion between formats.

* <strike>__Refine CellML-to-SemSim and SemSim-to-CellML converters to support lossless round tripping between these formats.__</strike>

* Develop SemSim-to-MATLAB converter

* <strike>__Refine SBML-to-SemSim converter__</strike>

* <strike>Develop SemSim-to-SBML converter</strike>

* <strike>Allow models originating from CellML to be merged with other models from other formats.</strike>

## SemSim API
* <strike>__Formally defining and possibly renaming SemSim base object properties__</strike>

* <strike>Subsume SemSim type constants under enum types.</strike>

* Public release of the SemSim API

## General
* Recognize basic mathematical equivalencies (ie: x^-y = 1/(x^y))

* <strike>Convert to a project (like JSim) based file format</strike>

* Integrate PMR search API _Janet_ into SemGen

* JSim-SemGen integration

* Allow users to define ontologies outside the SemSim canon.