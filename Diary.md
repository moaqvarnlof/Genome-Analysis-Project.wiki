**9/4**

Done with project plan.

**12/4**

Created a local GitHub respiratory on Uppmax and created and structured folders. 

Created a soft link in my home directory to the raw data to use in this project. 

Downloaded the SraRunTable.txt files which contains information about the whole datasets (saved on my own computer).

Wrote the script canu_job.sh.

Submitted batch job (sbatch canu_job.sh -M snowy).

**13/4**

Looked at the results from Canu.

Wrote the script quast_job.sh.

Submitted batch job (sbatch quast_job.sh -M snowy).

Looked at the results from Quast.

Re-structured my folders because I realised I wanted them structured in a different way. So the paths used in quast_job.sh and canu_job.sh are not correct anymore. 

Wrote the script prokka_job.sh.

Submitted batch job (sbatch prokka_job.sh -M snowy).

Looked at the results from PROKKA.

Wrote the script blast_job.sh.

Submitted batch job (sbatch blast_job.sh -M snowy).

**23/4**

Wrote and ran script MUM_job.sh.

Wrote script ACT_job.sh. I was not able to run the script from home so will run it next lab at BMC. 

**2/5** 

Ran ACT on the computers at BMC. 

Wrote trim_job.sh.

**3/5**

Ran trim_job.sh.

Wrote and ran BWA.sh.

Wrote fastQC.sh and fastQC_before_trim.sh and ran them.

**11/5**

Realised my script for the BWA job was incorrect so I tried to rewrite it and run it again.

**12/5-15/5**

Tried different versions of my BWA job script, since it did not work properly. Finally got it to run on 15/5. Also started writing the report during these days. 

Removed fasta-part from PROKKA.gff, and started trying to run Htseq.

**16/5**
Ran Htseq and DeSeq2.
Wrote report.

**17/5**
Finished the report and made the presentation.