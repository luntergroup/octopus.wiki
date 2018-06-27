#### Summary

The **cancer** calling model is for calling germline variation and somatic mutations in tumours. The model can jointly genotype multiple tumours from the same individual, and make use of a normal sample for improved classification power.

#### Usage: tumour-normal pairs

To call germline and somatic mutations in a paired tumour-normal sample, just specify which sample is the normal (`--normal-sample`; `-N`):

```shell
$ octopus -R hs37d5.fa -I normal.bam tumour.bam --normal-sample NORMAL
```
 
#### Usage: tumour only

It is also possible to genotype multiple tumours from the same individual jointly:

```shell
$ octopus -R hs37d5.fa -I normal.bam tumourA.bam tumourB.bam --normal-sample NORMAL
```

If a normal sample is not present the cancer calling model must be invoked explicitly:

```shell
$ octopus -R hs37d5.fa -I tumour1.bam tumour2.bam -C cancer
```

Be aware that without a normal sample, somatic mutation classification power is significantly reduced.

#### Performance considerations

* The number of genotypes considered by the model `--max-genotype` has a significant impact on overall runtime.
* The parameter `--max-somatic-haplotypes` controls the maximum number of unique segregating somatic haplotypes to be modelled. There must be at-least one somatic haplotype, but adding more can resolve somatic mutations falling on different germline haplotypes or multiple distinct haplotypes due to sub clonal evolution. 

#### VCF output

By default both germline and somatic variants are called, somatic mutations are tagged with the `SOMATIC` INFO field. The FORMAT `GT` field always puts somatic alleles after germline alleles. For example, two segregating somatic haplotypes in a diploid sample would be represented like:

```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	NA12878
1	100	.	A	C	.	.	SOMATIC	GT:PS	0|0|0|1:100
1	150	.	G	T	.	.	.	GT:PS	1|0|1|0:100
1	200	.	A	AC	.	.	SOMATIC	GT:PS	0|0|1|0:100
```

The last two columns in the `GT` fields are the somatic haplotypes; the somatic mutations `A>C` and `A>AC` are phased on different haplotypes, and the somatic mutation `A>AC` is phased with the germline variant `G>T`.

#### SOMATICs only

To report only `SOMATIC` calls just add the `--somatics-only` command. This will only work if calls are beings filtered already (i.e. it will have no effect if `-f off`). It is generally not recommended to use this option until you are 100% satisfied with your calls, as call filtering will not work correctly if germline variants have been filtered from the VCF; you will not be able to re-filter your SOMATIC-only VCF.