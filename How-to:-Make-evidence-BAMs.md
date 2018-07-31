Octopus can generate evidence BAMs which can be helpful to understand why a call has been made. Here's an example:

[[images/evidence_bam.png]]

Two conditions must be satisfied in order to make evidence BAMs:

  * All input BAMs must be single sample.
  * An output file (`--output`) must be specified (i.e. no stdout output).

Evidence BAMs are requested using the `--bamout` option. The argument to `--bamout` changes slightly depending on whether you're calling one or more samples. If you're only calling a single sample then the argument to `--bamout` is a *path* to output to, e.g:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus.bam
```

For single samples, octopus can also make split evidence BAMs  (one for each called haplotype). Here's an example:

[[images/split_evidence_bams.png]]

To request a split evidence BAM just drop the `.bam` from the input to `--bamout` option (i.e. just specify the file prefix):

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus
```

Evidences BAMs will be generated named `octopus1.bam`, ..., `octopusN.bam`, where `N` is number of haplotypes in the sample plus one. The plus one is for reads that cannot be assigned unambiguously to a haplotype (always the case for homozygous sites). Note that although each split BAM is in principle haploid, the variants present in each are only phased according to the phase sets called in the output VCF. For example, here's split BAMs for a region in HLA-C (generated using `-l aggressive`):

[[images/hla_evidence_bams.png]]

We can see the two split BAMs are haploid, however, octopus has only phased the variants up until the question mark so you cannot assume the variants to the left of the question mark are actually on the same haplotype as those on the right.

For multiple samples then the argument to `--bamout` is a *directory* where the evidence BAMs should be written to. The names of the input BAMs will be used for the evidence BAMs, so this cannot be a directory where any of the input BAMs are. Unfortunately split BAMs are not currently available for multi-sample calling.
