Basic design of the data model in the software. Ideally, I would like to store the data as JSON-LD formatted as 'kefed-extended-OBI' data, based on the core OBI ontology with a relatively small number of extensions defined for KEfED.

![Data Model](documents/kefed_iedb_dataModel.png)

In order to make this representation as *explicit* as possible, when instantiated for the example presented from the Richardson et al. 1998, the data look like this (for a single line in the data table). Note also that this reflects a calculation that aggregates the data over all entries in the table. The data in the papers themselves are MUCH more complex and have a more detailed data structure.  

![Example](documents/kefed_iedb_data_example.png)
[\[full-size image\]](documents/kefed_iedb_data_example.png)

This is essentially an extension of the initial work from modeling the 4 study papers (with some key differences). This forms the basis for our Karma-based modeling of actual data from the IEDB publicly-released database.  