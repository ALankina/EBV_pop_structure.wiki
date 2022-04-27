Welcome to the EBV_pop_structure wiki!


key analyses, the steps

1. Generate a big'ol alignment with metadata per sample -> year / continent / country / sample tissue
2. HMMcluster -> regions of structure
3. MDS (metric - cmdscale R package, non-metric Vegan R package)
  for : whole genomes, each region, and whats left ("conserved")
4. Phylogeny as above too iqtree GTR gamma heterogeneity
5. admixture for whole genome and conserved