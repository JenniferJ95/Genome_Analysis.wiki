After doing the assemblies, the next step is to find out what genetic elements there are in the genome for the organism. This is done both by doing a structural annotation and a functional annotation. The structural annotation is made to find the physical regions in a genome, interesting regions to find can be e.g. parts coding for genes, and repetitive sequences. Functional annotation has to do with the biology for the genes, it can be the genes biological function, subcellular location etc.

## Structural annotation - Maker2
Maker2 is a tool used to do genome annotation and predict genes in a genome, it can be used for both eukaryotic- and prokaryotic genomes. 

In this project the pipeline presented [here](https://reslp.github.io/blog/My-MAKER-Pipeline/) was followed. All the commands for this were done using the batch scripts [11_maker2.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/11_maker2.sh) and [12_maker2_2.sh](https://github.com/JenniferJ95/Genome_Analysis/blob/master/codes/12_maker2_2.sh). The scrips were run several times, with the different commands commented and uncommented dependent on which step was done at the specific time. This simply to not end up with a huge amount of scripts. The time reservation for the nodes was also changed in the script between runs when necessary. 

Unfortunately, this step was not successful. When following the [pipeline](https://reslp.github.io/blog/My-MAKER-Pipeline/), I always just got to step 4 which was to create another set of hmms with SNAP. Each time I did this, I just ended up with empty files for _genome.ann_ and _genome.dna_. I could not find out what caused this and therefore I could not complete the structural annotation. So because of this I had to move on and use the files for this that we had available from before. 

## Functional annotation - eggNOG-mapper
EggNOG-mapper is an [online](http://eggnog-mapper.embl.de) tool used to make a functional annotation of a genome. 

The sequence file used as input for this step was [Trinity-GG.fasta](https://github.com/JenniferJ95/Genome_Analysis/blob/master/analyses/03_rna_assembly/trinity/trinity_out_dir/Trinity-GG.fasta), which was the output from Trinity and the transcriptome assembly. The taxonomic scope was set to Chiroptera, which is the taxonomic order for bats. Moreover, orthology restrictions were set to 'Transfer annotations from one-to-one orthology only.

The results from the eggNOG-mapper were downloaded as an excel file and the output looked good. The annotation seemed to have worked because it found several genes. A presentation of these results can be found in the [Results](https://github.com/JenniferJ95/Genome_Analysis/wiki/Results) section. 