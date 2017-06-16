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





