In this section, the major results and the interesting genes found during the project are presented. Other results from analyses that were then used by other methods, like the quality control of the original data, were instead presented in the different sections for the methods. The idea for this results page is to present the final and concluding results for the project in total.

## Functional annotation - eggNOG-mapper
The annotation using eggNOG-mapper found a lot of genes and the files containing the whole results can be found [here](https://github.com/JenniferJ95/Genome_Analysis/tree/master/analyses/04_annotation/functional_annotation/eggnogmapper). There is one xlsx file and one tsv file, both having the result from the same run. The gene id is found in the second column, the gene name in the sixth column, and the last column contains a description for the gene that was found. 


reverse transcriptase
Coiled-coil domain-containing protein
RAD9 checkpoint clamp component B
Receptor for ATP that acts as a ligand-gated ion channel
CUT
RasGAP-activating-like protein 1
phosphatase non-receptor type 11
RBPJ-interacting and tubulin-associated protein
RBPJ-interacting and tubulin-associated
ATP-binding Cassette (ABC) Superfamily. Source PGD
ATP-binding Cassette (ABC) Superfamily. Source PGD
Acyl-CoA dehydrogenase family member 10
DEAD (Asp-Glu-Ala-Asp) box polypeptide 54
ATP-dependent RNA helicase DDX54
DEAD (Asp-Glu-Ala-Asp) box polypeptide 54
DEAD (Asp-Glu-Ala-Asp) box polypeptide 54
kinase-activated protein kinase 5
kinase-activated protein kinase 5
kinase-activated protein kinase 5
E3 ubiquitin-protein ligase HECTD4
E3 ubiquitin-protein ligase HECTD4
E3 ubiquitin protein ligase 4
E3 ubiquitin-protein ligase HECTD4
E3 ubiquitin-protein ligase HECTD4
Domain Homologous to E6-AP Carboxyl Terminus with
E3 ubiquitin-protein ligase HECTD4
Domain Homologous to E6-AP Carboxyl Terminus with
E3 ubiquitin-protein ligase HECTD4
Domain Homologous to E6-AP Carboxyl Terminus with
E3 ubiquitin-protein ligase HECTD4
Domain Homologous to E6-AP Carboxyl Terminus with
E3 ubiquitin-protein ligase HECTD4
E3 ubiquitin-protein ligase HECTD4
E3 ubiquitin-protein ligase DTX1
Reverse transcriptase (RNA-dependent DNA polymerase)
RasGAP-activating-like protein 1
Endonuclease-reverse transcriptase
IQ domain-containing protein D
RasGAP-activating-like protein 1


## Differential expression analysis - DESeq2 in R
From the analyses using DESeq2 several interesting genes were found where the expression levels had significant difference between the bats forelimbs and the hindlimbs. The ones examined in more detail was the ones found when picking out the genes that had adjusted p-value of less than 0.05, these 20 genes are presented in table 1. 

Furthermore, plots were made for each of the 20 genes visualizing the counts for them. All 20 plots for the different genes can be found [here](https://github.com/JenniferJ95/Genome_Analysis/tree/master/images_wiki/Plot_counts). On this page, two of them are shown in figure 1 and figure 2 to give an idea of how the plots look without putting all 20 up. 

Table 1: Genes with adjusted p-value less than 0.05 and showed different expression levels for the forelimbs and the hindlimbs.

![table genes deseq2](https://github.com/JenniferJ95/Genome_Analysis/blob/master/images_wiki/deseq2_table.png)

