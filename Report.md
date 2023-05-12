## Genome assembly and annotation
### DNA assembly
Canu | PacBio raw DNA reads | Raw DNA alignment


### Assembly evaluation
Quast | Raw DNA alignment | Quality report (Quast)
MUMmerplot | Raw DNA alignment | DNA dot plot (Mummer)


### Annotation
Prokka | Raw DNA alignment | Genome annotation


## Comparative genomics
### Homology search
blastn | Raw DNA alignment + Genome sequence of a different strain | Synteny comparison
### Visualization
ACT | Synteny comparison | Comparison visualization


## RNA mapping
### Reads preprocessing
Trimmomatic | Illumina raw RNA reads | Trimmed RNA reads
FastQC | Illumina raw RNA reads | Plots of quality statistics
FastQC | Trimmed RNA reads | Plots of quality statistics

### Aligner
BWA | Trimmed RNA reads + Raw DNA alignment | Reads aligned to genome (BAM)

### Differential Expression
Htseq | Reads aligned to genome (BAM) + Genome annotation | Read counts
Deseq2 | Read counts | Differential expression