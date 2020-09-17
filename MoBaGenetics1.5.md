<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Background](#background)
    - [Status of MoBa Genetics 1.5 vs. 1.0](#status-of-moba-genetics-15-vs-10)
    - [Important warning](#important-warning)
- [MoBa Genetics 1.5](#moba-genetics-15)
    - [Common documentation structure](#common-documentation-structure)
        - [raw-data](#raw-data)
            - [idat files](#idat-files)
            - [bedset files](#bedset-files)
    - [Norment2](#norment2)
        - [Jan20](#jan20)
            - [Jan20a](#jan20a)
            - [Jan20b](#jan20b)
            - [Raw files](#raw-files)

<!-- markdown-toc end -->

# Background
MoBa Genetics has a long history, and projects have historically used
genotyped data-sets before MoBa Genetics even exited. 

This page is about documenting what will later become the official
published version of MoBa Genetics (MoBa Genetics 1.5). Keep in mind
that as for version 1, "publish" here means accessible to projects
that have been allowed to use MoBa Genetics,

## Status of MoBa Genetics 1.5 vs. 1.0
[Version 1.0](MoBaGenetics1.0.md) of MoBa Genetics, also called the
September 2019 interim version, contains around 100.000 samples from
the Mother, Father and Child Cohort Study
([MoBa](https://www.fhi.no/en/studies/moba/)). The total cohort
consists of more than 250.000 samples/individuals (90.000 mothers
70.000 fathers) and the aim of MoBa Genetics 1.5 is to publish all
these.

As of September 2020, all samples have not been genotyped yet. What we
plan to do is:

* Getting all genotyped samples in-house
* Doing a rough check and naming harmonizing of the raw data
* Make these raw data available as fast as we can
* Develop a robust QC pipeline
* Fix/mark pedigree errors due to misplaced samples or unexpected father
* Run all the samples (including the ones part of MoBa Genetics 1.0) through
  the pipeline
* Merge all the individual sets to a large/final 250.000+ set

Since this has proved more time-consuming than expected, the raw-data
will be published before the QC data and the merged data-set.

## Important warning
While we work on MoBa Genetics 1.5 the data-structure and naming conventions
might change slightly, and data-errors might be corrected.

You will have access to the same raw-data as we have. The only thing
we will do is to standardize the naming of samples and the structure
in which they are presented.

For a starter, only data _not_ present in the Interim (1.0) version
will be available under the sub-directory MoBa Genetics1.5 and only
raw-data. This is to avoid duplicate content and create ambiguity in
the data.

Later, the version 1.0 will still be available in it's current form,
but 1.5 will be a more complete and better data-set.

# MoBa Genetics 1.5
Data is found on TSD, on project p229mobagenetics under the directory
data/durable/MoBaGenetics-V1.5. As stated above, until this version is
ready, only raw data are available and only for data not part for MoBa
Genetics 1.0. These data are found under the sub-directory Datasets.


## Documentation of common structure
Every data-set will be found on its own sub-directory - these are
listed below. They are organized by the project that scanned them.

### raw-data
These data are as delivered by the lab that processed the underlying
biological material. If you want to do your own QC or verify what has
been done, here is the place to look. The MoBa Genetics team will not
be able to help you with this, but you can of course use the slack
channel to discuss this with other members of the mobagenetic
community.

In most cases you will find both idat-files as well bedsets (suitable
for plink)

When the project, e.g. Norment2, scanned the biological material in
multiple batches, an internal name, i.e. Jan20 will be used. If there
were multiple chips used, there will be one subdirectory for each chip
(e.g. Jan20a and Jan20b)

#### idat files
Contains idat files (directory structure can vary) as well as a
samplesheet.


#### bedset files
Bedset suitable for analysis with programs like `plink`. The bedset
stem will, in the most complicate case be something like Norment2Jan20a

bedsets use the sentrixID as both sample and family id.

## Norment2

Ole Andreassen at NORMENT (Norsk senter for forskning på mentale
lidelser) have performed genotyping in several sub-projects between
2019 and 2020, all at deCODE genetics, Reykjavik, Iceland.

Due to the volume of the data (around 120.000 individuals), these have
been produced over several months, as well as different chips.

The names of the subsets (like Jan20) denote roughly when data was
returned to the NIPH.

### Jan20
Two different chips were used for these 17923
samples. Sub-directories are named Jan20a and Jan20b. 

#### Jan20a
Contains 13505 samples, scanned with DeCodeGenetics_V1 (information to
be updated)


#### Jan20b
Contains 4418 samples, scanned with DeCodeGenetics_V3, (information to
be updated)

#### Raw files
Bedsets were produced by deCODE and contains sex as estimated by them.

idat-files are accompanied by sampleSheetV1.txt and
sampleSheetV3.txt. These contain info on sex as estimated by deCODE,
as well as information on whether the sample is represented in the
corresponding bedset (indicated by column "plink"). There is also some
estimation on whether the sample was 'impure'.


