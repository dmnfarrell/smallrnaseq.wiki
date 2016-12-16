mirdeep2 is a popular miRNA discovery program written in perl. The command line usage is a little complicated so this module allows a configuration file to be used to provide settings. It also analyses the output results of mirdeep and provides summary plots. Requires you install mirdeep2 and add it to your path. 

## Command line usage

Installing smallrnaseq will add a mirdeep command that can be used without any python coding.

Run mirdeep using a configuration file
```
mirdeep2 -c mdp.conf -r
```

Config file format is as follows:
```
[base]
input = /path/to/input files #(fasta or fastq)
adapter = 
filetype = fastq
bowtieindex = /path/to/bowtie_index
refgenome = /path/to/ref_genome.fa
species = bta 
mature = 
hairpin = 
other = hsa
randfold = 1
mirbase = /path/to/mirbase_file
overwrite = 0
```

## Usage in Python:
```
from smallrnaseq import mirdeep2

#run mirdeep2 on multiple fastq files, stored in path
mirdeep2.run_multiple(path, fasta=False)

#get mirdeep results as a Pandas DataFrame
df = mirdeep2.get_results(path)

#filter the mirnas according to various parameters
df = mirdeep2.filter_expr_results(score=0, freq=30, meanreads=500)
```

## Links

1. [miRDeep2](https://www.mdc-berlin.de/8551903/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep "mirdeep2")
