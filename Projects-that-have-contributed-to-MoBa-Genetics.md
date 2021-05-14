This page is offered as a reference page to describe where MoBa
Genetics data have their origin. It also describes overall  details
about the data-files it contains. A corresponding page describes [nitty-gritty details about the sets](dataSetDetails)

<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [About version 1.0 vs 1.5](#about-version-10-vs-15)
- [Version 1.0 data-sets](#version-10-data-sets)
    - [HARVEST (PDB 1438, 315) 1438/Magnus/HARVEST24 and 315/Njølstad/HARVEST12](#harvest-pdb-1438-315-1438magnusharvest24-and-315njølstadharvest12)
        - [Selection criterias for samples in Harvest](#selection-criterias-for-samples-in-harvest)
    - [ROTTERDAM1 (PDB 315) - 315/Njølstad/ROTTERDAM1](#rotterdam1-pdb-315---315njølstadrotterdam1)
    - [ROTTERDAM2 (PDB 315) 315/Njølstad/ROTTERDAM2](#rotterdam2-pdb-315-315njølstadrotterdam2)
    - [NORMENT1 (PDB 1479)](#norment1-pdb-1479)
        - [FEB18 (PDB 1479) 1479/Andreassen/NORMENT-FEB18](#feb18-pdb-1479-1479andreassennorment-feb18)
        - [MAY16 (PDB 1479)1479/Andreassen/NORMENT-MAY16](#may16-pdb-14791479andreassennorment-may16)
        - [JUN15 (PDB 1479) 1479/Andreassen/NORMENT-JUN15](#jun15-pdb-1479-1479andreassennorment-jun15)
        - [JAN15 (PDB 1479) 1479/Andreassen/NORMENT-JAN15](#jan15-pdb-1479-1479andreassennorment-jan15)
    - [TED (PDB 1382) 1382/Reichborn-Kjennerud/ADHD](#ted-pdb-1382-1382reichborn-kjennerudadhd)
        - [Selection criterias for samples in TED](#selection-criterias-for-samples-in-ted)
            - [Group A (ADHD child cases)](#group-a-adhd-child-cases)
            - [Group B (Control children)](#group-b-control-children)
            - [Group C (Mothers of ADHD children)](#group-c-mothers-of-adhd-children)
            - [Group D (Fathers of ADHD children)](#group-d-fathers-of-adhd-children)
- [Version 1.5 data-sets](#version-15-data-sets)
    - [Norment2](#norment2)
        - [Jan20](#jan20)
            - [Jan20a](#jan20a)
            - [Jan20b](#jan20b)
            - [Raw files](#raw-files)
        - [Sep20](#sep20)
            - [Raw files](#raw-files-1)
                - [Idat files](#idat-files)
                - [Bedsets](#bedsets)

<!-- markdown-toc end -->

# About version 1.0 vs 1.5
Version 1.0 is complete and will not change, unless serious errors are
found. [Version 1.5](MoBaGenetics1.5) is in the process (from
September 2020) of being developed and will originally contain
raw-data sets not found in version 1.0 - so none of the QC described
on the [version 1.0 page](MoBaGenetics1.0) page will apply. Neither
will there be a merged data-set. This is done to ensure that the
merging of data and development of QC at the NIPH will not cause delay in
using (raw) data.

After all raw-data has been made available in 1.5, we will merge the
complete MoBa data-set, after having run QC on both old (1.0)
data-sets and new 1.5 data. At that point in time, 1.0 will only have
interest for projects that have started to use 1.0 and don't want to
switch.

Note that the above apply to genotyped samples. However, there can be
overlap in individuals: Certain individuals have been genotyped
several times. If so they will also be found in different sets. 


# Version 1.0 data-sets 

## HARVEST (PDB 1438, 315) 1438/Magnus/HARVEST24 and 315/Njølstad/HARVEST12
The project Better Health by Harvesting Biobanks (aka. Harvest) led by
Per Magnus received funding for genotyping 4000 triads (mother, father
and child) from the Norwegian Research Council around
2012/2013. Together with grants from the European Research Council and
the University of Bergen to the project Novel Tools for Childhood
Predisposition to Obesity and Diabetes led by Pål R. Njølstad
financing 7000 triads, this round of genotyping included approximately
11 000 tri.ads (33 000 samples). The samples were genotyped at
Genomics Core Facility, Trondheim, Norway. Two slightly different
chips were used; Illumina HumanCoreExome12v1.1 and Illumina
HumanCoreExome24v1.0.

### Selection criterias for samples in Harvest
The triads in the project were selected randomly, however samples matching any of the following criteria were excluded: 
 1. stillborn
 2. deceased
 3. twins
 4. non-existing Medical Birth Registry data
 5. missing anthropometric measurements at birth in Medical Birth Registry
 6. pregnancies where the mother did not answer the first questionnaire (Q1) (as a proxy for higher fallout rate)
 7. missing parental DNA samples.
 

## ROTTERDAM1 (PDB 315) - 315/Njølstad/ROTTERDAM1
Pål R. Njølstad/UiB extended genotyping in the project Novel Tools for
Childhood Predisposition to Obesity and Diabetes with 6000 triads (18
000 samples) in 2017. The selection criteria were the same as for
Harvest. The samples were genotyped at Erasmus MC, Rotterdam,
Netherlands using Illumina GSAMDv1.0 (aka. Global Screening Array MD
v.1.0).

## ROTTERDAM2 (PDB 315) 315/Njølstad/ROTTERDAM2
Pål R. Njølstad/UiB extended genotyping in the project Novel Tools for
Childhood Predisposition to Obesity and Diabetes with 3000 triads
(9000 samples) in 2018. The selection criteria were the same as for
Harvest. The samples were genotyped at Erasmus MC, Rotterdam,
Netherlands using Illumina GSAMDv1.0 (aka. Global Screening Array MD
v.1.0).

## NORMENT1 (PDB 1479)
Ole Andreassen at
[NORMENT](https://www.med.uio.no/norment/english/)(Norwegian Centre
for Mental Disorders Research) has performed genotyping in several
sub-projects between 2015 and 2018, all at deCODE genetics, Reykjavik,
Iceland. These are internally coded JAN15, JUN15, MAY16 and
FEB18. There should, in principle, not be any overlapping samples in
Harvest, Rotterdam1, Rotterdam2, MAY16 and FEB18. However, JAN15 and
JUN15 will have overlapping samples with other projects due to their
selection criteria.

### FEB18 (PDB 1479) 1479/Andreassen/NORMENT-FEB18
Approximately 3000 triads (9000 samples) were genotyped in 2018 at
deCODE genetics. The project used the same selection criteria as for
Harvest except for criteria 6 (pregnancies where the mother did not
answer the first questionnaire). Samples were genotyped using Illumina
GSA24v1.0 with additional 50k custom SNPs added by Decode Genetics.

### MAY16 (PDB 1479)1479/Andreassen/NORMENT-MAY16
Approximately 6000 triads (18 000 samples) were genotyped at deCODE
genetics in 2016. The project used the same selection criteria as for
Harvest except for criteria 6 (pregnancies where the mother did not
answer the first questionnaire). Samples were genotyped using Illumina
InfiniumOmniExpress-24v1.2.

### JUN15 (PDB 1479) 1479/Andreassen/NORMENT-JUN15
Approximately 3000 unrelated parents were genotyped as controls for a separate project in June 2015. The only exclusion criteria was samples from a plural birth pregnancy. Samples were genotyped at deCODE genetics using Illumina HumanOmniExpress-24v1.0.

### JAN15 (PDB 1479) 1479/Andreassen/NORMENT-JAN15
Approximately 3000 unrelated parents were genotyped as controls for a separate project in January of 2015.The only exclusion criteria was samples from a plural birth pregnancy. Samples were genotyped at deCODE genetics, using Illumina HumanOmniExpress-24v1.0.

## TED (PDB 1382) 1382/Reichborn-Kjennerud/ADHD 
Ted Reichborn-Kjennerud genotyped 5410 samples in 2016 and 2017 at
deCODE genetics Reykjavik Iceland, using Illumina
InfiniumOmniExpress-24v1-2. These are ADHD case and controls triads
and duos. Detailed selection criteria will be obtained. There are
overlapping samples with other sub-projects in MoBa Genetics.

Detailed overview of samples in this project: 
5818 samples were selected for genotyping.

* Case children: 1649
* Control children: 1651
* Mothers (only selected for cases): 1595
* Fathers (only selected for cases): 923

28 wells turned out empty, 5790 samples were sent for genotyping, 5410 samples successfully genotyped.


### Selection criterias for samples in TED
Criteria for inclusion in retrieval:
1. Data from the Medical Birth Registry of Norway (MBRN) available for the index pregnancy
2. DNA available for the index pregnancy/child
3. Live born (MBRN), still alive 
4. DNA available for child
 
#### Group A (ADHD child cases)
Selected among those fulfilling the inclusion criteria 1-4 and also fulfilling (regardless of available DNA from mother or father):

   5. ADHD diagnosis from NPR, list provided from project

#### Group B (Control children)
Fulfilling criteria 1-4 and also fulfilling: 

   6. No ADHD diagnosis, controls matched with group As age, sex and hospital  (When it comes to age; use born in same birth year. Hospital: use birth hospital. If the hospital is too small to get a control, then match on county at birth)

#### Group C (Mothers of ADHD children)
Fulfilling criteria 1-4, parents of Group A, ADHD list provided by project and also fulfilling:

   7. DNA available from mother (at any time point, might also come from other pregnancy)

#### Group D (Fathers of ADHD children)
Fulfilling criteria 1-4, parents of Group A, ADHD list provided by project and also fulfilling:

   8. DNA available from father (might also come from other pregnancy, and not depending on available DNA from mother)

# Version 1.5 data-sets 
## Norment2

Ole Andreassen at [NORMENT](https://www.med.uio.no/norment/english/)
(Norwegian Centre for Mental Disorders Research) has performed
genotyping in several sub-projects between 2019 and 2020, all at
deCODE genetics, Reykjavik, Iceland.

Due to the volume of the data (around 120.000 individuals), these have
been produced over several months, as well as different chips.

The names of the subsets (like Jan20) denote roughly when data was
returned to the NIPH.

### Jan20
Two different chips were used for these 17923
samples. Sub-directories are therefore named Jan20a and Jan20b. 

#### Jan20a
Contains 13505 samples, scanned with DeCodeGenetics_V1 (information to
be updated)


#### Jan20b
Contains 4418 samples, scanned with DeCodeGenetics_V3, (information to
be updated)

#### Raw files
Bedsets were produced by deCODE and contains sex as estimated by them.

idat-files are accompanied by sampleSheetV1.csv and
sampleSheetV3.csv. These contain info on sex as estimated by deCODE,
as well as information on whether the sample is represented in the
corresponding bedset (indicated by column "plink"). There is also some
estimation on whether the sample was 'impure'.

### Sep20
Contains 49979 samples total, scanned with DeCodeGenetics_V3. In order
to tamper a minimum with the raw-data, and due to the fact that the
plink-files were split in two, the names of files and directory
reflect the retrieval ID from the NIPH biobank (996 and 1029). You
will recognize those number if poking in raw files/directories.

#### Raw files

##### Idat files
These are found on multiple sub-directories. The retrieval IDs
mentioned above will show up here, and can be of interest if you want
to make new bedsets. 

##### Bedsets 
deCODE genetics produced these, and they are named by the biobank
retrieval ID the samples belonged to (R996 and R1029).


