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
|add_labels | 0 | whether to add labels to replace the file names in the results (0 or 1) |
|mirbase | 0 | map to mirbase only (0 or 1)|
|species | bta | mirbase species to use|
|pad5 | 3 | 3' flanking bases to add when generating mature mirbase sequences |
|pad3 | 5 | 5' flanking bases to add |
|sample_labels | samplefile.txt | csv file with sample labels |

### Examples 

#### Mapping to one or more libraries of known RNAs

Say we have a set of fastq files in the folder 'testfiles' that we want to count miRNAs in. We would simply set the options `mirbase = 1` and `path = testfiles`. If your file names are long and you want to replace them with short ids, set `add_labels = 1`. This also writes out a file called `samplelabels.csv` in the output folder. Note if just mapping to mirbase we don't have to set an index file since it is generated automatically.

#### Mapping to a reference genome with small RNA features (advanced)

There are some advantages to using a full reference genome in that it allows us to see of the reads align outside the target transcripts and we might therefore exclude them. Also we can normalise the read counts by the sum of all mapped reads. This depends on what features you have in the gtf file. To count our reads using features in a reference genome, provide the `ref_genome` name which should correspond to the index name of the reference sequence. We also need to set `features`, a set of features stored in a gtf, gff or bed file. Remember that the coordinates in this file must correspond to the reference sequence. See [[Counting features]] for more information. 

### Outputs

The main outputs are csv files with the counts for each sample in a column, also produced is a 'long form' csv file with a separate row for every sample. These csv files can be opened in a spreadsheet. Temporary files such as collapsed read files are placed in a 'temp' folder inside the output folder.

### Differential expression

This workflow is handled via some extra options not shown above for clarity. In the default file the additional options needed are in a separate [de] section. Most are blank by default. If you want to do differential expression analysis of the genes from your results the main thing you need to provide is a sample label file that matches the filenames you have analysed to the conditions. You then choose which conditions you want to compare. The options are explained below. 

| name   | example value   | meaning  |
|--------|-----------------|----------|
|sample_labels = labels.txt | csv/text file with sample labels |
|sep | , | separator for text file |
|sample_col | file_name | column for the sample file names |
|factors_col | status | column for factor labels |
|conditions | control,infected | conditions to compare from factor column (each replicate will have the same condition) |

This analysis is run using the R edgeR package, so R must be installed. See [[Installing R]]

#### Example
The sample label file below shows how we use the above options. Our filenames are in the Run_s column. We want to compare the conditions 3 and 6 months samples in the age_s (the 'factor') column. mirna_mature_counts.csv is the file where counts from our mirna analysis are stored. This should have a column for each sample. Note that you could use counts output from any program as long as they are csv and have the right column names, see [[Result file format]].
It is assumed you are using replicates.

```
Run_s	age_s	isolate_s
SRR3457948	3 months	animal1
SRR3457949	6 months	animal1
SRR3457950	6 months	animal4
SRR3457951	15 months	animal4
SRR3457952	3 months	animal5
SRR3457953	6 months	animal5
SRR3457954	15 months	animal5
SRR3457955	3 months	animal6
SRR3457956	6 months	animal6
...
```

So the config file will look like this:

```
[de]
sample_labels = SraRunTable.txt
sep = \t #tab delimiter
count_file = mirna_mature_counts.csv
sample_col = Run_s
factors_col = age_s
conditions = 3 months,6 months
```
