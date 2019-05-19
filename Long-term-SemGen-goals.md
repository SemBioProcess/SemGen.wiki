# Goals

## Modular composition
### Stage development

* <strike>Replace the existing Extractor and Merger tools in SemGen with Stage tool</strike>
    <strike>- Separate extractor logic from the tab UI.</strike>

* <strike>__Get the Stage working on non-Windows machines__</strike>

* <strike>__Improve submodel layouts and rendering performance in Stage__</strike>

* <strike>__Create PhysioMap visualization for models on the Stage__</strike>

### Extraction & Merging

* Support extraction of original models from a merged model

* <strike>__Improve clean-up of merged models, e.g. removing orphaned parts of model__</strike>

* Add capability to add glue code to models or otherwise edit the equations being merged.

* Allow a user to see what changes were made to merge two models

* Identify and quantify semantic similarity between physical properties during SemGen merging tasks. This way, SemGen will be able to recognize potential coupling points between related, but not identical, concepts. We have previously referred to this functionality as a “merging wizard.” We have also previously talked about implementing this wizard as a web service so that it is accessible to OpenCOR users.

### Searching

* Create a centralized repository of SemSim models and allow SemGen users to search and retrieve models from the repository.

## Annotation
* <strike>__Recursive processing of CellML units for automated property annotation__</strike>

* Support search and retrieval of composite annotations that have already been applied to SemSim models.
    - Set up server for storing RDF triples.
    - Create methods for interfacing with server.
    - Create logic for interpreting database format.

* <strike>__Support object property statements on custom physical entities such as part_of__</strike>

* Improved support for ionic and molecular states (bound, total, free, etc.)

* <strike>__Determine if UNIPROT, rather than the Protein Ontology is what we should use for protein terms__</strike>

* <strike>__Determine if Experimental Factor Ontology is suitable for annotating model experimental conditions. (The Ontology for Biomedical Investigations might be an alternative.)__</strike>

* <strike>__Refine UI for creating composite annotations without attaching them to codewords/submodels.__</strike>

* <strike>MathML equation parsing and display</strike>

* Develop additional methods to make property annotation more automated

* <strike>Convert all FMA URI's in previously-annotated models to the new scheme</strike>

* <strike>Show process participants in annotation panel</strike>

* <strike>Set highlighted text in the code editor as the free text</strike>

* Paper citations

* Ability to hide individual codewords/submodels

* User settable flags for annotator lists 

* View Paper in Text Display

* Display descriptions in ontology term reference selection dialogs

* Mark codewords using custom annotations such as the provenance for a parameter value

## Model-to-model translation
* <strike>__Refine CellML-to-SemSim and SemSim-to-CellML converters to support lossless round tripping between these formats.__</strike>

* Develop SemSim-to-MATLAB converter

* <strike>__Refine SBML-to-SemSim converter__</strike>

* <strike>Develop SemSim-to-SBML converter</strike>

* <strike>Allow models originating from CellML to be merged with other models from other formats.</strike>

## SemSim API
* <strike>__Formally defining and possibly renaming SemSim base object properties__</strike>

* <strike>Subsume SemSim type constants under enum types.</strike>

* <strike>Public release of the SemSim API</strike>

## General
* Recognize basic mathematical equivalencies (ie: x^-y = 1/(x^y))

* <strike>Convert to a project (like JSim) based file format</strike>

* Integrate PMR search API _Janet_ into SemGen

* JSim-SemGen integration

* Allow users to define ontologies outside the SemSim canon.