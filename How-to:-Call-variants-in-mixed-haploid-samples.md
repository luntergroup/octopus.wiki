If your sample contains an unknown mix of haploid clones (e.g. some bacteria or viral samples), use the `polyclone` calling model:

```shell
$ octopus -R H37Rv.fa -I mycobacterium_tuberculosis.bam -C polyclone
```

This model will automatically detect the number of subclones in your sample (up to the maximum given by `--max-clones`).
