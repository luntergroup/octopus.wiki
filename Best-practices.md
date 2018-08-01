Here we discuss some general guidelines for variant calling, from FASTQ to VCF.

#### References selection

Use the latest possible reference genome for your sample. Reference assemblies are often updated to reflect resolutions of complex loci, or to add decoy sequence which reduces mapping issues and improve calling quality.

#### Read mapping

Octopus requires mapped and aligned reads in the SAM format. The quality of the mapping software is therefore an essential part of the variant calling process. While the performance of mappers can vary considerably depending on the type of sequencing data used, BWA-MEM (default settings) is recommended as it is widely used, well tested, and has been shown to perform well on a wide range of data - in particular human genetic data.

#### Read preprocessing

Octopus does not require any read preprocessing after mapping, such as duplicate marking, indel realignment, or base quality recalibration. Octopus is unlikely to benefit from such techniques as reads are preprocessed internally, indels are essentially realigned during calling, and base quality scores are also internally manipulated depending on sequence context. If your data already has marked duplicates you may want to use one of `--allow-marked-duplicates` or `--allow-octopus-duplicates` to avoid over filtering duplicates.

#### Variant calling

Selecting the most appropriate [calling model](https://github.com/luntergroup/octopus/wiki/Calling-models) is the most important consideration. In some cases octopus will select the appropriate calling model if the supplied command line input suggest a unique calling model, in other cases the calling model must explicitly be chosen. Refer to the relevant calling model documentation for further advice on selecting parameters. 

#### Variant filtering

We recommend filtering octopus's output to reduce the number of false calls. We recommend using random forest filtering where possible, however threshold filtering is a good alternative if your data is atypical. Refer to [variant filtering page](https://github.com/luntergroup/octopus/wiki/Variant-filtering) for more information.