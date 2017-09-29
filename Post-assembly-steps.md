## Post assembly steps

So, you have spent lots of money sequencing the genome of your favourite beasty, you have a nice contig N50 and now you want to do something with the genome. But wait, your genome is still in 20,000 chunks. So how do you examine genome wide patterns of Fst, dn/ds, introgression . . . etc. etc. etc.? You need to know where these chunks (contigs) lie relative to each other in the genome. 

There are a few ways of addressing this issue, and they share the same common principle; you generate linkage information which connects distant regions of a chromosome and integrate this into an existing sequence assembly to connect adjacent contigs/scaffolds. These "long-range scaffolding" approaches can be used for short read assemblies or long read assemblies, but their efficacy relies heavily on the quality (contiguity, low number of gaps) of the initial sequencing assembly, thus long read assemblies respond particularly well to these approaches. 

Three long-range scaffolding approaches have become most used, and we will discuss a few briefly here. 

