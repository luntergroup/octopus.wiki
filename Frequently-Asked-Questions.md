* [Should I deduplicate my input BAMs?](#should-i-deduplicate-my-input-bams?)

### Should I deduplicate my input BAMs?

No. Octopus has its own deduplication algorithm so marking duplicates is not required. However, if you've already deduplicated your BAMs (i.e. by hard filtering or marking reads) then this is fine too; by default, Octopus will filter reads based on the the reads duplicate flag *before* applying it's own deduplication algorithm, so you wont over-filter reads. Note that duplicate read identification is an inference problem, so different deduplication methods may give different results.