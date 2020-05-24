In this section, the major results and the interesting genes found during the project are presented. Other results from analyses that were then used by other methods, like the quality control of the original data, were instead presented in the different sections for the methods. The idea for this results page is to present the final and concluding results for the project in total.

## Functional annotation - eggNOG-mapper
The annotation using eggNOG-mapper found a lot of genes and the files containing the whole results can be found [here](https://github.com/JenniferJ95/Genome_Analysis/tree/master/analyses/04_annotation/functional_annotation/eggnogmapper). There is one xlsx file and one tsv file, both having the result from the same run. Figure 1 shows a sample of the information in the files, the parts shown here is the gene id, gene name, and description of the gene. 

![eggnog result](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/eggnog_result.png)

Figure 1: Result from eggNOG-mapper, showing gene id, gene name, and description for the found genes.

## Differential expression analysis - DESeq2 in R
From the analyses using DESeq2 several interesting genes were found where the expression levels had significant difference between the bats forelimbs and the hindlimbs. The ones examined in more detail was the ones found when picking out the genes that had adjusted p-value of less than 0.05, these 20 genes are presented in table 1. 

Furthermore, plots were made for each of the 20 genes visualizing the counts for them. All 20 plots for the different genes can be found [here](https://github.com/JenniferJ95/Genome_Analysis/tree/master/images_wiki/Plot_counts). On this page, two of them are shown in figure 2 and figure 3 to give an idea of how the plots look.

Table 1: Genes with adjusted p-value less than 0.05 and showed different expression levels for the forelimbs and the hindlimbs.

![table genes deseq2](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/deseq2_table.png)

![gene id 129485](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/Plot_counts/id129485.png)
Figure 2: Plot visualizing the counts for the gene with id 129485.

![gene id 130130](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/Plot_counts/id130130.png)
Figure 2: Plot visualizing the counts for the gene with id 130130.