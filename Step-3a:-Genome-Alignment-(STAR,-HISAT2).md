
## **Reference Genome Alignment:**
The main consideration for aligners to map reads to a reference genome is their ability to _**split**_ between distant regions of the reference to account for reads that span across two or more exons. The sequencing libraries are constructed from transcribed RNAs, which are usually free of intronics sequences, and thus when aligning back to reference genomes,we need to consider the possibility of a read to be split across different distant regions of the genome. Some aligners can do _de novo_ spliced alignment while others need intron/exon boundary annotations from the reference genome through a GFF3 or GTF file. 

Most popular aligners for genome based alignment are _**[STAR](https://github.com/alexdobin/STAR), [HISAT2](http://ccb.jhu.edu/software/hisat2/index.shtml).**_

***

### [STAR](https://github.com/srkoppolu/SK_RNA-Seq/wiki/Step-3a:-Genome-Alignment-(STAR,-HISAT2)#STAR)  

STAR (Spliced Transcripts Alignment to a Reference) is a fast RNA-Seq read mapper, with support for splice-junction and fusion read detection. It aligns reads by finding the maximum mappable prefix (MMP) hits between reads (or read pairs) and the genome. Different parts of a read can be mapped to different genomic positions, corresponding to splicing or RNA-fusions.  
.  


**Indexing:**

First, the genome needs to be indexed:
```
# Generating genome indices
STAR --runMode genomeGenerate --genomeDir indices/genome --genomeFastaFiles genome.fa --runThreadN 16 --sjdbOverhang 99 --sjdbGTFfile genome.gff3 
```
where, the basic parameters to be set are:
* **--runThreadN** NumberOfThreads (_16_)
* **--runMode** genomeGenerate (_genomeGenerate_)
* -**-genomeDir** /path/to/genomeDir (_indices/genome_)
* **--genomeFastaFiles** /path/to/genome/fasta1 /path/to/genome/fasta2 ... (_genome.fa_) 
* **--sjdbGTFfile** /path/to/annotations.gtf (_genome.gff3_) {ENSEMBL - _gtf_ format; UCSC - _gff3_ format}
* **--sjdbOverhang** ReadLength-1 (_99_)

_**Note:**_ When creating a draft genome with large number of scaffolds, STAR is known to get resource-greedy. In such cases, the parameters **--genomeChrBinNbits** and **--limitGenomeGenerateRAM** can protect from abuse of memory usage during index creation. For more information, refer to the [STAR documentation](http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STAR.posix/doc/STARmanual.pdf).    
  
.  

**Alignment:**

After generating the genome index, we need to align our sample reads to the indexed genome with the following command:
```
# Aligning sample reads to indexed genome
STAR --genomeDir indices/genome --readFilesIn sample_1_sortmerna_trimmomatic_1.fq.gz sample_1_sortmerna_trimmomatic_2.fq.gz --runThreadN 16 --sjdbGTFfile genome.gff3 --outSAMtype BAM SortedByCoordinate --outFileNamePrefix results/sample_1_sortmerna_trimmomatic_STAR_  
```
After the alignment, the following types of output files would be generated:
* **Log Files:** 
    * Log.out
    * Log.progress.out
    * Log.final.out 
* **SAM Files**
* **Sorted-by-Coordinate BAM Files:** the output would be sorted by coordinate, similar to samtools sort command.
* **Splice junctions:** contains high confidence collapsed splice junctions in tab-delimited format with the following columns:
    * column 1: _chromosome_
    * column 2: _first base of the intron (1-based)_
    * column 3: _last base of the intron (1-based)_
    * column 4: _strand (0:undefined; 1:+; 2:-)_
    * column 5: _intron motif (0:non-canonical; 1:GT/AG; 2:CT/AC; 3:GC/AG; 4:CT/GC; 5:AT/AC; 6:GT/AT)_
    * column 6: _annotation (0:unannotated; 1:annotated)_
    * column 7: _number of uniquely mapping reads crossing the junction_
    * column 8: _number of multimapping reads crossing the junction_
    * column 9: _maximum spliced alignment overhang_  

***

### [HISAT2](https://github.com/srkoppolu/SK_RNA-Seq/wiki/Step-3a:-Genome-Alignment-(STAR,-HISAT2)#HISAT2)

HISAT2 (Hierarchical Indexing for Spliced Alignment of Transcripts) is a fast and sensitive alignment program for mapping NGS reads (whole-genome, transcriptome, and exome sequencing data) against the general human population or against a single reference genome. It is developed based on [HISAT](http://ccb.jhu.edu/software/hisat) and [Bowtie2](http://bowtie-bio.sf.net/bowtie2) implementations, and gives ouput alignments in [SAM](http://samtools.sourceforge.net/SAM1.pdf) format. It can be run on the command line under [Linux](http://ccb.jhu.edu/software/hisat2/dl/hisat2-2.1.0-Linux_x86_64.zip), [Mac OS X](http://ccb.jhu.edu/software/hisat2/dl/hisat2-2.1.0-OSX_x86_64.zip) and [Windows](http://www.di.fc.ul.pt/~afalcao/hisat2_windows.html). For proper installation instructions, please refer to the [manual](https://ccb.jhu.edu/software/hisat2/manual.shtml#building-from-source).  
.  


**[HISAT2 indices:](https://ccb.jhu.edu/software/hisat2/indexes.txt)**

Most of the HISAT2 indices are downloadable through their [website](https://ccb.jhu.edu/software/hisat2/manual.shtml#obtaining-hisat2). Each of these indexes comes with a shell script (e.g. make_grch38.sh) that provides instructions (or shell commands) for downloading a reference sequence, gene annotations, and SNPs, and building a HISAT2 index, which can be used to build the same downloadable HISAT2 index.

HISAT2 indexes named genome_tran or genome_snp_tran use Ensembl gene annotations, which include many more transcripts than RefSeq annotations, due to the inclusion of annotations as predicted by software.

_**Note:** The HISAT2 indexes for the human genome include only primary assembly.  If you choose to include alternative sequences introduced in GRCh38 and build your own HISAT2 indexes, then please be aware that those alternative sequences are nearly identical to the primary assembly in GRCh38 and as a result some reads may map to many more locations compared to when using the primary assembly only.  HISAT2 often skips those multi-mapped reads if the number of potential locations is more than the value specified by the -k option.  You may want to use a higher value for the -k option to resolve the issue._  
.  


**Alignment:**

The alignment can be achieved using the following code on the command line:
```
# Aligning sample reads to indexed genome using HISAT2
hisat2 -p 11 --dta -x ~/indices/genome -1 ~/samples/sample_1_sortmerna_trimmomatic_1.fq.gz -2 ~/samples/sample_1_sortmerna_trimmomatic_2.fq.gz -S sample_1_sortmerna_trimmomatic_HISAT2.sam 
```

In case of multiple samples, use the [hisat2align.sh](https://github.com/srkoppolu/SK_RNA-Seq/blob/master/hisat2align.sh) script to run the alignment for all samples, using the following code:
```
#!/usr/bin/bash

# bash script to align multiple sample files to the hisat2 indexed genome.
HISAT2SAMPLES = "sample_1 sample_2 sample_3 ... sample_N"
for SAMPLE in $HISAT2SAMPLES; do
     hisat2 -p 11 --dta -x ~/indices/genome -1 ~/samples/${SAMPLE}_sortmerna_trimmomatic_1.fq.gz -2 ~/samples/${SAMPLE}_sortmerna_trimmomatic_2.fq.gz -S ${SAMPLE}_sortmerna_trimmomatic_HISAT2.sam 
done
```
