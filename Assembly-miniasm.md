Miniasm is an OLC assembler, that is actually not performing Consensus (C) step and Overlap (O) of reads is expected to be provided on input, therefore Miniasm is only the Layout (L) step.

To compute Overlaps between reads using program `minimap2` :

```
minimap2 -x ava-pb <reads.fq.gz> <reads.fq.gz> | gzip -9 > <overlaps.paf.gz>
```

Compute the string graph and it's Layout using `miniasm`

```bash
miniasm -f <reads.fq> <overlaps.paf.gz> > <contigs.gfa>
```

and finally convert the assembly graph (`.gfa` file) to classical `fasta` format using basic unix utilities

```bash
## convert .gfa to .fasta
awk '/^S/{print ">"$2"\n"$3}' <contigs.gfa> | fold > <contigs.fa>
```

### Consensus using Racon

[Racon](https://github.com/isovic/racon) is a fast, stand alone module for computing consensus step of genome assembly. This module was build with OL steps expected to be computed by Minimap and Miniasm respectively. Using this three programs approaches very closely in quality the state of art assembly methods, but the computational speed in several orders of magnitude faster.

In this tutorial we do not cover Racon, however, this might be the solution for enormous plant genomes, or project where a huge amount of genomes are sequenced.

# Next

Go to tutorial [[ assembly using Miniasm | Assembly miniasm ]]

Go to tutorial [[ assembly using Canu | Assembly canu ]]

Finish this section, go to [[ Checkpoint | Checkpoint:-genome-assemnly ]]

Go back to [[ Table of content | Home#table-of-content ]].
