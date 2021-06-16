<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [What is ...](#what-is-)
    - [TSD](#tsd)
- [What data are you interested in](#what-data-are-you-interested-in)
    - [GWAS data](#gwas-data)
    - [Telomere and methylation data](#telomere-and-methylation-data)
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

# What is ...
## TSD
See https://www.uio.no/english/services/it/research/sensitive-data/, it is, for now, the only platform that will let you access the data.

# What data are you interested in
## GWAS data
As of March 2021, only snpArray/GWAS data are published, see [Version
1.0](MoBaGenetics1.0) and the unfinished [Version 1.5](MoBaGenetics1.5)

## Telomere and methylation data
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
channel so that researchers working with MoBa can help each other
out/collaborate. See [the README
file](https://github.com/folkehelseinstituttet/mobagen/blob/master/README.md)
for more information about how to join/connect.

# How to access data
## Can I use other platforms to analyze data than TSD?
For now, according to your contract, the answer is no. 

# How to return analyzed data to MobaGenetics
This is only relevant for you if you got biological
material from MoBa and, as pr. contract, is to return analyzed data to
NIPH. We get a lot of questions about why and how: See answers on
[Returning data to NIPH](Returning-data-to-NIPH)

# Can I share data/results (such as QC) with other projects
16.6.21: We are working on some details here, but the answer will
probably be that you can share QC under certain conditions. For the time being you are bound by the current contract that says that you cannot share or export data from  TSD. 


