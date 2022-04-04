This page contains a history and to a certain degree a road map on
[MoBaGenetics 1.5](MobaGenetics1.5).

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Status](#status)
- [Changelog](#changelog)
    - [April 2022](#april-2022)
        - [MobaGenetics 1.0: Idatfiles removed from the Norment Jan15 set](#mobagenetics-10-idatfiles-removed-from-the-norment-jan15-set)
    - [March 2022](#march-2022)
        - [snpArray update snp007](#snparray-update-snp007)
        - [Various QC related MobaGenetics 1.0 files uploaded](#various-qc-related-mobagenetics-10-files-uploaded)
        - [snpArray update snp001-003](#snparray-update-snp001-003)
    - [August 2021](#august-2021)
    - [June 2021](#june-2021)
        - [snp015a/b](#snp015ab)
    - [May 2021](#may-2021)
        - [snp019 -  data from University of Kiel](#snp019----data-from-university-of-kiel)
        - [Norment2 data](#norment2-data)
- [What to expect](#what-to-expect)
    - [Removal of old-style naming](#removal-of-old-style-naming)
    - [raw-files moving](#raw-files-moving)
    - [1.0 raw-files published in 1.5 format](#10-raw-files-published-in-15-format)
    - [Merged dataset/QC published](#merged-datasetqc-published)

<!-- markdown-toc end -->

# Status
On TSD p229/mobagenetics now contains raw-data for everything that the
NORMENT project has gentotyped since 2019 (all of it by deCODE). See
[individual datasets](MobaGenetics1.5#individual-datasets) for more details.

# Changelog

## April 2022
### MobaGenetics 1.0: Idatfiles removed from the Norment Jan15 set
04.04.22 The Norment Jan15 bedset (plinkfiles) contained 2983 samples,
while the sample sheet and idat-directories contained 3414. This has
now been corrected. A side-effect is that the samplesheet has been
renamed (since it had 3414 in its name).  

Actually, suitable links were made to the 1.5 directory - in theory
Windows systems could get a problem with that. Let us know and we will
fix by creating a copy :-D

(Sorry for introducing 1.0 changes in the 1.5 changelog) ...

## March 2022

### snpArray update snp007
The raw-data for [snp007](MoBaGenetics1.5#snp007) (aka [Norment
Jan15](Projects-that-have-contributed-to-MoBa-Genetics#jan15-pdb-1479-1479andreassennorment-jan15))
is now available.

### Various QC related MobaGenetics 1.0 files uploaded
29.03.2022 Yes, this is not 1.5, but we had requests for these files,
so they have been added to version 1.0. These are mainly flaglist,
that show what part of the QC samples/markers were removed.

The [MoBaGenetics1.0](MoBaGenetics1.0) has been updated accordingly.
The MERGEd set contain some extra pedigree info on the "ethnic core",
pca plots and markerlists.


### snpArray update snp001-003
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


## August 2021
10.08.21 [snp013](MobaGenetics1.5#snp013) is uploaded. This is a
rather small set (2426 samples) from 2018. There has been a bunch of
problems getting this in place, and we have given up getting details
like sample-well positions.


## June 2021
### snp015a/b
14.06.21 Even more updating of [snp015b](MobaGenetics1.5#snp015b)
documentation. This time it is about documentation of missing
idat-files due to duplicate tests on the same sample.

10.06.21 We had previously not received sample tray/well
positions for [snp015](MobaGenetics1.5#snp015a). Samplesheet files are now updated, and also contain more
information, including scan dates. The documentation of the set is also slightly updated.

## May 2021

### snp019 -  data from University of Kiel
26.05.21 A small dataset [snp019](MobaGenetics1.5#snp019)  (1164 samples) has been published on tsd.

### Norment2 data

25.5.21 [snp015](MobaGenetics1.5#snp015a), snp015b, snp016, snp018
published on TSD. snp017 has it's idat-directories (not files)
renamed. This is data from the Norment project that was genotyped
after the the preliminary MoBaGentics 1.0 was published.

26.5 The same data, but with the old namestyle/samplesheets (called
Norment2 on TSD) has been protected. Will later be removed.



# What to expect

## Removal of old-style naming
On TSD, the directory Norment2 was named to match the way MoBaGenetics
1.0 datasets were named. They have been republished and documented on
[individual datasets for 1.5](MobaGenetics1.5#individual-datasets) as
snp015-snp108.

The Norment2 is for now read protected to make sure nobody is using
it, and will be removed completely , probably early June 2021.


## raw-files moving
See [MoBaGenetics
1.5](MobaGenetics1.5##documentation-valid-for-all-data-sets) for the
current data-structure.  It is most probable that some directories/files in the
snp-sets will be moved and maybe even renamed. 

For idat-files, directories containing idat-files might move so they
reside directly under the idats directory. Currently some live in sub-directories.

plink/bedset-files might be moved so they are found directly under the bedset directory
## 1.0 raw-files published in 1.5 format
There is currently no overlap between version 1.0 and 1.5. Gradually,
all 1.0 sets will become part of 1.5. The names of the sets will be
snp001 ... snp014.

## Merged dataset/QC published
