Octopus calls variants and genotypes using a Bayesian model. Like any model, there are some aspects of real error that are not fully captured in the model which can lead to false calls. It is therefore recommended to filter calls with statistics that indicate modelling errors.

#### Measures

Octopus filters variants and genotypes by calculating various statistics (called 'measures' in octopus) for each site. The measures currently implemented are:

| Name        | Description           | Sample specific?  |
| ------------- |:-------------:| -----:|
| AC      | Number of called `ALT` allele | Yes |
| AD      | Minor empirical alt allele depth | Yes |
| AF      | Minor empirical `ALT` allele frequency      |   Yes |
| ARF | Fraction of reads that cannot be assigned to a unique called haplotype      |    Yes |
| BQ      | Minimum median base quality of reads supporting each allele | Yes |
| CRF      | Fraction of soft clipped reads covering the site | No |
| DC      | Number of reads supporting a called *de novo* haplotype in the offsprings parents | Yes |
| DENOVO      | Is the call a `DENOVO` mutation? | No |
| DP      | Read depth at the site | Yes |
| FRF      | Fraction of reads filtered for calling at the site | Yes |
| GC      | G + C fraction of reference around the site | No |
| GQ      | Called genotype quality `GQ` | Yes |
| GQD      | GQ divided by DP | Yes |
| MC      | Number of reads with mismatch at site in reads supporting variant haplotype  | Yes |
| MF      | Fraction of reads with mismatch at site in reads supporting variant haplotype  | Yes |
| MP      | Model Posterior calculated by octopus's calling model | No |
| MQ      | RMQ mapping quality of reads overlapping the site | No |
| MQ0      | Number of reads with mapping quality zero overlapping the site | No |
| QUAL      | `QUAL` of the call | No |
| QD      | `QUAL` / sum(`DP` for each sample) | No |
| REFCALL      | Is the call homozygous reference? | Yes |
| RPB      | Bias of variant w.r.t read position (head or tail) | Yes |
| SB      | Strand bias of `ALT` alleles | Yes |
| SD      | Strand bias of reads overlapping the site; probability mass in tails of Beta distribution | Yes |
| SC      | Number of reads supporting a called somatic haplotype in non `SOMATIC` samples | Yes |
| SHC      | Number of called somatic haplotypes | Yes |
| SMQ      | Median mapping quality of reads assigned to called somatic haplotypes | Yes |
| SOMATIC      | Is the call a `SOMATIC` mutation? | Yes |
| STR_LENGTH      | Length of STR overlapping the site | No |
| STR_PERIOD      | Period of STR overlapping the site | No |

#### Methods

There are multiple methods for using these measures for filtering described below. Two approaches are currently implemented:

1. Hard coded thresholds.
2. Random forests.

The random forest approach is preferred when sufficient training data is available (e.g. typical germline and somatic calling). Hard coded thresholds are appropriate for other cases (e.g. UMI low frequency calling).