<h1 ">Microstate Analysis in Cartool: A Step-By-Step Tutorial </h1>
<h5>

*** 

## Table of Contents

[1. Data Preparation](#data-preparation)
* [1.1 Data Preprocessing](#preprocessing)
* [1.2 Data Duration](#data-duration)
* [1.3 Data Format](#data-format)
* [1.4 Channel Locations](#channel-locations)
* [1.5 Spatial Filter](#spatial-filter)
* [1.6 Viewing Data](#viewing-data)
* [1.7 MRI Files](#mri-files)
* [1.8 Coregistering Electrodes to MRI Head](#coregistering-electrodes-to-mri-head)
* [1.9 Viewing Sources in AFNI](#viewing-sources-in-afni)

[2. Microstate Analysis](#microstate-analysis)  
* [2.1 Stage 1 Individual-Level](#stage-1-individual-level)
* [2.2 Stage 2 Group-Level](#stage-2-group-level)
* [2.3 Stage 3 Backfitting](#stage-3-backfitting)

[3. Source Localization](#source-localization)
* [3.1 Creating Inverse Solution Matrices](#creating-inverse-solution-matrices)
* [3.2 Computing Results of Inverse Solutions](#computing-results-of-inverse-solutions)
* [3.3 Thresholding Results](#thresholding-results)
* [3.4 Results of Inverse Solutions to Volumes](#results-of-inverse-solutions-to-volumes)
* [3.5 Viewing Source Localization Results in AFNI](#viewing-source-localization-results-in-afni)

***

## Data Preparation 

### Data Preprocessing
This tutorial's resting-state EEG data were preprocessed in [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) (Delorme & Makeig, 2004) in [MATLAB](https://www.mathworks.com/products/matlab.html) (MathWorks, Natick, MA) using custom scripts. The [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) section of this Wiki details the preprocessing pipeline and provides instructions and scripts if you wish to use it. You may also use Cartool to preprocess your data, but this is beyond the scope of the current tutorial for the time being.

### Data Duration
After your data are preprocessed, you should think about whether you want each participant to have the same duration of data or if you are okay with each participant having different durations of data (assuming when you preprocessed your data you rejected artifacted segments). If you prefer the latter, you may have to enter data duration as a covariate in statistical analyses later. For this reason – to limit any potential effects of data duration – it is recommended to trim each participant’s data to the same duration. A script for this is provided in the [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) section of this Wiki. 

### Data Format
Cartool accepts various EEG data formats (see **Reference Guide**), one of which is BrainVision Analyzer (BVA) format. Using EEGLAB, this tutorial converts data from its native .set file (which is not accepted by Cartool) to BVA’s .dat format (output: **.dat**, **.vhdr**, and **.vmrk** files). A script for this is provided in the [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) section of this Wiki. 

### Channel Locations
You will need a template channel/electrode locations file. This is a file that can be opened in Cartool and includes X, Y, and Z coordinates as well as channel labels for all EEG channels. Your EEG system should provide these values for your specific EEG net. If you use Magstim-EGI (Electrical Geodesics, Eugene, OR), you can go [here](https://www.egi.com/knowledge-center/item/71-sensor-position-files-for-visualizing-data-in-third-party-software) to find these values in **.sfp** format, which you can open with most text editors (you can also find these values in the MATLAB structure when you import an .mff file into EEGLAB). The [Cartool Community website](https://sites.google.com/site/cartoolcommunity/) website and **Reference Guide** includes examples of channel locations files. You can also very easily create a channel locations file: 
1. Open Excel.
2. In the first cell, input the total number of channels.
3. Below the first cell, enter X values in the first column, Y values in the second column, Z values in the third column, and channel labels in the fourth column.

<img width="200" alt="excel_chans" src="https://github.com/jamiegonzalez/idk/assets/131913466/91cf8352-430c-48c8-8e7b-aca639dcff7c">

4. Save your spreadsheet as a **.txt** file.
5. Exit out of Excel and change the file’s extension to **.xyz** (by renaming the file).
6. It should now be accepted by Cartool.
7. Open it in Cartool and make sure the channels look reasonable (e.g., looks like a helmet, no holes in the helmet). 

<img width="300" alt="Channel_Locations" src="https://github.com/jamiegonzalez/idk/assets/131913466/fe0b360d-4dcc-4c78-8115-ade107d75445">

This tutorial provides a channel locations file for an infant 128-channel HydroCel Geodesic Sensor Net that was downsampled to 105 channels. 

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1meT-G7NKvLqV8E0k68ozJENDUGZDnxUY/view?usp=drive_link)

### Spatial Filter
Before performing microstate analysis, it is recommended that you apply a spatial filter to the data. This filter is unique to Cartool and is a huge advantage for improving the signal-to-noise of your data. Specifically, it removes topographic outliers and smooths topographies. Cartool’s **Reference Guide** (and the citation below) describes this spatial filter in detail.
* Michel, C. M., & Brunet, D. (2019). EEG source imaging: a practical review of the analysis steps. *Frontiers in Neurology*, 10, 325. [https://doi.org/10.3389/fneur.2019.00325](https://doi.org/10.3389/fneur.2019.00325)

Here is an example of one data point from one participant before (left) and after (right) applying the spatial filter:

<img width="300" alt="Spatial_Filter_Demo" src="https://github.com/jamiegonzalez/idk/assets/131913466/f9172bf1-42cb-467a-b76e-12ba0408e6b6">

You will notice later that there will be several opportunities to apply the spatial filter during microstate analysis stages. However, it is preferred that you apply the spatial filter before starting microstate analysis so that you do not have to worry about it later. Importantly, you should only apply the spatial filter once. If you apply it now, do not apply it again later! 

To apply the spatial filter, go to **Tools** -> **EEG and Tracks** -> **Exporting / Reprocessing Tracks**. 

<img width="400" alt="tutorial_spat_file_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/b65085da-fa12-4fe4-8ade-6eb204f345cb">

Click **Other Filters**. Go to **Spatial Filter, using XYZ file** and click **Browse**. Find your channel locations file. Enter the **Sampling Frequency** at the bottom (250 Hz in this tutorial). 

<img width="400" alt="tutorial_spat_file_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/ec5ac2b6-d7c9-4b0e-a863-5e84ad38c2f1">

Press **OK**. Change the **Filename Infix** if you would like (here changed to SpatFilt) and leave the **Output File Type** as is. Press **Batch Process** and select the file(s) you would like to apply the spatial filter to (or just drag them in). 

<img width="400" alt="tutorial_spat_file_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/57101ff1-3225-4577-8a12-1fea4094b7ca">

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1lJhclkJzPVOoudGjplxvFMxe2-VfUE5u/view?usp=drive_link)

### Viewing Data
Now that you have a channel locations file and EEG data that are both able to be opened in Cartool, you can view the electrical potential topography at each time frame if you wish. To do this, you will need to “link” the files.

1. Open the channel locations file and one EEG data file in one Cartool window.

<img width="600" alt="viewing_data_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/238f7c28-b8a8-4b70-91b9-c02fc4eab12d">

2. Click on the first blue **New "Link Many" file** icon at the top of Cartool, which will open a new **.lm** window.

<img width="200" alt="viewing_data_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/41ca2c0b-8ba6-4339-bea2-5346f5f4a179">

3. Click on the yellow cross or plus sign at the top of Cartool (your cursor should now turn into a cross / plus sign).

4. First click on the channel locations window and then on the EEG data window (both files should appear in the “Link Many” window that was created previously).

5. Click somewhere outside of all three of those windows and your cursor should return to normal.

6. Now the files are “linked” and you can view the electrical potential topography of each time frame by clicking through the EEG data file (as you click on different time frames, the topography will change).

<img width="600" alt="viewing_data_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/cefdae66-31b9-4255-8d77-cb3a9cb9cb7c">

The topography is presented on your 3D channel locations file. If you click on this file, you can change it to 2D by pressing the 2D icon at the top of Cartool.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1Jzwt0_ZKA5uwkYCVEQSOaWi9zTPaYL2k/view?usp=drive_link)

### MRI Files
To perform source localization of your microstates, which is highly encouraged, but only if you are using a high-density channel net (preferably 100+ channels), you will need template MRI files. If you have individual MRI files, you will be able to get even better source localization estimates. However, for the time being, this tutorial focuses only on using template MRI files.

You will need four MRI files (T1-weighted), two of which are optional:

1. **Head**: The entire head, before skull-stripping and brain extraction.

<img width="300" alt="mri_head" src="https://github.com/jamiegonzalez/idk/assets/131913466/732a80bf-009b-4ea0-9e27-6205faf11c6e">

2. **Brain**: Just the brain, after stripping the skull.

<img width="300" alt="mri_brain" src="https://github.com/jamiegonzalez/idk/assets/131913466/612633c2-6fac-4c94-bd33-ee5a8a7bc460">

3. **Grey Matter Mask** (Optional): Extracted grey matter from the brain.

<img width="300" alt="mri_grey" src="https://github.com/jamiegonzalez/idk/assets/131913466/d84b120f-c828-4cbf-ad2d-78289d54e9b5">

4. **Tissues** (Optional): Segmented tissues which may include the scalp, fat, muscle, CSF, blood, eyes, air, the skull, the skull’s compact tissue, the skull’s cancellous tissue (spongy), the skull’s sutures, the brain, grey matter, and white matter.

<img width="300" alt="mri_tissues" src="https://github.com/jamiegonzalez/idk/assets/131913466/1d9f6790-52b1-47de-b6d4-6126ab2ec757">

The grey matter mask is optional because Cartool can extract it. The tissues file is optional because Cartool can estimate tissue boundaries. While optional, it is preferred you have both handy. 

Template MRI files are provided for use with data from 5-to-11-month-old infants (two sets of files; one set for 5-8-month-olds and another for 8-11-month-olds). These templates were retrieved from the [NIH MRI Study of Normal Brain Development](https://www.mcgill.ca/bic/software/tools-data-analysis/anatomical-mri/atlases/nihpd2) (citation below). However, they are of lower quality than adult templates, and it seems that they have not been well reviewed and/or they had too few participants. For example, some of the participants were co-registered incorrectly (e.g., appear as a sideways "ghost" head) and the brain mask was missing temporal poles. While these are corrected here, users must use extreme caution when downloading templates from this link or another (i.e., please thoroughly check anything you download as this will have major impacts on source localization results).
* Fonov, V. S., Evans, A. C., McKinstry, R. C., Almli, C. R., & Collins, D. L. (2009). Unbiased nonlinear average age-appropriate brain templates from birth to adulthood. *NeuroImage*, (47), S102. [https://doi.org/10.1016/S1053-8119(09)70884-5](https://doi.org/10.1016/S1053-8119(09)70884-5)

### Coregistering Electrodes to MRI Head
To perform source localization, you have to coregister the channel locations file to the MRI head file. Essentially, you will “glue” the EEG net to the skull. Cartool has a neat tool for doing this.

Go to **Tools** -> **Electrodes Coordinates and Solution Points** -> **Coregistering Electrodes to MRI Head**. Leave the preset as is if starting from scratch (which you are if you have not performed a coregistration before). Go to **Source XYZ file** and **Browse** for your channel locations file. Go to the **Target MRI Head file** and **Browse** for the MRI head file. Then, both will appear in your Cartool window together with the net placed poorly on the head as below. 

<img width="500" alt="poor_coreg" src="https://github.com/jamiegonzalez/idk/assets/131913466/27dbc87d-c8b0-4360-9d48-1e2fb6283ff1">

Clearly, this is not how the net was placed during the recording session! 

Use the **Actions** to get the EEG net in the correct place. It should represent as close as possible the way the net was placed on each participant during data collection. Of course, there will be error as each participant’s head is shaped differently and the net was likely not perfectly placed each time. Play around which each function to get a sense for how this tool works (**Rescale, Translate, Rotate**). 

<img width="500" alt="coreg_hover" src="https://github.com/jamiegonzalez/idk/assets/131913466/cb38a34f-d823-40e6-a9fa-7d36639013e3">

The net will hover, but when you press **Glue to Scalp** it will get as close to the skull as possible. If you are happy with the coregistration, click **Browse**, rename the file, and find the folder where you want to save it. Then press **OK**. If you are not happy with it, press **Glue to Scalp** again and keep playing around until you get it right. This takes practice!

<img width="400" alt="net_hover_good" src="https://github.com/jamiegonzalez/idk/assets/131913466/3169e5f5-e3d0-4ad7-95c5-b93df0f0d3cd">

<img width="400" alt="net_glued" src="https://github.com/jamiegonzalez/idk/assets/131913466/b70fb896-e0a3-43e8-bf91-d0969effa65c">

_Note._ If you have fiducial channels (i.e., nasion, right and left preauricular points), which are present in the above images (FidNz is the nasion and FidT9 is the left preauricular point), you can use them to guide the placement (this can be quite helpful). However, after you save the file, you must open it again in a text editor, and remove the fiducial channels (because they do not contain any recorded EEG data). This will not affect the other channels. If you do not remove the fiducial channels from your **.xyz** file, you will get an error later during microstate analysis.

The coregistered 105-channel locations files for each set of MRIs (one for the 5-8-month-olds and another for 8-11-month-olds) is available for download in the [Files](https://github.com/jamiegonzalez/idk/wiki/Files) tab of this Wiki.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1vfrK3rQRatogdGRx9DABArCJbQHNBKpS/view?usp=drive_link)

### Viewing Sources in AFNI

Source localization results may be viewed in Cartool. However, after converting source localization results to volumes, they can also be viewed and manipulated in other software packages. One of these is [Analysis of Functional NeuroImages (AFNI)](https://afni.nimh.nih.gov/). If you would like to view your source localization results in AFNI, as demonstrated later, you will have to download AFNI (it is free). This is not required, however.

***

## Microstate Analysis

This tutorial performs microstate analysis on one group of 55, 5-to-10-month-old infants in 3 primary stages. This tutorial also performs source localization on group-level microstates. Please be aware that some details will be left out of this tutorial as they are described thoroughly in Cartool's **Reference Guide**.

### Stage 1: Individual-Level

The first stage of microstate analysis is performed at the individual-level. For each participant, _k_-means clustering identifies 1) an optimal set of _k_ microstates (**Entire Dataset** approach below; traditional method), or 2) many optimal sets of _k_ microstates (**Resampling** approach below; new method). The latter approach is recommended.

Go to **Tools** -> **EEG and Tracks** -> **Segmentation of EEG files**

In the **File Presets** drop-down, select one of the following:
1. Resting / First Stage on Individual(s) / Entire Dataset
2. **Resting / First Stage on Individual(s) / Resampling** (RECOMMENDED)

The resampling approach is recommended because it drastically improves the results of _k_-means clustering. This approach is described in detail in Cartool's **Reference Guide** with reasons for why you should use it.

In the **(1) Segmenting Groups of Files** section, click **Add New Group of Files** and load your preprocessed and spatially filtered EEG data files.

In the **(2) Epochs** section, next to **Resampled Epochs**, which should already be selected if you selected the resampling preset above, enter the number of **Epochs** as **50** in the first box (50 is recommend, but you can set this number as you wish) and adjust the number of time frames in the second box (**[TF]**) so that you are **Covering** at least **95% Data** (do not modify the third box; it automatically changes as you adjust the first two boxes). 
* It is recommended that you get to **Covering 99.9% Data**, but anything above 95% is appropriate (the higher this number, the more data you are representing in the _k_-means computation). The number of time frames will depend on the duration of your data. For example, with 300 seconds or five minutes of data, you must input **50 Epochs, of 10000 [TF], Covering 99.9% Data**. The more data you have, the higher the number of time frames you will enter in the second box. 
* If you chose to perform Stage 1 on the **Entire Dataset**, ignore this section (it will not be selected).

In the **(3) Files Options** section, click **Browse** to set the path of where you want to save the results of Stage 1. Sometimes, strangely, after selecting your file path, the number of **Epochs** in the first box changes. If this happens, just change it back to 50 (or whatever number you entered).

<img width="400" alt="stage_1_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/407ee5f1-c9ae-4621-a0aa-d59a10e66ec0">

Click **Next**.

In the **Computation Presets** drop-down, select **EEG / Surface / Rest. States / Individuals / K-Means (recommended)**.

The recommended approach will extract topographies only at GFP peaks, which have the highest signal-to-noise. The **All Data** approach will extract topographies at every time frame, which will decrease the quality of your _k_-means output. Backfitting (Stage 3; described later) will be performed on all time frames, however.

In the **(1) Data Preprocessing** section, deselect the **Spatial Filter** because you already applied it earlier (be careful not to apply the spatial filter more than once). Also, deselect **But Excluding Bad Epochs** because you should have already excluded any bad epochs during preprocessing (which is the case if you are using the [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) scripts provided in this tutorial). If you only marked bad epochs during preprocessing, but did not remove them, then you should keep this option selected and provide marker information so that Cartool knows what data to include and what data to exclude.

In the **(2) Clustering Parameters** section, do not change anything unless you do not want to use _k_-means. While you technically can use T-AAHC, _k_-means is always recommended for resting-state data. This is why T-AAHC is not an option in the presets drop-down for resting-state, but you can change from _k_-means to T-AAHC here if you wish.

In the **(3) Temporal Postprocessing** section, do not change anything. Temporal postprocessing is performed during backfitting (Stage 3), not now.

<img width="400" alt="stage_1_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/28ff344f-9de3-44b6-92a9-41dd73ff0414">

Click **Process**.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1FFYZczOEfkyGkN6MLVKo-Qdhar-DZNdB/view?usp=drive_link)

#### Stage 1 Outputs

After the computation is done, the location you specified will contain a folder with four files for each resampled epoch for each participant (or just four files for each participant if you did not use the **Resampling** approach).
1. Data file with **.ep** extension (contains the identified optimal microstates for a given epoch).
2. Verbose file with **.vrb** extension (tells you what was done; inputs and history).
3. Error file with **.data** extension (tells you how many microstates were optimal for a given epoch... more on this later during Stage 2).
4. Markers file with **.mrk** extension (ignore this; it is not needed or important).

In this tutorial, the number of resampled epochs is set to 50, which means that each participant will have 200 files. Since there are 55 participants in this tutorial, 11,000 files will be produced. Do not worry - these files are tiny! All together, the folder takes up only 353 MB.

### Stage 2: Group-Level

The second stage of microstate analysis is performed at the group-level. Here, _k_-means clustering identifies, for the group of participants, 1) an optimal set of _k_ microstates (**Entire Dataset** approach below; traditional method), or 2) many optimal sets of _k_ microstates (**Resampling** approach below; new method). As in Stage 1, the __Resampling__ approach is recommended. If using the __Resampling__ approach, one optimal set of _k_ microstates will then be identified from the many optimal sets of _k_ microstates. As such, the result of Stage 2 will be one set of _k_ microstates that best explain the topographic variance of the group of participants.

Go to **Tools** -> **EEG and Tracks** -> **Segmentation of EEG files**

In the **File Presets** drop-down, select one of the following:
1. Resting / Second Stage on Group(s) / Entire Dataset
2. **Resting / Second Stage on Group(s) / Resampling** (RECOMMENDED)

In the **(1) Segmenting Groups of Files** section, click **Add New Group of Files** and load all of the data files (the ones with a **.ep** extension) that are in your Stage 1 results folder. In this tutorial's data, this is 2750 files (i.e., 50 resampled epochs x 55 participants in Stage 1 = 2750 **.ep** files).

In the **(2) Epochs** section, next to **Resampled Epochs**:
* **Epochs** = 100 (always).
* **Time frames** **[TF]** = 1000 (dependent on your data; here 1000 results in **Covering 99.9% Data***).

In the **(3) Files Options** section, click **Browse** to set the path of where you want to save the results of Stage 2.

<img width="400" alt="stage_2_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/b565e4ff-e14c-4ace-ae99-a2a12abdfbb8">

Click **Next**.

In the **File Presets** drop-down, select **EEG / Surface / Rest. States / Grand Clust. / K-Means**.

Now, **Whole Data** is selected, meaning that all the data that was produced in Stage 1 will be used in this stage. Nothing else needs to be touched.

<img width="400" alt="stage_2_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/baf721de-2334-4af3-a064-05f21251ccc7">

Click **Process**.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1ekGzuUW4G1hRKtOsiSmulBhiwrltiVju/view?usp=drive_link)

#### Stage 2 Outputs

After the computation is done, the location you specified will contain a folder with one folder called **Resampling**, one **.data** file, and several **.ep** files.

1. The **Resampling** folder will contain - similar to the outputs of Stage 1 - four files per resampled epoch. 

2. The **.data** file will contain the optimal solution of _k_ microstates.

<img width="400" alt="stage_2_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/97645ce9-47a1-4e70-a6fa-0888b449d06a">

Notice that at the top of this window, it says **Segmentation = 5** **MetaCrit = 1**. This means that the optimal microstate solution is five microstates. The five-microstate solution is also highlighted in red. You can click on the other two solutions and you will see the **Segmentation** number change as well as the **MetaCrit**, which is discussed in Cartool's **Reference Guide**. 
* The following paper also summarizes the meta-criterion nicely: Bréchet, L., Brunet, D., Birot, G., Gruetter, R., Michel, C. M., & Jorge, J. (2019). Capturing the spatiotemporal dynamics of self-generated, task-initiated thoughts with EEG and fMRI. _Neuroimage_, 194, 82-92. [https://doi.org/10.1016/j.neuroimage.2019.03.029](https://doi-org.proxy.lib.duke.edu/10.1016/j.neuroimage.2019.03.029)

3. The **.ep** files are the different microstate solutions.
* Since the optimal solution is five microstates, the relevant file with the five microstates is the one ending in **Resampled.05.(05).ep**.
* You can open this file in a new Cartool window and _link_ it to your channel locations file to view the five microstates.

<img width="700" alt="stage_2_4" src="https://github.com/jamiegonzalez/idk/assets/131913466/5c647286-2c25-42f7-89f2-b0c9fd63cefd">

* To link the two files as in the screenshot above, highlight the entire left window with your cursor (you can see it is highlighted in red), and in the right window, select the 2D symbol and then the 10th symbol (which looks like a few microstates partially overlapping each other and three dots on top of them) to display all five microstates at the same time. These are the group-level microstates. All that is left is to _backfit_ them to the original data (Stage 3).
* If you are curious, you can also view the other solutions that are not optimal. 

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1N5o1mNeXdrQvmAc8rJyUG_canVtiCkUl/view?usp=drive_link)

### Stage 3: Backfitting

The third stage of microstate analysis - called backfitting - is performed at the individual-level. The optimal set of microstates that were identified for the group in Stage 2 can now be backfit to the original spatially-filtered data of each participant. This procedure results in a spreadsheet with values of each microstate's temporal properties for each participant. 

Go to **Tools** -> **EEG and Tracks** -> **Fitting templates to EEG files**

In the **(1) Template to Fit** section, click **Browse** next to **Fit with Templates from File** and find your **.ep** file with the optimal number of microstates (it should be in your Stage 2 outputs folder). In this tutorial, this is the file ending in **Resampled.05.(05).ep**.

In the **(2) Groups of Files to be Fitted** section, click **Add New Group of Files** and find your original spatially-filtered EEG data. Select all of the files (here there are 55) and click **Open**.

Do not do anything in the **(3) Epochs to fit** section.

In the **(4) Output Options** section, click **Browse** to set the path of where you want to save the results of Stage 3.

<img width="400" alt="stage_3_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/a3a97cb1-d434-4ec4-b041-a7e396c6ddb4">

Click **Next**.

In the **File Presets** drop-down, select **EEG / Surface / Spontaneous**. This preset will backfit the microstates to all time frames rather than just GFP peaks.

In **(1) Data Preprocessing**, deselect the **Spatial Filter, using XYZ file**, which is preselected. You already applied the spatial filter before you began the microstate analysis, so you do not need to do it again. Leave everything else as is in this section, and in the **(2) Labeling Parameters** section as well.

In the **(3) Temporal Postprocessing** section, select **Rejecting Small Segments** so that both **Segments Temporal Smoothing** and **Rejecting Small Segments** are selected. Now, the number you enter for both **Window Half Size** and **Shorter or equal to** boxes will be the same. In fact, when you change the first one, the second one should change too. This number will depend partially on your data's sampling rate and the minimum duration of time for which you believe a microstate is a microstate. For example, if a microstate is not a microstate if it is shorter than 30 ms, then the number to enter in these two boxes is 8 because the sampling rate here is 250 Hz or 1 data point for every 4 ms. If you enter 8, that means microstates shorter than 32 ms will be rejected (the first half will go to the preceding microstate and the second half will go to the proceeding microstate). Also, the sliding window for temporal smoothing will be 32 ms as well. Leave the **Strength (Besag factor)** as is (should be automatically 10). Additional information about temporal postprocessing can be found in Cartool's **Reference Guide**.

<img width="400" alt="stage_3_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/0ea323a0-7d1c-4c63-a975-f0a1486b682f">

Click **Next**.

In the **(1) Variables to Extract** section, select which temporal properties you want values for. Those recommended are:
* Mean GFP
* Mean Correlation
* GEV
* Mean Duration
* Time Coverage
* Segment Count Density (which is Occurrence)

In the **(2) Markov Chains** section, select **Joint States Probabilities & Transition Matrices**. This will give you a spreadsheet with transition probabilities. 

You do not need to do anything in the **(3) Resting States** section.

<img width="400" alt="stage_3_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/6bcba248-4ff9-4f84-96e4-d2492abf1624">

Click **Process**.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1r_2N6wqUq9eM0zKAgKOsW5oLt7rE5C7v/view?usp=drive_link)

#### Stage 3 Outputs

After the computation is done, the location you specified will contain a folder with several files and folders. For this tutorial, only the following are relevant:
* **Data Clusters** folder: Contains five files per participant. Each file represents all time points labeled with a particular microstate. This folder will be needed for source localization later.
* **Markov Chains** folder: Contains transition probabilities. See Cartool's **Reference Guide** for more information. 
* File ending in **.csv**: Spreadsheet with values for all temporal parameters
* File ending in **.ep**: The same microstate solution file as in Stage 2.
* File ending in **.vrb**: History file with input parameters.

_Note._ For all files, microstates are ordered in the same order as in the **.ep** file. The order DOES NOT correspond to canonical microstate A, B, C, D, E, F, G labeling. 

***

## Source localization

You are ready to perform source localization on the microstates. Source localization is important because it helps to determine the functional significance of microstates. Without source localization, it will be very hard to interpret any brain-behavior relationships you observe with the temporal properties of microstates; especially when working with populations that do not have much previous microstate analysis with source localization research to base findings on (e.g., infants and children).

_Note 1._ Each step of source localization must be done separately for different age groups / different sets of MRI files. In this tutorial, there are separate MRI files for 5-to-8- and 8-to-11-month-olds. Thus, for the current tutorial, you should perform source localization separately for 5-to-7-month-olds (using the MRI files for 5-to-8-month-olds) and 8-to-10-month-olds (using the MRI files for 8-to-11-month-olds). The steps below will only be demonstrated for the 5-to-7-month-olds, so they should be repeated for the 8-to-10-month-olds after.

_Note 2._ Source localization will take up several GB of storage on your computer. Check your storage capacity before starting to prevent crashing.

### Creating Inverse Solution Matrices 

Go to **Tools** -> **Inverse Solutions** -> **Creating Inverse Solution Matrices**.

In the **(1) MRIs Preprocessing** section, next to **MRIs Presets**, select **Skip MRI Preprocessing** or **Template MRI / Already Preprocessed MRIs** (they are the same) because your MRIs should be ready to go (if you followed all steps in the **Data Preparation** section). **Browse** for all of the files (Head, Brain, Grey Mask, Tissues). As discussed in the **Data Preparation** section, the grey mask and tissues files are recommended but optional if you do not have them.

In the **(2) Electrodes Preprocessing** section, next to **Electrodes Presets**, select **Coregistration already done / Just load the file already** because your channels should be ready to go (if you followed all steps in the **Data Preparation** section). **Browse** for the file. 

In the **(3) Solution Space** section, next to **Solution Space Presets**, select **Computing the Solution Points / Adult**. The difference between the **Adult** and the **Newborn** options is that the **Adult** one will only place solution points in the grey matter while the **Newborn** one will place solution points in the entire brain (grey and white matter). This is because grey and white matter are not yet differentiated in the newborn brain. In this tutorial, the **Adult** option is selected because grey and white matter is differentiated enough in 5-to-10-month olds. 

Next, select the **Number / Resolution of Sol. Points**. Numbers < 10 will be spacing of voxels in millimeters while numbers > 10 will be the number of solution points fit in the grey matter. Using millimeters is recommended because it is easier to understand / interpret. 5 mm will be used in this tutorial to represent a 5 mm resolution of source localization results.

In the **Lead Field (Forward Model)** section, select which **LSMAC** model you want. It is recommended that you use a 4- or 6-shell model as these are the most recent and accurate. For this tutorial's data, a 4-shell model will be selected (select **LSMAC / 4-Shell / Exact Equations**). 

Next to **Targeted Age**, enter the mean age of your participants in years (here, .54), which will automatically adjust the **Skull Conductivity** and **Adjusting Skull Mean Thickness to** values.

In the **(5) Inversion (Inverse Model)** section, select which **Inverse Models** you want. This will depend on the goals of your analysis. In this tutorial, only **LORETA** is selected. Discussion of the different inverse models is beyond the scope of this tutorial, but is an important _a priori_ decision that you should make.

Finally, in the **Options** section, **Browse** for your output path. Next to **User Annoyance Level**, **Interactive Processing** is recommended, which will walk you through several checks to make sure the inverse solution matrices are created properly. 

<img width="300" alt="sources_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/609078e1-6302-4e70-b0bd-06f7660505ce">

Press **OK**.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1jyebdFJinrLOkhie3aXZeKjiEUnjuV9k/view?usp=drive_link)

This process will produce a folder with your inverse solution matrices. You will need these in the next step. 

### Computing Results of Inverse Solutions

Go to **Tools** -> **Inverse Solutions** -> **Computing Results of Inverse Solutions**.

Next to **EEG Presets**, select **Resting States - Clusters from Fitting output**. Clusters are produced during Stage 3 (backfitting) of microstate analysis.

In the **(1) Groups of EEG Files** section, press **Add New Groups of Files** and browse for the **Data Clusters** folder in your microstate analysis Stage 3 output folder. Select all files. Cartool will then organize them for you by microstate. Check to make sure it is accurate. Here, you should have 29 files (each from one participant) and five clusters, one for each microstate (remember this is only the 5-to-7-month-olds for now; the other 26 participants will be processed separately since they require different inverse solution matrices). 

In the **(2) EEG Preprocessing** section, deselect **EEG Spatial Filter, using XYZ file**. The data are already spatially filtered.

In the **(3) Inverse Processing** section, select **Browse** next to **Inverse Matrix File** and find the file with your inverse model, which you created in the previous step (here, LORETA). The file will end in a **.is** extension. Do not touch anything else in this section.

Also, do not touch anything in the **(4) Inverse Postprocessing** or **(5) Output Options** sections.

<img width="300" alt="sources_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/80dd3111-4c9a-4925-819f-d119eb602253">

Click **Process**.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1Qz9jOEvAoYu9dRYEM37wMGM1crlmrwcb/view?usp=drive_link)

This process will produce source localization results for each of your microstate. They will be in the **Data Clusters** folder of your Stage 3 outputs folder. There will be a **.ris** file for each microstate (it will look something like **Centroids.Cond 1.ris**, **Centroids.Cond 2.ris**, and so on). And there will be a **Centroids.Subj Mean.ris** file as well. This will contain the mean sources for each microstate across participants in one file. The latter is the file you will work with in the next step. 

### Thresholding Results 

Right now, the **Centroids.Subj Mean.ris** file contains the mean sources for each microstate across participants. This file needs to be thresholded so that only the sources that are active in at least 95% of participants (95th percentile of active sources) for each microstate are displayed (or whatever threshold you want based on your goals).

Go to **Tools** -> **EEG and Tracks** -> **Exporting / Reprocessing Tracks**.

Click **Other Filters** and select **Thresholding, keeping Above**. Enter .95 (or whatever threshold you want). At least .90 is recommended. The greater this threshold, the more likely your sources are reflective of the true sources of a particular microstate. 

Press **OK**.

In the **(5) Output File** section, rename the **Filename Infix** if you wish, and importantly, change the **Output File Type** to **Binary file .ris (Results of Inverse Solutions)**.

Press **Batch Process** and find your **Centroids.Subj Mean.ris** file (or just drag it in). 

When asked to provide a sampling frequency, either leave it as 1000 or press **Cancel** (canceling will still run the above process). DO NOT change it to the sampling frequency of your data. The **Centroids.Subj Mean.ris** file has one time frame for each microstate, so if you change it to anything but 1000, your data will be wrong.

<img width="300" alt="sources_5" src="https://github.com/jamiegonzalez/idk/assets/131913466/ee5c2f0a-0c40-467b-a15d-69ada4c491c1">

<img width="300" alt="sources_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/f82e517a-4bb5-4137-a38c-53ae4bca2915">

Now, you will have source localization results that are thresholded to the 95th percentile.

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1iOZXi5IETQUuro28DZugLgi1T34yS7if/view?usp=drive_link)

You can view your sources directly in Cartool. To do this, open and link (using a **.lm** or **Link Many** window) the following files in one Cartool window:
* Brain MRI (file with **.nii** extension)
* Thresholded source localization results file (file with **.ris** extension)
* Solution points file (file with **.spi** extension)

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1kQhbl-ypSQvws5jB4vKJesL-tUOsmbdk/view?usp=drive_link)

Alternatively, you can convert your source localization results to volumes and view them in other software (e.g., AFNI). This will now be demonstrated in the following steps. If you are satisfied with viewing your source localization results in Cartool, you may stop reading this tutorial here. 

### Results of Inverse Solutions to Volumes

Currently, source localization results are 2D. To view them in AFNI, they need to be converted to 3D.

Go to **Tools** -> **Inverse Solutions** -> **Results of Inverse Solutions to Volumes**.

Leave the **Preset** as **Nifti files**. 

In the **(1) Volume Parameters** section, **Browse** for your **Grey Mask File** and your **Solution Points File**. Leave **Interpolation Type** as **Fast Cubic Kernels**.

In the **(2) Temporal Parameters** section, select **Processing All Data**. 

You do not need to change anything in the **(3) Output Options** section. 

<img width="300" alt="sources_4" src="https://github.com/jamiegonzalez/idk/assets/131913466/6c8a9c09-efd5-4c0d-a419-4232485c058a">

Press **Batch Process** and find your thresholded source localization file (or just drag it in). Cartool will now create a separate **.nii** file for each microstate in the same folder. The file ending in **TF0.ris.nii** will be microstate one, **TF1.ris.nii** will be microstate two, and so on (i.e., the numbers start from 0 not 1).

**Click the icon below for a video demonstration!**

[<img width="80" src="https://github.com/jamiegonzalez/idk/assets/131913466/8a2dbd86-21b5-4c98-ba82-a6b573a1d0ec" alt="video"/>](https://drive.google.com/file/d/1IHcpHQGJvvkQhAn3pMAG8RiX_SMZFWUV/view?usp=drive_link)

### Viewing Source Localization Results in AFNI

You are ready to view your results in AFNI. You will need the volumes files you created for each microstate in the previous section and the template brain MRI file. In AFNI, select the brain MRI file as your underlay and one of the microstate volume files as your overlay. You should now see 3D sources on an MRI brain. 

AFNI is advantageous because you can easily manipulate your data. For example, it is possible to demean and binarize sources, to calculate the overlap of sources or Dice coefficients between two source volumes, etc.. Demonstration of these manipulations is beyond the scope of the current tutorial for the time being.