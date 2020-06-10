#### Summary

The **cancer** calling model is for calling germline variation and somatic mutations in tumours. The model can jointly genotype multiple tumours from the same individual, and make use of a normal sample for improved classification power.

#### Usage: tumour-normal pairs

To call germline and somatic mutations in a paired tumour-normal sample, just specify which sample is the normal (`--normal-sample`; `-N`):

```shell
$ octopus -R hs37d5.fa -I normal.bam tumour.bam --normal-sample NORMAL
```

It is also possible to genotype multiple tumours from the same individual jointly:

```shell
$ octopus -R hs37d5.fa -I normal.bam tumourA.bam tumourB.bam -N NORMAL
```

#### Usage: tumour only

If a normal sample is not present the cancer calling model must be invoked explicitly:

```shell
$ octopus -R hs37d5.fa -I tumourA.bam tumourB.bam -C cancer
```

Be aware that without a normal sample, somatic mutation classification power is significantly reduced.

#### VCF output

By default both germline and somatic variants are called, somatic mutations are tagged with the `SOMATIC` INFO field. The `GT` fields for `SOMATIC` variants and any other variants in the same phase set (`PS`) are augmented with the number of unique somatic haplotypes inferred. For example, two segregating somatic haplotypes in a diploid sample would be represented like:

```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	NA12878
1	100	.	A	C	.	.	SOMATIC	GT:PS	0|0|0|1:100
1	150	.	G	T	.	.	.	GT:PS	1|0|1|0:100
1	200	.	A	AC	.	.	SOMATIC	GT:PS	0|0|1|0:100
```

The last two columns in the `GT` fields are the somatic haplotypes; the somatic mutations `A>C` and `A>AC` are phased on different haplotypes, and the somatic mutation `A>AC` is phased with the germline variant `G>T`.

#### `QUAL` vs `PP`

For both paired and tumour-only calling, octopus reports two quality scores for each call (both germline and somatic):

  * `QUAL` is the posterior probability the variant is *segregating* in the sample regardless of somatic classification.
  * `PP` (an `INFO` field) is the posterior probability the variant is segregating **and** classified correctly.

The difference between `QUAL` and `PP` indicates the uncertainty in the calls classification; a call may have high `QUAL` but low `PP` if the classification is uncertain (common in tumour-only calling or if the normal coverage is low). `PP` should always be less than `QUAL` in theory.

#### `HPC`, `MAP_HF` and `HF_CR`

Octopus infers a probability distribution over haplotype frequencies, including any somatic haplotypes. For each variant in a phase-block with a `SOMATIC` variant, three statistics are reported that relate to haplotype frequency (per haplotype).

  * `HPC` is the Dirichlet posterior pseudo-count. Note that this count includes the prior count so should not be taken to mean the empirical count.
  * `MAP_HF` (`FORMAT`) is the [Maximum a Posteriori](https://en.wikipedia.org/wiki/Maximum_a_posteriori_estimation) haplotype frequency point estimate.
  * `HF_CR` (`FORMAT`) is a [credible interval](https://en.wikipedia.org/wiki/Credible_interval) of the haplotypes frequency. The mass of the credible interval is specified by `--credible-mass`. The credible interval gives you an indication of how certain the MAP_HF estimate is; A very narrow interval means the MAP estimate is very certain, a wide interval means it is uncertain.

#### Performance considerations

* The number of genotypes considered by the model `--max-genotype` has a significant impact on overall runtime.
* The parameter `--max-somatic-haplotypes` controls the maximum number of unique segregating somatic haplotypes to be modelled. There must be at-least one somatic haplotype, but adding more can resolve somatic mutations falling on different germline haplotypes or multiple distinct haplotypes due to sub clonal evolution. 

#### SOMATICs only

To report only `SOMATIC` calls just add the `--somatics-only` command. This will only work if calls are beings filtered already (i.e. it will have no effect if `-f off`). It is generally not recommended to use this option until you are 100% satisfied with your calls, as call filtering will not work correctly if germline variants have been filtered from the VCF; you will not be able to re-filter your SOMATIC-only VCF.