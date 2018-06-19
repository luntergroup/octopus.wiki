#### Usage

Multiple samples from the same population, without pedigree information, can be called jointly:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam NA12891.bam NA12892.bam
```

Joint calling samples may increase calling power, especially for low coverage sequencing.

#### Setting ploidies

Octopus can currently joint call samples that have the same ploidies for all contigs. You can set ploidies with the `--organism-ploidy` (`-P`):

```shell
$ octopus -R hs37d5.fa -I haploid1.bam haploid2.bam haploid3.bam -P 1
```

and `--contig-ploidies` (`-p`) options

```shell
$ octopus -R hs37d5.fa -I NA12878.bam NA12891.bam NA12892.bam -p X=1
```

Octopus sets the organism ploidy to 2 by default and also sets chromosome Y to ploidy 1. X is left as two, so if your samples are all male, you could set `-p X=1`. Octopus cannot currently jointly call samples with different contig ploidies. So

```shell
$ octopus -R hs37d5.fa -I NA12878.bam NA12891.bam NA12892.bam -p NA12878:X=1 NA12892:X=1
```

will **not** currently work.

#### Performance considerations

For joint calling, the single most important parameter which will determine performance is `--max-joint-genotypes`. This parameter determines the maximum number of joint genotype vectors octopus can consider. The number of possible joint genotype vectors at a given site is exponential in the number of samples, so this value will usually be significantly lower than the number of possible joint genotypes. Octopus will select the 'best' `--max-joint-genotype` joint genotype vectors for genotyping using approximation. Increasing this value may improve accuracy, but result in longer runtimes and more resources.