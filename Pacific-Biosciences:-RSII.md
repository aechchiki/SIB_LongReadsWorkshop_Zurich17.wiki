# The instrument 

The RSII is a sequencing instrument providing long reads, and commercialized by PacBio:  

![PacBio RSII](https://cnafinance.com/wp-content/uploads/2015/10/Pacific-Biosciences-of-California-PACB-Stock-News.jpg)

# The sequencing technology

Sequencing calls on a PacBio RSII platform are based on the optical detection of the incorporation of a single phospholinked (type of) nucleotide. This is essentially the principle on which the SMRT (Single Molecule Real Time) sequencing chemistry is based, and happens in tiny ZMWs microwells (Zero Mode Waveguides) integrated on the flowcell (SMRTcell):

![SMRTcell](http://getfilings.com/sec-filings/100920/PACIFIC-BIOSCIENCES-OF-CALIFORNIA-INC_S-1.A/g93531ifc.jpg)

In each ZMWs, at the bottom, a natural polymerase incorporates complementary bases to a DNA/cDNA fragment. Circular sequences attach to the bottom of the SMRTcell wells, and are continuously read, and a movie is recorded:

![SMRT-sequencing](https://images.nature.com/full/nature-assets/nbt/journal/v27/n2/images/nbt0209-150-F1.gif) 

Hairpin-form adapters (SMRTbell) are ligated on both sides of double-stranded DNA fragments, forming a circular sequence:

![SMRTbell](http://media.springernature.com/full/springer-static/image/art%3A10.1186%2Fs40793-017-0239-1/MediaObjects/40793_2017_239_Fig1_HTML.gif)

Nowadays, the total length of movie allows to record up to 75,000 nucleotide basecalls. This implies that short DNA fragments will be read many times, while long fragments may be read just one or twice. The complete sequence is called a _polymerase read_. After the adapter sequences are removed, the sequence is split into _subreads_. The consensus of subreads is called a _circular consensus read_ (CCS) or _read of insert_ (ROI).

![PB-reads](http://files.pacb.com/software/smrtanalysis/2.2.0/doc/smrtportal/help/!SSL!/Webhelp/3Part_Reads_Def.png)
