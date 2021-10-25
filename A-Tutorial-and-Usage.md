# A Guide For EasyMicroPlot Package





### 1. INSTALLATION 

	if(! require("devtools")) install.packages("devtools")
	library(devtools)
	install_github("xielab2017/EasyMicroPlot",subdir='Version_0.5.0')



### 2. Easy to run (Recomened)

#### EMP_MICRO
```
## Analysis and result generate in the output folder
 EMP_MICRO(EMP$micro,EMP$mapping)

## When mapping and microbial relative abundance  filies have already been deposited in working directory         
## Users could activate easy mode without load data.
 EMP_MICRO()
```
```

.Result/
├── RFCV_result
│   ├── Imprortance
│   ├── model
│   └── taxonomy
├── alpha_result
│   ├── Post-Hoc
│   ├── data
│   ├── html
│   └── pic
├── beta_result
│   ├── bray_0.001_0.7
│   └── jaccard_0.001_0.7
├── cooc_result
│   └── pic
├── core_data
│   ├── species_0.001_70%.txt
│   └── species_0.001_70%_info.txt
└── structure_result
    ├── pic
    ├── taxonomy
    └── top_abundance
```

#### EMP_META
```
## Data preparation
 meta_data <- EMP$meta
 meta_data <- na.omit(meta_data)
 meta_data <- meta_data[meta_data$Diarrhea=='n'&meta_data$Astriction=='n'&meta_data$Antibiotics=='n'&meta_data$Synbiotics=='n',]


## Identify the categorical and continuous variable
 col_str <- 'MetS'
 col_num <- colnames(meta_data)[!colnames(meta_data)%in%c('SampleID','MetS','Diarrhea','Astriction','Antibiotics','Synbiotics')]


## For regroup of meta data
re <- EMP_META(data = meta_data,estimate_group = 'MetS',missing_plot = F,new_col_id = 'Group',col_str = col_str,
                   col_num = col_num,keep_col = 'SampleID',regroup = T,clust_min = 2,clust_max = 9)

## For table
 re$summary$summary_table

## For detailed summary of meta data
 re$summary$summary_info

## Show cluster details
 re$regroup$regroup_info

## Show regroup result 
 new_group <- re$regroup$regroup_data                
```



#### EMP_COR
```
## Prepare the bacteria taxa data
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                           min_relative = 0.001,min_ratio = 0.7) 
 sp <- core_data$filter_data$species


## Analysis and plot
## When ** cor_output = T **, cooc picture is generated in working directory.
 cor_re <- EMP_COR(data = sp,meta=meta,cor_output = T,method = 'spearman')
```


### 3. Each function in this workflow

#### meta_summary
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## For summary of meta data
 meta <- meta_summary(EMP$meta,estimate_group = 'MetS',keep_col = 'SampleID')

## For table
 meta$summary_table

## For detailed summary of meta data
 meta$summary_info
```

#### meta_regroup
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Data preparation
 meta_data <- EMP$meta
 meta_data <- na.omit(meta_data)
 meta_data <- meta_data[meta_data$Diarrhea=='n'&meta_data$Astriction=='n'&meta_data$Antibiotics=='n'&meta_data$Synbiotics=='n',]


## Identify the categorical and continuous variable
 col_str <- 'MetS'
 col_num <- colnames(meta_data)[!colnames(meta_data)%in%c('SampleID','MetS','Diarrhea','Astriction','Antibiotics','Synbiotics')]


## For regroup of meta data
 re <- meta_regroup(data = meta_data,new_col_id = 'Group',col_str = col_str,
                   col_num = col_num,keep_col = 'SampleID',regroup = T,clust_min = 2,clust_max = 9)

## Show cluster details
 re$regroup_info

## Show regroup result 
 new_group <- re$regroup_data
```

#### data_filter
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Result
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7)
```


#### alpha_plot
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## For Student -Test in comparation
 alpha_re <- alpha_plot(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7,
           method = 'ttest') 
## For one-way ANOVA and Post Hoc test
 alpha_re <- alpha_plot(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7,
           method = 'LSD')
## Support ggplot theme parameters
 library(ggplot2)
 newtheme=newtheme_slope=theme(axis.text.x =element_text(angle = 90, hjust = -1,size = 15),
                                       axis.title=element_text(size=15,face="bold",colour = 'black'))
 alpha_re=alpha_plot(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7,
                    method = 'ttest',mytheme = newtheme) 

## Plot 
 alpha_re$plot$species$pic$Total

## Interactive visualization
 alpha_re$plot$species$html$Total
```

#### beta_plot
```
## Load data
library(EasyMicroPlot)
data(EMP)

## Result 
 beta_re <- beta_plot(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7,distance = 'bray') 

## Plot 
 beta_re$plot$species$pic$p12

## Interactive visualization
 beta_re$plot$species$html$p12
```

#### cooc_plot
```
## Load data
data(EMP)

## Result 
## When ** cooc_output = T **, cooc picture is generated in working directory.
 cooc_re <- cooc_plot(data = EMP$micro,design = EMP$mapping,min_relative = 0.001,min_ratio = 0.7,cooc_method = 'spearman',cooc_output = T) 
##show attributes of net analysis profile at different levels 
 cooc_re$cooc_profile$species


## When some globe parameters do not works well for specific plot, 
## ** cooc_plot_each ** is prepared for this.
 cooc_plot_each(result$plot$Control$species,cooc_output=T,vertex.size = 8,
 	   vertex.label.cex =2 ,edge.width =2 )
```


#### structure_plot
```
## Load data
 library(EasyMicroPlot)
 data(EMP)


## Generate Top abundance barplot (easy running in default parameters)
 structure_re <- structure_plot(data = EMP$micro,design = EMP$mapping,
                                 min_relative = 0.001,min_ratio = 0.7) 

## Plot
 structure_re$pic$genus$barplot$Total
 structure_re$pic$genus$barplot$CT


## Show Top abundance taxonomy
 structure_re$result$filter_data$species
 structure_re$result$filter_data$species_ID 


## Support ggplot theme parameters
 library(ggplot2)
 newtheme_slope=theme(axis.text.x =element_text(angle = 45, hjust = 1,size = 10))
 structure_re <- structure_plot(data = EMP$micro,design = EMP$mapping,
                               min_relative = 0.001,min_ratio = 0.7,mytheme =newtheme_slope)
 structure_re$pic$family$barplot$Total         
```
#### tax_plot
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Data preparation 
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                           min_relative = 0.001,min_ratio = 0.7)
 sp <- core_data$filter_data$species


## Taxonomy boxplot
## For Student -Test in comparation
 tax_re <- tax_plot(data = sp,tax_select = c('V14','V15','V16'),method = 'ttest')
## For one-way ANOVA and Post Hoc test
 tax_re <- tax_plot(data = sp,tax_select = c('V14','V15','V16'),method = 'SNK')

## Plot
 tax_re$pic$V14

## Interactive visualization
 tax_re$html$V14

## Support ggplot theme parameters
 library(ggplot2)
 newtheme_slope=theme(axis.text.x =element_text(angle = 45, hjust = 1,size = 10))
 tax_re <- tax_plot(data = sp,tax_select = c('V14','V15','V16'),method = 'ttest',mytheme = newtheme_slope)
```
#### RFCV
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Generate core data
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                             min_relative = 0.001,min_ratio = 0.7)            
## Prepare training data              
 sp <- core_data$filter_data$species

## Generate rfcv
 RFCV_result <- RFCV(sp)

## Show RFCV curve
 RFCV_result$RFCV_result_plot$curve_plot

## Show intersection and union tax among all the best models under different random number seed
 RFCV_result$RFCV_result_plot$intersect_num
 RFCV_result$RFCV_result_plot$union_num
```


#### RFCV_data_binary
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Generate core data
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                             min_relative = 0.001,min_ratio = 0.7)            
## Prepare training data              
 sp <- core_data$filter_data$species

## Modify the group into two cases when multiple group exists. 
 sp <- RFCV_data_binary(sp,rf_estimate_group = 'ID',id_not = 'NO_ID')
```



#### RFCV_roc
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Generate core data
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                             min_relative = 0.001,min_ratio = 0.7)            
## Prepare training data              
 sp <- core_data$filter_data$species

## Modify the group into two cases when multiple group exists. 
 sp <- RFCV_data_binary(sp,rf_estimate_group = 'CT',id_not = 'Cases')

## Generate rfcv
 RFCV_result <- RFCV(sp)

## Show intersection and union tax among all the best models under different random number seed
 RFCV_result$RFCV_result_plot$intersect_num
 RFCV_result$RFCV_result_plot$union_num

## ROC
## Parameter *rf_tax_select* allows users to select optional tax 
## **union** and **intersect** means the intersection and union tax of models above
RFCV_roc(RFCV_result,rf_tax_select = c("V143", "V83" , "V101", "V121"),rf_estimate_group = 'Cases')
RFCV_roc(RFCV_result,rf_tax_select = 'union',rf_estimate_group = 'Cases')
RFCV_roc(RFCV_result,rf_tax_select = 'intersect',rf_estimate_group = 'Cases')
```
#### EMP_COR
```
## Load data
 library(EasyMicroPlot)
 data(EMP)


## Prepare the bacteria taxa data
 core_data <- data_filter(data = EMP$micro,design = EMP$mapping,
                           min_relative = 0.001,min_ratio = 0.7) 
 sp <- core_data$filter_data$species


## Analysis and plot
## When ** cor_output = T **, cooc picture is generated in working directory.
 cor_re <- EMP_COR(data = sp,meta=EMP$iron,cor_output = T,method = 'spearman')
```
