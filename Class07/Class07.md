# Class07
Zarina Arreaga

## Backround

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionality reduction**.

## K-means

The main function in “base R” for K-means clustering is called
`kmeans()`

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use the `rnorm()` function:

``` r
rnorm(10)
```

     [1] -0.7274926  1.5729626 -0.2747986  0.3163375 -0.1767899 -0.4219323
     [7] -1.0548252 -2.8270622 -1.2342974  0.1831604

``` r
hist(rnorm(100000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and a second set with a mean of +3

``` r
tmp<- c(rnorm(30,mean=-3), rnorm(30,mean=+3))

x<- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -3.2756732  2.0574123
     [2,] -3.7072094  3.3429547
     [3,] -2.6206711  2.2930403
     [4,] -3.2247210  3.8285166
     [5,] -4.1711457  2.7800677
     [6,] -1.1799086  2.2010868
     [7,] -3.0092208  2.6619863
     [8,] -1.5255120  4.3056907
     [9,] -1.4298433  3.0603391
    [10,] -0.9940992  3.0066440
    [11,] -3.0637496  3.4084133
    [12,] -3.3448015  3.3190952
    [13,] -5.6145745  2.9305182
    [14,] -2.3377158  4.4260553
    [15,] -5.0175130  2.6072035
    [16,] -2.5192047  3.3561687
    [17,] -2.3287543  4.6967315
    [18,] -3.0155060  3.1199303
    [19,] -2.4872609  2.7074491
    [20,] -3.6666530  2.0758959
    [21,] -5.0552377  4.1187859
    [22,] -3.0435159  4.1611554
    [23,] -4.1153020  3.5746443
    [24,] -3.7577344  5.1153580
    [25,] -1.3655891  2.5010766
    [26,] -3.0890884  3.4083019
    [27,] -1.9612133  4.1442928
    [28,] -3.6830750  2.4298178
    [29,] -2.5747684  3.2803095
    [30,] -3.0433261  1.0903777
    [31,]  1.0903777 -3.0433261
    [32,]  3.2803095 -2.5747684
    [33,]  2.4298178 -3.6830750
    [34,]  4.1442928 -1.9612133
    [35,]  3.4083019 -3.0890884
    [36,]  2.5010766 -1.3655891
    [37,]  5.1153580 -3.7577344
    [38,]  3.5746443 -4.1153020
    [39,]  4.1611554 -3.0435159
    [40,]  4.1187859 -5.0552377
    [41,]  2.0758959 -3.6666530
    [42,]  2.7074491 -2.4872609
    [43,]  3.1199303 -3.0155060
    [44,]  4.6967315 -2.3287543
    [45,]  3.3561687 -2.5192047
    [46,]  2.6072035 -5.0175130
    [47,]  4.4260553 -2.3377158
    [48,]  2.9305182 -5.6145745
    [49,]  3.3190952 -3.3448015
    [50,]  3.4084133 -3.0637496
    [51,]  3.0066440 -0.9940992
    [52,]  3.0603391 -1.4298433
    [53,]  4.3056907 -1.5255120
    [54,]  2.6619863 -3.0092208
    [55,]  2.2010868 -1.1799086
    [56,]  2.7800677 -4.1711457
    [57,]  3.8285166 -3.2247210
    [58,]  2.2930403 -2.6206711
    [59,]  3.3429547 -3.7072094
    [60,]  2.0574123 -3.2756732

``` r
plot(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try `kemeans()` on this input data `x`.

``` r
k<- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.200311 -3.007420
    2 -3.007420  3.200311

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 60.52457 60.52457
     (between_SS / total_SS =  90.5 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to access each component
result:

> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What component of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  3.200311 -3.007420
    2 -3.007420  3.200311

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col=c(1,2))
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
k<-kmeans(x,centers = 2)
plot(x,col= k$cluster)
points(k$centers,col="blue", pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4<- kmeans(x,centers = 4)
plot(x,col= k4$cluster)
points(k4$centers,col="blue", pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B** You need to tell me K-means the number of clusters (i.e. set
> `centers=2`)!!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans<- NULL

for(i in 1:10){
  #cat(i,"\n")
 km <- kmeans(x, centers = i)
 ans<- c(ans,km$tot.withinss)
}
```

``` r
plot(ans, typ="o", 
     xlab = "Number of clusters", 
     ylab = "Total sum of Squares Distance")
```

![](Class07_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R for Hierarchical Clustering is called
`hclust()`

This function does not take your “raw” data for clustering. You must
first build a “distance matrix” from your data and pass this as input
for `hclust()`.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8,col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our `hclust` object (our “tree” or “cluster dendrogram”) we
can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` arguments to `cutree()`

``` r
cutree(hc,k=4)
```

     [1] 1 2 1 2 2 1 1 1 1 1 2 2 2 1 2 2 1 2 1 1 2 2 2 2 1 2 1 1 2 1 3 4 3 3 4 3 4 4
    [39] 4 4 3 3 4 3 4 4 3 4 4 4 3 3 3 3 3 4 4 3 4 3

> Q. Make a plot of input data `x` with your clusters from `hclust()`
> (i.e. colored by cluster membership from cutting the tree)?

``` r
grps<- cutree(hc, h=8)
plot(x, col=grps)
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex datasets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

### Data import

The data is made available in csv format so we can use `read.csv()`

``` r
x<- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame named `x`?
> What R functions could you use to answer this question?

There are 17 rows and 4 columns in `x`. We can check this using
`dim(x)`, `nrow(x)`, and `ncol(x)`.

``` r
dim(x)
```

    [1] 17  4

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

> Q2. Which approach to solving the ‘row-names problem’ mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

I prefer using `read.csv(..., row.names = 1)` during data import rather
than deleting the first column after with `x <- x[,-1]`because if we run
the `x <- x[,-1]` code chunk multiple times this will delete a new
column of data each time.

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
library(tidyr)
library(tibble)
library(ggplot2)

x_long <- x |> 
  rownames_to_column("Food") |> 
  pivot_longer(cols = -Food, 
               names_to = "Country", 
               values_to = "Consumption")


head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-24-1.png)

> Q4: Changing what optional argument in the above ggplot() code results
> in a stacked barplot figure?

Changing position=“dodge” to position=“stack” results in a stacked
barplot.

``` r
ggplot(x_long) +
  aes(x=Country, y=Consumption, fill=Food) +
  geom_col(position="stack") +
  theme_bw() +
  theme(legend.position = "right",
        legend.key.size = unit(0.4, "cm"),
        legend.text = element_text(size = 8))
```

![](Class07_files/figure-commonmark/unnamed-chunk-25-1.png)

\##Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`
plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q5: We can use the pairs() function to generate all pairwise plots for
> our countries. Can you make sense of the following code and resulting
> figure? What does it mean if a given point lies on the diagonal for a
> given plot?

Each panel is comparing two countries and each colored dot is one of the
food categories. If a point lies on the diagonal it means both countries
consume equal amounts of that food. Points off the diagonal show
differences between countries.

``` r
library(pheatmap)
pheatmap(as.matrix(x))
```

![](Class07_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q6. Based on the pairs and heatmap figures, which countries cluster
> together and what does this suggest about their food consumption
> patterns? Can you easily tell what the main differences between N.
> Ireland and the other countries of the UK in terms of this data-set?

England, Wales, and Scotland cluster together, this suggestis they have
similar food consumption patterns. N. Ireland is most different from the
other three countries, which is hard to tell just from the pairs plot
but becomes clearer while looking at the heatmap.

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

\##PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`:

This function will require the transpose of our dataset

``` r
pca<- prcomp(t(x))
```

We can see how well our PCA results are doing in terms of the *varance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot)

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -4.894696e-14
    Wales     -240.52915 -224.646925 -56.475555  5.700024e-13
    Scotland   -91.86934  286.081786 -44.415495 -7.460785e-13
    N.Ireland  477.39164  -58.901862  -4.877895  2.321303e-13

``` r
library(ggplot2)

ggplot(pca$x)+
  aes(PC1,PC2)+
  geom_point(col=c("orange","red","blue","darkgreen"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-32-1.png)

> Q7. Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
library(ggplot2)
library(ggrepel)

ggplot(pca$x) +
  aes(PC1, PC2, label = rownames(pca$x)) +
  geom_point(col = c("orange", "red", "blue", "darkgreen"), size = 3) +
  geom_text_repel()
```

![](Class07_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q8. Customize your plot so that the colors of the country names match
> the colors in our UK and Ireland map and table at start of this
> document.

``` r
df <- as.data.frame(pca$x)
df$Country <- rownames(df)


my_cols <- c("orange", "red", "blue", "darkgreen")

ggplot(df) +
  aes(x = PC1, y = PC2, label = Country) +
  geom_point(size = 3, color = my_cols) +
  geom_text(vjust = -0.5, color = my_cols) +
  xlab("PC1 (67.4%)") +
  ylab("PC2 (29.1%)") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-34-1.png)

``` r
v <- round( pca$sdev^2/sum(pca$sdev^2) * 100 )
v
```

    [1] 67 29  4  0

``` r
z <- summary(pca)
z$importance
```

                                 PC1       PC2      PC3          PC4
    Standard deviation     324.15019 212.74780 73.87622 3.175833e-14
    Proportion of Variance   0.67444   0.29052  0.03503 0.000000e+00
    Cumulative Proportion    0.67444   0.96497  1.00000 1.000000e+00

``` r
variance_df <- data.frame(
  PC = factor(paste0("PC", 1:length(v)), levels = paste0("PC", 1:length(v))),
  Variance = v
)

ggplot(variance_df) +
  aes(x = PC, y = Variance) +
  geom_col(fill = "steelblue") +
  xlab("Principal Component") +
  ylab("Percent Variation") +
  theme_bw() +
  theme(axis.text.x = element_text(angle = 0))
```

![](Class07_files/figure-commonmark/unnamed-chunk-37-1.png)

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue") +
  xlab("PC1 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class07_files/figure-commonmark/unnamed-chunk-38-1.png)

> Q9: Generate a similar ‘loadings plot’ for PC2. What two food groups
> feature prominantely and what does PC2 maninly tell us about?

The two food groups that feature most prominently on PC2 are
Fresh_potatoes and Soft_drinks.PC2 shows the variation separating
Scotland from Wales.

``` r
ggplot(pca$rotation) +
  aes(x = PC2,
      y = reorder(rownames(pca$rotation), PC2)) +
  geom_col(fill = "steelblue") +
  xlab("PC2 Loading Score") +
  ylab("") +
  theme_bw() +
  theme(axis.text.y = element_text(size = 9))
```

![](Class07_files/figure-commonmark/unnamed-chunk-39-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our new result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.694538519
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.489884628
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.279023718
    Fish                -0.084414983 -0.050754947  0.03906481 -0.008483145
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.076097502
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.034101334
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248 -0.090972715
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237 -0.039901917
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.016719075
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902  0.030125166
    Processed_Veg       -0.036488269 -0.045451802  0.05289191 -0.013969507
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.184072217
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.191926714
    Beverages           -0.026187756 -0.030560542 -0.04135860  0.004831876
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.103508492
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.316290619
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001847469

``` r
ggplot(pca$rotation)+
  aes(PC1, row.names(pca$rotation))+
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-41-1.png)
