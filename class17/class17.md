# Class 17 - Online
David Gooding

``` r
data <- read.csv("373531-SampleGenotypes-Homo_sapiens_Variation_Sample_rs8067378 (2).csv")
head(data)
```

      Sample..Male.Female.Unknown. Genotype..forward.strand. Population.s. Father
    1                  NA19648 (F)                       A|A ALL, AMR, MXL      -
    2                  NA19649 (M)                       G|G ALL, AMR, MXL      -
    3                  NA19651 (F)                       A|A ALL, AMR, MXL      -
    4                  NA19652 (M)                       G|G ALL, AMR, MXL      -
    5                  NA19654 (F)                       G|G ALL, AMR, MXL      -
    6                  NA19655 (M)                       A|G ALL, AMR, MXL      -
      Mother
    1      -
    2      -
    3      -
    4      -
    5      -
    6      -

``` r
colnames(data)
```

    [1] "Sample..Male.Female.Unknown." "Genotype..forward.strand."   
    [3] "Population.s."                "Father"                      
    [5] "Mother"                      

Sort the data

``` r
mxl <- data[grepl("MXL", data[[3]]), ]
table(mxl[[2]])
```

    A|A A|G G|A G|G 
     22  21  12   9 

``` r
sum(mxl[[2]] == "G|G") / nrow(mxl)
```

    [1] 0.140625

``` r
sum(mxl[[2]] == "G|G") / nrow(mxl) * 100
```

    [1] 14.0625

> Q14. Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3? Hint: An
> example boxplot is provided overleaf – yours does not need to be as
> polished as this one

``` r
data <- read.table("https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt",
                   header = TRUE)

head(data)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
table(data[,2])
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(data[,3], data[,2], median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

``` r
boxplot(data[,3] ~ data[,2],
        xlab = "Genotype",
        ylab = "ORMDL3 Expression",
        main = "ORMDL3 Expression by Genotype",
        col = c("lightblue", "lightgreen", "pink"))
```

![](class17_files/figure-commonmark/unnamed-chunk-3-1.png)

The A/A genotype have higher ORMDL3 expression than the G/G genotype.
The SNP is associated seems to change in ORMDL3 expression.
