--------------------------------
# For instructions on using the latest deepTools version, please [go here](http://deeptools.readthedocs.org/en/latest/). This page only applies to deepTools 1.5

Using deepTools within Galaxy
=============================

We have a publicly available deepTools installation embedded within the Galaxy framework: [__deeptools.ie-freiburg.mpg.de__](http://deeptools.ie-freiburg.mpg.de). This server also contains some additional tools that will enable users to analyse and visualize data from high-throughput sequencing experiments (or: next-generation sequencing, abbreviated NGS).

The information on this page are meant to:

* **provide a brief introduction into the Galaxy framework _in general_**: [Galaxy][] is a tremendously useful platform developed by the Galaxy Team at Penn State and the Emory University.
This platform is meant to offer access to a large variety of bioinformatics tools that can be used without computer programming experiences. That means, that the basic features of Galaxy will apply to every tool, i.e. every tool provided within a Galaxy framework will look very similar and will follow the concepts of Galaxy.
* **introduce you to the specific tools that are available in _our_ web server dedicated to NGS data analysis**

If you do not know the difference between a BAM and a BED file, that's fine - just make sure you have a look at this brief overview [here](https://github.com/fidelram/deepTools/raw/master/manual/PDFs/Galaxy_DataFormats_NGS.pdf "NGS Data Formats") before starting your analysis as NGS data relies on several specific __data formats__.

For more specific help, check our [FAQ](FAQ) and the [example workflows](Example-workflows). 

-----------------------------------------------------------------------------------
## Table of Content

  * [Basic features of Galaxy](#basics)
  * [Data import](#upload)
      * [upload files](#dataup)
      * [import shared files](#dataim)
      * [download annotation and publicly available tracks](#downloadann)
  * [Tools](#tools)
      * [deepTools - NGS data handling](#deepTools)
      * [peak calling (ChIP-seq specific)](#peaks)
      * [operating on genomic intervals](#BED)
      * [working with text files and tables](#textfiles)
  * [Galaxy workflows](#workflows)    
  * [deepTools Galaxy Tips and FAQ](Galaxy-related-FAQs)

[Go to deepTools Galaxy](http://deeptools.ie-freiburg.mpg.de)

<a name="basics"></a>
Basic features of Galaxy
-------------------------

The Galaxy team develops the platform, but since it is impossible to meet all bioinformatics needs (that can range from evolutionary analysis to data from mass spectrometry to high-throughput DNA sequencing (and way beyond)) with one single web server, many institutes have installed their own versions of Galaxy tuned to their specific needs. Our [deepTools Galaxy][] is such a specialized server dedicated to the analysis of high-throughput DNA sequencing data. The overall makeup of this web server, however, is the same as for any other Galaxy installation, so if you've used Galaxy before, you will learn to use deepTools in no time! 

### The start site

Here is a screenshot of what you should see at [deeptools.ie-freiburg.mpg.de](http://deeptools.ie-freiburg.mpg.de):

<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_startsite.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_startsite.png" Title="Screenshot of deepTools Galaxy" />
</a>

The start site contains 4 main features:

  * __Top menu__: will lead you to other sections of Galaxy (away from the actual analysis part), such as workflows (registered users only) and content shared with you by other users such as sample data sets, pages and workflows
  * __Tool panel__ "What can be done": this lists all the _tools_ installed in this Galaxy instance
  * __Main frame__ "What am I doing?": the center frame is your main working space where input will be required from you once you use a tool. In addition, you will always find general information about the tool here
  * __History panel__ "What did I do?": here you can find all _files_ that one produces or uploads
      * the history is like a log book: everything you ever did is recorded here (unless you deleted things permanently)
      * histories can be shared with other users, they can also be downloaded
      * for each file that was produced, you will find all kinds of useful information such as the tool that was used to create the file, the tool's parameters etc.

For those visual learners, here's an annotated screenshot:
        
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_startsite_with_comments.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_startsite_with_comments.png" Title="Screenshot of deepTools Galaxy" />
</a>

In the default state of the tool panel you see the __tool categories__, e.g. "Get Data". If you click on them, you will see the __individual tools__ belonging to each category, e.g. "Upload File from your computer", "UCSC Main table browser" and "Biomart central server" in case you clicked on "Get Data". To use a tool such as "Upload File from your computer", just click on it.

The **tool _search_ panel** is extremely useful as it allows you to enter a  key word (e.g. "bam") that will lead to all the tools mentioning the key word in the tool name.

Once you've uploaded any kind of data, you will find the history on the right hand side filling up with green tiles. Each tile corresponds to one data set that you either uploaded or created. The data sets can be images, raw sequencing files, text files, tables - virtually anything. The content of a data set _cannot_ be modified - every time you want to change something _within_ a data file (e.g. you would like to sort the values or add a line or cut a column), you will have to use a Galaxy tool that will lead to a _new_ data set being produced. This behaviour is often confusing for Galaxy novices (as histories tend to accumulate data sets very quickly), but it is necessary to enforce the strict policy of documenting _every modification_ to a given data set. Eventhough your history might be full of data sets with strange names, you will always be able to track back the source and evolution of each file. Also, every data set can be downloaded to your computer.

Have a look at the following screenshot to get a feeling for how many information Galaxy keeps for you (which makes it very feasible to reproduce any analysis):

<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_screenshot_dataSet.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_screenshot_dataSet.png" Title="a Galaxy data set" />
</a>

Each data set can have 4 different states that are intuitively color-coded:
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_screenshot_dataSetStates.png" target="_blank">
     <img src="raw.githubusercontent.com/fidelram/deepTools/release-1.6/Gal_screenshot_dataSetStates.png" Title="different possible states of a Galaxy data set" />
</a>

If you encounter a failure after you've run a tool, please follow those steps (in this order):

1. click on the center button on the lower left corner of the failed data set ("i"): now check whether you chose the __correct data files__
2. if you're sure that you chose the correct files, hit the re-run button (blue arrow in the lower left corner) - check again whether your files had the __correct file format__ 
  + if you suspect that the format might be incorrectly assigned (e.g. a file that should be a bed-file is labelled as a tabular file), click the edit button (the pencil) of the input data file - there you can change the corresponding attributes
3. if you've checked your input data and the error is persisting, click on the green bug (lower left corner of the failed data set) and send the __bug report__ to us. You do not need to indicate a valid email-address unless you would like us to get in touch with you once the issue is solved.


<a name="upload"></a>
Data import into Galaxy
-------------------------

There are three main ways to populate your Galaxy history with data files:

1. [Data upload from your computer](#dataup)
2. [Import a shared data set from the Galaxy data library](#dataim)
3. [Download annotation data from public servers](#downloadann)

additional option: [Copy data sets between histories](#copy)


<a name="dataup"></a>
#### Upload files from your computer
The data upload of files <2 GB that lie on your computer is fairly straight-forward: click on the category "Get data" and choose the tool "Upload file". Then select the file via the "Browse" button.
        
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_DataUpload.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_DataUpload.png" Title="Screenshot of the data upload tool" />
</a>

For files >2GB there's the option to upload via an FTP server. If your data is available via an URL that links to an FTP server, you can simply paste the URL in the empty text box. 

If you do not have access to an FTP server, you can directly upload to our Galaxy's FTP.
* first register with deeptools.ie-freiburg.mpg.de (via “User” ⟶ “register”; registration requires an email address and is free of charge)
* You will also need an FTP client, e.g. [filezilla](https://filezilla-project.org/ "Filezilla web site").
* Then login to the __FTP client__ using your __deepTools Galaxy user name and password__ (host: deeptools.ie-freiburg.mpg.de). Down below you see a screenshot of what that looks like with filezilla.
* Copy the file you wish to upload to the remote site (in filezilla, you can simply drag the file to the window on the right hand side)
* Go back to [deepTools Galaxy][]
* Click on the tool "Upload file" (⟶ "Files uploaded via FTP") - here, the files you just copied over via filezilla should appear. Select the files you want and hit “execute”. They will be moved from the FTP server to your history (i.e. they will be deleted from the FTP once the upload was successful).

<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_filezilla.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_filezilla.png" Title="Screenshot of filezilla" />
</a>

<a name="dataim"></a>
#### Import data sets from the Galaxy data library

If you would like to play around with sample data, you can import files that we have saved within the general data storage of the deepTools Galaxy server. Everyone can import them into his or her own history, they will not contribute to the user's disk quota.

You can reach the data library via "Shared Data" in the top menu, then select "Data Libraries".

Within the Data Library you will find a folder called "Sample Data" that contains data that we downloaded from the [Roadmap project][] and [UCSC][]. More precisely, we donwloaded the [FASTQ][] files and mapped the reads to the human reference genome (version hg19) to obtain the [BAM] files you see. In addition, you will find signal tracks of DNase-seq data from UCSC, bigWig files with GC content for flies and mice and some annotation files.

<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_DataLib.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_DataLib.png" Title="Screenshot of how to get to the Data Library" />
</a>

<a name="downloadann"></a>
#### Download annotation files from public data bases

In many cases you will want to query your sequencing data results for known genome annotation, such as genes, exons, transcription start sites etc. These information can be obtained via the two main sources of genome annotation, [UCSC][] and [BioMart][]. Please note that UCSC and BioMart will cater to different ways of genome annotation, i.e. genes defined in UCSC might not correspond to the same regions in a gene file downloaded from BioMart. (For a brief overview over the issues of genome annotation, you can check out [Wikipedia](http://en.wikipedia.org/wiki/Genome_project "Genome annotation article"), if you'd always wanted to know much more about those issues, [this](http://www.ncbi.nlm.nih.gov/pubmed/22510764 "A beginner's guide to eukaryotic genome annotation, Nat. Genetics, 2012") might be a good start.)

You can access the data stored at UCSC or BioMart conveniently through our Galaxy instance which will import the resulting files into your history. Just go to __"Get data"__ ⟶ "UCSC" or "BioMart".

The majority of annotation files will probably be in BED format, however, you can also find other data sets. UCSC, for example, offers a wide range of data that you can browse via the "group" and "track" menus (for example, you could download the GC content of the genome as a signal file from UCSC via the "group" menu ("Mapping and Sequencing Tracks"). Note, however, that the download through this interface is limited to 100,000 lines per file which might not be sufficient for some mammalian data sets). 

Here's a screenshot from downloading a BED-file of all RefSeq genes defined for the human genome (version hg19):
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_UCSC.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_UCSC.png" Title="Screenshot of the UCSC main table browser (not Genome Browser)" />
</a>

And here's how you would do it for the BioMart approach:
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_biomart.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_biomart.png" Title="Screenshot of the BioMart main table browser" />
</a>

Per default, __BioMart will not output a BED file__ like UCSC does. It is therefore important that you make sure you get all the information you need (most likely: chromosome, gene start, gene end, ID, strand) via the "Attributes" section. You can click on the "Results" button at any time to check the format of the table that will be sent to Galaxy (Note that the strand information will be decoded as 1 for "forward" or "plus" strand and -1 for "reverse" or "minus" strand.)

>Be aware, that BED files from UCSC will have chromosomes labelled with “chr” while ENSEMBL usually returns just the number – this might lead to incompatibilities, i.e. when working with annotations from UCSC and ENSEMBL, you need to make sure to use the same naming!

<a name="copy"></a>
#### Copy data sets between histories
In case you have registered with deepTools Galaxy you can have more than one history. In order to minimize the disk space you're occupying we strongly suggest to __copy__ data sets between histories when you're using the same data set in different histories. This can easily be done via the History panel's option button ⟶ "Copy dataset". In the main frame, you should now be able to select the history you would like to copy from on the left hand side and the target history on the right hand side.

[Back to the deepTools Galaxy](http://deeptools.ie-freiburg.mpg.de/)

Which tools can I find in the deepTools Galaxy?<a name="tools"></a>
-------------------------------------------------------

As mentioned above, each Galaxy installation can be tuned to the individual interests. Our goal is to provide a Galaxy that enables you to __quality check, process and normalize and subsequently visualize your data obtained by high-throughput DNA sequencing__.

We provide the following kinds of tools:

1. [deepTools - NGS data handling](#deepTools)
2. [peak calling (ChIP-seq specific)](#peaks)
3. [operating on genomic intervals](#BED)
4. [working with text files and tables](#textfiles)


<a name="deepTools"></a>
#### deepTools

The most important category is called __"deepTools"__ that contains 8 major tools (for information on the data formats, see our [Glossary](Glossary#wiki-formats)):

| tool | type | input files | main output file(s) | application |
|------|------|-------------|---------------------|-------------|
| [bamCorrelate][] | QC | 2 or more BAM | clustered heatmap | Pearson or Spearman correlation between read distributions |
| [bamFingerprint][]| QC | 2 BAM | 1 diagnostic plot | assess enrichment strength of a ChIP sample |
| [computeGCBias][] | QC | 1 BAM | 2 diagnostic plots | calculate the exp. and obs. GC distribution of reads|
| [bamCoverage][] | normalization | BAM | bedGraph or bigWig | obtain the normalized read coverage of a single BAM file |
| [bamCompare][] | normalization | 2 BAM | bedGraph or bigWig | normalize 2 BAM files to each other using a mathematical operation of your choice (e.g. log2ratio, difference)|
| [computeMatrix][] | visualization | 1 bigWig, 1 BED | zipped file, to be used with heatmapper or profiler | compute the values needed for heatmaps and summary plots |
| [heatmapper][] | visualization | computeMatrix output | heatmap of read coverages | visualize the read coverages for genomic regions |
| [profiler][] | visualization | computeMatrix output | summary plot ("meta-profile") | visualize the average read coverages over a group of genomic regions |

We have compiled several sources of detailed information specifically about the usage of deepTools:

1. General overview of [how we use deep Tools](About-deepTools)
2. Each individual tool is described in more detail on separate pages - just follow the links in the table above
3. For each tool, you will find specific explanations within the [deepTools Galaxy][] main frame, too.
4. the [example workflows](Example-workflows) might help to get a feeling for the kinds of analyses than can be done with [deepTools Galaxy][]

<a name="peaks"></a>
#### Peak calling

In ChIP-seq analysis, peak calling algorithms are essential downstream analysis tools to identify regions of significant enrichments (i.e. where the ChIP sample contained significantly more sequenced reads than the input control sample). By now, there must be close to 100 programs out there (see [Wilbanks et al.](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0011471 "Wilbanks et al.") for a comparison of peak calling programs).

In contrast to deepTools that were developed for handling and generating _continuous_ genome-wide profiles, peak calling will result in a _list of genomic regions_. Have a look at the screenshot to understand the difference.

<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_peaksVsBigWigs.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_peaksVsBigWigs.png" Title="Screenshot of IGV browser displaying bigWig and BED files" />
</a>

We have included the peak callers [MACS][] and [SICER][] within our Galaxy instance with [MACS][] being the most popular peak calling algorithm for the identification of localized transcription factor binding sites while [SICER][] was developed for diffuse ChIP-seq signals. Note that MACS version 1.14 is quite different from MACS version 2 (which has still not been released officially).


<a name="BED"></a>
#### Working with genomic intervals

Galaxy has 2 file formats to store lists of genomic regions:

* INTERVAL
    * tab-separated
    * requirements:
        1. Column: chromosome
        2. Column: start position
        3. Column: end position
     * all other columns can contain any value or character

* BED
    * very similar to INTERVAL, but stricter when it comes to what is expected to be kept in which column:
        * 1. to 3. Column: same as interval
        * Column 4: name
        * Column 5: score
        * Column 6: strand

In case you would like to work with several lists of genomic regions, e.g. generate a new list of regions that are found in two different files etc., there are two categories of tools dedicated to performing these tasks:
* Operate on genomic intervals
* BEDtools

Each tool's function is explained within Galaxy. Do browse those tools as they will give you a very good glimpse of the scope of possible analyses!

<a name="textfiles"></a>
#### Working with text files and tables
In addition to deepTools that were specifically developed for the handling of NGS data, we have incorporated several standard Galaxy tools that enable you to manipulate tab-separated files such as gene lists, peak lists, data matrices etc.

There are 3 main categories:

* __Text manipulation__
    * unlike Excel where you can easily interact with your text and tables via the mouse, data manipulations within Galaxy are strictly based on commands. If you feel like you would like to do something to certain _columns_ of a data set, go through the tools of this category
    * e.g. adding columns, cutting columns, pasting two files side by side, selecting random lines etc. 
    * a very useful tool of this category is called _Trim_ - if you need to remove some characters from a column, this tool's for you! (for example, sometimes you need to adjust the chromosome naming between two files from different source - using _Trim_, you can remove the "chr" infront of the chromosome name)
* __Filter and Sort__
    * in addition to the common sorting and filtering, there's the very useful tool to _select lines that match an expression_ (for example, using the expression _c1=='chrM'_ will select all rows from a BED file with regions located on the mitochondrial chromosome)  
* __Join, Subtract, Group__
   * this category is very useful if you have several data sets that you would like to work with, e.g. by comparing them


<a name="workflows"></a>
Workflows
--------------------
Workflows are Galaxy's equivalent of protocols. This is a very useful feature as it allows users to _share their protocols and bioinformatic analyses_ in a very easy and transparent way.
This is the graphical representation of a Galaxy workflow that can easily be modified via drag'n'drop within the workflows manual (you must be registered with deepTools Galaxy to be able to generate your own workflows or edit published ones).
<a href="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_workflow.png" target="_blank">
     <img src="https://raw.githubusercontent.com/fidelram/deepTools/release-1.6/examples/Gal_workflow.png" Title="Example Galaxy workflow" />
</a>

<a name="help"></a>
Where to get help?
--------------------

Please check our [deepTools Galaxy FAQs](Galaxy-related-FAQs)

* general Galaxy help: http://wiki.galaxyproject.org/Learn
* specific help with deepTools Galaxy: deeptools@googlegroups.com
* if you encounter a failing data set (marked in red), please send a bug report via Galaxy and we will get in touch

-----------------------------------------------------------------------------------
[Galaxy]: http://galaxyproject.org/ "General Galaxy platform from Penn State"
[GEO]: http://www.ncbi.nlm.nih.gov/geo/ "GEO database"
[Roadmap project]: http://www.roadmapepigenomics.org/data "Roadmap web site"
[UCSC]: http://genome.ucsc.edu/ "UCSC Genome web site"
[BioMart]: http://www.biomart.org/ "Biomart web site"
[deepTools Galaxy]: http://deeptools.ie-freiburg.mpg.de/ "deepTools Galaxy at the Max-Planck-Institute of Immunobiology and Epigenetics"

[bamCorrelate]: https://github.com/fidelram/deepTools/wiki/QC
[bamFingerprint]: https://github.com/fidelram/deepTools/wiki/QC
[computeGCBias]: https://github.com/fidelram/deepTools/wiki/QC
[bamCoverage]: https://github.com/fidelram/deepTools/wiki/Normalizations
[bamCompare]: https://github.com/fidelram/deepTools/wiki/Normalizations
[correctGCbias]: https://github.com/fidelram/deepTools/wiki/Normalizations
[computeMatrix]: https://github.com/fidelram/deepTools/wiki/Visualizations
[heatmapper]: https://github.com/fidelram/deepTools/wiki/Visualizations
[profiler]: https://github.com/fidelram/deepTools/wiki/Visualizations

[MACS]: http://www.ncbi.nlm.nih.gov/pubmed/22936215 "How to use MACS, Nature Protocols"
[CCAT]: http://www.ncbi.nlm.nih.gov/pubmed/20371496 "CCAT original publication"
[SICER]: http://bioinformatics.oxfordjournals.org/content/25/15/1952.full "SICER original publication"

[BAM]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bam "binary version of a SAM file; contains all [2bit]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-2bit "binary file for storage of genome sequences"
[BAM]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bam "binary version of a SAM file; contains all information about aligned reads"
[bed]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bed "text file that usually contains gene information such as chromosome, gene start, gene end, gene name, strand information - can be used for any genomic region representation"
[BED]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bed "text file that usually contains gene information such as chromosome, gene start, gene end, gene name, strand information - can be used for any genomic region representation"
[bedGraph]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bedgraph "text file that contains genomic intervals and corresponding scores, e.g. average read numbers per 50 bp"
[bigWig]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bigwig "binary version of a bedGraph file; contains genomic intervals and corresponding scores, e.g. average read numbers per 50 bp"
[FASTA]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-fasta "simple text-file containing nucleotide or protein sequences"
[FASTQ]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-fastq "text file of raw reads (almost straight out of the sequencer)"
[SAM]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-sam "text file containing all information about aligned reads"
[bin]: https://github.com/fidelram/deepTools/wiki/Glossary#terminology "typically a small region of the genome, used to 'store' a score; created by artificially dividing the genome"
[read]: https://github.com/fidelram/deepTools/wiki/Glossary#terminology "the DNA piece that was actually sequenced  ("read") by the sequencing machine (usually between 30 to 100 bp long, depending on the read-length of the sequencing protocol)" 
[input]: https://github.com/fidelram/deepTools/wiki/Glossary#terminology "confusing, albeit commonly used name for the 'no-antibody' control sample for ChIP experiments"

