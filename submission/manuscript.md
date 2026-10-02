

\usepackage[left]{lineno}

\linenumbers

\modulolinenumbers

\usepackage{helvet}

\renewcommand*\familydefault{\sfdefault}

\usepackage[T1]{fontenc}

# rchime: An R package for detecting chimeras in amplicon sequencing data

**Running title:** rchime

Sarah L. Westcott<sup>1</sup>, Patrick D. Schloss<sup>1</sup>

To whom correspondence should be addressed  

1 Department of Microbiology & Immunology, University of Michigan, Ann
Arbor, MI 48109

**Software Announcement**

## Abstract

A longstanding challenge in analyzing amplicon sequencing data is the
presence of chimeras, which are PCR products that are formed by two or
more templates. rchime is an R package that implements the UCHIME
algorithm which efficiently screens amplicon sequence collections for
chimeras.

## Announcement

A persistent problem in analyzing 16S rRNA gene sequence data and other
amplicon sequencing data is the detection and removal of sequences from
PCR products by two or more templates (1–4). Over the past 30 years,
several methods have been developed for detecting these chimeric
sequences (5–7). The most effective approach is the algorithm
implemented in UCHIME and USEARCH (7, 8). This approach can be
implemented using a reference-based approach using an external database
of trusted sequences or in a *de novo* approach by placing greater trust
in more abundant non-chimeric sequences in a dataset.

Aside from the original UCHIME and USEARCH tools, a faster version of
the algorithm has been available for free through the open source
VSEARCH software package (9). These tools are accessible through the
mothur and qiime2 software packages (10–12). We created the rchime
package to make the popular algorithm available within the R programming
environment, which an increasing number of researchers are using for
their data analysis and visualization.

Users can detect chimeras using either the *de novo* or reference-based
approaches. In either approach, users provide an R data frame including
DNA sequences and names of the sequences. For the *de novo* approach,
abundance data are provided for each sequence in each sample it is
found. In the reference-based approach, an additional data frame of
reference sequences and names are provided. A built-in data frame is
provided within the package that contains the “gold” database of trusted
non-chimeric sequences (6). Either approach returns a list indicating
which sequences are chimeric and diagnostic data indicating the nature
of the chimeras. To accelerate chimera detection the code has been
parallelized.

The rchime package is built using the Rcpp to integrate our own and
modified versions of existing C++ code from VSEARCH into R. The package
can be used on any operating system. The RcppThread package was also
used to facilitate parallelization of the code. In addition to supplying
the sequence and abundance data as a data frame, it can also be provided
as a strollur object created using the strollur package (13).

To illustrate the similar performace of VSEARCH and rchime, we used the
example data included with rchime that contains 6,084 unique 16S rRNA
gene sequences from 20 samples on a MacBook Pro. Because VSEARCH does
not separate sequences by sample, we first treated the sequences as
coming from the same sample. The *de novo* approach required 2.6 seconds
in VSEAERCH and rchime required 2.7 seconds (median of 50 iterations).
Next, we detected chimeras in each sample separately with the *de novo*
approach using the VSEARCH implementation in mothur, which took 5.0
seconds and rchime, which took 4.2 seconds. The sequences classified as
being chimeras were the same across implementations.

By integrating commonly used tools like rchime, clustur (14), and
phylotypr (15) into the R programming environment, we hope that
researchers will experience easier installation, a more gentle learning
curve, and better integration of tools than they often experience using
stand-alone tools with a command line interface.

**Data availability.** rchime (currently version 0.1.2) can accessed
through the Comprehensive R Archive Network (CRAN; DOI:
10.32614/CRAN.package.rchime) and developmental versions are available
through the project’s GitHub website (https://github.com/mothur/rchime).
The package’s GitHub repository includes the package’s source code, the
website’s source code, automated tests written using the testthat R
package, and an issue tracker where users can post questions, bug
reports, and suggestions for future features. A pkgdown version of the
documentation including multiple articles describing its use is hosted
at (https://mothur.org/rchime). The rchime package is available under
the GPL License (v3).

## References

<div id="refs" class="references csl-bib-body" entry-spacing="1"
line-spacing="2">

<div id="ref-Ashelford2005" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">**Ashelford KE**, **Chuzhanova
NA**, **Fry JC**, **Jones AJ**, **Weightman AJ**. 2005. At least 1 in 20
16S rRNA sequence records currently held in public repositories is
estimated to contain substantial anomalies. Applied and Environmental
Microbiology **71**:7724–7736.
doi:[10.1128/aem.71.12.7724-7736.2005](https://doi.org/10.1128/aem.71.12.7724-7736.2005).</span>

</div>

<div id="ref-Hugenholtz2003" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">**Hugenholtz P**, **Huber T**.
2003. Chimeric 16S rDNA sequences of diverse origin are accumulating in
the public databases. International Journal of Systematic and
Evolutionary Microbiology **53**:289–293.
doi:[10.1099/ijs.0.02441-0](https://doi.org/10.1099/ijs.0.02441-0).</span>

</div>

<div id="ref-Wang1996" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">**Wang GCY**, **Wang Y**. 1996.
The frequency of chimeric molecules as a consequence of PCR
co-amplification of 16S rRNA genes from different bacterial species.
Microbiology **142**:1107–1114.
doi:[10.1099/13500872-142-5-1107](https://doi.org/10.1099/13500872-142-5-1107).</span>

</div>

<div id="ref-Wang1997" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">**Wang GC**, **Wang Y**. 1997.
Frequency of formation of chimeric molecules as a consequence of PCR
coamplification of 16S rRNA genes from mixed bacterial genomes. Applied
and Environmental Microbiology **63**:4645–4650.
doi:[10.1128/aem.63.12.4645-4650.1997](https://doi.org/10.1128/aem.63.12.4645-4650.1997).</span>

</div>

<div id="ref-Quince2011" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">**Quince C**, **Lanzen A**,
**Davenport RJ**, **Turnbaugh PJ**. 2011. Removing noise from
pyrosequenced amplicons. BMC Bioinformatics **12**.
doi:[10.1186/1471-2105-12-38](https://doi.org/10.1186/1471-2105-12-38).</span>

</div>

<div id="ref-Haas2011" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">**Haas BJ**, **Gevers D**, **Earl
AM**, **Feldgarden M**, **Ward DV**, **Giannoukos G**, **Ciulla D**,
**Tabbaa D**, **Highlander SK**, **Sodergren E**, **Methé B**,
**DeSantis TZ**, **Petrosino JF**, **Knight R**, **Birren BW**. 2011.
Chimeric 16S rRNA sequence formation and detection in sanger and
454-pyrosequenced PCR amplicons. Genome Research **21**:494–504.
doi:[10.1101/gr.112730.110](https://doi.org/10.1101/gr.112730.110).</span>

</div>

<div id="ref-Edgar2011" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">**Edgar RC**, **Haas BJ**,
**Clemente JC**, **Quince C**, **Knight R**. 2011. UCHIME improves
sensitivity and speed of chimera detection. Bioinformatics
**27**:2194–2200.
doi:[10.1093/bioinformatics/btr381](https://doi.org/10.1093/bioinformatics/btr381).</span>

</div>

<div id="ref-Edgar2010" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">**Edgar RC**. 2010. Search and
clustering orders of magnitude faster than BLAST. Bioinformatics
**26**:2460–2461.
doi:[10.1093/bioinformatics/btq461](https://doi.org/10.1093/bioinformatics/btq461).</span>

</div>

<div id="ref-Rognes2016" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">**Rognes T**, **Flouri T**,
**Nichols B**, **Quince C**, **Mahé F**. 2016. VSEARCH: A versatile open
source tool for metagenomics. PeerJ **4**:e2584.
doi:[10.7717/peerj.2584](https://doi.org/10.7717/peerj.2584).</span>

</div>

<div id="ref-Bolyen2019" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">**Bolyen E**, **Rideout JR**,
**Dillon MR**, **Bokulich NA**, **Abnet CC**, **Al-Ghalith GA**,
**Alexander H**, **Alm EJ**, **Arumugam M**, **Asnicar F**, **Bai Y**,
**Bisanz JE**, **Bittinger K**, **Brejnrod A**, **Brislawn CJ**, **Brown
CT**, **Callahan BJ**, **Caraballo-Rodríguez AM**, **Chase J**, **Cope
EK**, **Da Silva R**, **Diener C**, **Dorrestein PC**, **Douglas GM**,
**Durall DM**, **Duvallet C**, **Edwardson CF**, **Ernst M**, **Estaki
M**, **Fouquier J**, **Gauglitz JM**, **Gibbons SM**, **Gibson DL**,
**Gonzalez A**, **Gorlick K**, **Guo J**, **Hillmann B**, **Holmes S**,
**Holste H**, **Huttenhower C**, **Huttley GA**, **Janssen S**,
**Jarmusch AK**, **Jiang L**, **Kaehler BD**, **Kang KB**, **Keefe CR**,
**Keim P**, **Kelley ST**, **Knights D**, **Koester I**, **Kosciolek
T**, **Kreps J**, **Langille MGI**, **Lee J**, **Ley R**, **Liu Y-X**,
**Loftfield E**, **Lozupone C**, **Maher M**, **Marotz C**, **Martin
BD**, **McDonald D**, **McIver LJ**, **Melnik AV**, **Metcalf JL**,
**Morgan SC**, **Morton JT**, **Naimey AT**, **Navas-Molina JA**,
**Nothias LF**, **Orchanian SB**, **Pearson T**, **Peoples SL**,
**Petras D**, **Preuss ML**, **Pruesse E**, **Rasmussen LB**, **Rivers
A**, **Robeson MS**, **Rosenthal P**, **Segata N**, **Shaffer M**,
**Shiffer A**, **Sinha R**, **Song SJ**, **Spear JR**, **Swafford AD**,
**Thompson LR**, **Torres PJ**, **Trinh P**, **Tripathi A**, **Turnbaugh
PJ**, **Ul-Hasan S**, **Hooft JJJ van der**, **Vargas F**,
**Vázquez-Baeza Y**, **Vogtmann E**, **Hippel M von**, **Walters W**,
**Wan Y**, **Wang M**, **Warren J**, **Weber KC**, **Williamson CHD**,
**Willis AD**, **Xu ZZ**, **Zaneveld JR**, **Zhang Y**, **Zhu Q**,
**Knight R**, **Caporaso JG**. 2019. Reproducible, interactive, scalable
and extensible microbiome data science using QIIME 2. Nature
Biotechnology **37**:852–857.
doi:[10.1038/s41587-019-0209-9](https://doi.org/10.1038/s41587-019-0209-9).</span>

</div>

<div id="ref-Caporaso2010" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">**Caporaso JG**, **Kuczynski J**,
**Stombaugh J**, **Bittinger K**, **Bushman FD**, **Costello EK**,
**Fierer N**, **Peña AG**, **Goodrich JK**, **Gordon JI**, **Huttley
GA**, **Kelley ST**, **Knights D**, **Koenig JE**, **Ley RE**,
**Lozupone CA**, **McDonald D**, **Muegge BD**, **Pirrung M**, **Reeder
J**, **Sevinsky JR**, **Turnbaugh PJ**, **Walters WA**, **Widmann J**,
**Yatsunenko T**, **Zaneveld J**, **Knight R**. 2010. QIIME allows
analysis of high-throughput community sequencing data. Nature Methods
**7**:335–336.
doi:[10.1038/nmeth.f.303](https://doi.org/10.1038/nmeth.f.303).</span>

</div>

<div id="ref-Schloss2009" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">**Schloss PD**, **Westcott SL**,
**Ryabin T**, **Hall JR**, **Hartmann M**, **Hollister EB**,
**Lesniewski RA**, **Oakley BB**, **Parks DH**, **Robinson CJ**, **Sahl
JW**, **Stres B**, **Thallinger GG**, **Van Horn DJ**, **Weber CF**.
2009. Introducing mothur: Open-source, platform-independent,
community-supported software for describing and comparing microbial
communities. Applied and Environmental Microbiology **75**:7537–7541.
doi:[10.1128/aem.01541-09](https://doi.org/10.1128/aem.01541-09).</span>

</div>

<div id="ref-Westcott2026" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">**Westcott SL**, **Johnson G**,
**Schloss PD**. 2026. Strollur: An R package for working with amplicon
sequence data in R. Microbiology Resource Announcements.
doi:[10.1128/mra.00839-26](https://doi.org/10.1128/mra.00839-26).</span>

</div>

<div id="ref-Johnson2025" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">**Johnson G**, **Westcott SL**,
**Schloss PD**. 2025. Clustur: An R package for clustering features
using sparse distance matrices. Microbiology Resource Announcements
**14**.
doi:[10.1128/mra.01238-24](https://doi.org/10.1128/mra.01238-24).</span>

</div>

<div id="ref-Schloss2025" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">**Schloss PD**. 2025. Phylotypr:
An R package for classifying DNA sequences. Microbiology Resource
Announcements **14**.
doi:[10.1128/mra.01144-24](https://doi.org/10.1128/mra.01144-24).</span>

</div>

</div>
