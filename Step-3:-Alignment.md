If the raw read quality is sufficiently clean or after the data has been filtered and trimmed to acceptable standards, the next step would be to align the reads to a reference genome/transcriptome.  

There is no standard aligner tool that can be applied to all projects. Novel aligners are actively being developed and so the choice of aligners will depend on several factors:
* reference to be used (genome / transcriptome)
* the data type (short reads / longer reads)
* the available computational power, etc.

Most recent aligners use either _**BWT**_ (Burrows-Wheeler transformation) or _**MEM**_ (Maximum Exact Matches) based approaches to perform alignment, while older generation aligners relied on a _**spliced-seed approach**_. Several effective and popular aligners include [_**Bowtie2**_](http://bowtie-bio.sourceforge.net/bowtie2/), [_**BWA-mem**_](http://bio-bwa.sourceforge.net/) and [_**GSnap**_](http://research-pub.gene.com/gmap/). For a more updated  list of the different aligners, check [here](http://wwwdev.ebi.ac.uk/fg/hts_mappers/). These alignment tools generally require two steps:
1. The reference genome/transcriptome is converted to an 'indexed reference'
2. Fast read mapping  

_**Note:** Based on the speed of the aligner and the number of reads to align, consider breaking up reads into multiple files for parallel processing across multiple nodes on a HPC cluster._  

### **Reference Genome Alignment:**
The main consideration for aligners to map reads to a reference genome is their ability to _**split**_ between distant regions of the reference to account for reads that span across two or more exons. The sequencing libraries are constructed from transcribed RNAs, which are usually free of intronics sequences, and thus when aligning back to reference genomes,we need to consider the possibility of a read to be split across different distant regions of the genome. Some aligners can do _de novo_ spliced alignment while others need intron/exon boundary annotations from the reference genome through a GFF3 or GTF file. 

### **Reference Transcriptome Alignment:**
When mapping to a reference transriptome, the intron/exon boundaries are irrelevant. The only consideration is for gapped alignments depending on the type of transcriptome assembled. This is usually achieved through two basic strategies:
1. assemble a single, longest gene model for each set of splice variants, and
2. try to reconstruct each variant separately. 

The first case needs intron/eon boundary information to account for splicing, while the second does not need that. However, it is much more difficult to assemble all variants accurately, and so might be practical to assemble a single, longest gene model. 