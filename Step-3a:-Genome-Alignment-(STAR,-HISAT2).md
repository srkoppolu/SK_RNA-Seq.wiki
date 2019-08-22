
## **Reference Genome Alignment:**
The main consideration for aligners to map reads to a reference genome is their ability to _**split**_ between distant regions of the reference to account for reads that span across two or more exons. The sequencing libraries are constructed from transcribed RNAs, which are usually free of intronics sequences, and thus when aligning back to reference genomes,we need to consider the possibility of a read to be split across different distant regions of the genome. Some aligners can do _de novo_ spliced alignment while others need intron/exon boundary annotations from the reference genome through a GFF3 or GTF file. 

Most popular aligners for genome based alignment are _**[STAR](https://github.com/alexdobin/STAR), [HISAT2](http://ccb.jhu.edu/software/hisat2/index.shtml).**_


### [STAR](https://github.com/srkoppolu/SK_RNA-Seq/wiki/Step-3a:-Genome-Alignment-(STAR,-HISAT2)#STAR)  

STAR (Spliced Transcripts Alignment to a Reference) is a fast RNA-Seq read mapper, with support for splice-junction and fusion read detection. It aligns reads by finding the maximum mappable prefix (MMP) hits between reads (or read pairs) and the genome. Different parts of a read can be mapped to different genomic positions, corresponding to splicing or RNA-fusions.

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



### [HISAT2](https://github.com/srkoppolu/SK_RNA-Seq/wiki/Step-3a:-Genome-Alignment-(STAR,-HISAT2)#HISAT2)

HISAT2 (Hierarchical Indexing for Spliced Alignment of Transcripts) is a fast and sensitive alignment program for mapping NGS reads (whole-genome, transcriptome, and exome sequencing data) against the general human population or against a single reference genome. It is developed based on [HISAT](http://ccb.jhu.edu/software/hisat) and [Bowtie2](http://bowtie-bio.sf.net/bowtie2) implementations, and gives ouput alignments in [SAM](http://samtools.sourceforge.net/SAM1.pdf) format. It can be run on the command line under [Linux](http://ccb.jhu.edu/software/hisat2/dl/hisat2-2.1.0-Linux_x86_64.zip), [Mac OS X](http://ccb.jhu.edu/software/hisat2/dl/hisat2-2.1.0-OSX_x86_64.zip) and [Windows](http://www.di.fc.ul.pt/~afalcao/hisat2_windows.html). For proper installation instructions, please refer to the [manual](https://ccb.jhu.edu/software/hisat2/manual.shtml#building-from-source).
