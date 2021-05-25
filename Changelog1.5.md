This page contains a history and to a certain degree a road map on
[MoBaGenetics 1.5](MobaGenetics1.5).

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Status](#status)
- [Changelog](#changelog)
    - [May 2021 Raw data from norment](#may-2021-raw-data-from-norment)
- [What to expect](#what-to-expect)
    - [raw-files moving](#raw-files-moving)
    - [1.0 raw-files published in 1.5 format](#10-raw-files-published-in-15-format)
    - [Merged dataset/QC published](#merged-datasetqc-published)

<!-- markdown-toc end -->

# Status
On TSD p229/mobagenetics now contains raw-data for everything that the
NORMENT project has gentotyped since 2019 (all of it by deCODE). See
[individual datasets](MobaGenetics1.5#individual-datasets) for more details.

# Changelog
## May 2021 Raw data from norment

25.5.21 snp015a, snp015b, snp016, snp018 published on TSD. snp017 has it's idat-directories (not files) renamed.


# What to expect

## Removal of old-style naming
On TSD, the directory Norment2 was named to match the way MoBaGenetics
1.0 datasets were named. They have been republished and documented on
[individual datasets for 1.5](MobaGenetics1.5#individual-datasets) as
snp015-snp108.

The Norment2 directory will be removed, probably early June 2021.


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
