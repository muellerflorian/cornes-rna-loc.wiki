
Source code to analyze RNA levels along an annotated axes in c. elegans. 

Workflow is implemented in Python and relies on ImJoy to provide an easy-to-use interface.

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/example-line_plots_ci.png" width="400px"  alt="example-line_plots_ci.png" >

# Data preparation

Images have to be saved as single-channel z-stacks, follow a naming convention permitting to
extract information about the experiment, channel and field of view (fov). To permit
automated analysis, data has to be further organized in a strict folder structure.

## Test data

We provide already processed test data, that allows seeing how the data is named and organized 
and verify if the analysis package gives the same results.

You can download these data from [**here**](https://www.dropbox.com/s/rujuzg9plpe9i63/cornes-axes-enrich.zip?dl=0).

## Organization and naming conventions

RNA detection is performed with FISH-quant. Please consult the dedication documentation
for how to organize and name your data [**here**](https://fish-quant.github.io/fq-imjoy/data/).

For this workflow, please create an additional folder called `axes_enrichment` with a subfolder `annotations` in the `analysis` folder. This folder will contain all results related to the axes' enrichment annotation and computation.

```
├─ fq-imjoy-demo/
│  ├─ acquisition                          # Folder with raw images
│  │  ├─ C1-wt_pos0.tif
│  │  ├─ ...
│  ├─ analysis                             # Folder with all analysis results
│  │  ├─ axes_enrichment                   # Folder with results for axes enrichment
│  │  │  ├─ annotations
│  │  │  │  ├─ C1-wt_pos0.tif
│  │  │  ├─ results
│  │  │  │  ├─ ...
│  │  ├─ spot_detection                   # Folder with spot detection results
```

## Image orientation

Images are rotated to ensure the same orientation among different images in a data-set,
facilitating the comparison of results.

1. **Loop** is on the left side of the image.
2. **Distal part** is on the upper right side of the image.

<img src="https://github.com/muellerflorian/cornes-rna-loc/blob/master/img/axes-enrich-img-orientation.png" width="600px"  alt="axes-enrich-img-orientation.png" >

## Split channels

This workflow requires that each channel is stored as a separate z-stack. 
If your images are stored as multi-channel z-stacks you have to split these images into individual channels. This can be done with different software packages, e.g. with [Fiji](https://fiji.sc/).

1. Open image stack in FIJI.
2. Split channels

    a. From menu: `Image` > `Color` > `Split channels`
    a. Save each channels with a unique channel identifier, e.g. `C1-` or `DAPI_`.

# Analysis

The analysis involves 3 steps

1. **RNA detection** to localize RNAs in 3D.
2. **Manually outlining the axes** across the embryo along which RNA enrichment is then calculated.
3. **Calculate RNA enrichment**. To facilitate combining/comparing results, counts will also be summarized in bins with a user-defined step-size.

## RNA detection

RNA molecules are detected with FISH-quant running on our computational platform **ImJoy**. Please follow the detailed instructions provided [**here**](https://fish-quant.github.io/fq-imjoy/fq-overview/) for how to install and run FISH-quant. 

Please also read the next section on how to manually draw the axes along which RNA enrichment will be calculated.

__Note for the test data__
For the analysis of the test-data the following parameters can be used to reproduce the RNA detection

1. `Regular expression`: `(?P<file_ident>.*)_(?P<fov>.*)_(?P<channel>.*)\.(?P<img_ext>.*)`
2. `Channels`: name = `FISH`, identifier = `w2CY5`. If you want to use the DAPI channel for annotations, you can also add `DAPI`, identifier = `w1DAPI`
3. `LOG filter`: sigma_xy = 1, sigma_z = 1
4. `RNA detection`: min_dist = 2, threshold = 37 

## Manual outlining of axes

Once you loaded an image into FISH-quant, you can draw the outline in this tool. For this

1. Double-click on the loaded image. If you have multiple channels, e.g. also a DAPI channel, select the desired one. This will open an image viewer.
2. In this viewer, you can perform different annotations.
3. Press on `+ Add layer` and select `vector` from the pulldown menu.
4. Select the vector layer, and press the pencil button to enable the `Draw mode`
5. As the annotation geometry, select the symbol for `LineString`.
6. Then draw **ONE** line defining the axes of the embryo.
7. When you are satisfied with the annotation, you can export it by pressing on `Export` button. 
8. This might open a dialog asking if the download location can be accessed, please confirm.
9. Save the annotation in the folder `analysis\axes_enrichment\annotation`, and under the same **FISH** image with the file-extension `json`, e.g. `C1-wt_pos0.json`

## Automatic analysis of enrichment data

This is done with an ImJoy plugin that can be installed from 
<a href="https://imjoy.io/#/app?w=fq-main&plugin=muellerflorian/cornes-rna-loc:CALC-Axes-Enrichment&upgrade=1" target="_blank">**here.**</a> 

The plugin will be installed in the workspace `fq-main`, where the FISH-quant is also installed. 

Alternatively, you can also use the provided Jupyter notebook.

The strict file organization permits batch processing an entire folder. 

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