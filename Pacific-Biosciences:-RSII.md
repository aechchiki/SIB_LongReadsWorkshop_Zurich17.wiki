# The instrument

The RSII is a sequencing instrument providing long reads, and commercialized by PacBio:  

![PacBio RSII](https://cnafinance.com/wp-content/uploads/2015/10/Pacific-Biosciences-of-California-PACB-Stock-News.jpg)

# The sequencing technology

Here you can find a [video](https://youtu.be/v8p4ph2MAvI) briefly explaining the technology.

Sequencing calls on the PacBio RSII platform are based on the optical detection of the incorporation of phospholinked nucleotide, in form of a movie.

This is the principle behind the SMRT (Single Molecule Real Time) sequencing, and happens in tiny ZMWs microwells (Zero Mode Waveguides) directly on the sequencing flowcell (SMRTcell):

![SMRTcell](http://getfilings.com/sec-filings/100920/PACIFIC-BIOSCIENCES-OF-CALIFORNIA-INC_S-1.A/g93531ifc.jpg)

At the bottom of each ZMWs, a natural polymerase incorporates complementary bases to a DNA/cDNA fragment:

![SMRT-sequencing](https://images.nature.com/full/nature-assets/nbt/journal/v27/n2/images/nbt0209-150-F1.gif)

The polymerase continuously 'reads' the fragment to be sequenced, which has to be prepared with hairpin adapters (SMRTbell), where the polymerase can bind to start reading the template. SMRTbells are ligated on both sides of each double-stranded DNA fragment, forming a circular sequence:

![SMRTbell](http://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs40793-017-0239-1/MediaObjects/40793_2017_239_Fig1_HTML.gif)

The fragments to be sequenced can differ in length. This implies that, for a given sequencing time, short DNA fragments will be read many times, while long fragments may be read just few times completely.  

The complete sequence is called a _polymerase read_. After the adapter sequences are removed, the sequence is split into _subreads_. The consensus of subreads is called a _circular consensus read_ (CCS) or _read of insert_ (ROI).

![PB-reads](http://files.pacb.com/software/smrtanalysis/2.2.0/doc/smrtportal/help/!SSL!/Webhelp/3Part_Reads_Def.png)

# PacBio in numbers

(updated September 2017)

- RSII flowcell has 150,000 ZMWs, Sequel flowcell has 1,000,000 ZMWs;
- Typical RSII flowcell yield in ~1G base pairs of sequenced nucleotides; Sequel 5 - 8 Gbp.
- Optimal sequencing run yields in half or reads longer than 20k and some reads longer than 60k

![PB-length-distribution](http://www.pacb.com/wp-content/uploads/2015/08/SMRT_Technology_Read_Lengths.Spotlight.Read_length.png)

# Next

Learn about [[ Oxford Nanopore Technologies: MinION | Oxford Nanopore Technologies: MinION ]].

Find out what [[ Biological material | Biological material ]] we will be working with.

Go to page with tips, how to do a proper [[ File organization | File organization ]].

If you know everything above, jump to [[ Checkpoint | Checkpoint:-sequencers ]].

Go back to [[ Table of content | Home#table-of-content ]].
