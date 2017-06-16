Here we describe initial KEfED modeling efforts restricted to a set of four papers that are curated into the IEDB. This provides the initial models that we will then attempt to model in a KEfED-enabled OBI-derived formalism.   

Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [Initial papers](#initial-papers)
   * [Week 1](#week-1)
   * [Week 2](#week-2)
   * [Week 3](#week-3)
   * [Week 4](#week-4)
      * [Elements](#elements)
      * [Modeling the Protocol](#modeling-the-protocol)
      * [Modeling how variables parameterize the Protocol Steps](#modeling-how-variables-parameterize-the-protocol-steps)
      * [Rewriting the Richardson et al. example](#rewriting-the-richardson-et-al-example)
         * [Elements](#elements-1)
         * [Protocol](#protocol)
         * [Variables](#variables)
         * [Value Specifications](#value-specifications)
   * [Week 8](#week-8)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# Initial papers

* [PMID 9499101](http://europepmc.org/articles/PMC109540/)
    * Figures 3 and 4, Table 3 challenge assay after immunization
* [PMID 19224639](http://europepmc.org/articles/PMC2759087)
    * Figure 1C and Supporting Information Table 1 challenge assay after immunization
* [PMID 14671086](http://europepmc.org/articles/PMC303425)
    * Figure 1 antigen processing assay
* [PMID 16982895](http://www.jimmunol.org/content/177/7/4577)
    * Table 1 and Figures 1, 2, 3, 4 and 5 x-ray crystallography assay

We will initially focus on Richardson et al 1998 (PMID 9499101) to flesh out in detail.

# Week 1

**Richardson et al 1998 - Fig 3 + 4**

![KEfED model](documents/9499101-fig3+4-kefed.png)
[\[pdf\]](documents/9499101-fig3+4-kefed.pdf)

In discussion with Bjoern and the IEDB team, we need to tailor he model more precisely to the existing representation in IEDB. This includes referring to these elements from IEDB.

1. Record for the paper: (http://www.iedb.org/reference/1006618)
1. Record for the assay: (http://www.iedb.org/assay/1509122)
1. Record for the epiptope: (http://www.iedb.org/epitope/53122)
1. Note that we also want to frame our representation of the assays we are using directly to the structure of the 'Assay Finder' elements in the IEDB interface. 

# Week 2

We redesigned this following feedback in order to match the existing design of the data in IEDB:

![KEfED model](documents/9499101-fig3+4-v2-kefed_model.png)
[\[pdf\]](documents/9499101-fig3+4-v2-kefed_model.pdf)

with the following substructure for each data element.

![KEfED model](documents/9499101-fig3+4-v2-data_structures.png)
[\[pdf\]](documents/9499101-fig3+4-v2-data_structures.pdf)

Furthermore, one of the goals of this modeling work is also to add a 'part-of' relationship where a subsection of a more fine-grained model can be incorporated into a single process. It is currently unclear how to effectively model that in OBI.

![KEfED model](documents/9499101-fig3+4-v2a-kefed_model.png)
[\[pdf\]](documents/9499101-fig3+4-v2a-kefed_model.pdf)

# Week 3

In order to make this more concrete, we now have defined ontological elements for this design based on the OoEVV model \(see [OOEVV Bioportal Page](http://bioportal.bioontology.org/ontologies/OOEVV)\) as expressed in a the following design spreadsheet:

> [GOOGLE DOCS SPREADSHEET](https://docs.google.com/spreadsheets/d/1xug533BenLbluU8Jvbe_FTyVSwtkuG5XtRX7MF3QySg/edit?usp=sharing)

# Week 4

Following feedback about disconnects between our model and the base OBI design and IEDB's implementation of elements of the model. We sought to redefine the KEfED formalism as closely aligned to existing OBI data as possible. 

To attempt to be able to fully express the KEfED methodology, we added some terms to OBI in this extension: [obi_kefed.ttl](documents/obi_kefed.ttl)
Base OBI ontology: [obi.ttl](documents/obi.ttl)
James Overton's example driven from Panepinto 2002 experiment: [Panepinto2002.ttl](documents/Panepinto2002.ttl)

As a worked example for the Richardson paper, we fleshed out the example in diagrams to show how [the model defined above](https://github.com/SciKnowEngine/kefedProject/wiki/Study-Papers#week-2) could be drawn out in this formalism. 

## Elements

Here we show the existing ontological elements we will be using for this example. These are all existing OBI classes. 

<img src="documents/04_core_obi_elements.png" width="550px" />

## Modeling the Protocol 

Again, here are the various classes and Object properties we will be using to model the skeleton of the workflow. 

We provide two extensions to the existing OBI model here: 

1. a `planned process` can `provide input to` and `receive input from` another planned process.
2. We introduce the notion that a `planned process` can `have a first part`, meaning that the parts of a process can have a starting point defined. 

<img src="documents/04_base_obi_protocol.png" width="550px" />

## Modeling how variables parameterize the Protocol Steps 

Following James' work with Panepinto, we here use the three types of variables in a study design (whilst also defining a new class: `study design variable` as the single parent of all three). We also define the `parameterizes` object property to permit such variables to be connected to elements in the workflow. 

Importantly, the relationship between `value specification` and the values that they can take is left open. We will specify it in more detail within our worked example. 

<img src="documents/04_elements_variables_valueSpecs.png" width="550px" />
 
## Rewriting the Richardson et al. example 

Here we define the elements needed for the simple top level Richardson example. 

### Elements

There are new elements:

1. `name measurement datum` and `nominal value specification` classes to denote data that corresponds to named elements. This could be extended to denote naming conventions in various domains. This is different from the `categorical measurement datum` and `categorical value specification` since we are referring to data that are simply names of things rather than being groups of things (note: 'Nominal' might need to be changed, since that has some proscribed meaning corresponding closely to the categorical value specification) 
2. `ontological term value specification` is designed to accommodate the common situation where we want to use an ontological data structure as the value of a given variable.  
3. `natural language measurement datum` and `natural language value specification` classes denote data that corresponds to simple free text in data fields. 

<img src="documents/example_from_9499101_elements.png" width="550px" />

### Protocol

The representation links a `study design` instance to a `protocol` instance. This is `realized` and `concretized` by a single high level `planned process` that denotes the entire workflow. This process is then decomposed by `has part` properties into constituent processes that use the `has specified input` and `has specified output` properties to denote interactions with lower-level `planned process` instances. 

We also use the `is first part of` property to denote the starting point of the process (which is crucial for metadata propagation).    

<img src="documents/example_from_9499101_protocol.png" width="550px" />

### Variables

Here, we define several instances of the 'study design constant variable`, 'study design independent variable`, and `study design dependent variable` classes and link them using our new `parametrizes` object property to elements of the protocol. 

<img src="documents/example_from_9499101_protocol+variables.png" width="550px" />

### Value Specifications

Finally, we specify various value specifications, with some informal attempts to provide details of specifications for specific data types. At present, we specify the `immunogen` and `antigen` variables by pointing to an appropriate instance 
of an immunogen or antigen class as specified in OBI. 

<img src="documents/example_from_9499101_variables+valueSpecs.png" width="550px" />

Note that this representation only represents a set of possible experiments that could be performed by laying out the study design and protocol and saying what potential values each constant, parameter and measurement could take. Under KEfED, this would then be instantiated by performing metadata propagation from the start of the protocol to any dependent variables that provide measurements. 

The end product of this work is this model: [pmid9499101_f3+4.ttl](documents/pmid9499101_f3+4.ttl)

# Week 8
Following development for a couple of weeks on getting the underlying data model / schema sorted out for the KEfED interface, we started working with the data from the IEDB system to act as a suitable target for the overall project. 

James Overton was kind enough to specify a query that we can process on the server (with 3 added columns for the measurement outcome):

```

-- Use the reference_id to select from the `bcell` table.
-- Looking at https://github.com/SciKnowEngine/kefedProject/wiki/Study-Papers#week-2
-- these are approximately the columns we want:

SELECT

  -- article 
  article.pubmed_id,
  article.reference_id,
  
  -- host
  bcell.h_organism_id AS host_taxon_id,
  bcell.h_age AS host_age,

  -- in vivo process 1
  bcell.iv1_process_type,
  bcell.iv1_adjuvants,
  bcell.iv1_route,
  bcell.iv1_dose_schedule,

  -- iv1 immunogen
  iv1_immunogen.object_type AS iv1_immunogen_type,
  iv1_immunogen.object_sub_type AS iv1_immunogen_sub_type,
  iv1_immunogen.object_description AS iv1_immunogen_description,
  iv1_immunogen.organism_id AS iv1_immunogen_organism_id,

  -- iv1 immunogen containing object
  iv1_container.object_type AS iv1_container_type,
  iv1_container.object_sub_type AS iv1_container_sub_type,
  iv1_container.object_description AS iv1_container_description,

  -- antibody
  bcell.ab_type,
  bcell.ab_materials_assayed,
  bcell.ab_immunoglobulin_domain,

  -- antigen
  antigen.object_type AS antigen_type,
  antigen.object_sub_type AS antigen_sub_type,
  antigen.object_description AS antigen_description,
  antigen.organism_id AS antigen_organism_id,

  -- assay
  assay_type.obi_id AS assay_type,
  assay_type.assay_type AS assay_type_name,

  -- results
  bcell.as_num_subjects AS num_subjects,
  bcell.as_num_responded AS num_responded,
  bcell.as_response_frequency AS response_frequency,
  bcell.as_location AS location,
  bcell.as_char_value AS char_value,
  bcell.as_num_value AS num_value,
  bcell.as_inequality AS inequality,
  bcell.as_type_id AS type_id
  
  
FROM bcell
LEFT JOIN assay_type ON bcell.as_type_id = assay_type.assay_type_id
LEFT JOIN object AS iv1_immunogen ON bcell.iv1_imm_object_id = iv1_immunogen.object_id
LEFT JOIN object AS iv1_container ON bcell.iv1_con_object_id = iv1_container.object_id
LEFT JOIN object AS antigen ON bcell.ant_object_id = antigen.object_id
LEFT JOIN article ON bcell.reference_id = article.reference_id
WHERE assay_type.assay_type = "in vivo assay" 
and article.pubmed_id = 9499101;
```
This returns all data from the relevant epitope page pertaining to a given reference based on the high-level design pattern we developed on the call last week. 

What we can now do is map this directly to a linked data version using Karma!

