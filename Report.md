## Genome assembly and annotation
### DNA assembly
The software used for DNA assembly was _Canu_. 

Input: PacBio raw DNA reads

Output: Raw DNA alignment 

### Assembly evaluation
To evaluate the assembly, _Quast_ and _MUMerplot_ was used. 

Input for both softwares was the raw DNA alignment (the output from _Canu_) and the outputs were a quality report (Quast) and a DNA dot plot (MUMerplot).

[result_quast](https://github.com/moaqvarnlof/Genome-Analysis-Project/files/11461484/report.txt)

![mummer_output](https://github.com/moaqvarnlof/Genome-Analysis-Project/assets/92517438/6602cb2c-e7a5-4e27-a527-81c528ee3376)

### Annotation
_Prokka_ was used to annotate the genome.

Input: Raw DNA alignment from _Canu_

Output: Annotated genome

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