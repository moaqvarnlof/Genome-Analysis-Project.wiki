## Introduction
The aim of this project was to investigate _Leptospirillum ferriphilum DSM 14647T_ and how it is able to survive in acidic and metal-rich environments. Through different analyses, the entire genome of the certain strain of _Leptospirillum ferriphilum_ was obtained, and the proteins expressed when exposed to different environments were investigated. The paper _Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral- Oxidizing Model Species Leptospirillum ferriphilumT_ served as a template during this project. The obtained results were analysed per se, but also compared to the results in the paper. 

Before starting the analyses, the data needed to perform the analyses was retrieved from the project folder on UPPMAX (the same data that was used in the paper). This included _DNA raw data(PacBio)_ and _RNA raw data(Illumina)_. From the same folder, _RNA trimmed reads_ and a _reference genome_ were also retrieved. 

## Genome assembly and annotation
### DNA assembly
The software used for DNA assembly was _Canu_, since it is a de novo WGS (whole-genome shotgun) assembler specialised in assembling PacBio and Oxford Nanopore sequences. During the assembly, _Canu_ first corrects the input reads so the accuracy of the bases is improved. Then the the reads are trimmed to get sequences of as high quality as possible, and lastly, the reads are ordered into contigs and consensus sequences and graphs of alternate paths are generated. 

The following command was used to run _Canu_:

`canu -p ASSEMBLY_PREFIX -d OUTPUT_PATH genomeSize=2.4m useGrid=false maxThreads=4 -pacbio PATH_TO_INPUT_RAW_READS`

Input: PacBio raw DNA reads (from _Leptospirillum ferriphilum_). 

Output: Raw DNA alignment. 

useGrid and maxThreads are run time parameters.

(Here I made a mistake that I did not realise until I was finished with the project. According to the paper, the genome size is 2.6m but I set it to 2.4m in the command for some reason..)

The two contigs found are seen in the table below, the first one being longer and with a higher coverage than the second one.

| tigLen        | coverage      |
| ------------- | ------------- |
| 2566160       | 21.54         |
| 51054         | 9.61          |

 

### Assembly evaluation
To evaluate the assembly, _Quast_ and _MUMerplot_() was used. 

_Quast_ computes various metrics from genome assemblies, so the input was the raw DNA alignment (the output from _Canu_), and the output a quality report. The first time _Quast_ was run, the command used was `quast.py -o $output_directory $file`. Then, _Quast_ was run with a reference genome as an additional input: `quast.py $file -R $reference -o $output`. 

Here are some results from the quality reports: 

| from report.txt    |          |   
|--------------------|----------|
| Number of contigs  | 2        |
| Largest contig     | 2566160  |
| Total length       | 2617214  |
| Reference length   | 2610531  |
| GC (%)             | 54.10    |
| Reference GC (%)   | 54.14    |
| N50                | 2566160  |
| Genome fraction (%)| 97.567   |
| Largest alignment  | 1571067  |
|Total aligned length| 2566160  |
| NA50               |  1571067 |

The whole quality reports are found here: ([result_quast1](https://github.com/moaqvarnlof/Genome-Analysis-Project/blob/588246e8666e538962d8b28113dce44ff84147f7/analyses/02_assembly_evaluation/report.txt)) & [result_quast2](https://github.com/moaqvarnlof/Genome-Analysis-Project/blob/588246e8666e538962d8b28113dce44ff84147f7/analyses/02_assembly_evaluation/report2.txt).

***

_MUMerplot_ takes the input from _mummer_ and creates a DNA dot plot. The commands used for this were:

`mummer -mum -b -c $reference $assembled_genome > $output_path/mummer_output.mums`

`mummerplot -Q $assembled_genome -R $reference $output_path/mummer_output.mums -p mummer_output --png`

`gnuplot mummer_output.gp`

The resulting plot is seen below.

![mummer_output](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/6602cb2c-e7a5-4e27-a527-81c528ee3376)

The blue lines in the plot represents parts that are the same in the alignment from Canu and the reference genome. 

### Annotation
_Prokka_ was used to annotate the genome.

Input: Raw DNA alignment from _Canu_

Output: Annotated genome

The results from _Prokka_:

**contigs**: 2
**bases**: 2617214
**CDS**: 2633
**CRISPR**: 1
**rRNA**: 6
**tRNA**: 48
**tmRNA**: 1

## Comparative genomics
### Homology search
Here, the software _blastn_ was used. 

Inputs: 

Raw DNA alignment from _Canu_ 

Genome sequence of a different strain (reference genome) 

Output: Synteny comparison

### Visualization
_ACT_ was used to produce a comparison visualization from the synteny comparison received from _blastn_:
![act2](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/fb60f08c-cde0-4c97-82a3-a5985fa0bf76)

## RNA mapping
### Reads preprocessing
To trim raw RNA reads, _Trimmomatic_ was used.

Input: Illumina raw RNA reads

Output: Trimmed RNA reads

To evaluate the quality of the RNA reads, _FastQC_ was used both on the Illumina raw RNA reads and on the trimmed RNA reads. 
This produced plots of quality statistics. 



### Aligner
The software _BWA_ was then used to align the trimmed RNA reads to the DNA alignment.

Inputs: 

Trimmed RNA reads from _Trimmomatic_

Raw DNA alignment from _Canu_

Output:

RNA reads aligned to genome (BAM)


### Differential Expression
Lastly, the softwares _Htseq_ and _Deseq2_ were used.

_Htseq_ inputs:

Reads aligned to genome (BAM) from _BWA_


Genome annotation from _Prokka_ 

Output: Read counts

_Deseq2_ input: Read counts from _Htseq_ 

Output: Differential expression



## Conclusions
**comparison to the original paper??**