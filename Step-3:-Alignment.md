If the raw read quality is sufficiently clean or after the data has been filtered and trimmed to acceptable standards, the next step would be to align the reads to a reference genome/transcriptome.  

There is no standard aligner tool that can be applied to all projects. Novel aligners are actively being developed and so the choice of aligners will depend on several factors:
* reference to be used (genome / transcriptome)
* the data type (short reads / longer reads)
* the available computational power, etc.

Most recent aligners use either _**BWT**_ (Burrows-Wheeler transformation) or _**MEM**_ (Maximum Exact Matches) based approaches to perform alignment, while older generation aligners relied on a _**spliced-seed approach**_. Several effective and popular aligners include [_**Bowtie2**_](http://bowtie-bio.sourceforge.net/bowtie2/), [_**BWA-mem**_]() and [**GSnap**_]. For a more updated  list of the different aligners, check [here](http://wwwdev.ebi.ac.uk/fg/hts_mappers/).