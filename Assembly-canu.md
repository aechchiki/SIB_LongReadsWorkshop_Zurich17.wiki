Choose the appropriate parameters to run Canu:

```
usage:   canu [-correct | -trim | -assemble | -trim-assemble] \
              [-s <assembly-specifications-file>] \
               -p <assembly-prefix> \
               -d <assembly-directory> \
               genomeSize=<number>[g|m|k] \
              [other-options] \
              [-pacbio-raw |
               -pacbio-corrected |
               -nanopore-raw |
               -nanopore-corrected] file1 file2 ...
```

create a command

The output directory contains many files. The most interesting ones are:

- `*.correctedReads.fasta.gz` : file containing the input sequences after correction, trim and split based on consensus evidence.
- `*.trimmedReads.fastq` : file containing the sequences after correction and final trimming
- `*.layout` : file containing informations about read inclusion in the final assembly
- `*.gfa` : file containing the assembly graph by Canu
- `*.contigs.fasta` : file containing everything that could be assembled and is part of the primary assembly

� How many contigs were produced? Does the total size seem to match your expectations?

# Next

Go to tutorial [[ assembly using Miniasm | Assembly miniasm ]]

Finish this section, go to [[ Checkpoint | Checkpoint:-genome-assemnly ]]

Go back to [[ Table of content | Home#table-of-content ]].
