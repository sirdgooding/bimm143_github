# Class 16: Analyzing sequencing data in the cloud
David Gooding

## Background

In bioinformatics we often need to analyze data-sets that are too large
(or would take too long) to analyze on our local lab computers. The goal
of this hands-on session is to show you how to obtain and work with
large biomolecular sequencing data-sets using cloud computing resources.
In particular, we will query, download, decompress and analyze data from
NCBI’s main Sequence Read Archive (SRA) the world’s largest publicly
available repository of high throughput sequencing data.

To get started, I will need to launch the AWS Instance
(https://awsed.ucsd.edu/)

> Q1. Can I build and connect to AWS instance?

Connection instructions from AWS webpage

    chmod 400 "bimm143_dave.pem"
    ssh -i "bimm143_dave.pem" ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com

``` bash
KEY=~/Downloads/bimm143_dave.pem
SERVER=ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com

echo $KEY $SERVER
```

    /Users/dave/Downloads/bimm143_dave.pem ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com

chmod 400 \$KEY

`ssh -i $KEY $SERVER`

First move to where my “Key” is using `cd` `cd ~/Downloads`

Check this cd worked `pwd`

Then run the `ssh` connection command
`ssh -i "bimm143_dave.pem" ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> computer?

In a new terminal on my laptop, I will: First move to where my “Key” is
using `cd` `cd ~/Downloads`

Check this cd worked `pwd`

scp -i \$KEY \$SERVER:remote_file local_file . Then run the `scp`
connection command
`scp -i "bimm143_dave.pem" ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now run `scp` to the remote machine:

scp -i \$KEY local.md \$SERVER:.

`scp -i "bimm143_dave.pem" local.md ubuntu@ec2-35-89-62-242.us-west-2.compute.amazonaws.com:torture.md`

------------------------------------------------------------------------

## !! Remeber to STOP Your AWS Instance !!

------------------------------------------------------------------------

# GitHub CoPiliot Play

``` r
#Make a vector x with 1 to 5
x <- 1:5

x
```

    [1] 1 2 3 4 5

``` r
# Add 10 to x
x <- x + 10

x
```

    [1] 11 12 13 14 15

Plot x

``` r
plot(x)
```

![](Class16_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
# q: What is the defiention of varience?
# A: The variance is the average of the squared differences from the mean.
```

\##Practice: Calculating GC Content with Copilot

Important

> Q. Write an R function called gc_content() with the help of GitHub
> Copilot.

Your function should take one input, a DNA sequence supplied as a single
string, and return the percentage of bases that are G or C as a number.

First make a test sqeuence where I know what the answer should be.

``` r
s1 <- "ATGC"
```

With CoPilot’s help, I wrote the following function to calculate the GC
content of a DNA sequence:

``` r
gc_content <- function(dna_sequence) {
  # Convert the sequence to uppercase to ensure consistency
  dna_sequence <- toupper(dna_sequence)
  
  # Count the number of G and C bases
  g_count <- sum(strsplit(dna_sequence, NULL)[[1]] == "G")
  c_count <- sum(strsplit(dna_sequence, NULL)[[1]] == "C")
  
  # Calculate the total length of the sequence
  total_length <- nchar(dna_sequence)
  
  # Calculate the GC content percentage
  gc_percentage <- ((g_count + c_count) / total_length) * 100
  
  return(gc_percentage)
}


#Test a longer sequence with known GC content 30 characters long with a known GC content of 50% (15 G/C out of 30 total bases).
s2 <- "ATGCGATCGATCGATCGATCGATCGATCGA"
nchar(s2)
```

    [1] 30

``` r
gc_content(s1)
```

    [1] 50

``` r
gc_content(s2)
```

    [1] 50

``` r
gc_content("AAAA")
```

    [1] 0

``` r
gc_content("GCCG")
```

    [1] 100

``` r
gc_content("AtgC")
```

    [1] 50

``` r
gc_content("AATGC")
```

    [1] 40

I accept CoPilot’s suggestion and run the function on my test sequence
`s1`. The expected output is 50% since there are 2 G/C bases out of 4
total bases. This leads me to trust the code and I can now use it to
calculate the GC content of other sequences.

Adding photos of my unquie watch:
