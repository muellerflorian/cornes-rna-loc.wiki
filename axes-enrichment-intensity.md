
Source code to analyze **intensity levels** along an annotated axes in c. elegans. 

Workflow is implemented in Python and relies on ImJoy to provide an easy-to-use interface.

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/axes-enrich-intensity.png" width="400px"  alt="axes-enrich-intensity.png" >

# Overview of analysis

1. Each pixel is assigned to the closest point on the axes. Pixels that are further away than the defined threshold will be ignored. 
2. Distance along the axes are calculated.
   1. **0**: position of the "loop", i.e. the point that is the furthest on the left.
   2. Distances start at the distal part, i.e. negative distances are reported for the upper part. 
3. Pixels, or more precisely their intensity values, are attributed for each point along the axes. 
4. For each point on the axis, the assigned intensity values are analyzed and the specified quantile assigned.

# How to perform analysis 

## Data organization & annotation

Please consult the plugin about RNA enrichment along an axis for how to

* Organize the data
* Annotate an axis

## ImJoy plugin

The automated analysis is performed with an **ImJoy plugin** that can be installed from 
<a href="https://imjoy.io/#/app?w=fq-main&plugin=muellerflorian/cornes-rna-loc:CALC-axes-enrich-INT&upgrade=1" target="_blank">**here.**</a> 

The plugin will be installed in the workspace `fq-main`, where the FISH-quant is also installed. 

The strict file organization permits batch processing an entire folder. 

## Using the plugin

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/axes-enrich-int-plugin-menu.png" width="300px" alt="axes-enrich-int-plugin-menu.png" >

From the plugin menu, you have to specify some parameters 

Option            | Type | Default           | Description
------------------|------|-------------------|-----------------------------------------------------------------
`Path DATA`   | str  |                       | Full path to the folder containing the data.
`CH annotation`  | str  |     w2CY5              | String to identify the channel in which the annotation was performed. 
`CH image`  | str  |     w3cy3              | String to identify the channel in which the intensity levels should be quantified 
`MAX dist`        | int  | 100               | Maximum allowed distance between an RNA and the outlined axes.
`N bin`           | int   | 20                | Bin size to summarize counts.
`INTquantile`           | int   | 80| Quantile that is used to quantify pixel intensities for each point on axes.

Once specified, you can press on the plugin name and the folder will be processed. 

## Results

Several result files will be saved in the folder `analysis\axes_enrichment\results[suffix-results]`. The `suffix-results` allows to analyze
spot detection results with different intensity thresholds, e.g. for the detection of individual RNAs or transcription sites.

The file names start with the name of the image and carry a suffix

* **rna-counts-per-file.csv**: csv file with summary of RNA counts for each analyzed file. Contains the total number of detected RNAs, their mean/median intensity as well as their standard deviation. 

* **__axes_enrich.csv**: csv file with all information about the axes enrichment.
  * ax1, ax2: coordinates of the polygon defining the axes
  * dist_orig: distance along axes (in pixel, with 0 being the loop)
  * int: intensity value for each point

* **__axes_enrich__binned.csv**: csv file with binned counts.
  * dist_bin: distance along axis (in pixel, with 0 being the loop)
  * int_bin: binned intensity values.   

* **__axes_enrich.png**: plot summarizing the analysis results.
