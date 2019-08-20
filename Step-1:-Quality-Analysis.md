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

[Here](https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf) is a good FastQC manual.

Here are examples of a good and bad sequence data:

![Good Quality Data](https://usegalaxy.org/u/lisa-scheifele/d/bbd44e69cb8906b59057fd75238362ff/per_base_quality.png) ![Bad Quality Data](https://lh5.googleusercontent.com/_KAKU58ax51Y/TZQtBGsweyI/AAAAAAAAADA/MVEx7AStm_o/s800/per%20base%20sequence%20quality.png)


To run fastqc on every sequencing file from terminal/command line:
```
fastqc -t 8 –o qc/raw/ *.fq.gz
```

***

**[MultiQC](https://multiqc.info/)** is a relatively new tool that aggregates the output of FastQC into one report (html/pdf). It is a command line tool available with any python module. [Here](https://multiqc.info/docs/) are further details on using MultiQC.

Generally, run the following command:
```
# If in the directory containing the FastQC output files
multiqc [options] .

# If not,
multiqc [options] path/to/FastQC-ouput_directory
```

We usually get the ffollowing statistics as output:
* Sample Name
* % Dups
* % GC
* Length
* M Seqs (millions of sequences)