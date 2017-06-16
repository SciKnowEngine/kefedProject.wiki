# Basic plan + capabilities 

We use the mxgraph application platform as the base for the application with the following components:

1. list of resources on the left : drawn from OBI terms + capability of adding new elements.
     - use the basic element set of graphics
2. main drawing palette with drag and drop from the left hand panel of resources
     - move elements around
     - draw edges between nodes: 
         - [variable] ---parameterize--> [material-entity/measurement-datum/planned-process]
         - [material-entity/measurement-datum] ---is_specified_input_to --> [planned-process]
         - [planned-process] ---is_specified_output_of --> [material-entity/measurement-datum]
         - [planned-process] ---provides_input_to --> [planned-process]
3. edit / add metadata to each element
     - variables link to value specifications
     - material-entity links to the terminology + names etc. 
     - planned-process links to terminology + names etc. 
4. Capability to save + load KEfED model to the underlying database 
5. Create an organization of models on the server based on 'Study Design'.
6. Zoom into the sub-processes in a service process to nest models together.
7. Functions that are implemented in the `draw.io` / `mxGraph` interface:
![Menubar](documents/menubar.png)
     - This includes Zoom, Undo/Redo and Menu items
-----
# Milestones

1. ~Basic interface design template complete~.
2. ~Drag and drop functionality with basic elements complete.~
3. Drag and drop functionality with OBI elements complete.
4. Manual construction of an OBI-compatible model complete
5. Storage and retrieval of an OBI-compatible model complete.
6. Implement methods for defining sub-processes within a process.

7. Develop the spreadsheet component.

# Technical Programming Elements

1. Polymer to provide interactions with DIG
    1. (https://github.com/SciKnowEngine/digapp-ht)
1. GraphMX / draw.io interface
    1. (https://github.com/jgraph/mxgraph)
1. Ontologies (OBI + ECO)
    1. OBI: (http://obi-ontology.org/) 
    1. Use the OWL-api library to work with ontologies in Java  (http://owlapi.sourceforge.net/)
    1. Use Blazegraph system for linked data (blazegraph.com)
1. Spring Boot for the server side of the system 