This code file is compementary to the scRNA seq analysis of Rstudio file, because it contains an extra analysis of doublet removal, using training models. 

Data from the publication : ¨ A molecular single-cell lung atlas of lethal COVID-19¨

#doublet removal (scvi model, solo model, filtering)
#preprocessing (MT-, ribo_genes, sorting) 
#remove outliers (QC metrics: violin plot-->filtering)
![Violin_Plot_For_Filtering](violin_plot_for_filtering.png)

Figure1: Visualization of different counts to filter out the outliers. 

#Normalization (log counts)

#clustering (statistics, variability graph --> filtering, normalization, umap-->leidenalg)
![Variance_Plot](variance_plot.png)

Figure2: Visualization of high valiable cells for further filtering.

![Clustering](clustering.png)

Figure3: Clustering Plot. 
