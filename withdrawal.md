<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Background](#background)
- [Sample deletion](#sample-deletion)
    - [Methylation](#methylation)
        - [What do you delete](#what-do-you-delete)
        - [What samples have been/will be deleted?](#what-samples-have-beenwill-be-deleted)

<!-- markdown-toc end -->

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
### What do you delete

When we delete samples we delete:
- Idats files
- References to idat-files in samplesheets

Furthermore, the QC is rerun. The effect of this is that the sample
will not contribute to the [QC results](Methylation#qc). Therefore no
data on or including the sample will found under the result directories.


### What samples have been/will be deleted?

You will find one or more files on directories called *withdrawal*
under Methylation/Datasets. You will find file(s) here with
*sentrixList* as part of their name, possibly with a date. The files
contain samples (identified by SentrixId) from individuals that have
asked to have their data deleted from MoBa.

The script *findIdats.sh* that can be run under linux and will look
through all idat-files and show what data are to be deleted
soon. If the script does not produce a list, the data has already been
delete. (The script only show the 'green' idats. Results contain the
path to the file so you can see what set it is part of)





