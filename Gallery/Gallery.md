
<div style="text-align: center">
<a href="https://github.com/fidelram/deepTools/wiki/Gallery#hmDNase"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_DNase_thumb.png"/ Title="DNase signal for mouse enhancers"></a>

<a href="https://github.com/fidelram/deepTools/wiki/Gallery#hmTATA"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_TATA_thumb.png"/ Title="Heatmap of TATA scores around mouse gene TSS"></a>

<a href="https://github.com/fidelram/deepTools/wiki/Gallery#hmGC"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_GC_thumb.png"/ Title="GC content for fly and mouse genes"></a>

<a href="https://github.com/fidelram/deepTools/wiki/Gallery#CpG"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_CpG_thumb.png"/ Title="GC content for fly and mouse genes"></a>

</div>

----------------------------------------------

<a name="hmDNase"></a>
## DNase accessibility at enhancers in murine ES cells

The following image demonstrates that enhancer regions are typically small stretches of highly accessible chromatin. Yellow and blue color tiles indicate  large numbers of reads that were sequenced, black spots indicate missing data points. An appropriate labeling of the y-axis was neglected.

<a href="https://raw.github.com/fidelram/deepTools/master/gallery/hm_DNase.png"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_DNase.png"/ Title="Heatmap of TATA scores around mouse gene TSS"></a> 

| Fast Facts | |
|---|----|
| computeMatrix mode| reference-point |
| regions file | [BED][] file with typical enhancer regions from [Whyte et al., 2013][] (download [here](https://raw.github.com/fidelram/deepTools/master/gallery/Whyte_TypicalEnhancers_ESC.bed)) |
| signal file | [bigWig][] file with [DNase signal from UCSC][] |
| heatmap cosmetics | labels, titles, heatmap height |

#### Command
```
$ deepTools-1.5.7/bin/computeMatrix reference-point \
 -S DNase_mouse.bigwig \
 -R Whyte_TypicalEnhancers_ESC.bed \
 --referencePoint center \
 -a 2000 -b 2000 \ ## regions before and after the enhancer centers
 -out matrix_Enhancers_DNase_ESC.tab.gz 

$ deepTools-1.5.7/bin/heatmapper \
 -m matrix_Enhancers_DNase_ESC.tab.gz\
 -out hm_DNase_ESC.png \
 --heatmapHeight 15  \
 --refPointLabel enh.center \
 --regionsLabel enhancers \
 --plotTitle 'DNase signal' \
```

<a name="hmTATA"></a>
## TATA

<a href="https://raw.github.com/fidelram/deepTools/master/gallery/hm_TATA.png"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_TATA.png"/ Title="Heatmap of TATA scores around mouse gene TSS"></a> 

| Fast Facts | |
|---|----|
| computeMatrix mode| reference-point |
| regions file | [BED][] file with all mouse genes (from UCSC table browser) |
| signal file | [bigWig][] file of TATA psem scores |
| heatmap cosmetics | color scheme, labels, titles, color for missing data was set to grey, heatmap height |

<a name="hmGC"></a>
## GC content

<a href="https://raw.github.com/fidelram/deepTools/master/gallery/hm_GC.png"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_GC.png"/ Title="Heatmaps of GCcontent for fly and mouse genes"></a> 

| Fast Facts | |
|---|----|
| computeMatrix mode| scale-regions |
| regions files | [BED][] files with mouse and fly genes (from UCSC table browser) |
| signal file | [bigWig][] files with GC content |
| heatmap cosmetics | color scheme, labels, titles, color for missing data was set to white, heatmap height |


<a name="hmCpG"></a>
## CpG methylation

<a href="https://raw.github.com/fidelram/deepTools/master/gallery/hm_CpG.png"><img src="https://raw.github.com/fidelram/deepTools/master/gallery/hm_CpG.png"/ Title="Heatmaps CpG methylation percentages around the TSS of ESC-active genes"></a> 

| Fast Facts | |
|---|----|
| computeMatrix mode| rerence-point |
| regions files | [BED][] file mouse genes expressed in ES cells |
| signal file | [bigWig][] files with fraction of methylated cytosins (from [Stadler et al., 2011][]) |
| heatmap cosmetics | color scheme, labels, titles, color for missing data was set to customized color, y-axis of profiles were changed, heatmap height |


------------------------------------
[Whyte et al., 2013]: http://dx.doi.org/10.1016/j.cell.2013.03.035 "Master Transcription Factors and Mediator Establish Super-Enhancers at Key Cell Identity Genes"
[DNase signal from UCSC]: http://hgdownload.cse.ucsc.edu/goldenPath/mm9/encodeDCC/wgEncodeUwDnase/wgEncodeUwDnaseEscj7S129ME0SigRep1.bigWig "download DNase sample from UCSC"
[Stadler et al., 2011]:  http://dx.doi.org/10.1038/nature10716 "DNA-binding factors shape the mouse methylome at distal regulatory regions"

[bamCorrelate]: https://github.com/fidelram/deepTools/wiki/QC
[bamFingerprint]: https://github.com/fidelram/deepTools/wiki/QC
[computeGCBias]: https://github.com/fidelram/deepTools/wiki/QC
[bamCoverage]: https://github.com/fidelram/deepTools/wiki/Normalizations
[bamCompare]: https://github.com/fidelram/deepTools/wiki/Normalizations
[correctGCbias]: https://github.com/fidelram/deepTools/wiki/Normalizations
[computeMatrix]: https://github.com/fidelram/deepTools/wiki/Visualizations
[heatmapper]: https://github.com/fidelram/deepTools/wiki/Visualizations
[profiler]: https://github.com/fidelram/deepTools/wiki/Visualizations 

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