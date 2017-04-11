The parameters used for the alignment/mapping procedure can be important in the final counts produced, irrespective of the aligner used.

This can be a complex topic in itself and general users will be confused by the many options. The command line tool for smallrnaseq takes the simple approach of providing a default alignment parameter for general mapping to libraries and another for mapping mirnas. Both can be changed in the config file if needed.

### Bowtie 

For general mapping `-v 1 --best` is used. `-v 1` reports read mappings with up to one mismatch, options `--best` orders the mappings from best to worse alignments. Another option `-a` means report all valid alignments. This may be useful when mapping to the genome.

For mirna mapping `-n 1 -l 20` is used. This means 

### Subread

`-m 2 -M 1` is the default for general alignment to libraries. If you use subread you can check the parameters by typing `subread-align --help` at the command line. Or refer to the website.

### Code example

If using the package in your python code, aligner parameters are set via the aligners module. This is done before calling mapping routines such as `map_rnas`.

for example: 

```
from smallrnaseq import aligners
aligners.BOWTIE_PARAMS = '-v 0 --best'
aligners.SUBREAD_PARAMS = '-m 0 -M 1'
```

### References

* Shi, J., Dong, M., Li, L., Liu, L., Luz-Madrigal, A., Tsonis, P. A., … Liang, C. (2015). mirPRo–a novel standalone program for differential expression and variation analysis of miRNAs. Scientific Reports, 5, 14617. http://doi.org/10.1038/srep14617

* Friedländer, M. R., Mackowiak, S. D., Li, N., Chen, W., & Rajewsky, N. (2012). miRDeep2 accurately identifies known and hundreds of novel microRNA genes in seven animal clades. Nucleic Acids Research, 40(1), 37–52. http://doi.org/10.1093/nar/gkr688