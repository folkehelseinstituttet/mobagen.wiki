<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Introduction](#introduction)
- [Documentation valid for all data-sets](#documentation-valid-for-all-data-sets)
    - [raw-data](#raw-data)
        - [idat files](#idat-files)
- [Individual datasets](#individual-datasets)
    - [met005](#met005)

<!-- markdown-toc end -->

# Introduction
This page is about methylation data found on p229methylation/data/durable/Datasets on TSD.
As of September 2020 the data is neither complete nor in it's final
form, the same disclaimers exists as for [MoBa Genetics
1.5](MoBaGenetics1.5)

# Documentation valid for all data-sets
Every data-set will be found on its own sub-directory under Datasets.
They are organized by batches named met_nnn_. On this very page, you will find further information about the batches. 

## raw-data
These data are almost as delivered by the lab that processed the
underlying biological material. We might have done some minor renaming
in order to protect/standardize IDs. 


### idat files
Contains idat files (directory structure can vary) as well as a
samplesheet, typically called sampleSheet\_met_nnn_.csv. 

We are aiming to have sample-files that contain the same information
as found on the [Illumina sample sheet
format](https://sapac.support.illumina.com/content/dam/illumina-support/documents/documentation/software_documentation/genomestudio/genomestudio-2011-1/genomestudio-gx-module-v1-0-user-guide-11319121-a.pdf) -
see appendix A.

We will try to include optional but relevant fields as sample
plate/well, and extra information that the scanning lab gave us will
usually be left untouched. We can however not give you any support on
these fields.


If we have them, manifest (often .bpm) files will be placed here as
well.

# Individual datasets
## met005

* NIPH reference of the project: PDB2327/Biobankretrieval 1003
* Project lead: Per Magnus
* Processed by lab: Erasmus (Rotterdam)
* Chip used: Illumina infinium  methylEPIC v1 manifest B5
* Date scanned: 2020.06.24
* Number of samples 1000



