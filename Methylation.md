# Table of contents <!-- :TOC_4_gh: -->
- [Introduction](#introduction)
  - [WARNING. PLEASE READ](#warning-please-read)
  - [DISCLAIMERS](#disclaimers)
  - [Changelog](#changelog)
  - [Naming conventions and historical comments](#naming-conventions-and-historical-comments)
- [Documentation valid for all data-sets](#documentation-valid-for-all-data-sets)
  - [adm](#adm)
  - [raw-data](#raw-data)
    - [idat files](#idat-files)
      - [Sample-sheets](#sample-sheets)
- [QC](#qc)
  - [Participant withdrawal](#participant-withdrawal)
  - [Details on what is done in the QC](#details-on-what-is-done-in-the-qc)
    - [Set splitting](#set-splitting)
    - [QC Pipeline Workflow](#qc-pipeline-workflow)
      - [Step 0 - splitting large datasets](#step-0---splitting-large-datasets)
      - [Step 1 - Build RGset](#step-1---build-rgset)
      - [Step 2 - Filter probes from RGset](#step-2---filter-probes-from-rgset)
      - [Step 3 - PCA plot/boxplots of control probes](#step-3---pca-plotboxplots-of-control-probes)
      - [Step 4 - Filter samples](#step-4---filter-samples)
      - [Step 5 - Preprocess RGChannelSet to MethylSet widt ss-Noob](#step-5---preprocess-rgchannelset-to-methylset-widt-ss-noob)
      - [Step 6 - Genomwide density plots](#step-6---genomwide-density-plots)
      - [Step 7 - Filter out samples that failed manual QC](#step-7---filter-out-samples-that-failed-manual-qc)
      - [Step 8 - QC plot for selected preprocessing method](#step-8---qc-plot-for-selected-preprocessing-method)
      - [Step 9 - Estimate cell type proportions](#step-9---estimate-cell-type-proportions)
      - [Step 10 - Convert GenomicMethylSet to GenomicRatioSet and add annotations](#step-10---convert-genomicmethylset-to-genomicratioset-and-add-annotations)
      - [Step 11 - Sex prediction and removement of discordant gender/predicted sex samples](#step-11---sex-prediction-and-removement-of-discordant-genderpredicted-sex-samples)
      - [Step 12 - Seperate out sex chromosome measurements from autosomal measurements](#step-12---seperate-out-sex-chromosome-measurements-from-autosomal-measurements)
      - [Step 13 - BMIQ on beta values from GenomicRatioSet](#step-13---bmiq-on-beta-values-from-genomicratioset)
      - [Step 14 - Plot density after BMIQ](#step-14---plot-density-after-bmiq)
      - [Step 15 - Plot histogram of differences](#step-15---plot-histogram-of-differences)
      - [(Step 16 - Clean up)](#step-16---clean-up)
      - [More information](#more-information)
  - [Directories and results available](#directories-and-results-available)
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
  - [met009](#met009)
  - [met010](#met010)

# Introduction
This page is about methylation data (raw data and QC results) are found on
p229methylation/data/durable/Datasets on TSD. ([Getting access to TSD](Access-data-from-TSD))

## WARNING. PLEASE READ
(... and excuse the caps-lock. But this is really important).

The NIPH has an obligation to remove all data (including methylation
data) from MoBa participants that have withdrawn their consent. This
means that raw-data and QC'ed results from withdrawn individuals has
been removed. Furthermore more data will be removed with sort/no
warning when more individuals withdraw their consent.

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

# QC 
The QC is extensively using the
[minfi](https://bioconductor.org/packages/devel/bioc/vignettes/minfi/inst/doc/minfi.html)
libraries.

## Participant withdrawal
If participant in the MoBa cohort opt to withdraw, their idat-files
will be deleted and the QC-rerun. This will be done in suitable
intervals. See more details on the [withdrawal](withdrawal) page. 

## Details on what is done in the QC
### Set splitting
As mentioned below, some of the larger sets have been split into
smaller sets. In a future version, we anticipate to merge results into
larger files. However, having smaller files is not necessary bad: The
result files are of such size that unless you have very much memory,
you will not be able to handle them efficiently.

In addition child and parents will be split, due to properties of the blood that was used:
blood for parents, umbilical cord blood for newborn.

Feel free to merge them yourself if you want.

### QC Pipeline Workflow
(The source code will probably be available for all to see on GitHub).

#### Step 0 - splitting large datasets
Memory limitations will cause systems to crash/use slowly so big sets
are split. This is configured in
`MetCommon/QC/input/globalConfig.yaml`

#### Step 1 - Build RGset
- load iDat files to RGset (all information in minfi object format)

#### Step 2 - Filter probes from RGset
- poor quality probes (detection p-value larger than 0.01 for more than 5 % of the samples)
- cross-hybridizing probes (probes shown to have more than 1 possible binding site in the genome)
- non-CpG methylation (CpH, (H = A, C or T))
- probes influenced by SNPs with higher than 0.05 MAF. SNP placed in
  interrogated CpG or at the neighboring positions

#### Step 3 - PCA plot/boxplots of control probes
- PCA plot: PC2 against PC1 from PCA of approximately 1200 Red and Green channel control probes
	- meant to use as documentation and to get intuition of possible amount of outliers
- boxplot of control probe values for each sample
	- if a sample has outlying pattern, such as very narrow range of values -> remove sample

#### Step 4 - Filter samples 
- filter samples with:
	- more than 25% missing/infinite values for control probes
	- more than 10% probes with high detection p value (> 0.01)
	- less than 90% bisulphite conversion rate (calculated with
      bscon() function, which uses bisulphite conversion control
      probes to estimate conversion rate)
#### Step 5 - Preprocess RGChannelSet to MethylSet widt ss-Noob
- single-sample-(normal-exponential out-of-band) method used for
      background subtraction and dye-bias correction. It uses
      out-of-band probes to estimate a normal-exponential background
      signal for each color channel, and normalizes the signal from
      regular probes based on these estimated distributions to obtain
      a purer signal where the background is removed. This algorithm
      only uses information within each sample to correct each
      sample. It has been shown to be one of the better background
      subtraction and dye-bias correction methods:
      https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5408810/
- from the authors of ssNoob: "We note that on the Beta value scale,
      there is no difference between values returned by Noob or
      ssNoob. Differences are confined to the methylated and
      unmethylated signals."

#### Step 6 - Genomwide density plots

- plotting of genomewide densities of RAW methylation data and after
  ssNoob is applied
	- if a sample has clear outlying distribution from the others,
      remove sample

#### Step 7 - Filter out samples that failed manual QC
Manual inspection of earlier results (mainly PCA (step 3) and
genomwide density plots (step 6) resulted in samples that will be
removed from further QC due to poor quality.

These are documented in
`QC/input/met*_manual_remove_samples_bad_density.txt`for every set.

#### Step 8 - QC plot for selected preprocessing method

#### Step 9 - Estimate cell type proportions

- check median methylated intensity against median unmethylated
  intensity, and remove samples with (median_M + median_U)/2 <
  10.5. Indicates low signal from either one or both channels.

- cell type proportion estimation. Uses either Blood reference set or
CordBlood reference set, dependening on input to config.yaml
  - Blood reference set: http://dx.doi.org/10.1371/journal.pone.0041361
  - CordBlood reference set: http://dx.doi.org/10.1080/15592294.2016.1161875

#### Step 10 - Convert GenomicMethylSet to GenomicRatioSet and add annotations

#### Step 11 - Sex prediction and removement of discordant gender/predicted sex samples

- measures the median intensity values from combined methylated and
unmethylated signal from Y chromsome probes and the same for X
chromosome probes. If the differences between these medians is more
than 2 (less than -2) a female is predicted.


	
#### Step 12 - Seperate out sex chromosome measurements from autosomal measurements

#### Step 13 - BMIQ on beta values from GenomicRatioSet

The Beadchips (450k/EPIC) have 2 different probe designs, I and
II. These have a clear difference in dynamic range for the obtained
methylation measurements. 

BMIQ projects the global distribution of probe type II measurements
onto the distribution of probe type I, meaning that the methylation
values from probe type II measuements are slightly shifted. This is
especially an usual step when analyzing regions of data, i.e. looking
for different methylation regions. It is also believed that the
dynamic range of probe type I is more correct than probe type II.

BMIQ is calculated only within each sample.

#### Step 14 - Plot density after BMIQ
plots created of genomewide distribution of methylation values after
BMIQ is applied.

#### Step 15 - Plot histogram of differences
Plot histogram of differences between raw methylation values and after
ssNoob is applied, and between methylation values after ssNoob is
applied and BMIQ is applied. These plots are for documenting the
difference after each major normalization method is applied.

#### (Step 16 - Clean up)

Clean up and delete unnecessary temporary data stored at intermediate
steps.


#### More information

- Detection p value: a detection p value greater than 0.01 should not
be trusted. It is calculated by comparing the total dna signal
(methylated + unmethylated) for each position and sample to the
background signal level. The background is estimated using the
negative control probes, assuming a normal distribution. Calculations
are performed on the original (non-log) scale.

- Negative control probes: specifically design not to match the human
  genome, reads/signal from these probes in red and green channel to
  estimate the background signal distribution.

- Out of band probes: for a given type I bead, the intensity from the
  unused color channel has been proposed as a means of estimating
  background signal, and termed the out-of-band intensity.


## Directories and results available
Results of the QC are found under each individual set, in a
subdirectory called QC. Child/parent splitting my occur if relevant.

Resultfiles contain numberes that can be traced back to the QC-step. For example,  `met009\_child-01_4_probes_failed_per_sample_p0.01.csv` is from set met009, child-01 batch, step 4. 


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
  intensity measures from control probes for each sample. 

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

The underlying data for the plots are found under the results directory, see below. 

The plots found are

- 3\_control\_probe\_PCA\_plot.pdf PC2 against PC1 from PCA of
  log2()-values from intensity measures from control probe. 
  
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

- 3\_control\_probe\_PCA.rds The PCA object of PCA analysis from
  control probes described under plots.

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

Number of samples are specified to be 'original number of
samples'. This is because some participants have withdrawn from MoBa
and their sample information has been deleted.  Also, we are only
considering samples where we actually got returned idat-files (pairs
of raw data files for each samples). 

The results of the QC might have fewer samples than the original due
to samples excluded during QC. All these samples should be traceable
through the QC-results (see above).

Finally participants in MoBa might have asked to have their data
deleted - this will no decrease the 'original number of samples' but
the idat-files will be gone both from the raw-data and all
intermediary QC-results.

## met001
- NIPH reference of the project: PDB291/Biobankretrieval 406
- Project lead: Wenche Nystad
- Selection criteria: Asthma
- Processed by lab:
- Chip used: Illumina Infinium 450k BeadChip
- Date scanned: 2011?
- Original number of samples: 1204 (including controls and failed/low
  concentration as well as duplicated)
- Also referred in literature/other places as MoBa-1

The set contains control-samples as well as samples with errors. Check
 samplesheet comment field for details.  We might clean up the set
 later.

Sample info: Singleton childs only, umbilical cord blood

Warning: As of 14.7.22 there are duplicates in this set, this will be cleaned up. 

## met002
- NIPH reference of the project: PDB594/Biobankretrieval 491
- Project lead: Wenche Nystad
- Selection criteria: Asthma?
- Processed by lab:
- Chip used: Illumina Infinium 450k BeadChip
- Date scanned: 1.14.2013 - 24.2.2013
- Original number of samples: 864 (including controls, failed/low 
  concentration and probably duplicates)
- Also referred in literature/other places as MoBa-2

The samplesheet contains (for now) a column called Best_run. This
might be the result of a previous QC effort. 
We might clean up the set later.

Sample info: Singleton childs only, umbilical cord blood

Warning: As of 14.7.22 there are duplicates in this set, this will be cleaned up. 

## met003
- NIPH reference of the project: PDB1152/Biobankretrieval 555/556
- Project lead: Monica Munthe-Kaas
- Selection criteria: Cancer
- Processed by lab: IARC (Lyon, France)
- Chip used: Illumina Infinium 450k BeadChip
- Date scanned: Between August and December 2013
- Original number of samples: 264
- Also referred to as MoBa-3

Note the we currently do not have sample_plate/well info in the
samplesheet. However a plate variable call MoBa1, MoBa2 and MoBa3
indicates that there were 3 runs. These name are not to be confused by
the earlier naming of the sets themselves.

Sample info: Childs only, umbilical cord blood

WARNING: The Sex column in the samplesheet cannot be trusted (always 1)

## met004
- NIPH reference of the project: PDB2374/Biobankretrieval 972
- Project lead: Siri Håberg
- Processed by lab: Life and Brain Laboratory, Bonn, Germany
- Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3
- Date scanned: 2019.6.3 - 2019.7.4
- Original number of samples: 6046

Sample info: Triads with [k1/k2](sampleTypes) blood for parents,
umbilical cord blood for childs

## met005

- NIPH reference of the project: PDB2327/Biobankretrieval 1003
- Project lead: Per Magnus
- Processed by lab: Erasmus (Rotterdam, the Netherlands)
- Chip used: Illumina Infinium Human MethylationEPIC BeadChip V1 manifest B5
- Date scanned: 2020.06.24
- Original number of samples: 1000

Consists only of mothers

## met006

- NIPH reference of the project: PDB1299/Biobankretrieval 716/717
- Project title: Epigenetic effects of parcetamol during pregnancy and
  the risk of neurodevelopmental disorders (ADHD) in childhood
- Project lead: Robert Lyle
- Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
- Chip used: Illumina Infinium 450k BeadChip
- Date scanned: 2015
- Original number of samples: 384
- Selection criteria: ADHD/Paracetamol

Sample info: Childs only, umbilical cord blood
## met007
- NIPH reference of the project: PDB1299/Biobankretrieval 943
- Project title: Epigenetic effects of paracetamol during pregnancy and
  the risk of neurodevelopmental disorders (ADHD) in childhood
- Project lead: Robert Lyle
- Processed by lab: Norwegian Radium Hospital, Department of Medical Genetics
- Chip used: Illumina Infinium Human MethylationEPIC BeadChip
- Date scanned: April-May 2019
- Original number of samples: 261
- Selection criteria: ADHD/Paracetamol

Sample info: Childs only, umbilical cord blood

## met008
- NIPH reference of the project: PDB315/Biobankretrieval 1994
- Project lead: Pål Njølstad
- Processed by lab: Erasmus (Rotterdam)
- Chip used: Illumina Infinium  Human MethylationEPIC BeadChip manifest B5 (???)
- Date scanned: 2021.07.13
- Original number of samples: 3741 (?) to be checked
- Selection criteria: Obesity/diabetes for childs

Sample Info: Same as/see met004

## met009
- NIPH reference of the project: PDB1605/Biobankretrieval 958 and 1161
- Project lead: Nur Duale
- Processed by lab: Life and Brain Laboratory, Bonn, Germany
- Chip used: Illumina Infinium  Human MethylationEPIC BeadChip V1 manifest B3
- Date scanned: 2021.07.20 - 2021.07.30
- Original number of samples: 1456
- Selection criteria: ADHD

Sample info: Triads with [k1/k2/m](sampleTypes) blood for parents,
umbilical cord blood for childs

## met010
For now this is a teaser - data has not been received nor QC'ed

- NIPH reference of the project: PDB2240/Biobankretrieval 2715
- Project lead: Robert Lyle
- Processed by lab: Life and Brain Laboratory, Bonn, Germany
- Chip used: Illumina Infinium  Human MethylationEPIC 
- Date scanned: 
- Original number of samples: 1059
- Selection criteria: Use of paracetamol, anti-psychotic medication, no opiates/triptans


