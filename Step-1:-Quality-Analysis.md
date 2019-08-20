The first step in the pipeline is the quality control validation of the raw sequence data files.   


**[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)** is a tool that is most commonly used for checking the quality of raw sequence files. It can take input in the form of _**bam**_, _**sam**_ or _**fastq**_ files and provides a quick overview of the quality of reads. The summary graphs and tables can be used to assess areas which may be problematic.  

 
FastQC analyses the sequence data to provide the following metrics:
* _**Basic statistics:**_ _filename, filetype, total sequences, sequence length_ and _GC content_
* _**Per base sequence quality:**_ _median(red), mean(blue), yellow box (25th-75th percentile), black whiskers (10th-90th percentile); should also be able to recognize the platform used automatically._
* _**Per sequence quality scores:**_ _A density plot for the mean sequecnce quality using 'Phred Score' (Q = -10log<sub>10</sub>P, where P is the probability of an incorrect base call)._
* _**Per base sequence content:**_ _We should typically see an even distribution for the four bases across the sequence length. Parallel lines are best, while wobbly lines are of concern._
* _**Per base GC content:**_ _Distribution of GC content across the sequence length. irregularities in the GC content within the sequence length is of concern._
* _**Per sequence GC content:**_ _A density plot of the mean GC content across all sequences. Typically, a good overlay betwen theoretical and observed distributions is expected. An overshoot of otherwise a good overlay distribution suggests some kind of contamination._
* _**Per base N content:**_ _Tells if there are any uncalled bases in the library._
* _**Sequence Length Distribution:**_ _A density plot for sequence lengths._
* _**Sequence Duplication Levels:**_ _Tells us how unique the sequences are within the library._
* _**Overpresented sequences:**_ _Looks at individual sequences which are overrepresented within the library. This is another way of looking at the duplications._

[Here](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf) is a good FastQC manual and [here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/) are some files describing the outputs of fastqc.


To run fastqc on every sequencing file from terminal/command line:
```
fastqc -t 8 –o qc/raw/ *.fq.gz
```

***

**[MultiQC](https://multiqc.info/)** is a relatively new tool to create a single report with interactive plots for multiple bioinformatic analyses across many samples. It is a python command line tool available through [Python Package Index](https://pypi.python.org/pypi/multiqc/) or through conda using [Bioconda](http://bioconda.github.io/). 

_**Note:**_ The major advantage of using MultiQC is that its reports can describe multiple analyses steps and large number of samples within a single plot, and multiple analysis tools making it ideal for routine fast quality control.

Generally, run the following command:
```
# If in the directory containing the FastQC output files
multiqc [options] .

# If not,
multiqc [options] path/to/FastQC-ouput_directory
```

We usually get the following statistics as output ([example](https://multiqc.info/examples/rna-seq/multiqc_report.html)):
* Sample Name
* % Dups
* % GC
* Length
* M Seqs (millions of sequences)

According to its [GitHub](https://github.com/ewels/MultiQC) page, tools currently supported by MultiQC include (complete list and instructions found [here](https://multiqc.info/docs/)):

**Read QC & pre-processing** | **Aligners / quantifiers** | **Post-alignment processing** | **Post-alignment QC**
-----------------------------|----------------------------|-------------------------------|----------------------
[Adapter Removal](http://multiqc.info/docs/#adapter-removal) | [BBMap](http://multiqc.info/docs/#bbmap) | [Bamtools](http://multiqc.info/docs/#bamtools) | [biobambam2](http://multiqc.info/docs/#biobambam2)
[AfterQC](http://multiqc.info/docs/#afterqc) | [BISCUIT](http://multiqc.info/docs/#biscuit) | [Bcftools](http://multiqc.info/docs/#bcftools) | [BUSCO](http://multiqc.info/docs/#busco)
[Bcl2fastq](http://multiqc.info/docs/#bcl2fastq) | [Bismark](http://multiqc.info/docs/#bismark) | [GATK](http://multiqc.info/docs/#gatk) | [Conpair](http://multiqc.info/docs/#conpair)
[BBTools](http://multiqc.info/docs/#bbmap) | [Bowtie](http://multiqc.info/docs/#bowtie-1) | [HOMER](http://multiqc.info/docs/#homer) | [DamageProfiler](http://multiqc.info/docs/#damageprofiler)
[BioBloom Tools](http://multiqc.info/docs/#biobloom-tools) | [Bowtie 2](http://multiqc.info/docs/#bowtie-2) | [HTSeq](http://multiqc.info/docs/#htseq) | [DeDup](http://multiqc.info/docs/#dedup)
[ClipAndMerge](http://multiqc.info/docs/#clipandmerge) | [HiCUP](http://multiqc.info/docs/#hicup) | [MACS2](http://multiqc.info/docs/#macs2) | [deepTools](http://multiqc.info/docs/#deeptools)
[Cluster Flow](http://multiqc.info/docs/#cluster-flow) | [HiC-Pro](http://multiqc.info/docs/#hic-pro) | [Picard](http://multiqc.info/docs/#picard) | [Disambiguate](http://multiqc.info/docs/#disambiguate)
[Cutadapt](http://multiqc.info/docs/#cutadapt) | [HISAT2](http://multiqc.info/docs/#hisat2) | [Prokka](http://multiqc.info/docs/#prokka) | [goleft](http://multiqc.info/docs/#goleft-indexcov)
[leeHom](http://multiqc.info/docs/#leehom) | [Kallisto](http://multiqc.info/docs/#kallisto) | [RSEM](http://multiqc.info/docs/#rsem) | [HiCExplorer](http://multiqc.info/docs/#hicexplorer)
[InterOp](http://multiqc.info/docs/#interop) | [Long Ranger](http://multiqc.info/docs/#longranger) | [Samblaster](http://multiqc.info/docs/#samblaster) | [methylQA](http://multiqc.info/docs/#methylqa)
[FastQC](http://multiqc.info/docs/#fastqc) | [Salmon](http://multiqc.info/docs/#salmon) | [Samtools](http://multiqc.info/docs/#samtools) | [miRTrace](http://multiqc.info/docs/#mirtrace)
[FastQ Screen](http://multiqc.info/docs/#fastq-screen) | [Slamdunk](http://multiqc.info/docs/#slamdunk) | [SnpEff](http://multiqc.info/docs/#snpeff) | [mosdepth](http://multiqc.info/docs/#mosdepth)
[Fastp](http://multiqc.info/docs/#fastp) | [STAR](http://multiqc.info/docs/#star) | [Subread featureCounts](http://multiqc.info/docs/#featurecounts) | [Peddy](http://multiqc.info/docs/#peddy)
[FLASh](http://multiqc.info/docs/#flash) | [Tophat](http://multiqc.info/docs/#tophat) | [Stacks](http://multiqc.info/docs/#stacks) | [phantompeakqualtools](http://multiqc.info/docs/#phantompeakqualtools)
[Flexbar](http://multiqc.info/docs/#flexbar) |  | [THetA2](http://multiqc.info/docs/#theta2) | [Preseq](http://multiqc.info/docs/#preseq)
[Jellyfish](http://multiqc.info/docs/#jellyfish) |  |  | [QoRTs](http://multiqc.info/docs/#qorts)
[KAT](http://multiqc.info/docs/#kat) |  |  | [Qualimap](http://multiqc.info/docs/#qualimap)
[MinIONQC](http://multiqc.info/docs/#minionqc) |  |  | [QUAST](http://multiqc.info/docs/#quast)
[Skewer](http://multiqc.info/docs/#skewer) |  |  | [RNA-SeQC](http://multiqc.info/docs/#rna-seqc)
[SortMeRNA](http://multiqc.info/docs/#sortmerna) |  |  | [RSeQC](http://multiqc.info/docs/#rseqc)
|   |   |   | [Sargasso](http://multiqc.info/docs/#sargasso)
|   |   |   | [Supernova](http://multiqc.info/docs/#supernova)
|   |   |   | [VCFTools](http://multiqc.info/docs/#vcftools)
|   |   |   | [VerifyBAMID](http://multiqc.info/docs/#verifybamid)


The following figure shows a summary of the Quality Analysis steps involved in Step-1([source](https://galaxyproject.org/tutorials/ngs/#putting-it-all-together)):
![steps in step-1](https://galaxyproject.org/tutorials/ngs/movie1.png)

**Citation format for MultiQC:**

Please consider citing MultiQC if you use it in your analysis.

**MultiQC: Summarize analysis results for multiple tools and samples in a single report**  
_Philip Ewels, Måns Magnusson, Sverker Lundin and Max Käller_   
Bioinformatics (2016)   
doi: [10.1093/bioinformatics/btw354](http://dx.doi.org/10.1093/bioinformatics/btw354)   
PMID: [27312411](http://www.ncbi.nlm.nih.gov/pubmed/27312411)  


@article{doi:10.1093/bioinformatics/btw354,  
author = {Ewels, Philip and Magnusson, Måns and Lundin, Sverker and Käller, Max},  
title = {MultiQC: summarize analysis results for multiple tools and samples in a single report},  
journal = {Bioinformatics},  
volume = {32},  
number = {19},  
pages = {3047},  
year = {2016},  
doi = {10.1093/bioinformatics/btw354},  
URL = { + http://dx.doi.org/10.1093/bioinformatics/btw354},  
eprint = {/oup/backfile/Content_public/Journal/bioinformatics/32/19/10.1093_bioinformatics_btw354/3/btw354.pdf}  
}  
