<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [How to I get access to genetic data from MoBa?](#how-to-i-get-access-to-genetic-data-from-moba)
    - [How to obtain access](#how-to-obtain-access)
    - [How to acknowledge the use of the data](#how-to-acknowledge-the-use-of-the-data)
- [What is ...](#what-is-)
    - [MoBa](#moba)
    - [TSD](#tsd)
- [What data are you interested in](#what-data-are-you-interested-in)
    - [GWAS data](#gwas-data)
    - [Methylation data](#methylation-data)
    - [Telomere](#telomere)
- [Individuals and Samples](#individuals-and-samples)
    - [Can individuals have samples in different sets](#can-individuals-have-samples-in-different-sets)
- [Where can I get more help and info?](#where-can-i-get-more-help-and-info)
    - [Official info from the Norwegian Institute of Public Health (NIPH)](#official-info-from-the-norwegian-institute-of-public-health-niph)
    - [Slack](#slack)
- [How to access data](#how-to-access-data)
    - [Can I use other platforms to analyze data than TSD?](#can-i-use-other-platforms-to-analyze-data-than-tsd)
- [How to return analyzed data to MobaGenetics](#how-to-return-analyzed-data-to-mobagenetics)
- [Can I share data/results (such as QC) with other projects](#can-i-share-dataresults-such-as-qc-with-other-projects)

<!-- markdown-toc end -->

# How to I get access to genetic data from MoBa?
You will find details on the [NIPH site](https://www.fhi.no/en/studies/moba/for-forskere-artikler/genetic-data-from-the-norwegian-mother-and-child-cohort-study-mobagenetics/). 

## How to obtain access
If your project does not yet have access please review the information
and apply as described at the NIPH MoBa Genetics website:
[https://www.fhi.no/en/op/data-access-from-health-registries-health-studies-and-biobanks/data-from-moba/genetic-data-from-the-norwegian-mother-and-child-cohort-study-mobagenetics/](https://www.fhi.no/en/op/data-access-from-health-registries-health-studies-and-biobanks/data-from-moba/genetic-data-from-the-norwegian-mother-and-child-cohort-study-mobagenetics/)

The datasets will be, if you get access, available on
[TSD](https://www.uio.no/english/services/it/research/sensitive-data/)
in the shared folder between project p229 and the respective
subprojects. If you have access to the shared folder the data should
be available to you.

## How to acknowledge the use of the data
The Norwegian Mother, Father and Child Cohort Study is today one of
the world's largest genotyped triad cohorts. A lot of resources at the
Norwegian Institute of Public Health, and in the research groups that
funded genotyping and spent a lot of time preparing the data, has been
crucial for now allowing general access to this resource for all
researchers. Please acknowledge their efforts by following the
guidelines at the [NIPH](https://www.fhi.no/en/) webpage [checklist
for
papers](https://www.fhi.no/en/studies/moba/for-forskere-artikler/checklist-for-papers/)



# What is ...
## MoBa
See https://www.fhi.no/en/studies/moba/ . For projects that already
have - or are applying for data see (in norwegian)
https://www.fhi.no/studier/moba/forskere/moba-prosjekter/ .
## TSD
See https://www.uio.no/english/services/it/research/sensitive-data/,
it is, for now, the only platform that will let you access the data.

# What data are you interested in
## GWAS data
As of March 2021, only snpArray/GWAS data are published, see [Version
1.0](MoBaGenetics1.0) and the unfinished [Version
1.5](MoBaGenetics1.5). You might want to check out the entry on [sharing of QC](#can-i-share-dataresults-such-as-qc-with-other-projects) below. 

## Methylation data
These are not yet part of MoBa Genetics - (actually the name MoBa
Genetics will be reserved for GWAS data).

We have slowly started the way towards publishing these - currently no one has access yet.
See more on [Methylation](Methylation)


## Telomere 
These are not yet part of MoBa Genetics - (actually the name MoBa
Genetics will be reserved for GWAS data).

We work on publishing these (raw) data as well, but the current
TSD infrastructure and contracts forces us to wait. Furthermore, our
main effort has been put in GWAS data. We expect at least Methylation
raw data to be published before end of 2021, check out the
[methylation page](Methylation) for more info.


# Individuals and Samples
## Can individuals have samples in different sets
Yes. There can be overlap in both samples and individuals. There are two kind of overlap

1. The sample belongs to sets in version 1.0 and 1.5. Version 1.5 is a
   superset of 1.0, so you will easilly be able to identify these
1. The individual have had multiple samples (each with uniq
   sentrix-id) genotyped as part of different data-sets/batches. It is
   up to you to make sure you take this in account when analyzing your
   data.

#  Where can I get more help and info?
## Official info from the Norwegian Institute of Public Health (NIPH)
https://www.fhi.no/en/studies/moba/
## Slack
Slack is an instant messaging app widely used. The NIPH has created a
workspace so that researchers working with MoBa can help each other
out/collaborate. See our [slack](slack) page for more info. 

# How to access data
## Can I use other platforms to analyze data than TSD?
For now, according to your contract, the answer is no. 

# How to return analyzed data to MobaGenetics
This is only relevant for you if you got biological
material from MoBa and, as pr. contract, is to return analyzed data to
NIPH. We get a lot of questions about why and how: See answers on
[Returning data to NIPH](Returning-data-to-NIPH)

# Can I share data/results (such as QC) with other projects

Projects in MoBa that already have access to MoBa-based genetic data
may share quality-controlled versions (QC) of these data, however an
application must be sent to the MoBa administration (mobaadm atsign
fhi.no) prior to any sharing of such data.

Requirements that must be met before MoBa can
approve an application: 

- Both FROM (the project sharing data) and TO (the project receiving
 data) must have access to and approval from the Regional Committees
 for Medical and Health Reseach Ethics
 ([REK](https://rekportalen.no/#/omrek)) and from MoBa for the use of
 the same genetic data
- Both FROM and TO must have approval from REK stating that sharing of
 such data between the projects is allowed

MoBa will only approve applications with the following conditions:

- Only quality-controlled versions of the genetic data can be
 shared
- The quality-controlled files are only a product of the genetic data
 that both projects already have access to. No project-specific data
 can be shared
- The sharing of data is made in accordance with established data
 processing plans and within the framework of Services for sensitive
 data
 ([TSD](https://www.uio.no/english/services/it/research/sensitive-data/)).
 - The data never leaves TSD. The project administrator of FROM sends
 a request to TSD to create a folder that allows read-only sharing
 with and only with TO. The request to TSD must include the
 REK-approval for sharing of QC-data
 - Any costs associated with such sharing will be charged to the
 projects involved, and not MoBa
 - The projects themselves must agree upon how to credit the
 researchers who performed the quality control work.


