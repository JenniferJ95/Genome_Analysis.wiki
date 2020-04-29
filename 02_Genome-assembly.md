# SOAPdenovo
SOAPdenovo was used to do the genome assembly because this dataset contains short-reads. In the command I ran, I specified kmer (-K option) to 49, this because they had kmer as 49 in the article. The result from the assembly were then to be checked using mummerplot.

# Nucmer
To create a file that MUMmerplot can have as input, I chose to use nucmer on the result I got from soapdenovo. Nucmer use mummer and find all possible unique matches. Then this can be used in mummerplot.

# MUMmerplot
I used mummerplot to get a plot to show how good the assembly was that I got from the assembly made my soapdenovo. 