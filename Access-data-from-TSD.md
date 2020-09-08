<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Background](#background)
    - [Windows vs Linux clients](#windows-vs-linux-clients)
        - [First time instructions for Windows users](#first-time-instructions-for-windows-users)
- [Documentation of MOBAGENETICS-V1](#documentation-of-mobagenetics-v1)
    - [MERGEd data-set](#merged-data-set)
    - [Individual data-sets](#individual-data-sets)
        - [imputed](#imputed)
        - [raw-data](#raw-data)
- [Older set - MoBa\_harvest](#older-set---mobaharvest)

<!-- markdown-toc end -->

# Background
This page is of use to you only after you getting access to MoBa
Genetics data as well as to
[TSD](https://www.uio.no/english/services/it/research/sensitive-data).

## Windows vs Linux clients
You can access TSD with both - in the documentation below we will
refer to paths on the unix form, using / to separate directories.

Regardless of what you choose to use, the MoBa Genetics team cannot
help you install software you need on TSD - Contact TSD directly.

The home of the MoBa Genetic data on TSD is
/tsd/p229mobagenetics/data/durable (windows users will want to mount
up \\\tsd-evs\p229mobagenetics\data\durable). Furthermore, almost everybody
will want to access the structure MOBAGENETICS-V1.

### First time instructions for Windows users

Windows users should mount the disk when accessing TSD for the first
time: Inside TSD, open the file explorer and right-click _This PC_ and
select _Map network drive_ from the menu. The drive name could be M:
(for MoBa) and the folder name is
\\\tsd-evs\p229mobagenetics\data\durable (type it instead of using
Browse). Select “Reconnect at sign-in” for convenience and press
Finish.

If you have problems or want to map up more drives, refer The TSD
documentation [Map up network
drives](http://www.uio.no/english/services/it/research/storage/sensitive-data/use-tsd/directories-files/shortcuts/index.html)
for details.

Note that since files are generated on a linux system, you might need
some non-standard tools on windows (.gz files …) as well as
experience the typical end-of-line problems.


# Documentation of MOBAGENETICS-V1
The underlying data-sets of v1.0 are as described on this site's [main page](https://github.com/folkehelseinstituttet/mobagen). Most users will be satisfied with the MERGE sub-directory below.

## MERGEd data-set
This is the merged data-set. Sub-directories are

* plink: bedsets suitable for use with [plink](https://www.cog-genomics.org/plink/) and the source for the other data
* vcf: imputed data 
* bgen: Plink2 generated bgen 1.2 files 
* markerinfo: info on the markers but split in all data-sets (and
  sub-data-sets of these). This is of great help to find what sets had
  what markers. Refer to the section on the individual data-sets for
  more info.

## Individual data-sets
Every [data-set](Projects-that-have-contributed-to-MoBa-Genetics)
resides it's own sub-directory. They are organized by the project that
scanned them. They all contain the following directories under the
data sub-directory.

Certain projects have scanned multiple data-sets, sometime even with
different chips.  When the project, e.g. Norment1, scanned the
biological material in multiple batches, an internal name, i.e. Feb18
was be used. Se the [complete list of sets for v1.0](Projects-that-have-contributed-to-MoBa-Genetics) for details on the sets.

If there were multiple chips used, there will be one
sub-directory for each chip.


### imputed
Imputed based on the corresponding bedset (plink)-files found under
raw-data.

All batches were imputed at the [Sanger Imputation
Service](https://imputation.sanger.ac.uk/) using PBWT and the HRC v1.1
reference panel. Pre-phasing prior to imputation was performed using
Shapeit2. In batches with available triads, pre-phasing was performed
locally (pre-phasing using pedigree information was not possible at
Sanger). In batches without triads pre-phasing and imputation were
both performed at Sanger. Of special note, the X-chromosome was always
pre-phased without pedigree information due to limitations in the
software.

### raw-data
These data are close to what was delivered by the lab that processed
the underlying biological material. Check out details on the Minor
changes section of https://github.com/folkehelseinstituttet/mobagen,
the changes are related to renaming of SNPs and individuals.

If you want to do your own QC or verify what has been done, the
raw-data area is the place to look. The MoBa Genetics team will not be
able to help you with this, but you can of course use the slack
channel to discuss this with other members of the community.

There are be two types of files here:
* Bedset suitable for analysis with programs like `plink` (directory plink)
* idat files

# Older set - MoBa\_harvest
An old version of the data are available on MoBa_harvest. This
directory is only of interest for projects that have started/completed
their analysis on these data.


