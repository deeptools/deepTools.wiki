[**WIKI-START**](Home) > [**Glossary**](Glossary)

Like most specialized fields, next-generation sequencing has inspired many an acronym. We are trying to keep track of those abbreviations that we heavily use. Do make us aware if something is unclear: deeptools@googlegroups.com

If you are unfamiliar with  some of the [**terminology**](https://github.com/fidelram/deepTools/wiki/Glossary#terminology) or the **file formats** of next-generation sequencing data, do have a look [down below](https://github.com/fidelram/deepTools/wiki/Glossary#wiki-formats).

Abbreviations <a name="abbreviations"></a>
---------------

### Genomes
Reference genomes are usually referred to by their abbreviations, such as:
* hg19 = human genome, version 19
* mm9 = _Mus musculus_ genome, version 9
* dm3 = _Drosophila melanogaster_, version 3
* ce10 = _Caenorhabditis elegans_, version 10

for a more thorough list of available reference genomes and their abbreviations, see the [UCSC browser](http://hgdownload.soe.ucsc.edu/downloads.html).

| Acronym 	| full phrase         			| Synonyms/Explanation	|
|---------	|----------------------------	|-----------|
| <ANYTHING>-seq| -sequencing  |indicates that an experiment was completed by DNA sequencing using NGS	|
| ChIP-seq	| chromatin immunoprecipitation sequencing | NGS technique for detecting transcription factor binding sites and histone modifications (see entry "Input" for more information) |
| DNase		| deoxyribonuclease				|micrococcal nuclease				|
| HTS		| high-throughput sequencing	|next-generation sequencing, massive parallel short read sequencing, deep sequencing	|
| Input | -- | control experiment typically done for ChIP-seq experiments (see above) - while ChIP-seq relies on antibodies to enrich for DNA fragments bound to a certain protein, the input sample should be processed exactly the same way, excluding the antibody. This way, one hopes to account for biases introduced by the sample handling and the general chromatin structure of the cells |
| MNase		| micrococcal nuclease			|DNase								|
| NGS		| next-generation sequencing	|high-throughput (DNA) sequencing, massive parallel short read sequencing, deep sequencing |
| RPGC | reads per genomic content | used to normalize read numbers (also: normalize to 1x sequencing depth), sequencing depth is defined as: (total number of mapped reads * fragment length) / effective genome size. |
| RPKM | reads per kilobase per million reads |used to normalize read numbers, the following formula is used by bamCoverage: RPKM (per bin) = number of reads per bin / ( number of mapped reads (in millions) * bin length (kb))|

<a name="terminology"></a>
NGS terminology
---------------
In addition to abbreviations, there are many specialized terms and different labs and people use different terms for the same thing.

| Term 	| Synonyms         			| Explanation	|
|---------|----------------------------	|-----------|
| bin | window, region  | For many calculations, the genome is divided into smaller chunks, for example for the calculation of read coverages. These regions can be as small as 1 bp, but really, they can be any size. We commonly use the term "bin" for those artificially created genome parts as we feel that we "store" scores (e.g. read coverages or motif scores) in them. |
| read | tag | This term refers to the piece of DNA that is sequenced ("read") by the sequencers. We try to differentiate between "read" and "DNA fragment" as the fragments that are put into the sequencer tend to be in the range of 200-1000 bp of which only the first 30 to 100 bp (depending on the read length) are in fact sequenced. Most of the deepTools will not only take those 30 to 100 bp into consideration when calculating coverages, instead they will extend the reads to match the original DNA fragment size. (The original size will either be given by you or, if you used paired-end sequencing, can be calculated by the distance of two read mates). |

<a name="formats"></a>
File Formats
-------------------

Data obtained from next-generation sequencing data must be processed several times. Most of the processing steps are aimed at extracting only those information that are truly needed for a specific down-stream analysis and to discard all the redundant entries. Therefore, **specific data formats are often associated with different steps of a data processing pipeline**. These associations, however, are by no means binding, but you should understand what kind of data is represented in which data format - this will help you to select the correct tools further down the road.

Here, we just want to give very brief key descriptions of the file, for elaborate information we will link to external websites. Be aware, that the sorting here is purely alphabetically, not according to their usage within an analysis pipeline that is depicted here:

 
<a href="https://raw.github.com/fidelram/deepTools/master/examples/flowChart_FileFormats.png" target="_blank">
     <img src="https://raw.github.com/fidelram/deepTools/master/examples/flowChart_FileFormats.png" Title=""Relationships between the different file formats within NGS data analysis pipelines"" />
</a>


Follow the links for more information on the different tool collections mentioned in the figure:
[deepTools](Home) | [samtools](http://samtools.sourceforge.net/http://samtools.sourceforge.net/) | [UCSCtools](http://hgdownload.cse.ucsc.edu/admin/exe/) | [BEDtools](http://bedtools.readthedocs.org/en/latest/) 

------------------------------------

###### BAM <a name="bam"></a>

* typical file extension: .bam
* *binary* file format (complement to [SAM][])
* contains information about sequenced reads *after alignment* to a reference genome
* each line = 1 mapped read, with information about:
    *  its mapping quality (how certain is the read alignment to this particular genome locus?)
    *  its sequencing quality (how well was each base pair detected during sequencing?)
    *  its DNA sequence
    *  its location in the genome
    *  etc.
* highly recommended format for storing data
* to make a BAM file human-readable, one can, for example, use the program samtools view (from UCSC tools) 
* for more information, see below for the definition of [SAM][] files


###### bed <a name="bed"></a>

* typical file extension: .bed
* text file
* used for genomic intervals, e.g. genes, peak regions etc.
* actually, there is a rather strict definition of the format that can be found at [UCSC][]
* for deepTools, the first 3 columns are important: chromosome, start position of the region, end position of the genome
* do not confuse it with the bedGraph format (eventhough they are quite similar)

###### bedGraph <a name="bedgraph"></a>

* typical file extension: .bg, .bedgraph
* text file
* similar to BED file (not the same!), it can ONLY contain 4 columns and 4th column MUST be a score
* again, read the [UCSC description](https://genome.ucsc.edu/FAQ/FAQformat.html#format1.8 "bedGraph definition at UCSC") for more details

###### bigWig <a name="bigwig"></a>

* typical file extension: .bw, .bigwig
* *binary* version of a [bedGraph][] file
* usually contains 4 columns: chromosome, start of genomic bin, end of genomic bin, score
* the score can be anything, e.g. an average read coverage
* [UCSC description](https://genome.ucsc.edu/FAQ/FAQformat.html#format6.1 "bigWig definition at UCSC") for more details

###### FASTQ <a name="fastq"></a>

* typical file extension: .fastq, fq
* text file, often gzipped (--> .fastq.gz)
* contains raw read information (e.g. base calls, sequencing quality measures etc.), but not information about where in the genome the read originated from

###### SAM <a name="sam"></a>

* typical file extension: .sam
* should be the result of an alignment of sequenced reads to a reference genome
* each line = 1 mapped read, with information about its mapping quality, its sequence, its location in the genome etc.
* it is recommended to generate the binary (compressed) version of this file format: [BAM][]
* for more information, see the [SAM specification](http://samtools.sourceforge.net/SAMv1.pdf "Samtools documentation of the SAM file format")
 
------------------------------------------
[UCSC]: http://genome.ucsc.edu/FAQ/FAQformat.html#format1 "File formats explained at UCSC"


[BAM]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bam "binary version of a SAM file; contains all information about aligned reads"
[bed]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bed "text file that usually contains gene information such as chromosome, gene start, gene end, gene name, strand information - can be used for any genomic region representation"
[bedGraph]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bedgraph "text file that contains genomic intervals and corresponding scores, e.g. average read numbers per 50 bp"
[bigWig]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-bigwig "binary version of a bedGraph file; contains genomic intervals and corresponding scores, e.g. average read numbers per 50 bp"
[FASTQ]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-fastq "text file of raw reads (almost straight out of the sequencer)"
[SAM]: https://github.com/fidelram/deepTools/wiki/Glossary#wiki-sam "text file containing all information about aligned reads"
