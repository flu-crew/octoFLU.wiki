Welcome to the nn_patristic_classifier wiki!

## Documentation

**nn_classifier.R**: reads in a tree, identifies clade (and other info) based on nearest neighbor for query sequences. Reference sequences are annotated with metadata information (clade, segment, state) split by the `|` character. (**Dependencies**: ape package)

The general format of the command is 

```
RScript nn_classifier.R <treefile.tre> [metadata column number...]
```

For example:

```
Rscript nn_classifier.R sample_data/sample2.tre 2

# A02430617	alpha
```

It is assumed that the query sequence has less `|` than the first metadata column specified. 
This R script relies on the `ape` package. 

----

**pipeline.sh**: creates the blast database from reference.fasta, identifies the segment (HA to NS) of the query fasta file and splits them out by segment, builds the segment trees, and runs `nn_classifier.R` to pull out classification of each segment. (**Dependencies**: NCBI blast, smof, R, mafft, FastTree)

```
bash pipeline.sh <query.fasta>
```
For example

```
bash pipeline.sh sample_data/sample2.fasta

# ==== Final results in  sample2.fasta_Final_Output.txt
# alignment and tree files in the 'sample2.fasta_output' folder
# Tree files are listed below: 
# -rw-r--r--  1 user  macusers  13641 Mar 15 09:41 sample2.fasta_output/H1.tre

cat sample2.fasta_Final_Output.txt

# A02430617	H1	alpha	1A.1.1 
# A02430842|alpha	H1	alpha	1A.1.1 
# A02430609|alpha	H1	alpha	1A.1.1 
# A02430761|gamma	H1	gamma	1A.3.3.3 
# A02430671|gamma	H1	gamma	1A.3.3.3 
# A02430672|gamma	H1	gamma	1A.3.3.3
```

---

**merge.R**: will attempt to merge segments into gene constellations. (**Dependencies**: reshape2 package)

General format of the command is:

```
Rscript merge.R <query_Final_Output.txt> 
```
The output will be in `Merge_Attempt.txt`. For example:

```
bash pipeline.sh sample_data/query.fasta

# ==== Final results in  query.fasta_Final_Output.txt
# alignment and tree files in the 'query.fasta_output' folder
# Tree files are listed below: 
# -rw-r--r--  1 user  macusers  15648 Mar 15 09:45 query.fasta_output/H1.tre
# -rw-r--r--  1 user  macusers  16997 Mar 15 09:45 query.fasta_output/H3.tre
# -rw-r--r--  1 user  macusers  10040 Mar 15 09:46 query.fasta_output/N1.tre
# -rw-r--r--  1 user  macusers  17585 Mar 15 09:46 query.fasta_output/N2.tre
# -rw-r--r--  1 user  macusers  13674 Mar 15 09:46 query.fasta_output/PB2.tre
# -rw-r--r--  1 user  macusers  11184 Mar 15 09:46 query.fasta_output/PB1.tre
# -rw-r--r--  1 user  macusers  15076 Mar 15 09:46 query.fasta_output/PA.tre
# -rw-r--r--  1 user  macusers  16300 Mar 15 09:46 query.fasta_output/NP.tre
# -rw-r--r--  1 user  macusers  18773 Mar 15 09:46 query.fasta_output/M.tre
# -rw-r--r--  1 user  macusers  13251 Mar 15 09:46 query.fasta_output/NS.tre

cat query.fasta_Final_Output.txt |awk -F'/' 'OFS="\t"{print $4,$0}' | awk -F'\t' 'OFS="\t" {print $1,$3,$4,$5}' > query_output.txt

Rscript mergeGC.R query_output.txt
head -5 Merge_Attempt.txt | column -t

# V1          H1            H3                        N1  N2          PB2            PB1            PA                NP                       M                     NS
# 18TOSU3605  -             2010-human_like|3.2010.1  -   2002_NA_N2  TRIG_avOrigin  -              TRIG_avOrigin     TRIG_classicalOrigin     pdm_EurasianSwOrigin  TRIG_classicalOrigin
# 18TOSU3611  -             2010-human_like|3.2010.1  -   2002_NA_N2  TRIG_avOrigin  -              TRIG_avOrigin     TRIG_classicalOrigin     pdm_EurasianSwOrigin  TRIG_classicalOrigin
# 18TOSU3614  -             2010-human_like|3.2010.1  -   2002_NA_N2  TRIG_avOrigin  -              TRIG_avOrigin     TRIG_classicalOrigin     pdm_EurasianSwOrigin  TRIG_classicalOrigin
# 18TOSU4522  alpha|1A.1.1  -                         -   2002_NA_N2  TRIG_avOrigin  TRIG_huOrigin  pdm_TRIGavOrigin  pdm_TRIGclassicalOrigin  pdm_EurasianSwOrigin  TRIG_classicalOrigin
``` 
