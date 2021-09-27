# A guide to perform a standard workflow for cilinical study with EasyMicroPlot package
Note: EasyMicroPlot packages aims to provide an easy-to-use microbiome analysis tool on R platform that accomplishes the core tasks of metagenomic down-stream analysis, specially designed by screening popular microbial analysis and visualization metric in recent clinic studies. In present study, we collected 694 bio-samples from Guangdong Gut Microbiome Project, and performed a series of standard workflow to reveal the influence of diet on gut microbiota and proved EMP package powerful ability and excellent convenience to address problems in this filed.

## Step 1: Install R and EMP package. 

Note:Users need to install R and R studio platform first.

### INSTALLATION 

	if(! require("devtools")) install.packages("devtools")
	library(devtools)
	install_github("xielab2017/EasyMicroPlot",subdir='Version_0.4.9')

## Step 2: Prepare demo data including Meta data and Microbial relative abundance.
Users could download data in Demo folder at this address `Tutorial data`containing 7 files.

Files name|Numbers|Info
---|---|---|
raw_meta.txt|1|Subjects-related information including various feature and clinic results without filter (**Only for test in meta_summary**)
meta.txt|1|Subjects-related information including various feature and clinic results (**Necessary**)
filtered_otu_table_even_L*.txt|6|Bacterial relative abundance at phylum, class, order, family, genus and species level (**Necessary**)

## Step 3: Start meta-data analysis.
Note:Deposit demo files into one folder and set here as the working directory for R.

### 3.1 Meta data summary and regroup according to diet and MetS status.


### 3.1.1 Read meta data and define the features 
```
>library(EasyMicroPlot)  
>raw_meta <- read.table('raw_meta.txt',header=T)
>meta <- read.table('meta.txt',header=T)
```


### 3.1.2 Generate a brief view about missing value
```
>data_summary <- meta_summary(raw_meta ,estimate_group = 'MetS',
                              missing_plot = T,width = 10,height = 8)
```

<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/missing_plot.png" width="80%" height="80%" />
</div>




### 3.1.3 Generate a three-line table format for meta data
```
>data_summary$summary_table
```


<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/tables.png" width="50%" height="50%" />
</div>

### 3.2 Regroup samples according to diet structure in meta data
>`meta_regroup` is designed to handle huge amounts of meta-data help decide groups using various cluster method and 26 evaluation algorithms

>`meta_regroup` is constructed based on package 'NbClust' and support kinds of cluster method.  

>Detailed information could be found at https://cran.r-project.org/web/packages/NbClust/NbClust.pdf

Function|Method|Distance
---|---|---|
Cluster|ward.D, ward.D2, single, complete, average, mcquitty, median, centroid, kmeans|euclidean, maximum, manhattan, canberra, binary, minkowski 
Estimate indices|kl,ch,hartigan,ccc,scott,marriot,trcovw,tracew,friedman,rubin,cindex,db,silhouette,duda,pseudot2,beale,ratkowsky,ball,ptbiserial, frey, mcclain, dunn, hubert, sdindex, dindex, sdbw




```
>c_str <- c('MetS')
>c_con <- colnames(meta)[!colnames(meta)%in%c('SampleID','MetS','Diarrhea',
                                              'Astriction','Antibiotics','Synbiotics')]
>data_regroup <- meta_regroup(data = meta, new_col_id = 'Group',col_str = c_str,
                             col_num = c_con,
                             keep_col = 'SampleID',regroup = F,clust_min = 2,clust_max = 9)
*********************************************************************** 
*** : The best number of clusters for Continuous variable data is  2 
 
*** : The best number of clusters for Categorical variable data is  2 
 

                   ***** Conclusion *****                            
 
***:  According to the majority rule, the best number of clusters is  4 
 
 
*********************************************************************** 
>data_regroup$regroup_info$data_num_clust_plot
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/vote.png" width="50%" height="50%" />
</div>

## Step 4: Start Micro-data analysis.
Note:Each individual module of EasyMicroPlot is a standalone program, and users could utilize part of them without dependence.

### 4.1 Generate core bacterial taxa according to minimum relative abundance and prevalence in each group
> `data_filter` could identify bacterial level by it self and Generate core bacterial taxa at different level.
>`pattern` parameter is used to search data in workspace. Users could only analysis data at specific level using this.

>`min_relative` is a threshold, under which relative abundance of bacteria taxa will be forced to 0.

>`min_ratio ` is a threshold, which means bacteria taxa will be excluded when its prevalence below this in every group.
```
>mapping <- data_regroup$regroup_data
>core_data <- data_filter(dir = '.',min_relative = 0.001, min_ratio = 0.7, 
                          design = mapping, pattern = 'L')
```


### 4.2 Alpha diversity
Note:`alpha_plot` support Student's t test and One way Analysis of Variance together with Post Hoc test including HSD, LSD, duncan, scheffe, REGW and SNK.
```
>alpha_re=alpha_plot(dir = '.',seed = 123,min_relative = 0.001,min_ratio = 0.7,
              design =new_mapping ,pattern = '_L7',method = 'LSD',
              output = F, html_out = F)	
>alpha_re=alpha_plot(dir = '.',seed = 123,min_relative = 0.001,min_ratio = 0.7,
              design =new_mapping ,pattern = '_L7',method = 'ttest',
              output = F, html_out = F)	
>alpha_re$plot$species$pic$Total
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/alpha_lsd.png" width="50%" height="50%" /><img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/alpha_ttest.png" width="50%" height="50%" />
</div>

```
>alpha_re$plot$species$html$Total
```
> `alpha_plot` also provide interactive plot and users could set the `html_out` parameter as `TRUE`.
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/alpha_html.png" width="80%" height="80%" />
</div>

### 4.3 Beta diversity
Note:`beta_plot` not only provide three aspect of PCoA including bray(Default),manhattan, euclidean, canberra, clark, kulczynski, jaccard, gower, altGower, morisita, horn, mountford, raup, binomial, chao, cao or mahalanobis, but also calculated the statistics result.
```
>beta_result=beta_plot(dir = '.',min_relative = 0.001,min_ratio = 0.7,
                      design = mapping,adjust = T,pattern = '_L7',
                      html_out = F,output=F,seed = 123,distance = 'bray',
                      method = 'LSD')
>beta_result$plot$species$pic$p12
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/bray-12.png" width="80%" height="80%" />
</div>


```
>beta_result$plot$species$test$PC2_test
 
                        difference pvalue signif.          LCL        UCL
Cases_1 - Cases_2      0.082836235 0.0216       *  0.012225252 0.15344722
Cases_1 - Control_1    0.072479205 0.0439       *  0.001997563 0.14296085
Cases_1 - Control_2    0.070359334 0.0310       *  0.006453397 0.13426527
Cases_2 - Control_1   -0.010357030 0.6964         -0.062502152 0.04178809
Cases_2 - Control_2   -0.012476901 0.5673         -0.055318711 0.03036491
Control_1 - Control_2 -0.002119871 0.9222         -0.044748167 0.04050842
```

### 4.4 Structure plot
Note: `structure_plot` is designed to filter data and making structure plot for Top abundance.

>`structure_plot` could identify top number according to mean(Default),median, max, min. 

>`estimate_group` allow users choosing groups in consideration for top abundance selection.

```
>library(ggplot2)
>newtheme_vertical=newtheme_slope=theme(axis.text.x =element_text(angle = 90, hjust = -1),
                                       axis.title=element_text(size=15,face="bold",colour = 'black'))
>barplot=structure_plot(dir = '.',min_relative = 0.001,min_ratio = 0.7,
                       design = mapping,num = 10,pattern = '_L7',
                       output = F,mytheme =  newtheme_vertical,measure = 'Others')

>barplot$pic$species$barplot$Control_1

```
>`structure_plot` support grammar of `ggplot2`, and users could design this freely.
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/str.png" width="80%" height="80%" />
</div>


### 4.4 Co-Occurrence plot
Note:`cooc_plot` could filtering data and making co-occurrence plot which will be generated in the workspace directly using `cooc_output=True`
```
>cooc_result=cooc_plot(dir = '.',min_relative = 0.001,min_ratio = 0.7,
                      cooc_output = T,design = mapping,pattern = '_L7',cooc_r = 0.3,
                      vertex.size = 15,vertex.label.cex = 0.5,set_color_level = 'phylum')
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/cooc.png" width="80%" height="80%" />
</div>

```
>cooc_plot_each(cooc_result$plot$Control_1$species,cooc_output=F, vertex.size = 20,
               vertex.label.cex =0.5, edge.width =4 )
```
>Users could plot each group with specific parameter using `cooc_plot_each`.
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/cooc_each.png" width="80%" height="80%" />
</div>



```
>result$cooc_profile$species
>cooc_result$cooc_profile$species
          num.vertices num.edges transitivity centralization_degree graph_density
Control_1           19        40    0.5660377             0.1549708     0.2339181
Control_2           20        37    0.7500000             0.1210526     0.1947368
Cases_2             21        45    0.5344828             0.1357143     0.2142857
Cases_1             18        53    0.6315789             0.3006536     0.3464052
```
>` cooc_plot` provide a series of network metrics for analysis.

### 4.5 Random forest model for key taxa screening
Note:`RFCV` provide Random forest model together with cross-validation to screen potential key taxa.

> `cut-off` for the optimal biomarkers is determined by consideration of lowest error rate plus standard deviation in accuracy matrix.

> `RF_importance ` parameter allows users select the importance index including MeanDecreaseAccuracy and MeanDecreaseGini.
```
>core_sp <- data_filter(dir = '.',min_relative = 0.001,min_ratio = 0.7,
                   design = mapping,adjust = F,pattern = 'L7')  
>sp <- core_sp$filter_data$species
>sp <- sp[sp$Group=='Cases_1'|sp$Group=='Control_1',] ## Filter the groups.
>sp$Group <- factor(sp$Group)
>rf <- RFCV(sp, seed_start = 123, ntree = 1000,kfold = 5, rep = 10)
>rf$RFCV_result_plot$curve_plot
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/2_curve.png" width="80%" height="80%" />
</div>

> `RFCV_roc` could test the prediction model using receiver operating characteristic curve.

> `RFCV_roc` acquire  a binary variable data. Users could transform multi-variable data using `RFCV_data_binary`.
```
>RFCV_roc(rf_4,rf_tax_select='intersect',rf_estimate_group = 'Cases_1')
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/2_curve_roc.png" width="50%" height="50%" />
</div>

### 4.5 Bacteria taxa analysis
Note: `tax_plot` is designed to perform comparison analysis using floating box plot. 

> Users could define 'tax_select' parameter to plot bacteria taxa they are interested in.

> `tax_plot` provide Student's t test and one way Analysis of Variance together with Post Hoc test including HSD, LSD, duncan, scheffe, REGW and SNK.


```
>taxa_re <- tax_plot(data = sp,tax_select =rf_4$RFCV_result_plot$intersect ,method='ttest' )
>taxa_re$pic$total
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/tax_ttest.png" width="50%" height="50%" />
</div>


> `tax_plot` support interactive plot and grammar of `ggplot2` using `mytheme `

```
>library(ggplot2)
>newtheme_vertical=newtheme_slope=theme(axis.text.x =element_text(angle = 45, hjust = 1),
                                       axis.title=element_text(size=15,face="bold",colour = 'black'))

>taxa_re <- tax_plot(data = sp,tax_select = c('V647','V725','V718','V671'),method = 'ttest'
           , mytheme = newtheme_vertical)
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/tax_test2.png
" width="80%" height="80%" />
</div>


> `tax_plot` support interactive plot.

```
>taxa_re <- tax_plot(data = sp,tax_select = c('V725'),method = 'ttest'
           , mytheme = newtheme_vertical)
>taxa_re$html$total
```

<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/tax_test3.png
" width="50%" height="50%" />
</div>


## Step 5: Correlation analysis between core bacteria taxa and meta data.
Note: `cor_plot_heat` and `cor_plot_detail` constructs links between meta-data and microbial abundance using Pearson, Spearman and Kendall index, and offer two artistic styles for beautiful visualization.

> Plot could be generated in workspace folder when `cor_output` parameter is `TRUE`.
```
## prepare the meta data
>meta <- read.table('meta.txt',header=T)
>meta <- subset(meta,select = -c(MetS,Diarrhea,Astriction,Antibiotics,Synbiotics))

## prepare the bacteria taxa data
>core_sp=data_filter(dir = '.',min_relative = 0.001,min_ratio = 0.7,
                    design = mapping,adjust = F,pattern = 'L7')  
>sp <- core_sp$filter_data$species

>cor1 <- cor_plot_heat(data = sp,meta_data =meta,file_name = 'cor1' ,cor_output = F,width = 5,height = 5)
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/cor1.png
" width="80%" height="80%" />
</div>

```
cor2 <- cor_plot_detail(data = sp,meta_data =meta,file_name = 'cor1' ,cor_output = F,width = 5,height = 5)
```
<div align=center>
<img src="https://github.com/xielab2017/EasyMicroPlot/blob/main/Tutorial%20plot/cor2.png
" width="80%" height="80%" />
</div>
