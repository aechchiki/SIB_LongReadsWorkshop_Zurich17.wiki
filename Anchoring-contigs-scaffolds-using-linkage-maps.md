Next generation sequencing and methods like RADseq or simply whole genome resequencing have made it readily possible to produce high density linkage maps for non-model organisms. Indeed many have been created, and it is often the case that a linkage map exists prior to the production of a reference genome. Although they are often produced with other aims in mind, they have great utility for genome assembly. Knowing the order of interspersed markers throughout the genome allows us to order and orient the contigs or scaffolds of a genome assembly to produce chromosome scale super-scaffolds. 

In this tutorial we will run through a short example using the yellow catfish [Tachysurus fulvidraco](https://en.wikipedia.org/wiki/Tachysurus_fulvidraco) genome assembly. The method details can be found in the ALLMAPS paper [(Tang et al. 2015)](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0573-1).
#### Sequence assembly Stats:

    * Technology used = Illumina HiSeq 2000
    * 9224 scaffolds (N50 = 1Mb), 718Mb in length
    * We focus here on 161 scaffolds which are longer than 1Mb
#### Linkage maps:

    *Backcross model
    *4 maps were made:
        *1 Male map made with R/QTL (BCMale) - 2442 unique markers
        *1 Male map made with JOINMAP (JMMale) - 2434 unique markers
        *1 Female map made with R/QTL (BCFemale) - 2507 unique markers
        *1 Female map made with JOINMAP (JMFemale) - 2495 unique markers




``code here``