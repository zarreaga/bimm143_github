# Class06
Zarina Arreaga

- [Backround](#backround)
- [All functions in R have at least 3
  things:](#all-functions-in-r-have-at-least-3-things)
- [A first function](#a-first-function)
- [A gene DNA function](#a-gene-dna-function)
- [A new generate protein function](#a-new-generate-protein-function)
- [BLASTp search against nr — are your peptides “unique in
  nature”?](#blastp-search-against-nr--are-your-peptides-unique-in-nature)

## Backround

## All functions in R have at least 3 things:

-a *name* (we pick that and use it to call the function) -input
*arguments* (one or more comma seperated inputs that go inside the
brackets when we call the function) -the *body* ( the line of R code
that do the work of the function)

## A first function

Here we will create a function `add()` to numbers together.

> **Q1a.** Yout first version of the function should add two input
> numbers together. For example, add(4,7) should return 11.

``` r
add<-function(x,y=0) {
x+y
}
```

Let’s test our new function:

``` r
add(x=4,y=7)
```

    [1] 11

How about:

``` r
add(10)
```

    [1] 10

``` r
add<-function(x,y=0,z=0){
  x+y+z
}
```

``` r
add(10,10,100)
```

    [1] 120

> **Q1b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4,7) and add( c(4,7,10) ).

``` r
add<-function(x,y=0) {
  sum(x, y)
}
```

``` r
add(c(4,7,10))
```

    [1] 21

``` r
add(c(4,7))
```

    [1] 11

> **Q1c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the … (dots) argument or the base R function sum().

For Homework!

``` r
add_all<-function(...){sum(c(...))}

add_all(1,2,4,-5)
```

    [1] 2

## A gene DNA function

Write a function `generate_dna()` that returns a random DNA sequence of
a length specified by the user.

> **Q2a.** Your first version should return a multi-element vector of
> single character nucleotides. For example `generate_dna(6)` might
> return “A”, “T”, “T”, “G”, “A”, “C”.

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size = 4)
```

    [1]  9 10  6  1

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotide sequences:

``` r
sample(x=c("A","C","G","T"), size = 15,replace = TRUE)
```

     [1] "G" "G" "T" "C" "G" "A" "G" "G" "A" "A" "G" "A" "C" "G" "T"

Cool! We have a working snipet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna<-function(len){
  sample(x=c("A","C","G","T"), size =len,replace = TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "T" "A" "C" "A" "C" "G"

> **Q2b.**Your second version should optionally be able to return either
> a multi-element vector of single character nucleotides (as before) or
> a single character string (not a vector of single letters but a singe
> vector of multiple letters). For example “AAGGCTG”.

The functions `paste()`, `paste()0` and `if()` might be useful here…

``` r
paste(c("A", "C", "A"), collapse = "")
```

    [1] "ACA"

``` r
flag <-FALSE
if(flag){
  cat("Look at me! We are in here")
} else{ cat("NOooooo!") 
}
```

    NOooooo!

Let’s combine these two things into our new improved function:

``` r
generate_dna <-function(len, collapse=FALSE){
  
  # Multi-element nucleotide vector
 s <- sample(x=c("A","C","G","T"),size=len ,replace=TRUE) 
 
 if(collapse){
 # Make a single element vector
 s<- paste(s, collapse = "")
 # cat("You picked TRUE!!!")
}
return(s)
}
```

``` r
generate_dna(6,collapse = F)
```

    [1] "A" "C" "T" "C" "T" "C"

``` r
generate_dna(6,collapse = T)
```

    [1] "GACGAA"

``` r
generate_dna(6)
```

    [1] "C" "A" "G" "G" "T" "T"

> **Q2c.**Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length.

``` r
len <- 90
paste(">length", len, sep = "")
```

    [1] ">length90"

``` r
generate_dna <-function(len, fasta=FALSE) {
  
  # Multi-element nucleotide vector
 s <- sample(x=c("A","C","G","T"), size=len ,replace=TRUE) 
 
 if(fasta){
    # Make a single element vector
 s <- paste(s, collapse = "")
 
 ## Add FASTA >id line
 id <- paste(">lenght", len, sep = "")
 s <-paste(id,s,sep = "\n")
 cat(s)
 }
return(s)
}
```

``` r
x <- generate_dna(10, fasta = T)
```

    >lenght10
    TTGTTTCCAT

## A new generate protein function

> **Q3.** Write a function `generate_protein()` that returns a random
> peptide/protein sequence of a length specified by the user. For
> example `generate_protein(6)` might return “WQRTAG”.

``` r
## From page 1 of lab-sheet
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M","F", "P", "S","T", "W", "Y", "V")
```

``` r
generate_protien <- function(len, fasta=FALSE) {
  
  aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M","F", "P", "S","T", "W", "Y", "V")
  
  # Multi-element amino-acid vector
 s <- sample(x=aa, size=len ,replace=TRUE) 
 
 if(fasta){
    # Make a single element vector
 s <- paste(s, collapse = "")
 
 ## Add FASTA >id line
 id <- paste(">lenght", len, sep = "")
 s <-paste(id,s,"\n", sep = "\n")
 cat(s)
 }
return(s)
}
```

``` r
x <- generate_protien(6, fasta=TRUE)
```

    >lenght6
    WPENRH

> **Q4.** Adapt and use your `generate_protein()` function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function `for()` or `sapply()` so that you do not have to call
> `generate_protein()` eight times by hand.

``` r
x <- generate_protien(6, fasta=T)
```

    >lenght6
    CTALMD

``` r
x <- generate_protien(7, fasta=T)
```

    >lenght7
    HFLDHQR

``` r
x <- generate_protien(8, fasta=T)
```

    >lenght8
    CRQKTPMH

``` r
x <- generate_protien(9, fasta=T)
```

    >lenght9
    LNGDPGCTL

``` r
x <- generate_protien(10, fasta=T)
```

    >lenght10
    GTQEMWSFIQ

``` r
x <- generate_protien(11, fasta=T)
```

    >lenght11
    CHPYHNQCCDI

``` r
x <- generate_protien(12, fasta=T)
```

    >lenght12
    MAWVPLCTMHWE

``` r
x <- generate_protien(13, fasta=T)
```

    >lenght13
    HMDGWGRERPHQH

We can do this with a `for()` loop:

``` r
for(i in 1:10){ 
  cat(i,"\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13){ 
  cat("length =" ,len,"\n")
  x <- generate_protien( len, fasta=T)
}
```

    length = 6 
    >lenght6
    QFKVTC

    length = 7 
    >lenght7
    IAPAPSK

    length = 8 
    >lenght8
    TKFCETPQ

    length = 9 
    >lenght9
    VWCNPRMRS

    length = 10 
    >lenght10
    QANCAEWLWF

    length = 11 
    >lenght11
    LYYECNSYHCM

    length = 12 
    >lenght12
    RDAGTGSYSDFE

    length = 13 
    >lenght13
    VCMWSSRWEETSQ

``` r
sapply(3:13, generate_protien, fasta=T)
```

    >lenght3
    HEL

    >lenght4
    SYAF

    >lenght5
    KHKYW

    >lenght6
    NCLFQP

    >lenght7
    QDTSNKD

    >lenght8
    QDCCRKQV

    >lenght9
    NQNLVNASQ

    >lenght10
    SGRNHWNYVE

    >lenght11
    ESHMMEWKPSR

    >lenght12
    LYHRFYGWLNQM

    >lenght13
    HAQSTVGVQTVHR

     [1] ">lenght3\nHEL\n\n"            ">lenght4\nSYAF\n\n"          
     [3] ">lenght5\nKHKYW\n\n"          ">lenght6\nNCLFQP\n\n"        
     [5] ">lenght7\nQDTSNKD\n\n"        ">lenght8\nQDCCRKQV\n\n"      
     [7] ">lenght9\nNQNLVNASQ\n\n"      ">lenght10\nSGRNHWNYVE\n\n"   
     [9] ">lenght11\nESHMMEWKPSR\n\n"   ">lenght12\nLYHRFYGWLNQM\n\n" 
    [11] ">lenght13\nHAQSTVGVQTVHR\n\n"

## BLASTp search against nr — are your peptides “unique in nature”?

> **Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/.
>
> | Length | %cov | %ide | Unique (Y/N) |
> |--------|------|------|--------------|
> | 6      | 100  | 100  | N            |
> | 7      | 100  | 100  | N            |
> | 8      | 88   | 100  | Y            |
> | 9      | 100  | 90   | Y            |
> | 10     | 100  | 90   | Y            |
> | 11     | 73   | 100  | Y            |
> | 12     | 75   | 100  | Y            |
> | 13     | 85   | 75   | Y            |

> **Q5a.** At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)?

My randomly generated peptides start to look “unique in nature” at
sequence 8 with 88% coverage and 100% Identity.

> **Q5b.** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe.

Short peptides are almost always found in nr while long ones typically
aren’t because short sequences have a smaller sequence space. This
allows a higher probability of matches.In short peptides, there are
around 3.2 million possible combinations while in long peptides there
are 10^26 possible combinations. Since the documented protein universe
is larger than the possible combinations for short peptides, they are
more likely to repeat by chance. On the other hand, in long peptides,
the sequence space is a lot larger than the known universe which makes
random matches very unlikely.

> **Q6.** In 3–6 sentences total and using your Q5 data and the
> reasoning from Q5b, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides?

The minimum length to be unique in nature is 8 amino acids. If the
immune system presents very short peptides, the sequence space would be
very small and the sequences would repeat many times throughout human
body proteins. This would cause immune cells to overlap with
self-proteins and trigger autoimmune destruction of healthy tissues.
Presenting longer peptides allows the sequence space to be large enough
to prevent random overlaps and the immune system is able to distinguish
the body’s cells and proteins from foreign things.
