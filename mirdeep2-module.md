This module script allows you to run mirdeep2 and/or analyse the output. Requires you install mirdeep2 and update your path.

## Usage

If you are using Python the modules can be used in another script. This assumes the miRDeep folder is in your path. Examples:
```
from mirnaseq import mirdeep2
#run mirdeep2 on multiple fastq files, stored in inpath
mirdeep2.runMultiple(inpath, fasta=False)
#get mirdeep results as a Pandas DataFrame
df = mirdeep2.getResults(path)
#filter the mirnas according to various parameters
df = mirdeep2.filterExprResults(score=0, freq=30, meanreads=500)
```

## Links

1. [miRDeep2](https://www.mdc-berlin.de/8551903/en/research/research_teams/systems_biology_of_gene_regulatory_elements/projects/miRDeep "mirdeep2")
