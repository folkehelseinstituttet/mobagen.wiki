<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Genotyping](#genotyping)
- [QC done by MobaGenetics/NIPH](#qc-done-by-mobageneticsniph)
    - [Markers/variant naming](#markersvariant-naming)
    - [Excluded samples/marker-lists](#excluded-samplesmarker-lists)

<!-- markdown-toc end -->

(This page is under construction and might become a template for other datasets)

# Genotyping

* Lab: Erasmus MC, Rotterdam, Netherlands
* Chip: Illumina GSAMDv1.0 (aka. Global Screening Array MD v.1.0)
* Labs QC report: _to be linked in later_

# QC done by MobaGenetics/NIPH
(Pipeline currently is interim-state see disclaimers on [README](https://github.com/folkehelseinstituttet/mobagen/blob/master/README.md) )

* Full QC-report _to be linked in later_

## Markers/variant naming

This section is relevant for the .bim file of the set, containing marker-information.
Illumina provides mappings to some rsID builds between the (Loci) naming on the chip.

The data in MobaGenetics have been mapped to Build 37 using [GSA 1.0 mapping](https://support.illumina.com/content/dam/illumina-support/documents/downloads/productfiles/global-screening-array-24/infinium-global-screening-array-24-v1-0-c1-b150-rsids.zip) with the following exceptions:


* If the mapping would create an rsID '.' (period), the chip-naming is kept
* If the mapping would create an rsID like rs878855075,rs886039578,rs797045813 , 
only the first id will be kept (here rs878855075)
* If the variant is part of the [HuGe-F added Multiple Disease markers](http://glimdna.org/global-screening-array.html) to the standard GSA chip (hence called GSA-MD), the marker-names are left unchanged. 

## Excluded samples/marker-lists

_We might add a link here to a list that show_

* what samples/markers have been removed 
* at what point in the QC pipeline
* for what reason



