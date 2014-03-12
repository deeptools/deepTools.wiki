#### [General deepTools-related questions](#general)
* [How does deepTools handle data from paired-end sequencing?](#PE)
* [I just want to try out a tool, how can I optimize the computation time?](#compTime)
* [Does it speed up the computation if I limit bamCorrelate to one chromosome, but keep the same numbers and sizes of sampling bins?](#bamCorrelateLimit)
* [When should I exclude regions from computeGCbias?](#excludeGC)
* [When should I use bamCoverage, when bamCompare?](#bamCompare_vs_bamCoverage)

###### Heatmapper
* [How can I increase the resolution of the heatmap?](#hmresolution)
* [How can I change the automatic labels of the clusters in a k-means clustered heatmap?](#hmlabels)

###### External data
* [How do I calculate the effective genome size for an organism that's not in your list?](#effGenomeSize)
* [Where can I download the 2bit genome files required for computeGCbias?](#2bit)

______________________________________________
#### How does deepTools handle data from paired-end sequencing?<a name="PE"></a>
Generally, all the modules working with [BAM] files (_bamCorrelate, bamCoverage, bamCompare, bamFingerprint, computeGCbias_) recognize paired-end sequencing data. You can enforce to ignore the fragment length based on the mate pairs using the option _doNotExtendPairedEnds_ ("advanced options" in Galaxy).
______________________________________________

#### How can I test a tool with little computation time? <a name="compTime"></a>
When you're playing around with the tools to see what kinds of results they will produce: limit the operation to one chromosome only to __save computation time__! ("advanced output options" &rarr; "Region of the genome to limit the operation to")

______________________________________________

#### Does it speed up the computation if I limit bamCorrelate to one chromosome, but keep the same numbers and sizes of sampling bins?<a name="bamCorrelateLimit"></a>
Yes. However, the way [bamCorrelate][] (and all the other deepTools handle the option "limit the computation to a specific region" is as follows: first, the _entire_ genome represented in the BAM file will be regarded and sampled, _then_ all the regions or sampled bins that do not overlap with the region indicated by the user will be discarded. This means that if you wanted 10,000 bins to be sampled and you focus on, let's say, chromosome 2, the final computation will not be performed on the whole set of 10,000 bins, but only on those bins that overlap with chromosome 2.
______________________________________________

#### When should I exclude regions from computeGCbias? <a name="excludeGC"></a>
In general, we recommend that you should only correct for GC bias (using [computeGCbias] followed by [correctGCbias]) if you observe that the majority of the genome (the region between 30-60%) is continuously GC-biased __and__ you want to compare this sample with another sample that is not GC-biased.

Sometimes, a certain GC bias is expected, for example for ChIP samples of H3K4me3 in mammalian samples where GC-rich promoters are expected to be enriched. To not confound the GC bias caused by the library preparation with the inherent, expected GC bias, we incorporated the possibility to supply a file of regions to [computeGCbias] that will be excluded from the GC bias calculation. This file should typically contain those regions that one expects to be significantly enriched per se. This way, the [computeGCbias] will focus on background regions.

_____________________________

#### When should I use bamCoverage, when bamCompare? <a name="bamCompare_vs_bamCoverage"></a>

Both tools produce bigWig files, i.e. they translate the read-centered information from a [BAM][] file into scores for genomic regions of a fixed size. The only difference is the _number of BAM files_ that the tools use as input: while bamCoverage will only take one BAM file and produce a coverage file that is mostly normalized for sequencing depth, [bamCompare] will take _two_ [BAM][] files that can be compared with each other using several mathematical operations. [bamCompare] will always normalize for sequencing depth like bamCoverage, but then it will perform additional calculations depending on what the user chose, for example:

* __bamCompare__:
   * ChIP vs. [input][] → obtain a bigWig file of log2ratios(ChIP/input)
   * treatment vs. control  → obtain a bigWig file of differences (Treatment - control)
   * Replicate 1 and Replicate 2  → obtain a bigWig file where the values from two BAM files are summed up  

______________________________________________

#### The heatmap I generated looks very "coarse", I would like a much more fine-grained image. <a name="hmresolution"></a>
* decrease the __[bin][] size__ when generating the matrix using computeMatrix
  * go to "advanced options" &rarr; "Length, in base pairs, of the non-overlapping [bin][] for averaging the score over the regions length" &rarr; define a smaller value, e.g. 50 or 25 bp
* make sure, however, that you used a sufficiently small [bin][] size when calculating the bigWig file, though (if generated with deepTools, you can check the option "[bin][] size")

______________________________________________

#### How can I change the automatic labels of the clusters in a k-means clustered heatmap?<a name="hmlabels"></a>
Each cluster will get its own box, exactly the same way as different groups of regions. Therefore, you can use the same option to define the labels of the final heatmap: Heatmapper &rarr; "Advanced output options" &rarr; "Labels for the regions plotted in the heatmap".

If you indicated 3 clusters for k-means clustering, enter here: C1, C2, C3 &rarr; instead of the full default label ("cluster 1"), the heatmap will be labeled with the abbreviations.
______________________________________________
#### How do I calculate the effective genome size for an organism that's not in your list?<a name="effGenomeSize"></a>
This is something you will have to find a solution outside of deepTools at the moment. We suggest to run faCount from UCSC tools. If you used multi-read alignment (e.g. with bowtie2), then you can use that tool to report the total number of bases as well as the number of unmapped bp, indicated by 'N'. The effective genome size is the total number of reads minus the number of 'N'.
______________________________________________
#### Where can I download the 2bit genome files required for _computeGCbias_?<a name="2bit"></a>
The 2bit files of most genomes can be found [here](http://hgdownload.cse.ucsc.edu/gbdb/).
Search for the .2bit ending. Otherwise, __fasta files can be converted to 2bit__ using the UCSC programm
faToTwoBit (available for different platforms from [here](http://hgdownload.cse.ucsc.edu/admin/exe/)

--------------------------------------------------------------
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

[Galaxy]: http://galaxyproject.org/ "General Galaxy platform from Penn State"
[GEO]: http://www.ncbi.nlm.nih.gov/geo/ "GEO database"
[Roadmap project]: http://www.roadmapepigenomics.org/data "Roadmap web site"
[UCSC]: http://genome.ucsc.edu/ "UCSC Genome web site"
[BioMart]: http://www.biomart.org/ "Biomart web site"
[deepTools Galaxy]: http://deeptools.ie-freiburg.mpg.de/ "deepTools Galaxy at the Max-Planck-Institute of Immunobiology and Epigenetics"

[2bit]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-2bit "binary file for storage of genome sequences"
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

