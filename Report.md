# Introduction
The aim of this project was to investigate _Leptospirillum ferriphilum DSM 14647T_ and how it is able to survive in acidic and metal-rich environments. Through different analyses, the entire genome of the certain strain of _Leptospirillum ferriphilum_ was obtained, and the proteins expressed when exposed to different environments were investigated. The paper _Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral- Oxidizing Model Species Leptospirillum ferriphilumT_ served as a template during this project. The obtained results were analysed per se, but also compared to the results in the paper. 

Before starting the analyses, the data needed to perform the analyses was retrieved from the project folder on UPPMAX (the same data that was used in the paper). This included _DNA raw data(PacBio)_ and _RNA raw data(Illumina)_. From the same folder, _RNA trimmed reads_ and a _reference genome_ were also retrieved. 

# Genome assembly and annotation
## DNA assembly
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

 

## Assembly evaluation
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

The whole quality reports are found here: [result_quast1](https://github.com/moaqvarnlof/Genome-Analysis-Project/blob/588246e8666e538962d8b28113dce44ff84147f7/analyses/02_assembly_evaluation/report.txt) & [result_quast2](https://github.com/moaqvarnlof/Genome-Analysis-Project/blob/588246e8666e538962d8b28113dce44ff84147f7/analyses/02_assembly_evaluation/report2.txt).

##

_MUMerplot_ takes the input from _mummer_ and creates a DNA dot plot. The commands used for this were:

```
mummer -mum -b -c $reference $assembled_genome > $output_path/mummer_output.mums

mummerplot -Q $assembled_genome -R $reference $output_path/mummer_output.mums -p mummer_output --png

gnuplot mummer_output.gp
```

The resulting plot is seen below.

![mummer_output](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/6602cb2c-e7a5-4e27-a527-81c528ee3376)

The blue lines in the plot represents parts that are the same in the alignment from Canu and the reference genome. 

## Annotation
_Prokka_ was the software used to annotate the assembled genome. 

Input: Raw DNA alignment from _Canu_

Output: Annotated genome

Command: 
`prokka --outdir $OUTPUT_DIRECTORY --force --addgenes --genus Leptospirillum --species ferriphilum --gram neg --usegenus --prefix Leptospirillum $DNA_ALIGNMENT`

The results from _Prokka_ were:
| Prokka results | |
|----------|---------|
| contigs | 2 |
| bases | 2617214 |
| CDS | 2633 |
| CRISPR | 1 |
|gene|2688|
| rRNA | 6 |
| tRNA | 48 |
| tmRNA | 1 |


# Comparative genomics
## Homology search
Here, the software _blastn_ was used to compare the annotated genome to the reference genome. The reference genome belongs to _Leptospirillum ferriphilum_.

Inputs: Raw DNA alignment from _Canu_ + Genome sequence of a different strain (the reference genome) 

Output: Synteny comparison

Command: `blastn -task blastn -query $annotated_genome -subject $reference -outfmt 6 > $output_path/homology.crunch`

## Visualization
_ACT_ was used to produce a comparison visualization from the synteny comparison received from _blastn_, the result is seen below.

Command: `act $annotated_genome $homology.crunch $reference`
![act2](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/fb60f08c-cde0-4c97-82a3-a5985fa0bf76)

The sequences seem to have different directions, but they seem to have conserved synteny and barely no unique regions in the sequences. 

# RNA mapping
## Reads preprocessing

Now, it was time to start working on the RNA reads instead of only DNA! To trim the raw RNA reads, _Trimmomatic_ was used.

Input: Illumina raw RNA reads

Output: Trimmed RNA reads

Command: 
```
trimmomatic PE -phred33 $forward_file $reverse_file "${code}"results/"${sample_file/_1/_1P}" "${code}"results/"${sample_file/_1/_1U}" "${code}"results/"${sample_file/_1/_2P}" "${code}"results/"${sample_file/_1/_2U}" ILLUMINACLIP:$adapter:2:30:10 SLIDINGWINDOW:4:15 LEADING:3 TRAILING:3 MINLEN:40 MAXINFO:40:0.5
```
For each raw RNA read that is trimmed 2 input files are needed for _trimmomatic_ - both the forward and the reverse read, and then there are 4 output files - forward paired and unpaired and reverse paired and unpaired. 


***

To evaluate the quality of the RNA reads, _FastQC_ was used both on the Illumina raw RNA reads and on the trimmed RNA reads. 
This produced plots of quality statistics. 

Command: `fastqc -t 2 $RNA_reads -o $output`

Here are 2 of the plots created from one of the raw RNA reads before trimming:


|Measure|Value|
|-----|-----|
|Filename|ERR2036629_1.fastq.gz|
|File type|Conventional base calls|
|Encoding|Sanger / Illumina 1.9|
|Total Sequences|24278349|
|Sequences flagged as poor quality|0|
|Sequence length|126|
|%GC|56|



![image](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/c51242c0-6979-41c8-ad89-384589d93093)

_ERR2036629 before trimming_

![image](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/da1d97af-8025-4a9b-9110-b5a396612c53)

_ERR2036629 before trimming_

Here are the same kind of the plots created from the same RNA read but after trimming:

|Measure|Value|
|-----|-----|
|Filename|ERR2036629_P1.trim.fastq.gz|
|File type|Conventional base calls|
|Encoding|Sanger / Illumina 1.9|
|Total Sequences| 21793091 |
|Sequences flagged as poor quality|0|
|Sequence length|40-126|
|%GC|56|


![image](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/b261413f-e59c-48ec-9bec-3be58b133840)

_ERR2036629 after trimming_

![image](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/ee8ff167-7694-4bc4-b87a-77b89de8cbfb)

_ERR2036629 after trimming_


## Aligner
The software _BWA_ was then used to align or map the trimmed RNA reads to the assembled genome. 

Inputs: 

Trimmed RNA reads from _Trimmomatic_ and Raw DNA alignment from _Canu_

Output:

RNA reads aligned to genome (BAM)

Command: 
`bwa mem -t 4 indexed $trimmed${file}_P1.trim.fastq.gz $trimmed${file}_P2.trim.fastq.gz | samtools view -S -b | samtools sort -o $output${file}.sorted.bam`


# Differential Expression
Lastly, the softwares _Htseq_ and _Deseq2_ were used to analyse the reads that were mapped to each feature of the genome by _BWA_. The mapped reads to each feature were counted with _Htseq_. Before running this analysis, the output file from _Prokka_ (.gff) was edited and the whole FASTA sequence was removed from the file.  

_Htseq_ inputs: Reads aligned to genome (BAM) from _BWA_ and Genome annotation from _Prokka_ 

Output: Read counts

Command: `htseq-count -f bam -r pos -s reverse -t CDS -i ID $path_bwa_outputs/${bwa_output_file}.sorted.bam $annotated_genome > ${bwa_output_file}.txt`

All softwares in this project except from _DeSeq2_ were run by creating a job script in the linux environment on UPPMAX, and then executing the script by scheduling the job on SLURM using the command `sbatch job.sh -M snowy`.

When the RNA reads mapped to each genome feature were counted with _Htseq_, the differential expression analysis was performed with _DeSeq2_. The output from Htseq was downloaded to a local computer and then the job script for DeSeq2 was executed in RStudio locally, since DESeq2 is a R package. 

_Deseq2_ input: Read counts from _Htseq_ 

Output: Differential expression

All raw RNA reads were not taken from the same culture of Leptospirillum ferriphillum, but from two separated ones. One culture was grown continuously and one was grown on minerals. The differential expression analysis made it possible to compare the two cultures.  


RESULTS:

_out of 2581 with nonzero total read count ,adjusted p-value < 0.1_

|  | |
|---|---|
| LFC > 0 (up) | 748, 29% |
| LFC < 0 (down) | 751, 29% |

So, there are 748 and 751 up- and downregulated genes respectively. 

MA plot:

![_MA](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/a4b98ec1-f741-4b35-81fe-9a9dc888111f)

MA_LFC plot:

![MA_LFC](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/b0747833-9e68-408d-b7ea-ed7a549593e8)

PCA plot:

![_PCA](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/1ff961d0-39f9-4065-bd38-7e11035d16a0)

Heat map:

![Rplot01](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/edb50395-81cc-4db4-9981-286135cb6531)

The genes in the heat map:

|Gene ID| |
|---|---|
|IAFKMHCL_00339|hypothetical protein|
|IAFKMHCL_01239|Sulfite reductase [ferredoxin]|
|IAFKMHCL_01325|Cbb3-type cytochrome c oxidase subunit CcoN1|
|IAFKMHCL_01753|hypothetical protein|
|IAFKMHCL_01754|hypothetical protein|
|IAFKMHCL_01755|hypothetical protein|
|IAFKMHCL_01757|hypothetical protein|
|IAFKMHCL_01794|hypothetical protein|
|IAFKMHCL_1795|Cation efflux system protein CusB|
|IAFKMHCL_1796|Cation efflux system protein CusA|
|IAFKMHCL_1797|Cation efflux system protein CusA|
|IAFKMHCL_01800|hypothetical protein|
|IAFKMHCL_01801|hypothetical protein|
|IAFKMHCL_1991|hypothetical protein|
|IAFKMHCL_02160|Glutamine--fructose-6-phosphate aminotransferase [isomerizing]|
|IAFKMHCL_02184|hypothetical protein|
|IAFKMHCL_02199|hypothetical protein|
|IAFKMHCL_02200|hypothetical protein|
|IAFKMHCL_02201|Regulatory protein AtoC|
|IAFKMHCL_02216|hypothetical protein|
|IAFKMHCL_02311 | Adenylylsulfate reductase subunit beta|
|IAFKMHCL_02312 |Adenylylsulfate reductase subunit alpha|
|IAFKMHCL_02533 |Flagellum site-determining protein YlxH|
|IAFKMHCL_02534 |Flagellar biosynthesis protein FlhF|
|IAFKMHCL_02536 |Flagellar biosynthesis protein FlhA|
|IAFKMHCL_02537| Flagellar biosynthetic protein FlhB|
|IAFKMHCL_02540|hypothetical protein|
|IAFKMHCL_02541|hypothetical protein|
|IAFKMHCL_02543|hypothetical protein|
|IAFKMHCL_02554|hypothetical protein|

