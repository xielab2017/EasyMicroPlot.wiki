# A Guide For EasyMicroPlot Package





### 1. INSTALLATION 

	if(! require("devtools")) install.packages("devtools")
	library(devtools)
	install_github("xielab2017/EasyMicroPlot",subdir='Version_0.5.0')



### 2. Easy to run (Recomened)



#### EMP_META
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
 col_num=colnames(meta_data)[!colnames(meta_data) 
 col_num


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

#### EMP_MICRO
```
## Load data
 library(EasyMicroPlot)
 data(EMP)

## Analysis and result generate in the output folder
 EMP_MICRO(EMP$micro,EMP$mapping)

## When mapping and microbial relative abundance  filies have already been deposited in working directory         
## Users could activate easy mode without load data.
 EMP_MICRO()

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
 cor_re <- EMP_COR(data = sp,meta=meta,cor_output = T,method = 'spearman')
```


### 3. Step by step to run


