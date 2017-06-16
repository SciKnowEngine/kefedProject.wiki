# IEDB Data
This is concerned with working with the data from the IEDB system to act as a suitable target for the overall project. 

James Overton specified a query that we can process on the server. We then edited this somewhat with the following columns:

* reference 
* host 
* in vivo process 1
   * adjuvant
   * route
   * dose_schedule
* iv1 immunogen
* iv1 immunogen-containing object 
* antibody
* antigen
* assay
* results

```
-- Given our initial modeling work on Fig 3 + 4 from Richardson 1998, 
-- Use the assay_type to select from the `bcell` table.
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
WHERE assay_type.assay_type = "in vivo assay";
```
This returns all data from the relevant epitope page pertaining to a assay type based on a high-level KEfED design pattern. 

## Data

[\[IEDB Download Page\]](http://www.iedb.org/database_export_v3.php)[\[Schema\]](http://www.iedb.org/doc/iedb_public_erd.pdf)[\[sql dump\]](http://www.iedb.org/downloader.php?file_name=doc/iedb_public.sql.gz)

Data table we use for Karma Modeling: [data_from_james_query_whole_db_invivoassay.csv](documents/data_from_james_query_whole_db_invivoassay.csv)

# Karma Model

![Screenshot](documents/karma_screenshot.png)
[\[png\]](documents/karma_screenshot.png)

The model file for this is here: 

* [data_from_james_query_whole_db_invivoassay.csv-model_part01.ttl.txt](documents/data_from_james_query_whole_db_invivoassay.csv-model_part01.ttl.txt)
