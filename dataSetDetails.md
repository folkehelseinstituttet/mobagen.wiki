<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Background](#background)
- [V1.0 Data-sets](#v10-data-sets)
    - [mb001](#mb001)

<!-- markdown-toc end -->

# Background
This page is under construction, and is part of MoBa Genetics
1.5. However, we will include information information that is relevant
for release 1.0 as well. 

The details here are typical reference details for the raw-data
available to you: Individual samples lacking, known weaknesses etc.

# V1.0 Data-sets

These are data-sets that existed in version 1.0. Keep in mind that file-names and structure has
changed slightly between 1.0 and 1.5: We here use the 1.5 terms.


## mb001

The set was called Harvest in v1.0 and is divided in 3 subsets:

* HumanCoreExome12v11a is analyzed on Illumina Human Core Exome12 v1.1
  at the same time as the corresponding set 'b'. Due to
  callibration/shift problems with the plates/batches, they need to be
  treated as two different sets. (In v1.0 plink files, this was called m12good)
* HumanCoreExome12v11b is analyzed on Illumina Human Core Exome12 v1.1. In v1.0 plink files this was called m12bad)
* HumanCoreExome24v10 is analyzed om Illumina Human Core Exome 24 v1.0


The idats files for HumanCoreExome12v11a have the following samples that should be mentioned

* There are two hapmap samples 9965536008\_R02C02 and
  9965557019\_R02C01 . These are tagget with Sample\_Group *Hapmap* in
  the samplesheet sampleSheet\_mb001\_HumanCoreExome12v11a.csv . Plate/well information is unknown for these.
* 9481136038\_R02C01 could not be genotyped and can therefore not be found in the corresponding bedset mb001\_HumanCoreExome12a






