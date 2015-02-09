### Goals for Auckland (April):#
**Demo model merging, using a new, D3 graphical display for model visualization.**

* Workbench/stage for models and components

**Demo some “interesting” queries over a whole bunch (25 -- 100?) of annotated CellML models.**

-A bit unclear on what is meant by this goal, could someone clarify?

### Long Term Goals:#
**Replace the existing Extractor and Merger tools in SemGen with a single drag-and-drop "Composer" tool that uses D3 visualization to support model extraction and merging workflows.**

* Separate extractor logic from the tab UI.

**Identify and quantify semantic similarity between physical properties during SemGen merging tasks. This way, SemGen will be able to recognize potential coupling points between related, but not identical, concepts. For example, "arterial resistance" and "arteriolar resistance"   A second example: total aortic <flow rate> vs. the same flow rate expressed as the product of a <flow rate per unit area> times a <cross-sectional area> of aorta. We have previously referred to this functionality as a “merging wizard.” We have also previously talked about implementing this wizard as a web service so that it is accessible to OpenCOR users. Establishing semantic similarity between properties requires formalizing and stablizing the OPB semantic model of property classes and relations; a work in progress but nearing completion.**

**Create a centralized repository of SemSim models (VPRKB?). Allow SemGen users to search and retrieve models from the repository. We will need to maintain a distinction between the uses/goals of a VPRKB and those of a PhysioMap. Perhaps they can be identical, but VPR use-cases (e.g., mappings to gene DBs) and PhysioMap use-cases (e.g., multiscale reasoning beyond CV use-cases) may require separate, but surely compatible, implementations.**

**Search and retrieval of composite annotations that have already been applied to SemSim models (currently, Chris plans to make composites accessible via the VPRKB, then we can provide a mechanism for querying the VPRKB in SemGen).**

* Set up server for storing RDF triples.
* Create methods for interfacing with server.
* Create logic for interpreting database format.

**Refine CellML-to-SemSim and SemSim-to-CellML converters to support lossless round tripping between these formats.** 

**Allow models originating from CellML to be merged with other models from other formats.**

**Develop SemSim-to-MATLAB converter**

**Develop SemSim-to-SBML converter**

**Refine SBML-to-SemSim converter**

**Public release of the SemSim API**

***

### Enhancements#

Annotation:
* Show process participants in annotation panel
* Set highlighted text in the code editor as the free text
* Copy annotations between codewords
* Paper citations
* Ability to create composite annotations without attaching them to codewords/submodels.
* Ability to hide codewords/submodels
* User settable flags for annotator lists. 
* View Paper in Text Display
* Compile CellML and show equations/compartments
* Display descriptions in ontology term reference selection dialogs
* Mark codewords using custom annotations

Extractor:

Merger:
* Specify/import model annotations for merged model

SemSim:

General:
* Recognize basic mathematical equivalencies (ie: x^-y = 1/(x^y))