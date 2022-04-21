<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Introduction](#introduction)
    - [WARNING. PLEASE READ](#warning-please-read)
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
        - [plots](#plots)
            - [sensitive\_plots](#sensitive_plots)
            - [plots](#plots-1)
        - [results](#results)
- [Individual datasets](#individual-datasets)
    - [met001](#met001)
    - [met002](#met002)
    - [met003](#met003)
    - [met004](#met004)
    - [met005](#met005)
    - [met006](#met006)
    - [met007](#met007)
    - [met008](#met008)

<!-- markdown-toc end -->
#+BEGIN_QUOTE 
# Table of content :TOC: 
#+END_QUOTE
- [Table of content](#table-of-content)
- [Introduction](#introduction)
  - [WARNING. PLEASE READ](#warning-please-read)
  - [DISCLAIMERS](#disclaimers)
  - [Changelog](#changelog)
  - [Naming conventions and historical comments](#naming-conventions-and-historical-comments)
- [About the QC](#about-the-qc)
  - [Software](#software)
- [Documentation valid for all data-sets](#documentation-valid-for-all-data-sets)
  - [adm](#adm)
  - [raw-data](#raw-data)
  - [QC](#qc)
- [Individual datasets](#individual-datasets)
  - [met001](#met001)
- [NIPH reference of the project: PDB594/Biobankretrieval 414](#niph-reference-of-the-project-pdb594biobankretrieval-414)
- [Project lead: Wenche Nystad](#project-lead-wenche-nystad)
- [Selection criteria: Asthma](#selection-criteria-asthma)
- [Processed by lab:](#processed-by-lab)
- [Chip used: Illumina Infinium 450k BeadChip](#chip-used-illumina-infinium-450k-beadchip)
- [Date scanned: 2011?](#date-scanned-2011)
- [Number of samples: 1204 (including controls and failed/low](#number-of-samples-1204-including-controls-and-failedlow)
- [Also referred in literature/other places as MoBa-1](#also-referred-in-literatureother-places-as-moba-1)
  - [met002](#met002)
- [NIPH reference of the project: PDB1423/Biobankretrieval 574](#niph-reference-of-the-project-pdb1423biobankretrieval-574)
- [Project lead: Wenche Nystad](#project-lead-wenche-nystad-1)
- [Selection criteria: Asthma?](#selection-criteria-asthma-1)
- [Processed by lab:](#processed-by-lab-1)
- [Chip used: Illumina Infinium 450k BeadChip](#chip-used-illumina-infinium-450k-beadchip-1)
- [Date scanned: 2013.1.14 - 24.2.2013](#date-scanned-2013114---2422013)
- [Number of samples: 864 (including controls, failed/low](#number-of-samples-864-including-controls-failedlow)
- [Also referred in literature/other places as MoBa-2](#also-referred-in-literatureother-places-as-moba-2)
  - [met003](#met003)
- [NIPH reference of the project: PDB1152/Biobankretrieval 555/556](#niph-reference-of-the-project-pdb1152biobankretrieval-555556)
- [Project lead: Monica Munthe-Kaas](#project-lead-monica-munthe-kaas)
- [Selection criteria: Cancer](#selection-criteria-cancer)
- [Processed by lab: IARC (Lyon, France)](#processed-by-lab-iarc-lyon-france)
- [Chip used: Illumina Infinium 450k BeadChip](#chip-used-illumina-infinium-450k-beadchip-2)
- [Date scanned: Between August and December 2013](#date-scanned-between-august-and-december-2013)
- [Number of samples: 264](#number-of-samples-264)
- [Also referred to as MoBa-3](#also-referred-to-as-moba-3)
  - [met004](#met004)
- [NIPH reference of the project: PDB2374/Biobankretrieval 972](#niph-reference-of-the-project-pdb2374biobankretrieval-972)
- [Project lead: Siri Håberg](#project-lead-siri-håberg)
- [Processed by lab: Life and Brain Laboratory, Bonn, Germany](#processed-by-lab-life-and-brain-laboratory-bonn-germany)
- [Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3](#chip-used-illumina-infinium--human-methylationepic-beadchip-v1-manifest-b3)
- [Date scanned: 2019.6.3 - 2019.7.4](#date-scanned-201963---201974)
- [Number of samples: 6046](#number-of-samples-6046)
  - [met005](#met005)
- [NIPH reference of the project: PDB2327/Biobankretrieval 1003](#niph-reference-of-the-project-pdb2327biobankretrieval-1003)
- [Project lead: Per Magnus](#project-lead-per-magnus)
- [Processed by lab: Erasmus (Rotterdam, the Netherlands)](#processed-by-lab-erasmus-rotterdam-the-netherlands)
- [Chip used: Illumina Infinium Human MethylationEPIC BeadChip V1 manifest B5](#chip-used-illumina-infinium-human-methylationepic-beadchip-v1-manifest-b5)
- [Date scanned: 2020.06.24](#date-scanned-20200624)
- [Number of samples: 1000](#number-of-samples-1000)
  - [met006](#met006)
- [NIPH reference of the project: PDB1299/Biobankretrieval 716/717](#niph-reference-of-the-project-pdb1299biobankretrieval-716717)
- [Project title: Epigenetic effects of parcetamol during pregnancy and](#project-title-epigenetic-effects-of-parcetamol-during-pregnancy-and)
- [Project lead: Robert Lyle](#project-lead-robert-lyle)
- [Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics](#processed-by-lab-norwegian-radium-hospital-department-of-medical-genetics)
- [Chip used: Illumina Infinium 450k BeadChip](#chip-used-illumina-infinium-450k-beadchip-3)
- [Date scanned: 2015](#date-scanned-2015)
- [Number of samples: 384](#number-of-samples-384)
- [Selection criteria:](#selection-criteria)
  - [met007](#met007)
- [NIPH reference of the project: PDB1299/Biobankretrieval 943](#niph-reference-of-the-project-pdb1299biobankretrieval-943)
- [Project title: Epigenetic effects of parcetamol during pregnancy and](#project-title-epigenetic-effects-of-parcetamol-during-pregnancy-and-1)
- [Project lead: Robert Lyle](#project-lead-robert-lyle-1)
- [Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics](#processed-by-lab-norwegian-radium-hospital-department-of-medical-genetics-1)
- [Chip used: Illumina Infinium Human MethylationEPIC BeadChip](#chip-used-illumina-infinium-human-methylationepic-beadchip)
- [Date scanned: April-May 2019](#date-scanned-april-may-2019)
- [Number of samples: 261](#number-of-samples-261)
- [Selection criteria:](#selection-criteria-1)
  - [met008](#met008)
- [NIPH reference of the project: PDB315/Biobankretrieval 1994](#niph-reference-of-the-project-pdb315biobankretrieval-1994)
- [Project lead: Pål Njølstad](#project-lead-pål-njølstad)
- [Processed by lab: Erasmus (Rotterdam)](#processed-by-lab-erasmus-rotterdam)
- [Chip used: Illumina Infinium  Human MethylationEPIC BeadChip manifest B5 (???)](#chip-used-illumina-infinium--human-methylationepic-beadchip-manifest-b5-)
- [Date scanned: 2021.07.13](#date-scanned-20210713)
- [Number of samples: 3741 (?) to be checked](#number-of-samples-3741--to-be-checked)
  - [met009 (under preparation)](#met009-under-preparation)
- [NIPH reference of the project: PDB1605/Biobankretrieval 958 and 1161](#niph-reference-of-the-project-pdb1605biobankretrieval-958-and-1161)
- [Project lead: Nur Duale](#project-lead-nur-duale)
- [Processed by lab: Life and Brain Laboratory, Bonn, Germany](#processed-by-lab-life-and-brain-laboratory-bonn-germany-1)
- [Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3](#chip-used-illumina-infinium--human-methylationepic-beadchip-v1-manifest-b3-1)
- [Date scanned: 2021.07.20 - 2021.07.30](#date-scanned-20210720---20210730)
- [Number of samples: 1456](#number-of-samples-1456)

# Introduction
This page is about methylation data found on
p229methylation/data/durable/Datasets on TSD.  The data is neither
complete nor in it's final form, the same disclaimers exists as for
the corresponding GWAS data in [MoBa Genetics 1.5](MoBaGenetics1.5).

However, as of 2022.2.4 we have share all the methylation data we have
returned as well as a QC'ed set.

Data is available on TSD infrastructure. 

## WARNING. PLEASE READ
(... and excuse the caps-lock. But this is really important).

The NIPH has an obligation to remove all data (including methylation
data) from MoBa participants that have withdrawn their consent. This
means that raw-data and QC'ed data from individuals might be removed
from TSD with no or very short warning.

See more details on the [withdrawal](withdrawal) page. 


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
They are organized by batches named met*nnn*. This section is about info valid on for all sets.

You will also find a directory MetCommon  with some data common for all sets. 

## adm
These are various administrative files. 
- md5.yymmdd contains md5 checksums for all files on a given date. The
  content will change slightly through the dates due to samples being
  removed due to participants [withdrawing](withdrawal) from the cohort. 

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

#### Sample-sheets
Sample-sheets might be augmented with extra information such as sex
and [sampleTypes](sampleTypes) describing where the DNA was extracted
from. This information comes from the NIPH biobank. The are found
under the idats directory described above.

## QC 

As mentioned below, some of the larger sets have been split into
smaller sets. In a future version, we anticipate to merge results into
larger files. However, having smaller files is not necessary bad: The
result files are of such size that unless you have very much memory,
you will not be able to handle them efficiently.

Feel free to merge them yourself if you want.

### input
The yaml-files found here document various parameters used during the QC like, QC thresholds and
methylation-chip used.

Please note that a global config files exists on a set denoted
MetCommon. The file is called MetCommon/QC/input/globalConfig.yaml 
and should be identical for all sets.

The *.yaml files are specific for the set. Some sets are split into
child and parents, this being reflected in the yaml-files.

Files named \*\_manual\_remove\_samples\_bad\_density.txt are actually
result of previous runs of the QC, documenting what samples were
removed due to poor quality/density. These samples still exist in the
[raw-data](#raw-data).

<Pointers to the QC documentation will be added here>

### plots
All plots are found the set/QC directory. As for the idat-files there
might be an extra directory layers for sets that have both child and
parent individuals.

There are two kind of plots: sensitive and non-sensitive.  The
directories contains plots produced during the QC. A [subset of these
plots](https://github.com/folkehelseinstituttet/mobagen/tree/master/Methylation/Datasets)
(those without sample-info) are currently (January 2022) piloted for
browsing on a public github project. The rest are only available for
those having been granted access to the data itself.


#### sensitive\_plots
These are plots with one .jpeg plot for each individual in the set
(possibly split in child and parent as mentioned above). The QC does
remove certain samples as it moves forward (starting with elements
removed manually in step 3 and documented on
\*\_manual\_remove\_samples\_bad\_density.txt on the input directory (see above)).

Removed samples are documented under *results* sub-directory (see
below) - meaning that the number of plots found will gradually
decrease.

Subdirectories are

- 3\_boxplots boxplot of log2()-values from
  intensity measures from control probes for each sample

- 6\_density\_plots genomewide density from RAW
  methylation values compared to after ssNoob is applied. Estimated
  from a random (set.seed) selection of 50000 CpGs.

- 14\_density\_plots Similar to
  6\_density\_plots, but with genomewide density
  after BMIQ is applied as well


#### plots
Due to current limitations, large sets have been split into smaller batches
and this is reflected on both the results (see below) and the plots.
The number of splits might be reduced in later versions of the QC.

All names below are generic, but might have the set number
(child/parent) in them. Using 3\_control\_probe\_PCA\_plot.pdf as an
example *met004*\_**child**-*02*\_3\_control\_probe\_PCA\_plot.pdf is for
the met004 set - a set split in child and parents. Furthermore it is
the second batch of childs.

The plots found are

- 3\_control\_probe\_PCA\_plot.pdf PC2 against PC1 from PCA of
  log2()-values from intensity measures from control probe

- 8\_qc\_plot.pdf minfi qc plot - median intensity from methylated vs
  unmethylated intensities. A mean of these being less than 10.5
  indicates bad sample/low signal

- 11\_sex\_plot.pdf The median intensity signal from chromosome Y
  probes against X probes, indicating Male or Female

- 15\_histogram\_of\_differences.pdf Comparison of RAW vs ssNoob
  methylation values. The difference of the two matrices are
  calculated, then the rowMeans (plot 1) and rowSds (plot 2) are
  calculated and plotted as histograms. The same is done between
  ssNoob methylation values and BMIQ methylation values. These plots
  are for documenting the difference after each major normalization
  method is applied.


### results
Results of the QC. More documentation to come - [CpGs](https://en.wikipedia.org/wiki/CpG_site) 

All files are prefixed by the setname and an underscore. In addition,
they might be split in child/parent and sub-batches as previously
described under [sensitive\_plots](#sensitive_plots).

Result-matrices are available as .csv and .rds
files. .rds files are easier to work with for R users, as they are much
faster to load into R and already in the correct format in terms of
colnames and rownames.

- 2\_probes\_removed.csv 2 column matrix of CpG-ids removed and why:
  "cross_hybridizing", "polymorphic" (SNP influenced),
  "high\_detection\_p"

- 2\_SNP\_Betas.rds Matrix of beta values for the 65 (450k) or 60 (EPIC)
SNPs on the array. Rows - rs id, column - samples

- 3\_control\_probe\_PCA.rds  The PCA object of PCA analysis from control probes

- 4\_bisulphite\_conversions.csv The calculated bisulphite conversion
  rate for each sample

- 4\_num\_probes\_with\_proportion\_failed\_samples\_p0.01.csv For
  each sample, the fraction of failed probes and the total of failed
  probes, compared to the detection p value cut off (0.01)

- 4\_probes\_failed\_per\_sample\_p0.01.csv For 5 different
proportions (0.5, 0.1, 0.05, 0.01, 0.0033), how many CpGs have a bad
detection p value for more than the give proportion of samples

- 8\_filtered\_samples.csv 2 column matrix of sample ids removed and
  why: "NA\_control\_probes" (too many NA/INF values), "bisulphite"
  (low bisulphite conversion),
  "low\_median\_meth\_or\_unmeth\_channel" (less than 10.5 mean median
  meth and unmeth log2-intensity), "manual\_removed\_bad\_density"
  (removed due to having outlying values in either the
  control\_probe\_boxplot or genome-wide density), "pvalue" (removed
  samples with less than 90% detected probes based on detection pvalue
  cutoff)

- 9\_estimated\_cell\_proportions.csv Matrix with samples as rows and
cell type proportions estimated as columns)

- 11\_added\_sex\_prediction\_to\_pheno.csv (Sample sheet data with
additional columns for predicted sex, median intensity across Y
chromosome probes, and median intenisty across X chromosome probes

- 12\_pvalueMat\_sex\_chr.csv

- 12\_pvalueMat\_autosomal.csv

- 12\_Noob\_beta\_matrix\_sex\_chr.csv  Beta values from CpGs at sex chromosomes; rows - CpGs, columns - samples

- 13\_beta\_values.csv Beta values from autosomal CpGs before BMIQ; rows - CpGs, columns - samples

- 13\_bmiqed\_beta\_values.csv Beta values from autosomal CpGs after BMIQ; rows - CpGs, columns - samples)


# Individual datasets

## met001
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

## met002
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

## met003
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

## met004
* NIPH reference of the project: PDB2374/Biobankretrieval 972
* Project lead: Siri Håberg
* Processed by lab: Life and Brain Laboratory, Bonn, Germany
* Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3
* Date scanned: 2019.6.3 - 2019.7.4
* Number of samples: 6046

Sample info: Triads with [k1/k2](sampleTypes) blood for parents,
umbilical cord blood for childs

## met005

* NIPH reference of the project: PDB2327/Biobankretrieval 1003
* Project lead: Per Magnus
* Processed by lab: Erasmus (Rotterdam, the Netherlands)
* Chip used: Illumina Infinium Human MethylationEPIC BeadChip V1 manifest B5
* Date scanned: 2020.06.24
* Number of samples: 1000

Consists only of mothers

## met006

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
## met007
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

## met008
* NIPH reference of the project: PDB315/Biobankretrieval 1994
* Project lead: Pål Njølstad
* Processed by lab: Erasmus (Rotterdam)
* Chip used: Illumina Infinium  Human MethylationEPIC BeadChip manifest B5 (???)
* Date scanned: 2021.07.13
* Number of samples: 3741 (?) to be checked

Sample Info: Same as/see met004

## met009 (under preparation)
* NIPH reference of the project: PDB1605/Biobankretrieval 958 and 1161
* Project lead: Nur Duale
* Processed by lab: Life and Brain Laboratory, Bonn, Germany
* Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3
* Date scanned: 2021.07.20 - 2021.07.30
* Number of samples: 1456

Sample info: Triads with [k1/k2/m](sampleTypes) blood for parents,
umbilical cord blood for childs
