<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Background](#background)
- [Sample deletion](#sample-deletion)
    - [Methylation](#methylation)
        - [What do you delete](#what-do-you-delete)
        - [What samples have been/will be deleted?](#what-samples-have-beenwill-be-deleted)

<!-- markdown-toc end -->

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

You will find one or more files on a directories called
*Methylation/Datasets/withdrawal*. Here you will find file(s) with
*sentrixList* as part of their name, possibly with a date. The files
contain samples (identified by SentrixId) from individuals that have
asked to have their data deleted from MoBa.

The script *findIdats.sh* that can be run under linux and will look
through all idat-files and show what data are to be deleted soon (or
already has been deleted - of the script does not produce a list, the
data has already been delete).  

To reduce output and facilitate
counting, the script only outputs the 'green' idats - however the
'red' counterpart will be deleted as well . Results contain the path
to the file so you can see what set it is part of)





