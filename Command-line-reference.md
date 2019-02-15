### Contents

* [General options](#general-options)
    * [Command `--help`](#command---help)
    * [Command `--version`](#command---version)
    * [Option `--config`](#option---config)
* [Read pre-processing options](#read-pre-processing-options)

## General options

### Command `--help`

Command `--help` (short `-h`) prints the list of available command line options.

```shell
$ octopus -h
octopus population calling options:

General:
  -h [ --help ]                         Produce help message
  --version                             Output the version number
  --config arg                          A config file, used to populate command
                                        line options
  --debug [=arg(="octopus_debug.log")]  Writes verbose debug information to 
                                        debug.log in the working directory
  --trace [=arg(="octopus_trace.log")]  Writes very verbose debug information 
                                        to trace.log in the working directory
  --fast                                Turns off some features to improve 
                                        runtime, at the cost of decreased 
                                        calling accuracy. Equivalent to '-a off
                                        -l minimal -x 50`
  --very-fast                           The same as fast but also disables 
                                        inactive flank scoring
<OUTPUT STRIPPED>
```

### Command `--version`

Command `--version` prints the version of the current binary.

```shell
$ octopus --version
octopus 0.6.1-beta (develop 961eda2)
```

### Option `--config`

Option `--config` 

### Option `--debug`

Option `--debug` 

### Option `--trace`

Option `--trace` 

### Command `--fast`

Command `--fast`

### Command `--very-fast`

Command `--very-fast`

### Option `--working-directory`

Option `--working-directory` (short `-w`) is used to set the working directory of the run. All output and temporary files will be relative to the working directory, unless absolute file paths are provided.

```shell
$ octopus -w ~/vcf -o octopus.vcf
```

The output will be in `~/vcf/octopus.vcf`.

## Read pre-processing options

## Variant discovery options

## Haplotype generation options

## Common variant calling options

## Population variant calling options

## Trio variant calling options

## Cancer variant calling options

## Polyclone variant calling options

## Cell variant calling options

## Phasing options

## Variant filtering options

