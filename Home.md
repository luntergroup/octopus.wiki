Octopus is a mapping-based variant caller that implements several calling models within a unified haplotype-aware framework. Octopus takes inspiration from particle filtering by constructing a tree of haplotypes and dynamically pruning and extending the tree based on haplotype posterior probabilities in a sequential manner. This allows octopus to implicitly consider all possible haplotypes at a given loci in reasonable time.

There are currently five calling models implemented:

- **individual**: call germline variants in a single healthy individual.
- **population**: jointly call germline variants in small cohorts.
- **cancer**: call germline and somatic mutations tumour samples.
- **trio**: call germline and _de novo_ mutations in a parent-offspring trio.
- **polyclone**: call variants in samples with an unknown mixture of haploid clones, such a bacteria or viral samples.

Octopus is currently able to call SNVs, small-medium sized indels, small complex rearrangements, and micro-inversions.