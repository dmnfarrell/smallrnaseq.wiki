This module script allows you to run mirdeep2 and/or analyse the output. Requires you install mirdeep2 and update your path. mirdeep2 is a popular miRNA discovery program written in perl. The command line usage is a little complicated so this module allows a configuration file to be used to provide settings.

## Usage

If you are using Python the modules can be used in another script. This assumes the miRDeep folder is in your path. 

### Command line:

Run mirdeep using a config file
```
mirdeep2 -c mdp.conf -r
```

### Code examples:
```
from smallrnaseq import mirdeep2
#run mirdeep2 on multiple fastq files, stored in inpath
mirdeep2.run_multiple(inpath, fasta=False)
#get mirdeep results as a Pandas DataFrame
df = mirdeep2.get_results(path)
#filter the mirnas according to various parameters
df = mirdeep2.filter_expr_results(score=0, freq=30, meanreads=500)
```

## Links

1. [miRDeep2](https://www.mdc-berlin.de/8551903/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep "mirdeep2")
