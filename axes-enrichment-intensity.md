THis plugins 
### Overview of analysis

1. Each RNA is assigned to the closest point on the axes. RNAs that are further away than the defined threshold will be ignored. 
2. Distance along the axes are calculated.
   1. **0**: position of the "loop", i.e. the point that is the furthest on the left.
   2. Distances start at the distal part, i.e. negative distances are reported for the upper part. 
3. RNA counts are attributed for each point along the axes. 
4. RNA counts are rather sparse and distances not exactly identical for different experiments. For these reasons, the data is also binned. Bins are determined from 0 for negative and positive distances with a user-defined bin size. Thes binned measurements can then be easily summarized and compared.

### Using the plugin

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/axes-enrich-rna-plugin-menu.png" width="300px" alt="axes-enrich-plugin-menu.png" >

From the plugin menu, you have to specify some parameters 

Option            | Type | Default           | Description
------------------|------|-------------------|-----------------------------------------------------------------
`Path ANALYSIS`   | str  |                   | Full path to the folder containing the analysis results.
`Suffix results`  | str  |                   | String that can be used as a suffix for the spot detection results, e.g. `-indiv` to indicate detection of individual RNA molecules which should then be saved in the folder `spot_detection-indiv`. The same suffix will be used to store the enrichment analysis. 
`MAX dist`        | int  | 100               | Maximum allowed distance between an RNA and the outlined axes.
`N bin`           | in   | 20                | Bin size to summarize counts.

Once specified, you can press on the plugin name and the folder will be processed. 

## Results

Several result files will be saved in the folder `analysis\axes_enrichment\results[suffix-results]`. The `suffix-results` allows to analyze
spot detection results with different intensity thresholds, e.g. for the detection of individual RNAs or transcription sites.

The file names start with the name of the image and carry a suffix

* **rna-counts-per-file.csv**: csv file with summary of RNA counts for each analyzed file. Contains the total number of detected RNAs, their mean/median intensity as well as their standard deviation. 

* **__axes_enrich.csv**: csv file with all information about the axes enrichment.
  * ax1, ax2: coordinates of the polygon defining the axes
  * dist_orig: distance along axes (in pixel, with 0 being the loop)
  * n_rna: number of spots for this data-point
  * n_rna_movavg: number of RNAs after calculating the smoothing average.

* **__axes_enrich__binned.csv**: csv file with binned counts.
  * dist_bin: distance along axis (in pixel, with 0 being the loop)
  * n_rna_bin: binned rna counts (sum or rnas in each bin). Values are the lower and upper limits of each bin, except for the last one where only the lower value is reported.   

* **__axes_enrich.png**: plot summarizing the analysis results.

## Create summary plots from multiple data-sets

We provide an ImJoy plugin that allows to create summary plots from multiple data-sets. It assumes that all results are in the same
folder. Different experimental conditions can be specified with strings. All files having a given string will be considered as 
one experimental condition, e.g. `WT` or `mutant`.

This is done with an ImJoy plugin that can be installed from 
<a href="https://imjoy.io/#/app?w=fq-main&plugin=muellerflorian/cornes-rna-loc:PLOT-Axes-Enrichment&upgrade=1" target="_blank">**here.**</a> 

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/plot-axes-enrich-plugin-menu.png" width="300px"  alt="axes-enrich-plugin-menu.png" >

From the plugin menu, you have to specify some parameters 

Option            | Type | Default           | Description
------------------|------|-------------------|-----------------------------------------------------------------
`Path RESULTS`    | str  |                   | Full path to the folder containing the analysis results.
`Path SAVE`       | str  |                   | Full path to the folder where results will be saved.
`Data sets`       | int  | WT, mutant         | List of data-sets, each data-set is defined with a unique string that has to be contained in the file-name. Different data-sets are separate by a `,`. Don't use extra spaces.
`Pixel-size`      | float| 0.104             | Pixel-size in micrometer

The plugin will go over all result files in the specified folder and pool them based on the specified data-sets. It will create
different plots saved as png and pdf.

1. Summary plot where each data-sets is shown as a shaded line plot with the mean +/- standard deviation.
2. Separate line plot for each data-set where each individual curve is shown.

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/example-line_plots_ci.png" width="400px"  alt="example-line_plots_ci.png" >