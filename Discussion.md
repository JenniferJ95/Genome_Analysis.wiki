This page will present a discussion and interpretation about the genes presented on the [Results](https://github.com/JenniferJ95/Genome_Analysis/wiki/Results) page, as well as a short discussion about the project in general. 

### Genes from eggNOG-mapper
As seen in figure 1 on the [Results](https://github.com/JenniferJ95/Genome_Analysis/wiki/Results) page, several genes were duplicated in the result. This could occur because of several aspects, one of them being that orthologs for the gene were found in several other species or taxonomic levels. The genes that had gene names were looked up at [GenBank](https://www.ncbi.nlm.nih.gov/genbank/). None of them seemed to have an impact on the development of limbs. Most of them had with signaling or transportation in cells to do. The gene HECTD4 was said to be expressed in a lot of tissues, e.g. bone marrow, and that was the most interesting thing found for the genes in the result. If one wants to read more about this gene, one can reach the page on GenBank for the gene [here](https://www.ncbi.nlm.nih.gov/gene/283450).

None of the genes found in eggNOG-mapper was mentioned in the paper either, which is why I decided to not go any further into the analysis of these genes. 

### Genes from differential expression analysis
The genes found in the differential expression analysis were presented in the [Results](https://github.com/JenniferJ95/Genome_Analysis/wiki/Results) page. In table 1, the gene id's, gene names, and the log 2 fold change for each gene were presented for the genes having different levels of expression in the forelimb and the hindlimb of the bats. When looking at the log 2 fold change one can see if the gene had more expression in the hindlimb or the forelimb. All genes having a negative log 2 fold change had more expression in the forelimb than the hindlimb, and the ones with a positive log 2 fold change had more expression in the hindlimb than the forelimb. Furthermore, all genes having a gene name starting with _'LOC'_ followed by numbers, are unknown open reading frames for genes. This means that they have not yet been characterized and we don't know what they are coding for. 

The genes that had gene names were more closely looked up at e.g. [GenBank](https://www.ncbi.nlm.nih.gov/genbank/) and a summary of their functions will be presented here. 

**P2RX7**: This gene was found to have more expression in the forelimb than the hindlimb. And this is a gene which products are receptors for ATP and has the function as ligand-gated ion channels. This has to do with cellular activity and can lead to changes in gene expression according to [this](https://www.ncbi.nlm.nih.gov/gene/5027) page on GenBank. P2RX7 was not mentioned in the article, but could have a higher expression level in the forelimbs due do more cellular activity in the forelimb than the hindlimbs. 

**ARPC3**: Also a gene that had a higher expression in the forelimb than the hindlimb. This is a gene that has been conserved through evolution and has been found in several other mammals. It says [here](https://www.ncbi.nlm.nih.gov/gene/10094) that it codes for a subunit of a protein complex, which works with the control of actin polymerization in cells. This could mean that the forelimbs are growing more than the hindlimb and therefore this gene has a higher expression level. ARPC3 was not mentioned in the paper.

**GPN3**: Had a higher expression level in forelimb than hindlimb. It encodes for a GTPase and according to [UniProt](https://www.uniprot.org/uniprot/Q9UHW5), it is required for proper localization of RNA polymerase 2. GPN3 was not mentioned in the paper. 

**FAM216A**: I couldn't find any relevant information about this gene. It was not mentioned in the article but according to my analysis it had a higher expression in the forelimb than the hindlimb.

**VPS29**: Showed a higher expression level in the forelimb. This gene was not mentioned in the paper. It encodes for a protein involved in the transportation of protein from endosomes to the Golgi network.

**PPP1CC**: This gene had a high expression level in the forelimb. It was not mentioned in the article. But it is said to code for a protein that belongs to the protein phosphatase family and it regulates several cellular processes. One of them being cell division. This is yet another proof of the forelimb having more cell divisions than the hindlimb and hence a faster growth rate. 

**CUX2**: CUX2 was shown in figure 2 and plot (c) in the paper and was one of the genes they had seen had different expression levels in the forelimb and hindlimb. And during my project this showed to have a higher expression level in the hindlimb. This is a [gene](https://www.ncbi.nlm.nih.gov/gene/23316) that has different domains that are DNA-binding motifs. Proteins with DNA-binding domains can have the function that they regulate transcription and hence which genes are expressed and when. Therefore, it is likely that this gene impacts other genes that have to do with the development of the hindlimbs. 

**FAM109A**: A gene with a higher expression level in the hindlimb. It codes for a protein that regulates actin polymerization. This means it has a similar function to the gene ARPC3 that had a higher expression level in the forelimb. FAM109A was not mentioned in the article.

**MAPKAPK5**: The only gene that was found both by eggNOG-mapper and the differential expression analysis, however, it was not mentioned in the paper. It showed a higher expression level in the forelimb than the hindlimb. It was not mentioned in the paper and the protein it encodes is a tumor suppressor.

**TMEM116**: Showed a higher expression level in the forelimb. It codes for a transmembrane protein, and I was not able to find any more information about the protein than that. TMEM116 was not mentioned in the article. 

**RPL6**: This is a gene that was mentioned in the paper in figure 5, plot (b). During my project it was found to have a higher expression level in the forelimb. RPL6 codes for a protein that is part of the 60S ribosomal subunit and hence, indirectly, has to do with translation. 

**TBX5**: A gene that may be the most interesting one found during my project and it was shown to have a higher expression level in the forelimb. TBX5 is discussed a lot in the paper and has evidence of being required for the development of the forelimb. It is needed for the forelimb bud initiation. A limb bud is an early stage of the development of limbs for vertebrates. TBX5 is therefore, the gene found during my project with the strongest evidence of really being a true result. 

### Conclusions
There were three genes found in the differential expression analysis that was also mentioned in the paper from their analysis. RPL6 and TBX5 were two of them, and these genes had a higher expression level in the forelimb than the hindlimb. The third gene was CUX2 and this one had a higher expression level in the hindlimb. 

From the annotation there were not any useful results. The eggNOG-mapper (functional annotation) didn't find any genes that were mentioned in the paper or otherwise seemed to have interesting functions connected to the development of the limbs. The structural annotation with Maker2 was not successful in this case and hence, did not generate any results at all.

### Improvements
If there was more time, I would have liked to do several of the analyses again and try out different parameters than was used during the project. This to see if this would have any impact on the results. It is really frustrating that the structural annotation did not work, and this is something I would have wanted to look into more. Maybe there was something wrong with the previous steps that I did wrong or the error was because of something else. 

Moreover, it would have been fun to do some of the extra analyses, which I did not have time for. E.g. I think that the ChIP-seq analysis for epigenomics would have been nice to try out. 

Even though there was a lot of error with some parts during the project and the structural annotation that did not work at all for me, I feel that I have learned a lot during this project. Not only about the specific tools but also how to understand how to use new tools I have never worked with before. 