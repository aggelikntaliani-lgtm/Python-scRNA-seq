This code file is compementary to the scRNA seq analysis of Rstudio file, because it contains an extra analysis of doublet removal, using training models. 

Data from the publication : ¨ A molecular single-cell lung atlas of lethal COVID-19¨

#doublet removal (scvi model, solo model, filtering)
#preprocessing (MT-, ribo_genes, sorting) 
#remove outliers (QC metrics: violin plot-->filtering)
![Violin_Plot_For_Filtering](violin_plot_for_filtering.png)
#Normalization (log counts)
#clustering (statistics, variability graph --> filtering, normalization, umap-->leidenalg)
![Variance_Plot](variance_plot.png)
![Clustering](clustering.png)
