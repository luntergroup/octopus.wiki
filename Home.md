Octopus is a mapping-based variant caller that implements several calling models within a unified haplotype-aware framework. Each calling model is designed for a particular kind of experimental design. Octopus takes inspiration from particle filtering by constructing a tree of haplotypes and dynamically pruning and extending the tree based on haplotype posterior probabilities in a sequential manner. This allows octopus to implicitly consider all possible haplotypes at a given loci in reasonable time.

There are currently six calling models currently available:

- [individual](https://github.com/luntergroup/octopus/wiki/Calling-models:-Individual): call germline variants in a single healthy individual with known ploidy.
- [population](https://github.com/luntergroup/octopus/wiki/Calling-models:-Population): jointly call germline variants in small cohorts with known ploidies.
- [trio](https://github.com/luntergroup/octopus/wiki/Calling-models:-Trio): call germline and _de novo_ mutations in a parent-offspring trio.
- [cancer](https://github.com/luntergroup/octopus/wiki/Calling-models:-Cancer): call germline and somatic mutations tumour samples.
- [polyclone](https://github.com/luntergroup/octopus/wiki/Calling-models:-Polyclone): call variants in samples with an unknown mixture of haploid clones, such a bacteria or viral samples.
- [cell](https://github.com/luntergroup/octopus/wiki/Calling-models:-Cell): call clonal and subclonal mutations in single cells.

Octopus is currently able to call SNVs, small-medium sized indels, small complex rearrangements, and micro-inversions.