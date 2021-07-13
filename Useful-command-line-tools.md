# Task: **Rename files with Perl one liner:**

`ls -1 *_R1_001.fastq.gz | perl -nle'$o=$_; s/_R1_001.fastq.gz/_R1.fastq.gz/; $n=$_; rename($o,$n)if!-e$n'`

`ls -1 *_R2_001.fastq.gz | perl -nle'$o=$_; s/_R2_001.fastq.gz/_R2.fastq.gz/; $n=$_; rename($o,$n)if!-e$n'`
