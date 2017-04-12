Provide free-text definitions for all codewords
This step simplifies subsequent annotation steps by removing the need to look up definitions in external sources such as journal article. It provides a minimal, human-readable, semantic definition of the model.

Collect from source publication(s), in-line comments, communication with authors, etc.
Spell out acronyms
Do not require model users to go elsewhere to understand the biophysical meaning of a codeword or sub-model

Confirm auto-added physical property annotations; add manually as needed
SemGen will attempt to accurately identify the OPB:Physical property that a codeword represents based on the codeword’s physical units and its mathematical relationship to other codewords;  however, this will not always be 100% accurate.

Always use an OPB term
In ambiguous cases, SemGen will not include a property annotation; it will be the user’s responsibility to specify it. In the future SemGen will offer suggestions on which OPB terms might be appropriate.

Annotate codewords that are properties of physical entities
Use the following recommended reference ontologies or create a custom term if an ontology term with the precise meaning is not available:

Foundational Model of Anatomy (FMA) for macromolecular structures on up
Mouse Adult Gross Anatomy (MA) ontology for rodent-specific anatomy
Cell Type Ontology (CL) for cell types not provided by the FMA
GeneOntology:cellular component for subcellular structures not in the FMA
Protein Ontology (PR) for proteins
Chemical Entities of Biological Interest (ChEBI) for atoms and small molecules (e.g. metabolites)

Annotate codewords that are properties of physical processes

Always create a custom term for physical processes. Provide a precise, human-readable definition for the new term. Define the term logically by specifying the thermodynamic sources, sinks and any mediating entities that participate in the process (SemGen provides an interface for this that allows the user to select from the physical entities entered in step 3). 

Rationale: Currently there is no reference ontology for multi-scale biological processes that associates the processes with their physical entities participants. This information is crucial for automating model composition because it indicates how the processes affect the thermodynamic states of the physical entities in the system. This information is also critical for intelligently re-formulating conservation and flow equations during the model merging process. The long-term vision is to eventually create a reference ontology of logically-defined biological processes by “harvesting” the custom process terms in SemSim models and aggregating them into a single knowledge base.

If the process is not thermodynamically conserved, what do we do? consumers and producers? 

Annotate codewords that are properties of constitutive dependencies
These may not need to be annotated.
What about OPB:Fluid_resistances?


Delineate and annotate sub-models
A SemSim sub-model is defined as a model section comprised of one or more codewords and the computations that solve them. Any codewords required for these computations, but which are not explicitly included in the sub-model, must go “along for the ride” as input parameters.

Provide a free-text definition for the sub-model
Identify the codewords in the sub-model and any sub-models that it subsumes

Provide model-level annotations
These are annotations that apply to the model as a whole - curatorial metadata, etc.

Describe the taxon in which the simulated processes occur using an NCBI organismal taxonomy reference term
Provide the PubMed ID and title of the model’s reference publication
Provide a list of authors associated with the model
Provide the contact name and email for those who annotated the model (vCard format as used in SBML and CellML?)
Provide a description of the model (the reference publication abstract could be used). Try to keep under 300 words
Enter any other high-level annotations that precisely describe the collection of processes simulated by the model (for example, a glycolysis model could have the annotation GO:glycolysis).
Others? Cut some of the above?
Rules of thumb
Be as precise as possible with your annotations
Use a composite annotation wherever possible
If the codeword’s meaning cannot be captured with the composite annotation structure, use a singular annotation term that provides a precise definition (what are the recommended ontologies for this? SNOMED? NCI Thesaurus?)  
Assert all custom entities and processes as a subclass of some reference ontology concept so that software tools can assess their semantic context. Should we use identifiers.org/isVersionOf for this?

We want SemGen to guide and constrain the annotation process to help achieve a high level of quality and consistency in semantic annotation. If you have suggestions about how to improve quality and/or consistency, please contact Maxwell Neal: mneal { at } uw [ dot ] edu.  
