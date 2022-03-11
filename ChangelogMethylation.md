This page contains a history and to a certain degree a road map on
[Methylation](Methylation) data from MoBa

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Status](#status)
- [Changelog](#changelog)
    - [March 2022](#march-2022)
        - [snpArray update](#snparray-update)
    - [February 2022](#february-2022)
        - [Sample delete and new QC](#sample-delete-and-new-qc)
        - [QC published](#qc-published)
    - [January 2022](#january-2022)
        - [QC plots (pilot) updated with public plots](#qc-plots-pilot-updated-with-public-plots)
        - [QC-result pilot updated](#qc-result-pilot-updated)
        - [met006 - confirmed correct idat files](#met006---confirmed-correct-idat-files)
        - [met006 - updated raw-data](#met006---updated-raw-data)
        - [met003 qc-results for discussion](#met003-qc-results-for-discussion)
        - [met004 split in child and parent](#met004-split-in-child-and-parent)
    - [December 2021](#december-2021)
        - [Tentative QC-directory set up](#tentative-qc-directory-set-up)
        - [Updated sample-sheets (met001-met002)](#updated-sample-sheets-met001-met002)
    - [November 2021](#november-2021)
        - [Updated sample-sheets (met003-met008)](#updated-sample-sheets-met003-met008)
        - [Updated sample-sheets (met003, met004, met008)](#updated-sample-sheets-met003-met004-met008)
    - [October 2021](#october-2021)
        - [met008](#met008)
        - [met004 and met005](#met004-and-met005)
        - [met003](#met003)
        - [met002](#met002)
        - [met001](#met001)
        - [met006 and met007](#met006-and-met007)
- [What to expect](#what-to-expect)
    - [Raw data sets](#raw-data-sets)
    - [QC](#qc)

<!-- markdown-toc end -->

# Status
TSD p229methylation only contains raw data-set, and only for some of the sets.
# Changelog

## March 2022
### snpArray update
11.03.2022 Until now, MoBaGenetics 1.0 files were not found on the
[MoBaGenetics 1.5](MoBaGenetics1.5) directory. Gradually, we are
including these - and rather recently
[snp001](MoBaGenetics1.5#snp001), snp002 and snp003 have been
added. This will continue until the totality of all raw-data sets have
been published.  

There still might be some changes in the directory
structure - some of these sets contain more than 50000 samples - so
for now many idats-directories contain subdirectories but not always
following the same pattern.

Also note that while MoBaGenetics 1.0 only consisted of datasets that
made it to the merged set, MoBaGenetics will have snp\* sets that will
not be part of the for now almost mythical to-be-QC'ed set.

## February 2022

### Sample delete and new QC
22.2.2022 The official [methylation](Methylation) documentation has
been updated, and a brand new page [withdrawal](withdrawal) is present
in the documentation.

Together these describes how the methylation directories will be
cleaned up as participant ask for their data to be deleted.

Also, the first batch of deletion has started, and within a few days,
a new data-set will replace the existing. A full QC has been run on
the data where 14 samples have been deleted. For various reasons we
lack the sentrixID for 12 more samples (belonging to met001 and
met002). These will be deleted as soon as we can track down their IDs.

Furthermore, the documentations now shows you what samples have or are
known to be deleted. If you have analysis that not yet have started,
then you are obliged to delete these samples yourself.


### QC published
5.2.2022 The totality of the QC was published to TSD, as well as some
updates on the official [methylation](Methylation) documentation.

There still can be changes to the data/structure - for example there
are certain results files that only exist in .rds format. Also note
the warning about the fact that soon some participants that have
recently withdrawn from MoBa will have their methylation data remove
from p22Methylation.

## January 2022

### QC plots (pilot) updated with public plots
2022.01.17
See link under [plots](Methylation#plots)

### QC-result pilot updated
2022.01.14 plots have been added. Documented on [QC results](Methylation#qc)

### met006 - confirmed correct idat files
2022.01.14 The previous met006 idat-files were also corrupt, but the
current ones are good (a successful QC has been run on them, soon to
be published.


### met006 - updated raw-data
The set turned out to be corrupt, and we now have published a better candidate

### met003 qc-results for discussion

2022.01.05 On TSD, under
[datasets/met003/QC/results](Methylation#met003-result-prototype) you will find a
very rough example of QC results. To be discussed on slack ...

Also the general section on [QC results](Methylation#qc) as been
updated with current status/prototype info.

### met004 split in child and parent
2022.01.05 For various reasons, it is an advantage to have child and
parent split within a set. This is now documented under [the
methylation page](Methylation#idat-files). Note the use of soft-links ...

You can see this for the met004 and met008 data-sets. (Vigilant users
might have observed this in December 2021, but it is only documented
now).


## December 2021

### Tentative QC-directory set up
Finalizing of QC is getting closer. The QC needs certain parameters, to run.
These have been tentatively described on [QC](Methylation#QC). The
files described are available on TSD as well.


### Updated sample-sheets (met001-met002)
2021.12.08
The samplesheets of met001 and met002 have been edited. 
- SentrixPostion is renamed to Sentrix_Position.
- A columns Sex has been added

## November 2021
### Updated sample-sheets (met003-met008)
2021.11.10 
- The sets met005, met006 and met007 have had their sample-sheets
  updated. These now contain sample-type information on the underlying
  sample-types, coded as described on [sampleTypes](sampleTypes). They
  also contains sex information for the individual - as recorded in
  the NIPH biobank.
- Due to an unfortunate typo in Illumina-documentation, the column
  Sentrix_Postion used to be named SentrixPosition. This is fixed for
  all most sample-sheets. The exception are the sets met001 and met002
  that still need some work because they can be used anyway.
- The sample-sheets that contained a column for sex, had the column
  wrongly named 'gender'. This has been fixed.

### Updated sample-sheets (met003, met004, met008)
The sets met003, [met004](Methylation#met004-only-idat-files) and
met008 have had their sample-sheets updated. They now contain
information on the underlying sample-type, coded as described on
[sampleTypes](sampleTypes). They also contains gender information for the individual.

The whole setup is experimental and might be changed later. The sample
sheets are the same as before, but new columns have been added at the
end.

## October 2021
### met008
2021.10.19 2021.10.13 Raw data/idats for [met008](Methylation#met008-only-idat-files) are published.

### met004 and met005
2021.10.13 Raw data/idats for [met004](Methylation#met004-only-idat-files) are published. 

met005 was allready published but has been restructured so it is
organized just as the other sets:

- The samplesheet sport the chip-name.
- The idats are now directly under the idats directory - they used to be in subdirectories
- For a very limited time, the dataset is found on met005.old. Will be deleted without warning.
### met003
2021.10.11 Raw data/idats for [met003](Methylation#met003-only-idat-files) are published.
### met002
2021.10.08 Raw data/idats for [met002](Methylation#met002-only-idat-files) are published.
### met001
2021.10.07 Raw data/idats for [met001](Methylation#met001-only-idat-files) are published.
### met006 and met007
2021.10.06 idat-files for these sets have been published. See
[Methylation](Methylation#individual-datasets) for details. met006 might be corrupted.

# What to expect

## Raw data sets
We hope to publish [these](Methylation#individual-datasets) during October 2020.

met005 is going to have its directory-structure changed. 

## QC
Every raw data set will have a QC'ed version of it, see [QC](Metylation#About-the-QC)

