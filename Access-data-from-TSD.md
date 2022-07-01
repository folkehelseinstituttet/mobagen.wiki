# Table of contents <!-- :TOC: -->
- [Background](#background)
  - [Windows vs Linux clients](#windows-vs-linux-clients)
- [Further documentation](#further-documentation)

# Background
This page is of use to you only after you getting access to [the GWAS/Methylation](https://www.fhi.no/en/studies/moba/for-forskere-artikler/research-and-data-access/) 
as well as to
[TSD](https://www.uio.no/english/services/it/research/sensitive-data). Make
sure you have received access confirmation from your MoBa administrator before you try accessing data.

The GWAS/snpArray data will be available to you through a shared directory
p229MobaGenetics, while methylation data will be found on
p229methylation. Both directories are on TSD.

The MoBa administrator is the one to give access to one or both of
these directories. One way of contacting them is you can contact them
is mail to [mobaadm@fhi.no](mailto:mobaadm@fhi.no) - but you probably
have been in touch with them during the apllication process.


Here is a link for [contacting
TSD](https://www.uio.no/english/services/it/research/sensitive-data/contact/)
directly - you might need them for installing software that is not
pre-installed or can be installed by yourself. 


## Windows vs Linux clients
You can access TSD with both - in the documentation below we will
refer to paths on the unix form, using / to separate directories.

Regardless of what you choose to use, the MoBa Genetics team cannot
help you install software you need on TSD - [Contact
TSD](https://www.uio.no/english/services/it/research/sensitive-data/contact/)
directly.

The home of the [MoBa Genetic data](MoBa-Genetics-Wikipage) on TSD is
`/tsd/p229mobagenetics/data/durable` (windows users will want to mount
up `\\tsd-evs\p229mobagenetics\data\durable` note slash vs backslash). Furthermore, almost everybody
will want to access the structure MOBAGENETICS-V1.

The corresponding home for [methylation](Methylation) data is `/tsd/p229methylation/data/durable`

### First time instructions for Windows users

Windows users should mount the disk when accessing TSD for the first
time: Inside TSD, open the file explorer and right-click _This PC_ and
select _Map network drive_ from the menu. The drive letter can be any
 letter not in use and the folder name is
`\\tsd-evs\p229mobagenetics\data\durable` or
`\\tsd-evs\p229methylation\data\durable` (type it instead of using
Browse). Select “Reconnect at sign-in” for convenience and press
Finish.

If you have problems or want to map up more drives, refer The TSD
documentation [Map up network
drives](https://www.uio.no/english/services/it/research/sensitive-data/help/windows-shortcuts.html)
for details. Also note that you are not allowed to access p229 itself,
but rather published sub-directories p229mobagenetics and p229methylation (see above).

Note that since files are generated on a linux system, you might need
some non-standard tools on windows (.gz files …) as well as
experience the typical end-of-line problems.


# Further documentation
The above should have pointed to the right place. Refer to the [wiki
home page](MoBa-Genetics-Wikipage) for the juicy stuff!




