Installing the package provides the command `smallrnaseq` in your path. This allows users is a command line interface to the library without the need for any Python coding at all. It provides a set of pre-defined functions with parameters specified in a text configuration file.

### Usage

Usage largely involves setting up the config file and having your input files prepared. Running the command `smallrnaseq -r` will create a default config file for you to work from. Just edit with a text editor and then to execute:

```
smallrnaseq -c default.conf -r
```

Several other functions are available from the command line without the config file, i.e. to collapse or trim reads. Type `smallrnaseq -h` to get a list of options.

### Configuration file settings

The advantage of configuration files is avoiding long commands that have to be re-typed or are prone to mistakes. Also the files can be kept to recall what setting we used or to copy them for another set of files. The current options available in the file are shown below. The meaning of each option is explained explained below.  If you are unsure or don't require an option value, leave it at the default. Options can be excluded from the file completely and defaults will be used but it's recommended to just leave unused options blank. You can also comment out lines with a '#' at the start if you want it to be ignored. The [base] heading should always be present an indicates a section of the file. (There is also a [de] section for some differential expression which can be ignored for other analyses).

```
[base]
filename = 
path = testfiles 
filetype = fastq
index_path = indexes 
aligner = bowtie  
bowtie_params = -v 1 --best 
ref_genome =   
features = 
indexes = RFAM,mirbase-hsa 
output = smrna_results  
counting = default
add_labels = 0 
mirbase = 0 
species = bta 
pad5 = 3
pad3 = 5
sample_labels = 
```

Settings explained:

| name   | example value   | meaning  |
|--------|-----------------|----------|
|filename |  test.fastq | input fastq file with reads |
|path | testfiles | folder containing fastq files instead of a single file|
|filetype | fastq
|index_path | indexes | location of bowtie or subread indexes |
|aligner | bowtie | which aligner to use, bowtie or subread|
|bowtie_params | -v 1 --best | alignment parameters|
|ref_genome | hg19 | reference genome index name|
|features | Homo_sapiens.GRCh37.75.gtf | genome annotation file |
|indexes | RFAM,mirbase-hsa | names of annotated library indexes to map to|
|output | smrna_results | output folder for temp files|
|counting | default | method of feature counting|
|add_labels | 0 | whether to add labels to replace the file names in the results |
|mirbase | 0 | map to mirbase only|
|species | bta | mirbase species to use|
|pad5 | 3 | 3' flanking bases to add when generating mature mirbase sequences |
|pad3 | 5 | 5' flanking bases to add |
|sample_labels | samplefile.txt | csv file with sample labels |

### Examples 

#### Example 1

Say we have a set of fastq files in the folder 'testfiles' that we want to count miRNAs in. We would simply set the options `mirbase = 1` and `path = testfiles`. If your file names are long and you want to replace them with short ids, set `add_labels = 1`. This also writes out a file called `samplelabels.csv` in the output folder. Note if just mapping to mirbase we don't have to set an index file since it is generated automatically.

#### Example 2

We want to count our reads using features in a reference genome. Provide the `ref_genome` name which should correspond to the index name of the reference sequence. We also need to set `features`, a set of features stored in a gtf, gff or bed file. Remember that the coordinates in this file must correspond to the reference sequence. See [[Feature counting]] for more information. 

### Outputs

The main outputs are csv files with the counts for each sample in a column, along with normalised count column. These csv files can be opened in a spreadsheet.

### Differential expression

This workflow is handled via some extra options not shown above for clarity. In the default file the additional options needed are in a separate [de] section. If you want to do differential expression analysis of the genes from your results you need to provide a sample label file, and which conditions you want to compare. The options are explained below. 

```
[de]
sample_labels = 
sep = ,
sample_col = 
factors_col = 
conditions = 
```

| name   | example value   | meaning  |
|--------|-----------------|----------|
|sample_labels = labels.txt | csv/text file with sample labels |
|sep | , | separator for text file |
|sample_col | file_name | column for sample file names |
|factors_col | age | column for factor labels |
|conditions | 3 months,6 months | conditions to compare from factor column |

This analysis is run using the R edgeR package, so R must be installed. See [[Installing R]]