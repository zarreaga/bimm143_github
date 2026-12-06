# Class 09: Structural Bioinformatics pt.1
Zarina Arreaga

## Backround

The [PBD database](https://www.rcsb.org/) is the main repository of
biomolecular structure information. Let’s have a look at the composition
of this database:

Visit PBD and click: Analyze \> PDB Statistics \> Experimental Method \>
Summary

We can “scrape” data from this page with the **datapasta** package that
we can install from CRAN `install.packages("datapasta")`

Then “Addins \> Paste as data.frame”:

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208193 37686 14866         407              267
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23
    7      90    37 261546

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
(pdb$Xray[7]+pdb$EM[7])/pdb$Total[7]*100
```

    [1] 94.00985

> Q2: What proportion of structures in the PDB are protein?

``` r
prot.ind <- pdb$Molecular.Type=="Protein (only)"
pdb$Total[prot.ind]/pdb$Total[7]*100
```

    [1] 85.68435

> Q3: Skipped!

## The Mol-star viewer

This viewer is embedded into many newer bioinformatics databases
including the PDB and Uniprot. The viewer is also accessible from it’s
homepage: https://molstar.org

![The HIV-Pr dimer bound to a drug molecule](1HSG.png)

HIV-Protease (or HIV-PR for short) is a critical HIV enzyme required for
virus replication. It is an Aspartal protease, which means it uses Asp
amino acid residues to cleave viral proteins.

![HIV-Pr with catalytic ASP25 and all-important active site water
molecule shown in spacefill](1HSG%20copy.png)

![Molecular surface display showing binding site/inhibitor
fit](1HSG_Surface.png)

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

We only see one atom per water molecule because hydrogen atoms are
usually not visible as they have low electron density. Only the heavier
oxygen atoms of the water molecule would be shown.

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

The critical water molecule mediates interactions between the inhibitor
and the catalytic aspartate residues in the active site. In the 1hsg
structure, this water molecule has the residue number 308.

## Bio3 in R

The **bio3d** package is for structural bioinformatics and allows us to
read structural data and perform bioinformatics analysis all within R
itself:

``` r
library(bio3d)

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdbseq(hiv)
```

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208193 37686 14866         407              267
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23
    7      90    37 261546

> Q7: How many amino acid residues are there in this pdb object?

There are 198 amino acid residues in this pdb object.

> Q8: Name one of the two non-protein residues?

One of the non-protein residues is HOH.

> Q9: How many protein chains are in this structure?

There are two protein chains, A and B.

### Quick structure viz in R

WE can use the new **bio3d.view** package to more easily view structures
quickly in R:

``` r
library(bio3dview)
```

``` r
view.pdb(hiv)
```

![](Class09_StructuralBioinformaticspt1_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
# Select our two ASP 25 amino acids
asp <- atom.select(hiv, resno=25)

## Draw them highlighted in Spacefill
view.pdb(hiv, 
         cols = c("navy","teal"),
         highlight=asp, 
         highlight.style ="spacefill", backgroundColor="pink" 
       )
```

![](Class09_StructuralBioinformaticspt1_files/figure-commonmark/unnamed-chunk-12-1.png)

## Predict the dynamics of ADK

Let’s read a new PDB structure of Adenylate Kinase and perform normal
mode analysis.

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.034 seconds.
     Diagonalizing Hessian...   Done in 0.717 seconds.

``` r
plot(m)
```

![](Class09_StructuralBioinformaticspt1_files/figure-commonmark/unnamed-chunk-13-1.png)

Also make a little molecular moview (trajectory) for viewing in Mol-star

``` r
mktrj(m, file="adk_dynamics.pdb")
```

``` r
view.nma(m)
```

![](Class09_StructuralBioinformaticspt1_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q10. Which of the packages above is found only on BioConductor and not
> CRAN?

The package found only in BioConductor and not CRAN is **msa**

> Q11. Which of the above packages is not found on BioConductor or
> CRAN?:

The package not found on BioConductor or CRAN is **bio3dview**

> Q12. True or False? Functions from the pak package can be used to
> install packages from GitHub and BitBucket?

**TRUE**

``` r
library(bio3d)
aa <- get.seq("1ake_A")
```

    Warning in get.seq("1ake_A"): Removing existing file: seqs.fasta

    Fetching... Please wait. Done.

``` r
aa
```

                 1        .         .         .         .         .         60 
    pdb|1AKE|A   MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
                 1        .         .         .         .         .         60 

                61        .         .         .         .         .         120 
    pdb|1AKE|A   DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDRI
                61        .         .         .         .         .         120 

               121        .         .         .         .         .         180 
    pdb|1AKE|A   VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
               121        .         .         .         .         .         180 

               181        .         .         .   214 
    pdb|1AKE|A   YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG
               181        .         .         .   214 

    Call:
      read.fasta(file = outfile)

    Class:
      fasta

    Alignment dimensions:
      1 sequence rows; 214 position columns (214 non-gap, 0 gap) 

    + attr: id, ali, call

> Q13. How many amino acids are in this sequence, i.e. how long is this
> sequence?

There are 214 amino acids in this sequence.
