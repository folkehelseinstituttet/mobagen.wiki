<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Introduction](#introduction)
    - [DISCLAIMERS](#disclaimers)
    - [Changelog](#changelog)
    - [Naming conventions and historical comments](#naming-conventions-and-historical-comments)
- [About the QC](#about-the-qc)
    - [Software](#software)
- [Documentation valid for all data-sets](#documentation-valid-for-all-data-sets)
    - [raw-data](#raw-data)
        - [idat files](#idat-files)
        - [Sample-sheets](#sample-sheets)
    - [QC](#qc)
        - [input](#input)
        - [results](#results)
        - [input](#input-1)
- [Individual datasets](#individual-datasets)
    - [met001 (only idat files)](#met001-only-idat-files)
    - [met002 (only idat files)](#met002-only-idat-files)
    - [met003 (result prototype)](#met003-result-prototype)
    - [met004 (only idat files)](#met004-only-idat-files)
    - [met005 (only idat files)](#met005-only-idat-files)
    - [met006 (only idat files)](#met006-only-idat-files)
    - [met007 (only idat files)](#met007-only-idat-files)
    - [met008 (only idat files)](#met008-only-idat-files)

<!-- markdown-toc end -->

# Introduction
This page is about methylation data found on p229methylation/data/durable/Datasets on TSD.
As of September 2020 the data is neither complete nor in it's final
form, the same disclaimers exists as for the corresponding GWAS data in [MoBa Genetics
1.5](MoBaGenetics1.5)

We currently (October 2021) work on publishing raw data for the sets
described below, and hope to have published QC versions of these sets within the year.

Data will be available on 
TSD infrastructure and contracts forces us to wait. Furthermore, our
main effort has been put in GWAS data. We expect at least Methylation
raw data to be published before end of 2021.

## DISCLAIMERS
We have not completely decided what the final 'product' is - this
includes details about duplicate samples and how they will be
handled. It has no practical implications for now - but be warned as
an idat-file can disappear or a samplesheet might change a little ...

## Changelog
We are maintaining a [changelog for methylation data](ChangelogMethylation)

## Naming conventions and historical comments

Various
[PACE](https://www.niehs.nih.gov/research/atniehs/labs/epi/pi/genetics/pace/projects/index.cfm)
publications/projects have historically denoted methylation sets from
MoBa by MoBa-1, MoBa-2 etc. This may later create confusions with
other non-methylation such as GWAS, so we have introduced met001, met002 as naming
convention for methylation data. In the same line of thoughts, GWAS
(snpArray) data will be called snp001, snp002.

To keep the naming confusion to a minimum, met001 will correspond to
MoBa-1 and so on.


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
will be deleted and the QC-rerun. This will be done in suitable
intervals.


# Documentation valid for all data-sets
Every data-set will be found on its own sub-directory under Datasets.
They are organized by batches named Met*nnn*. This section is about info valid on for all sets.


## raw-data
These data are almost as delivered by the lab that processed the
underlying biological material. We might have done some minor renaming
in order to protect/standardize IDs, as well as flatten out the
directory structure.  We will also remove participants who has
withdrawn from the cohort.

This makes it possible for you to run your own QC, or reuse those make
of others, such as [this one]
(https://github.com/bhklab/illuminaEPICmethylation). NIPH/MoBa cannot
not give you any support here of course.


### idat files
Red/Green files are found under the idats directory. So is the
corresponding samplesheet, typically called sampleSheet\_met*nnn*.csv.

We are aiming to have sample-files that contain the same information
as found on the [Illumina sample sheet
format](https://sapac.support.illumina.com/content/dam/illumina-support/documents/documentation/software_documentation/genomestudio/genomestudio-2011-1/genomestudio-gx-module-v1-0-user-guide-11319121-a.pdf) -
see appendix A.

We will try to include optional but relevant fields as sample
plate/well, and extra information that the scanning lab gave us will
usually be left untouched. We can however not give you any support on
these fields.

Whenever Sex is included (it will normally be for methylation data), M
means Male and F Female. Unknown might be both U or missing. 

For sets that contain both children and parents, you might see 3 directories:
- idats (all the individuals)
- idats_child (only childs, files are softlinks to the ../idats directory)
- idats_parents (left as an exercise for the reader)

The subsets also contain the corresponding sampleSheets.

### Sample-sheets
Sample-sheets might be augmented with extra information such as sex and
[sampleTypes](sampleTypes) describing where the DNA was extracted
from. This information comes from the NIPH biobank.

## QC 
(Warning! This section is still being discussed - it is published here in order
to facilitate discussion. Think of it as a (very light) RFC.)

### input
Parameters used during the QC, relevant for this data-set. More documentation to come
### results
Results of the QC. More documentation to come

(To be decided) A file (possibly named
metxxx\_4\_detection\_pvalues.csv ) contains a matrix of all the
individuals (columns) vs [CpGs](https://en.wikipedia.org/wiki/CpG_site) probabilities (rows).

### input
The yaml-files found here document various parameters used during the QC like, QC thresholds and
methylation-chip used.

The globalConfig.yaml (might be moved)
should be identical for all sets.  The met*xxx*\*.yaml files are
specific for the set. Some sets are split into child and parents, this
being reflected in the yaml-files.

Files named \*\_manual\_remove\_samples\_bad\_density.txt are actually
result of the QC, documenting what samples were removed due to poor
quality/density. These samples still exist in the [raw-data](#raw-data). 

<Pointers to the QC documentation will be added here>

# Individual datasets

## met001 (only idat files)
* NIPH reference of the project: PDB594/Biobankretrieval 414
* Project lead: Wenche Nystad
* Selection criteria: Asthma
* Processed by lab:
* Chip used: Illumina Infinium 450k BeadChip
* Date scanned: 2011?
* Number of samples: 1204 (including controls and failed/low
  concentration)
* Also referred in literature/other places as MoBa-1

The set contains control-samples as well as samples with errors. Check
 samplesheet comment field for details.  We might clean up the set
 later.

Sample info: Singleton childs only, umbilical cord blood

## met002 (only idat files)
* NIPH reference of the project: PDB1423/Biobankretrieval 574
* Project lead: Wenche Nystad
* Selection criteria: Asthma?
* Processed by lab:
* Chip used: Illumina Infinium 450k BeadChip
* Date scanned: 2013.1.14 - 24.2.2013
* Number of samples: 864 (including controls, failed/low 
  concentration and probably duplicates)
* Also referred in literature/other places as MoBa-2

The samplesheet contains (for now) a column called Best_run. This
might be the result of a previous QC effort. 
We might clean up the set later.

Sample info: Singleton childs only, umbilical cord blood

## met003 (result prototype)
* NIPH reference of the project: PDB1152/Biobankretrieval 555/556
* Project lead: Monica Munthe-Kaas
* Selection criteria: Cancer
* Processed by lab: IARC (Lyon, France)
* Chip used: Illumina Infinium 450k BeadChip
* Date scanned: Between August and December 2013
* Number of samples: 264
* Also referred to as MoBa-3

Note the we currently do not have sample_plate/well info in the
samplesheet. However a plate variable call MoBa1, MoBa2 and MoBa3
indicates that there were 3 runs. These name are not to be confused by
the earlier naming of the sets themselves.

Sample info: Childs only, umbilical cord blood

WARNING: The Sex column in the samplesheet cannot be trusted (always 1)

## met004 (only idat files)
* NIPH reference of the project: PDB2374/Biobankretrieval 972
* Project lead: Siri Håberg
* Processed by lab: Life and Brain Laboratory, Bonn, Germany
* Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3
* Date scanned: 2019.6.3 - 2019.7.4
* Number of samples: 6046

Sample info: Triads with (k1/k2) blood for parents, umbilical cord blood for childs

## met005 (only idat files)

* NIPH reference of the project: PDB2327/Biobankretrieval 1003
* Project lead: Per Magnus
* Processed by lab: Erasmus (Rotterdam, the Netherlands)
* Chip used: Illumina Infinium Human MethylationEPIC BeadChip V1 manifest B5
* Date scanned: 2020.06.24
* Number of samples: 1000

Consists only of mothers

## met006 (only idat files)

**WARNING**: These idats files are corrupt and we are trying to get
new ones from the project (initiated 2021.12.8) 

* NIPH reference of the project: PDB1299/Biobankretrieval 716/717
* Project title: Epigenetic effects of parcetamol during pregnancy and
  the risk of neurodevelopmental disorders (ADHD) in childhood
* Project lead: Robert Lyle
* Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
* Chip used: Illumina Infinium 450k BeadChip
* Date scanned: 2015
* Number of samples: 384
* Selection criteria: 

Sample info: Childs only, umbilical cord blood

## met007 (only idat files)
* NIPH reference of the project: PDB1299/Biobankretrieval 943
* Project title: Epigenetic effects of parcetamol during pregnancy and
  the risk of neurodevelopmental disorders (ADHD) in childhood
* Project lead: Robert Lyle
* Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
* Chip used: Illumina Infinium Human MethylationEPIC BeadChip
* Date scanned: April-May 2019
* Number of samples: 261
* Selection criteria: 

Sample info: Childs only, umbilical cord blood

## met008 (only idat files)
* NIPH reference of the project: PDB315/Biobankretrieval 1994
* Project lead: Pål Njølstad
* Processed by lab: Erasmus (Rotterdam)
* Chip used: Illumina Infinium  Human MethylationEPIC BeadChip manifest B5 (???)
* Date scanned: 2021.07.13
* Number of samples: 3741 (?) to be checked

Sample Info: Same as/see met004
