# Table of contents <!-- :TOC_4_gh: -->
- [Warning](#warning)
- [Background](#background)
- [Sample deletion](#sample-deletion)
  - [Methylation](#methylation)
    - [What do we delete](#what-do-we-delete)
    - [What samples have been/will be deleted?](#what-samples-have-beenwill-be-deleted)

# Warning 
Due to wiki-schizophrenia, this page has serious overlap with
information on the
[devops-wiki](https://fhi.visualstudio.com/MoBa/_wiki/wikis/MoBa.wiki/689/Deltagere-som-trekker-seg-fra-MoBa).

# Background

Participants in the MoBa cohort might withdraw their
consent/participation and ask for their data to be deleted. This
includes all data, including snpArray (GWAS) and
[methylation](Methylation) data.

MoBa is obliged to remove all information within a reasonable time frame. 

Your contract will furthermore force you to exclude these participants
from further research - but not from research allready done. The list
over samples you need to delete is described below, under [What
samples have been/will be
deleted?](#what-samples-have-beenwill-be-deleted)

# Sample deletion
## Methylation
### What do we delete

When we delete samples we delete:
- Idat files
- References to idat-files in samplesheets
- All results using/containing the samples

We rerun QC on the pruned dataset. The effect of this is that the
samples deleted will not contribute to the [QC
results](Methylation#qc). Therefore no data on or including the sample
will found under the result directories.


### What samples have been/will be deleted?

You will find one or more files on a TSD directories called
`p229methylation/Datasets/withdrawal`. Every time we delete, we document
everything that has been deleted, not only the most recent. You will
find timestamped filenames that contains the SentrixID as well has
what set they were part of.

All samples (identified by SentrixId) are from individuals that have
asked to have their data deleted from MoBa.





