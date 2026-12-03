# Class07: Machine Learning 1
David Gooding

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” K means clustering is called `kmeans()`

Before we go too deep let’s make up some “simple” data you can cluster
and know if we are getting good results or not. To do that we use the
`rnorm()` function

``` r
rnorm(10)
```

     [1]  1.6525651 -0.2593063  0.0610698  0.6953441  0.1618367 -0.1794872
     [7]  1.3212449  0.2673664  2.4193563 -0.6131072

``` r
hist( rnorm(10000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at -3 and +3.

``` r
tmp <- c(rnorm(30, mean = -3), rnorm(30, mean=+3))

x <- cbind(x= tmp, y= rev(tmp))

plot(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-3-1.png)

Now try `kmeans()` on this input data `x`

``` r
k <- kmeans(x, centers = 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.856009  3.094202
    2  3.094202 -2.856009

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 59.66116 59.66116
     (between_SS / total_SS =  89.9 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get the results we can use `k$size` etc. to access each component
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

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1 -2.856009  3.094202
    2  3.094202 -2.856009

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x, col = k$cluster)
points(k$centers, col= "blue", pch= 15)
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k <- kmeans(x, centers = 4)
k
```

    K-means clustering with 4 clusters of sizes 20, 20, 10, 10

    Cluster means:
              x         y
    1 -2.667481  3.711784
    2  3.711784 -2.667481
    3 -3.233064  1.859037
    4  1.859037 -3.233064

    Clustering vector:
     [1] 1 1 3 1 1 3 3 1 1 1 1 1 3 1 1 1 1 3 3 3 1 3 3 1 1 1 1 1 1 3 4 2 2 2 2 2 2 4
    [39] 4 2 4 4 4 2 2 2 2 4 2 2 2 2 2 4 4 2 2 4 2 2

    Within cluster sum of squares by cluster:
    [1] 20.29431 20.29431 14.34982 14.34982
     (between_SS / total_SS =  94.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

Now for the plot.

``` r
plot(x, col = k$cluster)
points(k$centers, col= "blue", pch= 15)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> **N.B** You need to tell K-means the number of cluster (i.e set
> ’center=2\`)!!

One approuch is to try different values for `centers` and pick the best
one:

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i,"\n")
km <- kmeans(x, centers = i)
ans <- c(ans,km$tot.withinss)
}
```

``` r
plot(ans, type = "o",
     xlab= "Number of clusters",
     ylab= "Total sum of Square Distance")
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

## Hierarchical Clustering

The main function in “base” R for is called `hclust()`

This function does not take your “raw” data for clusting. You must first
build a “distance matrix” from your data and pass this as input for
`hclust()`.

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
abline(h=8, col= "red")
```

![](class07_files/figure-commonmark/unnamed-chunk-14-1.png)

Once we have our `hclust()` object (our “tree”) we can “cut” the tree to
reavel the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either `h=` or `k=` to `cutree()`

``` r
grps <- cutree(hc, h=8)
```

> Q. Make. plot of input data `x` with your clusters from `hcluster()`

``` r
plot(x, col = grps)
```

![](class07_files/figure-commonmark/unnamed-chunk-17-1.png)

## (PCA): Principle Component Analysis

PCA is a dimensionality reduction method that is popular for realing
patterns in complex data sets.

### Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends of some regions being distinct from
others.

### Data Import

The data is made avaible in CSV format so we use `read.csv()`:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names = 1)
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

> Q1. How many rows and columns are in your new data frame named x? What
> R functions could you use to answer this questions?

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

Answered in class…

Some plots:

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

> Q3: Changing what optional argument in the above barplot() function
> results in the following plot?

Change to “False”

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

### Pairs plots and heatmaps

One plot can be useful for relativly small datasets is a `pairs()` plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

> **Kep-point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcom()`:

This function will require the transpose of our dataset.

``` r
pca <- prcomp(t(x))
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

We can see how well our PCA results are doing in terms of the *variance
captured* from the original data in each PC.

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a result
figure often called a PCA okt or a score-plot.

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) + 
  aes(PC1, PC2) +
  geom_point(col= c("orange", "red", "blue", "darkgreen"))
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `psa$xrotation`
competent of our result object:

``` r
ggplot(pca$rotation) +
  aes(x = PC1, 
      y = reorder(rownames(pca$rotation), PC1)) +
  geom_col(fill = "steelblue")
```

![](class07_files/figure-commonmark/unnamed-chunk-27-1.png)
