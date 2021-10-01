<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Introduction](#introduction)
- [About the QC](#about-the-qc)
    - [Software](#software)
    - [The merged set](#the-merged-set)
- [Documentation valid for all data-sets](#documentation-valid-for-all-data-sets)
    - [raw-data](#raw-data)
        - [idat files](#idat-files)
- [Individual datasets](#individual-datasets)
    - [met003 (not ready)](#met003-not-ready)
    - [met004 (not ready)](#met004-not-ready)
    - [met005 (not ready)](#met005-not-ready)

<!-- markdown-toc end -->

# Introduction
This page is about methylation data found on p229methylation/data/durable/Datasets on TSD.
As of September 2020 the data is neither complete nor in it's final
form, the same disclaimers exists as for [MoBa Genetics
1.5](MoBaGenetics1.5)

# About the QC
(QC of data is not yet performed, this section is a teaser of what is
to come. Don't trust anything here for now ... anything can change as
while we are setting this up and checking legal issues).

## Software
We hope to make source code code available on Github, so anyone with
access to the [raw-data](#raw-data) can rerun/tweek the QC. We are
most gratefull for any errors you might find that we can correct.

The QC will probably be run on the [Individual
datasets](#individual-datasets) independently of each others. Each set
is defined as a chunk with no batch-effects in it, suitable for the QC-package.

It is not yet decided what workflow-engine that will wrap the
individual steps together. It could be simply a shell-script, or we
will use [snakemake](https://snakemake.readthedocs.io/en/stable/)

If participant in the MoBa cohort opt to withdraw, their idat-files
will be deleted and the QC-rerun. This will be done in suitable intervals. 

## The merged set
This file contain a matrix of all the individuals vs
[CpGs](https://en.wikipedia.org/wiki/CpG_site).

In addition the raw-data (such as idat-files etc) will be available in
separate directories. See [Documentation valid for all
data-sets](#documentation-valid-for-all-data-sets) below.


# Documentation valid for all data-sets
Every data-set will be found on its own sub-directory under Datasets.
They are organized by batches named met_nnn_. On this very page, you
will find further information about the batches.

This makes it possible for you to run your own QC, or reuse those make
of others, such as [this one]
(https://github.com/bhklab/illuminaEPICmethylation). NIPH/MoBa cannot
not give you any support here of course.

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

## met003 (not ready)
* NIPH reference of the project: PDB1299/Biobankretrieval 716/717
* Project lead: Robert Lyle
* Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
* Chip used: Illumina 450k
* Date scanned: 2015
* Number of samples: 384

## met004 (not ready)
* NIPH reference of the project: PDB1299/Biobankretrieval 943
* Project lead: Robert Lyle
* Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
* Chip used: Infinium MethylationEPIC 
* Date scanned: April-May 2019
* Number of samples: 261

## met005 (not ready)

* NIPH reference of the project: PDB2327/Biobankretrieval 1003
* Project lead: Per Magnus
* Processed by lab: Erasmus (Rotterdam)
* Chip used: Illumina infinium  methylEPIC v1 manifest B5
* Date scanned: 2020.06.24
* Number of samples: 1000



