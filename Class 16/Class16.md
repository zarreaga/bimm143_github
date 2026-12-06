# Class 16
Zarina Arreaga

In a new terminal on my laptop, I will: First more or `ca` to where my
keyfile is `cd~/Downloads`

check this `cd` worked with `pwd`: `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file` \`scp -i “barry_key.pem”
ubuntu@ec2-35

> Q3. Can i transer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now i can `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.

## !! REmemebr to STOP your AWS. instance!!

-Find your running instance

-Click *instance state* \> *stop*

This will suspend sow we stop being charged for the resources

\#Github Copilot Play

``` r
# Make a vector x with 1:5
x <- 1:5

#Add 10 to x
x <- x + 10
```

Plot x

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
# q: what is the definition of variance
# A: Variance is the average of the squared differences from the mean.
```

q: what is the definition of variance a: Variance is a statistical
measurement that describes the spread of numbers in a data set. It is
calculated as the average of the squared differences from the mean,
providing insight into how much the values deviate from the average
value.

## Practice: Calculate GC content with Copilot.

> Q. Write an R function called `gc_content()` with the help of GitHub
> Copilot.

First make a test nucleotide sequence where I know what the answer
should be?

``` r
s1<- "ATGC"
```

Now we calculate the GC content of the sequence using the `gc_content()`
function. The GC content is the percentage of nucleotides in a DNA
sequence that are either guanine (G) or cytosine (C).

``` r
gc_content <- function(seq) {
  #convert the sequence to uppercase to ensure consistency
  seq <- toupper(seq)
  #count the number of G and C nucleotides
  gc_count <- sum(strsplit(seq, "")[[1]] %in% c("G
", "C"))
  #calculate the GC content as a percentage
  gc_percentage <- (gc_count / nchar(seq)) * 100
  return(gc_percentage)
}
```

Test our function with the test sequence:

``` r
gc_content(s1)
```

    [1] 25

Test with a longer sequence `s2` that is 30 characters long and has a
known GC content of 50%:

``` r
s2 <- "ATGCATGCATGCATGCATGCATGCATGC"
nchar(s2)
```

    [1] 28

``` r
gc_content(s2)
```

    [1] 25
