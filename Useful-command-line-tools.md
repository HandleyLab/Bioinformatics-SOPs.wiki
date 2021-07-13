# Task: **Rename files with Perl one liner:**

`ls -1 *_R1_001.fastq.gz | perl -nle'$o=$_; s/_R1_001.fastq.gz/_R1.fastq.gz/; $n=$_; rename($o,$n)if!-e$n'`

`ls -1 *_R2_001.fastq.gz | perl -nle'$o=$_; s/_R2_001.fastq.gz/_R2.fastq.gz/; $n=$_; rename($o,$n)if!-e$n'`

# Task: **How to find out what is in the each column, using the first row as an example with awk:**
`awk -F'\t' ' { for (i = 1; i <= NF; ++i) print i, $i; exit } ' <file>`

**-F = delimiter**

**Ex:** 
`awk -F'\t' ' { for (i = 1; i <= NF; ++i) print i, $i; exit } ' out.CAT.taxonomy`

1 # contig

2 classification

3 reason

4 lineage

5 lineage scores

6 superkingdom

7 phylum

8 class

9 order

10 family

11 genus

12 species

