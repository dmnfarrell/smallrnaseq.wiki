Much miRNA expression analysis uses the mature miRNA read counts of all isoforms (or isomiRs) of the mature sequence summed together. While this may be adequate for many cases it is also useful to consider the isoforms separately. This is true for several reasons:
 1. if the canonical mature sequence in miRBase is not even common in the tissue or samples you are studying and you wish to know this information.
 2. your samples contain two isoforms that differ such that one will not be detected in (for example) a PCR assay, giving an inconsistent result.
 3. two or more isoforms can better distinguish between sets of samples i.e. control and disease.

###Classifying isomiRs

sRNAbench/miRanalyzer provided a useful hierarchical method of classifying isomiRs. A similar scheme has been used by  Loher et al. The sRNAbench scheme is illustrated below:

<img src=https://raw.githubusercontent.com/dmnfarrell/smallrnaseq/master/img/isoclasses.png width=650px>

###Counting isomiRs

We have implemented the sRNAbench scheme. isomiR data is output by default when the map_mirnas method is called.

###References

* Telonis, A.G. et al., 2015. Beyond the one-locus-one-miRNA paradigm: microRNA isoforms enable deeper insights into breast cancer heterogeneity. Nucleic Acids Research, 43(19), pp.9158–9175.
* Loher,P., Londin,E.R. and Rigoutsos,I. (2014) IsomiR Expression Profiles in Human Lymphoblastoid Cell Lines Exhibit Population and Gender Dependencies. Oncotarget, 5, 8790–8802.