First you will need to have some kind of shell and the following programs already installed:

* blastn
* mafft
* FastTree
* python3

If properly installed on your path, the programs should be available by typing `which` and the name of the program in your terminal. 

**example

```
which blastn
which pip
which pip3
```

Each dependency provides its own instructions across operating system. 

## Downloading octoFLU

```
git clone https://github.com/flu-crew/octoFLU.git
```

## Download smof

```
# if you have commandline python
pip install smof

# if you have anaconda python
conda install smof
```

`smof` is a python package for providing unix-like functions to search, sample, and reformat fasta files.

Within the octoFLU folder, edit the `pipeline.sh` to fill in the paths using `which` command. 

```
BLASTN=blastn
MAKEBLASTDB=makeblastdb
SMOF=smof
MAFFT=mafft
FASTTREE=FastTreeMP
```



