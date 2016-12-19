miRNA-seq reads can be mapped to the known mirbase sequences as a quick way to count known mature mirnas. For more complete counting one should mount to the genome and count mirna features. Other programs such as mirdeep2 also predict novel mirnas.

For a quick miRNA count of your reads you can use the `map_mirbase` function provide the species three letter symbol

### Code examples
```
import smallrnaseq as srseq
res = srseq.map_mirbase(files=['test_1.fastq','test_2.fastq'], overwrite=True, aligner='bowtie', species='hsa')
srseq.compare_expression_profiles(res)
```

Mapping to the genome using a gtf file with miRNA (and other) features:
```
base.SUBREAD_INDEXES ='subread_indexes/'
featcounts = srseq.map_genome_features(['test_1.fastq'], 'bos_taurus', gtffile, 
                                        outpath='ncrna_map', aligner='subread')
#merge the gtf features with your counts
featcounts = srseq.merge_features(featcounts, gtffile)
```

### Command line
```

```
