# Sequencing on PacBio RSII: how raw data is generated

Sequencing calls on a PacBio RSII platform are based on the optical detection of the incorporation of a single phospholinked (type of) nucleotide. This is essentially the SMRT (Single Molecule Real Time) sequencing chemistry, and happens in ZMWs microwells (Zero Mode Waveguides) on the bottom of the flowcell (SMRTcell). At the bottom of ZMWs, a natural polymerase incorporates complementary bases to a DNA/cDNA fragment. 

Intuitively, the basecalling is done according to the corresponding base-level incorporation *events*, calculated based on the type of fluorescent dye (unique per nucleotide), over time. 

Optical raw data per SMRTcell is stored in a `*.bas.h5` (a type of HDF) and three associated `*.bax.h5` (each one containing a consecutive part of the nucleotide incorporation movie). 


# Content of *bax.h5 and *bas.h5 files

In the `*.bax.h5`, you can find the basecalling information, alongside with metadata about the sequencing run and instrument settings. The `*.bas.h5` file is basically there to link the `*.bax.h5` files and contains run metadata. You can find extensive documentation about `*bas.h5` archive layout [here](http://files.pacb.com/software/instrument/2.0.0/bas.h5%20Reference%20Guide.pdf).

This reads format is no longer used to store the basecalling information in newer instruments from PacBio, such as [Sequel](http://www.pacb.com/products-and-services/pacbio-systems/sequel/), in which data are stored in a [classical `*.bam` format](https://www.genomeweb.com/informatics/pacbio-unveils-plans-use-bam-format-sequence-data-user-community-weighs). However, all data produced by a RSII instrument will be still in the format `*.bas.h5` and `*.bax.h5` files, you are going to work with.


# Poretools: extract *.fastq from *.bas.h5

We will practice extraction on RNA sequencing data. We prepared a small [test dataset](TODO) to do this, as for downstream analysis we have already prepared a `*.fastq` dataset for you. 

```
mkdir $pacbio_rna/test && cd $pacbio_rna/test
wget TODO
```

You can extract this dataset using [pbh5tools](https://github.com/PacificBiosciences/pbh5tools), a set of python scripts to extract fasta/q from `*.h5` reads. The usage is detailed in the [documentation](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst). You will need [`bash5tools.py`](https://github.com/PacificBiosciences/pbh5tools/blob/master/doc/index.rst#tool-bash5toolspy) script to extract the reads in `*.fastq` format.

```
bash5tools.py <file.bas.h5> --outFilePrefix <prefix> --readType subreads --outType fastq
gzip -9 <prefix>.fastq
```

# Next

Go to: Checkpoint

Go to: [[Home | Home]]