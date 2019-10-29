Octopus calls variants and genotypes using a Bayesian model. Like any model, there are some aspects of real error that are not fully captured in the model which can lead to false calls. It is therefore recommended to filter calls with statistics that indicate modelling errors.

#### Measures

Octopus filters variants and genotypes by calculating various statistics (called 'measures' in octopus) for each site. The measures currently implemented are:

| Name        | Description           | Sample specific?  |
| ------------- |:-------------:| -----:|
| AC      | Number of called `ALT` allele | Yes |
| AD      | Minor empirical alt allele depth | Yes |
| ADP      | Number of reads that can be uniquely assigned to a called allele | Yes |
| AF      | Minor empirical `ALT` allele frequency (`AD` / `ADP`)   |   Yes |
| ARF | Fraction of reads that cannot be assigned to a unique called haplotype      |    Yes |
| BMC      | Number of base mismatches at variant sites in reads supporting variant haplotype  | Yes |
| BMF      | Fraction of base mismatches at variant sites in reads supporting variant haplotype  | Yes |
| BQ      | Minimum median base quality of reads supporting each allele | Yes |
| CC      | Classification confidence: `PP` / `QUAL` | No |
| CRF      | Fraction of soft clipped reads covering the site | No |
| DAD      | Number of realigned reads supporting ALT alleles identified as duplicates | Yes |
| DAF      | Fraction of realigned reads supporting ALT alleles identified as duplicates | Yes |
| DC      | Number of reads supporting a called *de novo* haplotype in the offsprings parents | Yes |
| DENOVO      | Is the call a `DENOVO` mutation? | No |
| DP      | Read depth at the site | Yes |
| DPC      | Concordance of allele support from duplicate reads | Yes |
| ER      | Mean error rate in reads overlapping the site | Yes |
| ERS      | Error rate standard deviation in reads overlapping the site | Yes |
| FRF      | Fraction of reads filtered for calling at the site | Yes |
| GC      | G + C fraction of reference around the site | No |
| GQ      | Called genotype quality `GQ` | Yes |
| GQD      | Genotype quality by depth: `GQ` / sum(`DP` for each sample) | Yes |
| ITV      | Is the variant a transversion? | No |
| MC      | Number of reads with mismatch at site in reads supporting variant haplotype  | Yes |
| MF      | Fraction of reads with mismatch at site in reads supporting variant haplotype  | Yes |
| MP      | Model Posterior calculated by octopus's calling model | No |
| MQ      | RMQ mapping quality of reads overlapping the site | No |
| MQ0      | Number of reads with mapping quality zero overlapping the site | No |
| MQD      | Maximum pairwise difference in median mapping qualities of reads supporting each haplotype | No |
| MRC      | Number of reads supporting the call that appear misaligned | Yes |
| NC      | Number of reads supporting a called somatic haplotype in non `SOMATIC` samples | Yes |
| QUAL      | Quality of the call | No |
| PP      | Posterior probability of the call | No |
| PPD      | Posterior probability by depth: `PP` / sum(`DP` for each sample) | No |
| QD      | Quality by depth: `QUAL` / sum(`DP` for each sample) | No |
| REFCALL      | Is the call homozygous reference? | Yes |
| REB      | Bias of variant w.r.t read end (head or tail) | Yes |
| RSB      | Bias of variant w.r.t read side (head or tail half) | Yes |
| RTB      | Bias of variant w.r.t read tail | Yes |
| SB      | Strand bias of `ALT` alleles | Yes |
| SD      | Strand bias of reads overlapping the site; probability mass in tails of Beta distribution | Yes |
| SF      | Maximum fraction of reads supporting ALT alleles that are supplementary | Yes |
| SHC      | Number of called somatic haplotypes | Yes |
| SMQ      | Median mapping quality of reads assigned to called somatic haplotypes | Yes |
| SOMATIC      | Is the call a `SOMATIC` mutation? | Yes |
| STRL      | Length of STR overlapping the site | No |
| STRP      | Period of STR overlapping the site | No |
| VL      | Maximum length of called allele for each sample | Yes |

#### Methods

There are multiple methods for using these measures for filtering described below. Two approaches are currently implemented:

1. [Hard coded thresholds](https://github.com/luntergroup/octopus/wiki/Variant-filtering:-thresholds)
2. [Random forests](https://github.com/luntergroup/octopus/wiki/Variant-filtering:-Random-Forest)

The random forest approach is preferred when sufficient training data is available (e.g. typical germline and somatic calling). Hard coded thresholds are appropriate for other cases (e.g. UMI low frequency calling).