# Generic HDF Format

The raw output of MinION and PacBio RSII are both stored in [Hierarchical Data Format (HDF5)](https://en.wikipedia.org/wiki/Hierarchical_Data_Format#HDF5). This is basically an archive file format specifically designed to store large amount of data, allowing rapid access to its contents. In our case, these files do not only contain the raw reads, but also metadata information generated during the sequencing run and the basecalling.

Data in HDF format can be explored using inbuilt [HDF5 tools](https://support.hdfgroup.org/HDF5/doc/RM/Tools.html), e.g.:

```
h5dump <HDF_file>       # examine contents of HDF file and dump content to ASCII
```

For the purposes of this tutorial, we will only need the reads sequences and their qualities, which can be easily stored in a fastq file for subsequent processing.

Our aim is thus to extract the basecalled reads from HDF format to fastq format.

# Next

Go to [[ Table of content | Home#table-of-content ]]

Go to tutorial [[ Extraction of MinION reads | MinION-HDF:-fast5 ]]

Go to tutorial [[ Extraction of PacBio reads | PacBio-HDF:-h5 ]]

I know all this stuff, take me to [[ Checkpoint | Checkpoint:-reads-extraction ]]
