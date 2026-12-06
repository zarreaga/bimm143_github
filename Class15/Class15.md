# Class15
Zarina Arreaga

\##Background The goal of this hands-on session is to run you through a
demonstration of using the command line on an Amazon Web Service (AWS)
instance to do some familiar bioinformatics analysis.

\#Inspect Sequences

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here?

- is a wildcard that matches any number of characters in file names. In
  the command `gunzip *.faa.gz`, it allows the command to target and
  decompress all files in the current directory that have a `.faa.gz`
  extension.

> Q2. How many sequences are in this mouse.1.protein.faa file?

There are 57055 sequences in the mouse.1.protein.faa file.

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

If we run the `head` command without the `> mm-first.fa` part, the
output will be displayed directly in the terminal instead of being saved
to a file.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

If we use two `>` symbols, it will append the output to the
`mm-first.fa` file instead of overwriting it. If the file already
exists, the new output will be added to the end of the existing content
and the new output will be added after it.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

We can determine the number of sequences in the `mm-second.fa` file by
using the `grep` command to count the number of sequence headers. We can
do this by searching for lines that start with the `>` character, which
indicates the beginning of a sequence header in FASTA format. The
command `grep -c "^>" mm-second.fa` will return the count of such lines,
giving us the total number of sequences in the file.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

To find the number of alignments in the BLAST results file, you import
`mm-second.x.zebrafish.tsv` into R using
`read.delim("mm-second.x.zebrafish.tsv", header = FALSE)`, assign the 12
standard BLAST tabular (-outfmt 6) column names with `colnames()`, and
call `nrow(res)` to count the rows (each row represents one alignment
hit). Because `mm-second.x.zebrafish.tsv` could not be generated and
downloaded due to AWS connection/permission issues with my account, the
exact alignment count was not obtained.

``` r
res <- read.delim("mm-second.x.zebrafish.tsv", header = FALSE)
colnames(res) <- c(
  "qseqid", "sseqid", "pident", "length", "mismatch", "gapopen",
  "qstart", "qend", "sstart", "send", "evalue", "bitscore"
)

nrow(res)
```

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

BLAST alignment bitscores are heavily right-skewed,most hits fall at
lower bitscores, with a smaller tail of high-scoring matches, or they
may form clusters/modes if there are distinct groups of weak vs. strong
matches.The 6 number summary statistics of the bitscore values can be
obtained using the `summary()` function in R, which provides the
minimum, 1st quartile (Q1), median, mean, 3rd quartile (Q3), and maximum
values. `mm-second.x.zebrafish.tsv` could not be generated and loaded
from AWS, the exact numerical values and plot distribution for this
dataset were not obtained.

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram(bins = 30) +
  labs(
    title = "Distribution of BLAST Alignment Bitscores",
    x = "Bitscore",
    y = "Count"
  )

summary(res$bitscore)
```

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

There is generally no straightforward linear relationship between
percent identity (pident) and bitscore (bitscore) for BLAST alignments.
While higher percent identity often correlates with higher bitscores,
the relationship can be influenced by other factors such as alignment
length and sequence complexity. Therefore, the plot may show a general
trend but with considerable variability. Since
`mm-second.x.zebrafish.tsv` could not be generated and loaded from AWS,
this describes the expected pattern rather than a plot generated from
the output.

``` r
ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.5) +
  labs(
    title = "Bitscore vs. Percent Identity",
    x = "Percent Identity (pident)",
    y = "Bitscore"
  )
```

> Q9. Finally, generate the following plot with associated trend line?

Plotting bitscore against the product of percent identity and alignment
length (pident \* length) can provide a clearer relationship, as it
combines both the quality of the match (percent identity) and the extent
of the alignment (length). This plot may reveal a more linear trend,
indicating that higher values of pident \* length generally correspond
to higher bitscores. Since `mm-second.x.zebrafish.tsv` could not be
generated and loaded from AWS, this describes the expected pattern
rather than a plot generated from the output.

``` r
library(ggplot2)

ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "lm", color = "red", se = FALSE) +
  labs(
    title = "Bitscore vs. (Percent Identity × Alignment Length)",
    x = "Percent Identity × Alignment Length (pident * length)",
    y = "Bitscore"
  )
```

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

Plotting -log(evalue) against pident \* length shows how alignment
confidence scales with match quality and length, typically producing an
upward trend similar to bitscore once E-values are transformed. We use
-log(evalue) because significant BLAST E-values span extreme orders of
magnitude that bunch up near zero on a linear scale, making it hard to
visualize differences. The -log transformation spreads out these values,
allowing for better visualization and interpretation of alignment
significance.

``` r
library(ggplot2)

ggplot(res, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "lm", color = "red", se = FALSE) +
  labs(
    title = "-log(E-value) vs. (Percent Identity × Alignment Length)",
    x = "Percent Identity × Alignment Length (pident * length)",
    y = "-log(E-value)"
  )
```
