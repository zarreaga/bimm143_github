# Class11
Zarina Arreaga

## Backround

We ran 3 AlphaFold2 predictions,

-HIV-PR_monomer -HIV_PR_dimer -My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
inform on model realibility

## 1. HIV-PR Monomer

### Read the AF models

``` r
pdb_files <- list.files(path="test_94b5b_0/",
                        full.names = T,
                        pattern =".pdb" )
pdb_files
```

    [1] "test_94b5b_0//test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "test_94b5b_0//test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "test_94b5b_0//test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "test_94b5b_0//test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "test_94b5b_0//test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile= "msa")
```

    Reading PDB files:
    test_94b5b_0//test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    test_94b5b_0//test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    test_94b5b_0//test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    test_94b5b_0//test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    test_94b5b_0//test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: test_94b5b_0//test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: test_94b5b_0//test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: test_94b5b_0//test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: test_94b5b_0//test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: test_94b5b_0//test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]test_94b5b   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]test_94b5b   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]test_94b5b   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]test_94b5b   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]test_94b5b   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]test_94b5b   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]test_94b5b   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]test_94b5b   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]test_94b5b   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]test_94b5b   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

\###RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
rd
```

                                                                    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000
    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000                                                           0.000
    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                           1.238
    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000                                                           0.209
    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000                                                           1.045
    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000                                                           1.118
                                                                    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000
    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000                                                           1.238
    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                           0.000
    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000                                                           1.225
    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000                                                           0.481
    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000                                                           0.602
                                                                    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000
    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000                                                           0.209
    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                           1.225
    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000                                                           0.000
    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000                                                           1.035
    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000                                                           1.107
                                                                    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000
    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000                                                           1.045
    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                           0.481
    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000                                                           1.035
    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000                                                           0.000
    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000                                                           0.297
                                                                    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000
    test_94b5b_0_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000                                                           1.118
    test_94b5b_0_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                           0.602
    test_94b5b_0_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000                                                           1.107
    test_94b5b_0_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000                                                           0.297
    test_94b5b_0_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000                                                           0.000

``` r
range(rd)
```

    [1] 0.000 1.238

and a heatmap display

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is accross all 5
AlphaFold models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="test_94b5b_0",
                       pattern=".a3m$",
                        full.names = TRUE)

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result

``` r
plot(sim, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
con <- consensus(aln, cutoff= 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON fomrat file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-12-1.png)

## 2. HIV-PR Dimer

### Read the AF models

``` r
pdb_files_2 <- list.files(path="HIV_dimer_23119",
                        full.names = T,
                        pattern =".pdb" )
pdb_files_2
```

    [1] "HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000.pdb"
    [5] "HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000.pdb"

``` r
library(bio3d)
pdbs_2 <- pdbaln(pdb_files_2, fit=TRUE, exefile= "msa")
```

    Reading PDB files:
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000.pdb 

``` r
pdbs_2
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_dimer_   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]HIV_dimer_   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]HIV_dimer_   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_dimer_   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files_2, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd_2 <- rmsd(pdbs_2, fit=T)
```

    Warning in rmsd(pdbs_2, fit = T): No indices provided, using the 198 non NA positions

``` r
rd_2
```

                                                                               HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000
    HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000                                                                      0.000
    HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000                                                                      0.492
    HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000                                                                      0.784
    HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000                                                                     11.998
    HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000                                                                     12.353
                                                                               HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000
    HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000                                                                      0.492
    HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000                                                                      0.000
    HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000                                                                      0.609
    HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000                                                                     11.864
    HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000                                                                     12.447
                                                                               HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000
    HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000                                                                      0.784
    HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000                                                                      0.609
    HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000                                                                      0.000
    HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000                                                                     11.935
    HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000                                                                     12.372
                                                                               HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000
    HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000                                                                     11.998
    HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000                                                                     11.864
    HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000                                                                     11.935
    HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000                                                                      0.000
    HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000                                                                      8.505
                                                                               HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000
    HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000                                                                     12.353
    HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000                                                                     12.447
    HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000                                                                     12.372
    HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_3_seed_000                                                                      8.505
    HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_2_seed_000                                                                      0.000

``` r
range(rd_2)
```

    [1]  0.000 12.447

Draw a heatmap of these RMSD matrix values

``` r
library(pheatmap)

colnames(rd_2) <- paste0("m",1:5)
rownames(rd_2) <- paste0("m",1:5)
pheatmap(rd_2)
```

![](Class11_files/figure-commonmark/unnamed-chunk-17-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is accross all 5
AlphaFold models

``` r
rf_2 <- rmsf(pdbs_2$xyz)
plot.bio3d(rf_2)
```

![](Class11_files/figure-commonmark/unnamed-chunk-18-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_2 <- read.fasta("HIV_dimer_23119/HIV_dimer_23119.a3m", to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim_2 <- conserv(aln_2)
```

Plot this conservation result

``` r
plot(sim_2, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
con_2 <- consensus(aln_2, cutoff= 0.9)
con_2$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m2.pdb <- read.pdb(pdb_files_2[1])
occ_2 <- vec2resno(c(sim_2[1:99], sim_2[1:99]), m2.pdb$atom$resno)
write.pdb(m2.pdb, o=occ_2, file="dimer_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON fomrat file in the results directory. We can use either:

``` r
plotb3(pdbs_2$b[1,], typ="l", lwd=2, ylab="pLDDT")
points(pdbs_2$b[2,], typ="l", col="red")
points(pdbs_2$b[3,], typ="l", col="blue")
points(pdbs_2$b[4,], typ="l", col="darkgreen")
points(pdbs_2$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-24-1.png)

## 3. My Find-A-Gene Sequence

### Read the AF models

``` r
pdb_files_3 <- list.files(path="Find_a_gene_f8916",
                        full.names = TRUE,
                        pattern = ".pdb")
pdb_files_3
```

    [1] "Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb"
    [2] "Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb"
    [4] "Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb"

``` r
library(bio3d)

pdbs_3 <- pdbaln(pdb_files_3, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb
    Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 4   name: Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: Find_a_gene_f8916/Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000.pdb 

``` r
pdbs_3
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]Find_a_gen   KDCVISNFQTQSNFEADKFVGKWYEIEWMTHQAENPNDFWDDYVTNYTLN
    [Truncated_Name:2]Find_a_gen   KDCVISNFQTQSNFEADKFVGKWYEIEWMTHQAENPNDFWDDYVTNYTLN
    [Truncated_Name:3]Find_a_gen   KDCVISNFQTQSNFEADKFVGKWYEIEWMTHQAENPNDFWDDYVTNYTLN
    [Truncated_Name:4]Find_a_gen   KDCVISNFQTQSNFEADKFVGKWYEIEWMTHQAENPNDFWDDYVTNYTLN
    [Truncated_Name:5]Find_a_gen   KDCVISNFQTQSNFEADKFVGKWYEIEWMTHQAENPNDFWDDYVTNYTLN
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]Find_a_gen   DDGSFSLFTAFRSNPNKTICSLQNAVMYRTSNAKYDVAVSSCRQIRHSPQ
    [Truncated_Name:2]Find_a_gen   DDGSFSLFTAFRSNPNKTICSLQNAVMYRTSNAKYDVAVSSCRQIRHSPQ
    [Truncated_Name:3]Find_a_gen   DDGSFSLFTAFRSNPNKTICSLQNAVMYRTSNAKYDVAVSSCRQIRHSPQ
    [Truncated_Name:4]Find_a_gen   DDGSFSLFTAFRSNPNKTICSLQNAVMYRTSNAKYDVAVSSCRQIRHSPQ
    [Truncated_Name:5]Find_a_gen   DDGSFSLFTAFRSNPNKTICSLQNAVMYRTSNAKYDVAVSSCRQIRHSPQ
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]Find_a_gen   WIISTDYIRYAIIYSCHVQNIDGTCKTWVAKTFSRKRTLDDRYISLAHDT
    [Truncated_Name:2]Find_a_gen   WIISTDYIRYAIIYSCHVQNIDGTCKTWVAKTFSRKRTLDDRYISLAHDT
    [Truncated_Name:3]Find_a_gen   WIISTDYIRYAIIYSCHVQNIDGTCKTWVAKTFSRKRTLDDRYISLAHDT
    [Truncated_Name:4]Find_a_gen   WIISTDYIRYAIIYSCHVQNIDGTCKTWVAKTFSRKRTLDDRYISLAHDT
    [Truncated_Name:5]Find_a_gen   WIISTDYIRYAIIYSCHVQNIDGTCKTWVAKTFSRKRTLDDRYISLAHDT
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151       159 
    [Truncated_Name:1]Find_a_gen   YKDLCLNRH
    [Truncated_Name:2]Find_a_gen   YKDLCLNRH
    [Truncated_Name:3]Find_a_gen   YKDLCLNRH
    [Truncated_Name:4]Find_a_gen   YKDLCLNRH
    [Truncated_Name:5]Find_a_gen   YKDLCLNRH
                                   ********* 
                                 151       159 

    Call:
      pdbaln(files = pdb_files_3, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 159 position columns (159 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise RMSD)

``` r
rd_3 <- rmsd(pdbs_3, fit=TRUE)
```

    Warning in rmsd(pdbs_3, fit = TRUE): No indices provided, using the 159 non NA positions

``` r
rd_3
```

                                                                         Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000
    Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000                                                                0.000
    Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                                0.717
    Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000                                                                0.558
    Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000                                                                0.479
    Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000                                                                0.428
                                                                         Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000
    Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000                                                                0.717
    Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                                0.000
    Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000                                                                0.981
    Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000                                                                0.869
    Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000                                                                0.794
                                                                         Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000
    Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000                                                                0.558
    Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                                0.981
    Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000                                                                0.000
    Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000                                                                0.527
    Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000                                                                0.488
                                                                         Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000
    Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000                                                                0.479
    Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                                0.869
    Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000                                                                0.527
    Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000                                                                0.000
    Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000                                                                0.432
                                                                         Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000
    Find_a_gene_f8916_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000                                                                0.428
    Find_a_gene_f8916_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000                                                                0.794
    Find_a_gene_f8916_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000                                                                0.488
    Find_a_gene_f8916_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000                                                                0.432
    Find_a_gene_f8916_unrelaxed_rank_005_alphafold2_ptm_model_1_seed_000                                                                0.000

``` r
range(rd_3)
```

    [1] 0.000 0.981

Draw a heatmap of these RMSD matrix values

``` r
library(pheatmap)

colnames(rd_3) <- paste0("m", 1:5)
rownames(rd_3) <- paste0("m", 1:5)
pheatmap(rd_3)
```

![](Class11_files/figure-commonmark/unnamed-chunk-28-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is accross all 5
AlphaFold models

``` r
rf_3 <- rmsf(pdbs_3$xyz)
plot.bio3d(rf_3)
```

![](Class11_files/figure-commonmark/unnamed-chunk-29-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_3 <- read.fasta("Find_a_gene_f8916/Find_a_gene_f8916.a3m", to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim_3 <- conserv(aln_3)
```

Plot this conservation result

``` r
plot(sim_3, typ="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
con_3 <- consensus(aln_3, cutoff=0.8)
con_3$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "G" "-" "W" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [145] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [163] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [181] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [199] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [217] "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m3_pdb <- read.pdb(pdb_files_3[1])
occ_3 <- vec2resno(sim_3[1:159], m3_pdb$atom$resno)
write.pdb(m3_pdb, o=occ_3, file="findagene_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON fomrat file in the results directory. We can use either:

``` r
plotb3(pdbs_3$b[1,], typ="l", lwd=2, ylab="pLDDT")
points(pdbs_3$b[2,], typ="l", col="red")
points(pdbs_3$b[3,], typ="l", col="blue")
points(pdbs_3$b[4,], typ="l", col="darkgreen")
points(pdbs_3$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-35-1.png)
