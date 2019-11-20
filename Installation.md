First you will need to have some kind of shell and the following programs already installed:

* [BLASTn](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)
* [MAFFT](https://mafft.cbrc.jp/alignment/software/source.html)
* [FastTree](http://www.microbesonline.org/fasttree/#Install)
* [Python3](https://www.python.org/downloads/)

If properly installed on your path, the programs should be available by typing `which` and the name of the program in your terminal. 

**example

```
which blastn

# /usr/local/bin/blastn

which pip3

# /anaconda3/bin/pip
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
BLASTN=/usr/local/bin/blastn
MAKEBLASTDB=/usr/local/bin/makeblastdb
SMOF=/anaconda3/bin/smof
MAFFT=/usr/local/bin/mafft
FASTTREE=/usr/local/bin/FastTreeMP
```



