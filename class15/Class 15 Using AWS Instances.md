# Class 15: Using AWS Instances
David Goodinng

## Background

The goal of this hands-on session is to run you through a demonstration
of using the command line on an Amazon Web Service (AWS) (Figure 1)
instance to do some familiar bioinformatics analysis.

Our previous Section 1 of this lab covered how to launch your own AWS
Elastic Compute Cloud (a.k.a. EC2) virtual machine instance and connect
to it via SSH. You will need to have completed that section before you
can do this one.

## Used AWS Instances to Process Data

This resuling with the data *“mm-second.x.zerbafish.tsv”*

> Nano is a simple text editor Some key UNIX commands include - pwd:
> Print Working dir - cd: Change Directory - ls: List files in current
> Dir - mkdir: make a new Dir - less: Pager to display/read txt files (q
> to exit) - rm: Remove (be careful it will delete everything)

> Change the permissions on our AWS keyhole: chmod 400
> “~/Downloads/bimm143_dave.pem”

> KEY=~/Downloads/bimm143_dave.pem
> SERVER=“ubuntu@ec2-54-149-29-48.us-west-2.compute.amazonaws.com” ssh
> -I \$KEY \$SERVER scp -i \$KEY
> \$SERVER:~/home/ubuntu/work/mm-second.x.zebrafish.tsv .

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

> A:It always you to access all files that have a same class/grouping
> \*(anything you want to do to multiple items)

> Q2.How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

> > A:grep -c “\>” mouse.1.protein.faa -\> 57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

> A:It would print out the first 11 lines into the terminal, rather than
> saving it to saving it to a new file

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

> A:It would duplicate the files, so instead of having 11 lines in the
> file, there would be 22 if the command was ran twice

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

> A:grep -c “\>” mm-second.fa -\> 95

## Analyze your results in R

Back on your own machine you can open a new RStudio project where you
are typically storing all your class work to date. Start a new quarto
document and use it to read your TSV results `mm-second.x.zebrafish.tsv`
file into R.

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total? 52447

``` r
res <- read.delim("mm-second.x.zebrafish.tsv",
                  header = FALSE)

colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")

nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)

ggplot(res, aes(x = bitscore)) +
  geom_histogram(bins = 30) +
  labs(title = "Distribution of BLAST Bitscores",
       x = "Bitscore",
       y = "Frequency")
```

![](Class-15-Using-AWS-Instances_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
library(ggplot2)

ggplot(res, aes(x = pident, y = bitscore)) +
  geom_point(alpha = 0.3) +
  labs(title = "Percent Identity vs. BLAST Bitscore",
       x = "Percent Identity (%)",
       y = "Bitscore")
```

![](Class-15-Using-AWS-Instances_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q9. Finally, generate the following plot with associated trend line?

``` r
library(ggplot2)

ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.2, color = "black") +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    x = "Percent Identity * Alignment Length",
    y = "Bit Score"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class-15-Using-AWS-Instances_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
library(ggplot2)

ggplot(res, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.2, color = "black") +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  labs(
    x = "Percent Identity * Alignment Length",
    y = "-log(E-value)"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](Class-15-Using-AWS-Instances_files/figure-commonmark/unnamed-chunk-5-1.png)
