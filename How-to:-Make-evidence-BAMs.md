Octopus can generate evidence BAMs which can be helpful to understand why a call has been made. Here's an example:

[[images/evidence_bam.png]]

Two conditions must be satisfied in order to make evidence BAMs:

  * All input BAMs must be single sample.
  * An output file (`--output`) must be specified (i.e. no stdout output).

Evidence BAMs are requested using the `--bamout` option. The argument to `--bamout` changes slightly depending on whether you're calling one or more samples: If you're only calling a single sample then the argument to `--bamout` is a *file* path to output to, e.g:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus.bam
```

For multiple samples the argument to `--bamout` is a *directory* path, e.g:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout minibams
```

Evidence BAMs with the same names as the input BAMs will be written to this directory, so this cannot be a directory where any of the input BAMs are.

Octopus can also make 'split' evidence BAMs where there is BAM file with reads supporting each called haplotype (plus one extra for reads that are ambiguous). Here's an example:

[[images/split_evidence_bams.png]]

Split evidence bams are requested with the `--split-bamout` option. For a single sample, the argument to `--split-bamout` is a file prefix, e.g:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus
```

Evidences BAMs will be generated named `octopus1.bam`, ..., `octopusN.bam`, where `N` is number of haplotypes in the sample plus one. The additional BAM is for reads that cannot be assigned unambiguously to a haplotype (always the case for homozygous sites). Note that although each split BAM is in principle haploid, the variants present in each are only phased according to the phase sets called in the output VCF. For example, here's split BAMs for a region in HLA-C (generated using `-l aggressive`):

[[images/hla_evidence_bams.png]]

We can see the two split BAMs are haploid, however, octopus has only phased the variants up until the question mark so you cannot assume the variants to the left of the question mark are actually on the same haplotype as those on the right.

For multiple samples then the argument to `--split-bamout` is a *directory* where the split evidence BAMs should be written to. The names of the input BAMs will be used for the prefixes of the evidence BAMs, with numeral tags as in the single sample case.