# Goals
## Modular composition
** * Replace the existing Extractor and Merger tools in SemGen with Stage tool**
    **- Separate extractor logic from the tab UI.**

** * Get the Stage working on non-Windows machines**

** * Improve submodel layouts and rendering performance in Stage**

* Identify and quantify semantic similarity between physical properties during SemGen merging tasks. This way, SemGen will be able to recognize potential coupling points between related, but not identical, concepts. We have previously referred to this functionality as a “merging wizard.” We have also previously talked about implementing this wizard as a web service so that it is accessible to OpenCOR users. Establishing semantic similarity between properties requires formalizing and stabilizing the OPB semantic model of property classes and relations; a work in progress but nearing completion.

* Create a centralized repository of SemSim models (VPRKB?) and allow SemGen users to search and retrieve models from the repository. We will need to maintain a distinction between the uses/goals of a VPRKB and those of a PhysioMap. Perhaps they can be identical, but VPR use-cases (e.g., mappings to gene DBs) and PhysioMap use-cases (e.g., multiscale reasoning beyond CV use-cases) may require separate, but surely compatible, implementations.

* Improve clean-up of merged models, e.g. removing orphaned parts of model

* Create PhysioMap visualization for models on the Stage

## Annotation
* Recursive processing of CellML units for automated property annotation

* Develop additional methods to make property annotation more automated

* Convert all FMA URI's to the new scheme

* Support search and retrieval of composite annotations that have already been applied to SemSim models (currently, Chris plans to make composites accessible via the VPRKB, then we can provide a mechanism for querying the VPRKB in SemGen).

    - Set up server for storing RDF triples.
    - Create methods for interfacing with server.
    - Create logic for interpreting database format.

* Support object property statements on custom physical entities such as part_of

* Improved support for ionic and molecular states (bound, total, free, etc.)

* Determine if UNIPROT, rather than the Protein Ontology is what we should use for protein terms

* Determine if Experimental Factor Ontology is suitable for annotating model experimental conditions.

* Show process participants in annotation panel

* Set highlighted text in the code editor as the free text

* Copy annotations between codewords

* Paper citations

* Refine UI for creating composite annotations without attaching them to codewords/submodels.

* Ability to hide codewords/submodels

* User settable flags for annotator lists 

* View Paper in Text Display

*CellML equation parsing and display

* Compile CellML and show equations/compartments

* Display descriptions in ontology term reference selection dialogs

* Mark codewords using custom annotations such as the provenance for a parameter value

## Merging
* Add capability to add glue code to models or otherwise edit the equations being merged.

* Allow a user to see what changes were made to merge two models

## Model-to-model translation
* Refine CellML-to-SemSim and SemSim-to-CellML converters to support lossless round tripping between these formats. 

* Allow models originating from CellML to be merged with other models from other formats.

* Develop SemSim-to-MATLAB converter

* Develop SemSim-to-SBML converter

* Refine SBML-to-SemSim converter

## SemSim API
* Formally defining and possibly renaming SemSim base object properties

* Public release of the SemSim API

## General
* Recognize basic mathematical equivalencies (ie: x^-y = 1/(x^y))

* Convert to a project (like JSim) based file format