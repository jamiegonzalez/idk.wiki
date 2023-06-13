<h1 ">Microstate Analysis in Cartool: A Step-By-Step Tutorial </h1>
<h5>

*** 

## Table of Contents

1. [Data Preparation](#data-preparation)

2. [Microstate Analysis](#microstate-analysis)  

3. [Source Localization](#source-localization)

***

## Data Preparation 

### Preprocessing
Our resting-state EEG data were preprocessed in [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) (Delorme & Makeig, 2004) in [MATLAB](https://www.mathworks.com/products/matlab.html) (MathWorks, Natick, MA) using custom scripts. The [Data Preprocessing](https://github.com/jamiegonzalez/idk/wiki/Data-Preprocessing) section of this tutorial details our preprocessing pipeline and provides instructions if you wish to use it. You may also use Cartool to preprocess your data, but we do not include a tutorial for this.

### Data Duration
After your data are preprocessed, you should think about whether you want each participant to have the same duration of data or if you are okay with each participant having different durations of data (assuming when you preprocessed your data you rejected segments). If you prefer the latter, you may have to enter data duration as a covariate in statistical analyses later. For this reason – to limit any potential effects of data duration – we prefer to trim each participant’s data to the same duration.

### Data Format
Cartool accepts various EEG data formats (see Reference Guide), one of which is BrainVision Analyzer (BVA) format. Using EEGLAB, we convert our data from its native .set file (which is not accepted by Cartool) to BVA’s .dat format (output: .dat, .vhdr, and .vmrk files). We provide a script for this conversion in the Data Preprocessing section.

### Spatial Filter
Before performing microstate analysis, we recommend applying a spatial filter to the data. This filter is unique to Cartool and is a huge advantage for improving the signal-to-noise of your data. Specifically, it removes topographic outliers and smooths topographies. Cartool’s **Reference Guide** (and the citation below) describes this spatial filter.
* Michel, C. M., & Brunet, D. (2019). EEG source imaging: a practical review of the analysis steps. *Frontiers in Neurology*, 10, 325. [https://doi.org/10.3389/fneur.2019.00325](https://doi.org/10.3389/fneur.2019.00325)

Here is an example of one data point from one participant before (left) and after (right) applying the spatial filter:

<img width="300" alt="Spatial_Filter_Demo" src="https://github.com/jamiegonzalez/idk/assets/131913466/f9172bf1-42cb-467a-b76e-12ba0408e6b6">

You will notice later that there will be opportunities to apply the spatial filter during the microstate analysis steps. However, we prefer to apply the spatial filter before this. Importantly, you should only apply the spatial filter once. If you apply it now, do not apply it again later! 

To apply the spatial filter, go to **Tools** -> **EEG and Tracks** -> **Exporting / Reprocessing Tracks**. 

<img width="400" alt="tutorial_spat_file_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/b65085da-fa12-4fe4-8ade-6eb204f345cb">

Click **Other Filters**. Go to **Spatial Filter, using XYZ file** and click **Browse**. Find your channel locations file. Enter the **Sampling Frequency** at the bottom (250 Hz in this tutorial). 

<img width="400" alt="tutorial_spat_file_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/ec5ac2b6-d7c9-4b0e-a863-5e84ad38c2f1">

Press **Ok**. Change the **Filename Infix** if you would like (here changed to SpatFilt) and leave the **Output File Type** as is. Press **Batch Process** and select the file(s) you would like to apply the spatial filter to (or just drag them in). 

<img width="400" alt="tutorial_spat_file_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/57101ff1-3225-4577-8a12-1fea4094b7ca">

### Channel Locations
You will need a template channel/electrode locations file. This is a file that can be opened in Cartool and includes X, Y, and Z coordinates as well as channel labels for all EEG channels. Your EEG system should provide these values for your specific EEG net. If you use Magstim-EGI (Electrical Geodesics, Eugene, OR) as we do, you can go [here](https://www.egi.com/knowledge-center/item/71-sensor-position-files-for-visualizing-data-in-third-party-software) to find these values in .sfp format, which you can open with most text editors (you can also find these values in MATLAB when you import an .mff file into EEGLAB). The Cartool Community website and Reference Guide includes examples of channel locations files. You can also easily create a channel locations file: 
1. Open Excel
2. In the first cell, input the total number of channels
3. Below the first cell, enter X values in the first column, Y values in the second column, Z values in the third column, and channel labels in the fourth column

<img width="200" alt="excel_chans" src="https://github.com/jamiegonzalez/idk/assets/131913466/91cf8352-430c-48c8-8e7b-aca639dcff7c">

4. Save your spreadsheet as a .txt file 
5. Exit out of Excel and change the file’s extension to .xyz (by renaming the file)
6. It should now be accepted by Cartool
7. Open it in Cartool and make sure the channels look reasonable (e.g., looks like a helmet, no holes in the helmet)

<img width="300" alt="Channel_Locations" src="https://github.com/jamiegonzalez/idk/assets/131913466/fe0b360d-4dcc-4c78-8115-ade107d75445">

This tutorial provides a channel locations file for an infant 128-channel HydroCel Geodesic Sensor Net that was downsampled to 105 channels (see Data Preprocessing & Data Files).

### Viewing Data
Now that you have a channel locations file and EEG data that are both able to be opened in Cartool, you can view the electrical potential topography at each time frame if you wish. To do this, you will need to “link” the files.
1. Open the channel locations file and one EEG data file in one Cartool window

<img width="600" alt="viewing_data_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/238f7c28-b8a8-4b70-91b9-c02fc4eab12d">

2. Click on the first blue **New "Link Many" file** icon at the top of Cartool, which will open a new **.lm** window

<img width="200" alt="viewing_data_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/41ca2c0b-8ba6-4339-bea2-5346f5f4a179">

3. Click on the yellow cross or plus sign at the top of Cartool (your cursor should now turn into a cross / plus sign)
4. First click on the channel locations window and then on the EEG data window (both files should appear in the “Link Many” window that was created previously)
5. Click somewhere outside of all three of those windows and your cursor should return to normal
6. Now the filed are “linked” and you can view the electrical potential topography of each time frame by clicking through the EEG data file (as you click on different time frames, the topography will change)

<img width="600" alt="viewing_data_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/cefdae66-31b9-4255-8d77-cb3a9cb9cb7c">

The topography is presented on your 3D channel locations file. If you click on this file, you can change it to 2D by pressing the 2D icon at the top of Cartool.

### MRI Files
To perform source localization of your microstates, which we encourage, but only if you are using a high-density channel net (100+ channels), you will need template MRI files. If you have individual MRI files, you will be able to get even better source localization estimates. This tutorial, however, focuses on using template MRI files. Later, when performing the source localization, we will briefly comment on how to adapt the method for individual MRI files.

You will need four MRI files (T1-weighted), two of which are optional:
1. Head: The entire head, before skull-stripping and brain extraction

<img width="300" alt="mri_head" src="https://github.com/jamiegonzalez/idk/assets/131913466/732a80bf-009b-4ea0-9e27-6205faf11c6e">

2. Brain: Just the brain, after stripping the skull

<img width="300" alt="mri_brain" src="https://github.com/jamiegonzalez/idk/assets/131913466/612633c2-6fac-4c94-bd33-ee5a8a7bc460">

3. Grey Matter Mask (Optional): Extracted grey matter from the brain

<img width="300" alt="mri_grey" src="https://github.com/jamiegonzalez/idk/assets/131913466/d84b120f-c828-4cbf-ad2d-78289d54e9b5">

4. Tissues (Optional): Segmented tissues which may include the scalp, fat, muscle, CSF, blood, eyes, air, the skull, the skull’s compact tissue, the skull’s cancellous tissue (spongy), the skull’s sutures, the brain, grey matter, and white matter.

<img width="300" alt="mri_tissues" src="https://github.com/jamiegonzalez/idk/assets/131913466/1d9f6790-52b1-47de-b6d4-6126ab2ec757">

The grey matter mask is optional because Cartool can extract it. The tissues file is optional because Cartool can estimate tissue boundaries. While optional, both are of course much better to have.

We provide template MRI files for use with data from 5- to 11-month-old infants (two sets of files; one set for 5-8-month-olds and another for 8-11-month-olds). We downloaded these templates from the [NIH MRI Study of Normal Brain Development](https://www.mcgill.ca/bic/software/tools-data-analysis/anatomical-mri/atlases/nihpd2) (citation below). However, they are of lower quality than adult templates, and it seems that they have not been well reviewed and/or they had too few participants. For example, we noticed that some of the participants were co-registered incorrectly (e.g., appear as a sideways "ghost" head) and that the brain mask was missing temporal poles. While we have corrected these errors for the templates we included in this tutorial, users must use _extreme_ caution if downloading templates from this link or another (i.e., please thoroughly check anything you download as this will have major impacts on your source localization).
* Fonov, V. S., Evans, A. C., McKinstry, R. C., Almli, C. R., & Collins, D. L. (2009). Unbiased nonlinear average age-appropriate brain templates from birth to adulthood. *NeuroImage*, (47), S102. [https://doi.org/10.1016/S1053-8119(09)70884-5](https://doi.org/10.1016/S1053-8119(09)70884-5)

### Coregistering Electrodes to MRI Head
To perform source localization, you also have to co-register the channel locations file to the MRI head file. Essentially, we “glue” the EEG net to the skull. Cartool has a neat tool for doing this.

Go to **Tools** -> **Electrodes Coordinates and Solution Points** -> **Coregistering Electrodes to MRI Head**. Leave the preset as is if starting from scratch (which you are if you have not performed a coregistration before). Go to **Source XYZ file** and **Browse** for your channel locations file. Go to the **Target MRI Head file** and **Browse** for the MRI head file. Then, both will appear in your Cartool window together with the net placed poorly on the head. 

<img width="500" alt="poor_coreg" src="https://github.com/jamiegonzalez/idk/assets/131913466/27dbc87d-c8b0-4360-9d48-1e2fb6283ff1">

Clearly this is not how we want the net placed on the head.

So, now we use the **Actions** to get the EEG net in place. It should represent as close as possible the way the net was placed on each participant. Of course, there will be error as each participant’s head is shaped differently and the net was likely not perfectly placed each time. Play around which each function (**Rescale, Translate, Rotate**). 

<img width="500" alt="coreg_hover" src="https://github.com/jamiegonzalez/idk/assets/131913466/cb38a34f-d823-40e6-a9fa-7d36639013e3">

The net will hover, but when you press **Glue to Scalp** it will get as close to the skull as possible. If you are happy with the coregistration, click **Browse**, rename the file, and find the folder where you want to save it. Then press Ok. If you are not happy with it, press **Glue to Scalp** again and keep playing around until you get it right.

<img width="400" alt="net_hover_good" src="https://github.com/jamiegonzalez/idk/assets/131913466/3169e5f5-e3d0-4ad7-95c5-b93df0f0d3cd">
<img width="400" alt="net_glued" src="https://github.com/jamiegonzalez/idk/assets/131913466/b70fb896-e0a3-43e8-bf91-d0969effa65c">

_Note._ If you have fiducial channels (i.e., nasion, right and left preauricular points), which we do in the above images (FidNz is the nasion and FidT9 is the left preauricular point), you can use them to guide the placement (it is helpful). However, after you save the file, you must open it again in a text editor, and remove the fiducial channels (because they do not contain any recorded EEG data). This will not affect the other channels. 

We provide the coregistered 105-channel locations files for each provided set of MRI files, here [INSERT LINK] (one for the 5-8-month-olds and another for 8-11-month-olds). 

## Microstate Analysis

This tutorial performs microstate analysis on one group of 55, 5-to-10-month-old infants in 3 stages + source localization.

### Stage 1: Individual-Level

The first stage of microstate analysis is performed at the individual-level. For each participant, an optimal set of microstates is identified (either one set if you select the entire dataset approach or many sets if you select the resampling approach below). 

Go to **Tools** -> **EEG and Tracks** -> **Segmentation of EEG files**

In the **File Presets** drop-down, select one of the following:
1. Resting / First Stage on Individual(s) / Entire Dataset
2. **Resting / First Stage on Individual(s) / Resampling** (RECOMMENDED)

We recommend the resampling approach, which improves the results of K-means clustering. This approach is described in Cartool's Reference Guide, including reasons for why you should use it.

In the **(1) Segmenting Groups of Files** section, click **Add New Group of Files** and load your preprocessed and spatially filtered EEG data files.

In the **(2) Epochs** section, next to **Resampled Epochs**, which should already be selected if you selected the resampling preset above, enter the number of **Epochs** as **50** in the first box (we recommend always using 50) and adjust the number of time frames in the send box (**[TF]**) so that you are **Covering** at least **95% Data** (do not modify the third box; it automatically changes as you adjust the first two boxes). We like to get to **Covering 99.9% Data**, but anything above 95% is appropriate (the higher this number, the more data you are representing in the K-means computation). The number of time frames will depend on the duration of your data. For example, with 5 minutes of data, we need **50 Epochs, of 10000 [TF], Covering 99.9% Data**. The more data you have, the higher the number of time frames you will enter in the second box. If you chose to perform Stage 1 on the Entire Dataset, ignore this section (it will not be selected).

In the **(3) Files Options** section, click **Browse** to set the path of where you want to save the results of Stage 1. Sometimes, strangely, after selecting your file path, the number of Epochs in the first box changes. If this happens, just change it back to 50.

<img width="400" alt="stage_1_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/407ee5f1-c9ae-4621-a0aa-d59a10e66ec0">

We are not done yet! Click **Next**.

In the **Computation Presets** drop-down, select **EEG / Surface / Rest. States / Individuals / K-Means (recommended)**.

The recommended approach will extract topographies only at GFP peaks, which have the highest signal-to-noise. The **All Data** approach will extract topographies at every time frame, which will decrease the quality of your K-means output. For example, the time between GFP peaks may represent transition topographies (i.e., those that reflect the transition between one microstate to an another). We do not want to include these topographies in the K-means computation because they do not represent microstates per se. Backfitting (Stage 3; described later) will be performed on all time frames though.

In the **(1) Data Preprocessing** section, deselect the Spatial Filter because we already applied it earlier (be careful not to apply the spatial filter more than once). Also, deselect **But Excluding Bad Epochs** because you should have already excluded any bad epochs during preprocessing (which is the case if you are using our data preprocessing scripts). If you only marked bad epochs during preprocessing, but did not remove them, then you should keep this option selected and provide marker information so that Cartool knows what data to include versus exclude.

In the **(2) Clustering Parameters** section, do not change anything unless you do not want to use K-Means. While you technically can use T-AAHC, we always recommend K-Means for resting-state data. This is why T-AAHC is not an option in the presets drop-down for resting-state, but you can change from K-means to T-AAHC here if you would like.

In the **(3) Temporal Postprocessing** section, do not change anything either. This is done during backfitting (Stage 3), not now.

<img width="400" alt="stage_1_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/28ff344f-9de3-44b6-92a9-41dd73ff0414">

Click **Process**.

#### Stage 1 Outputs

After the computation is done, the location you specified will contain a folder with four files for each resampled epoch for each participant (or just four files for each participant if you did not use the resampling approach).
1. Data file with **.ep** extension (contains the identified optimal microstate)
2. Verbose (history/information) file with **.vrb** extension (tells you what was done; inputs)
3. Error file with **.data** extension (tells you how many microstates was optimal... more on this later during Stage 2)
4. Markers file with **.mrk** extension (ignore this; not important)

In this tutorial, we chose to have 50 epochs during resampling, which means each participant should have 200 files. Since we have 55 participants, this will result in 11,000 files. Do not worry - these files are tiny! All together, the folder takes up only 353 MB. 

### Stage 2: Group-Level

The second stage of microstate analysis is performed at the group-level. An optimal set of microstates is identified for the group. 

Go to **Tools** -> **EEG and Tracks** -> **Segmentation of EEG files**

In the **File Presets** drop-down, select one of the following:
1. Resting / Second Stage on Group(s) / Entire Dataset
2. **Resting / Second Stage on Group(s) / Resampling** (RECOMMENDED)

In the **(1) Segmenting Groups of Files** section, click **Add New Group of Files** and load all of the data files (the ones with a **.ep** extension) that are in your Stage 1 results folder. In our tutorial data, this is 2750 files (i.e., 50 resampled epochs x 55 participants in Stage 1 = 2750 files).

In the **(2) Epochs** section, next to **Resampled Epochs**, again, we recommend the resampling approach:
* **Epochs** = 100 (always)
* **Time frames** **[TF]** = 1000 (dependent on your data; here 1000 gives us **Covering 99.9% Data***)

In the **(3) Files Options** section, click **Browse** to set the path of where you want to save the results of Stage 2.

<img width="400" alt="stage_2_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/b565e4ff-e14c-4ace-ae99-a2a12abdfbb8">

We are not done yet! Click **Next**.

In the **File Presets** drop-down, select **EEG / Surface / Rest. States / Grand Clust. / K-Means**.

Now, **Whole Data** is selected, meaning that all the data that was produced in Stage 1 will be used in this stage. Nothing else needs to be touched.

<img width="400" alt="stage_2_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/baf721de-2334-4af3-a064-05f21251ccc7">

Click **Process**.

#### Stage 2 Outputs

After the computation is done, the location you specified will contain a folder with one folder called **Resampling**, one **.data** file, and several **.ep** files.
1. The **Resampling** folder will contain - similar to the outputs of Stage 1 - four files per resampled epoch
2. The **.data** file will contain the optimal microstate solution

<img width="400" alt="stage_2_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/97645ce9-47a1-4e70-a6fa-0888b449d06a">

* At the top of this window, it says **Segmentation = 5** **MetaCrit = 1**. This means that the optimal microstate solution is 5 microstates. The 5-microstate solution is also highlighted in red. You can click on the other two solutions and you will see the segmentation number change as well as the **MetaCrit**, which is discussed in Cartool's Reference Guide. 

3. The **.ep** files are the different microstate solutions
* Since the optimal solution is 5 microstates, the only one of these files that we care about is the one ending in **Resampled.05.(05).ep**
* You can open this file in a new Cartool window and _link_ it to your channel locations file to view the 5 microstates

<img width="700" alt="stage_2_4" src="https://github.com/jamiegonzalez/idk/assets/131913466/5c647286-2c25-42f7-89f2-b0c9fd63cefd">

* Here, when I linked the two files, I then highlighted the entire left window with my cursor (you can see it is highlighted in red), and in the right window, I selected the 2D symbol and the 10th symbol (which looks like a few microstates partially overlapping each other and three dots on top of them) to display all five microstates at the same time. These are our group-level microstates! All that is left is to _backfit_ them onto the original data (Stage 3).
* If you are curious, you can also view the other solutions that are not optimal. 

### Stage 3: Backfitting

The third stage of microstate analysis is performed at the individual-level. The optimal set of microstates that we identified for the group - the result of Stage 2 - can now be back-fit or back-projected to the original spatially-filtered data of each participant. This procedure results in a spreadsheet with values of each microstate's temporal properties for each participant. 

Go to **Tools** -> **EEG and Tracks** -> **Fitting templates to EEG files**

In the **(1) Template to Fit** section, click **Browse** next to **Fit with Templates from File** and find your **.ep** file with the optimal number of microstates (it should be in your Stage 2 outputs folder). In this tutorial, this is the file ending in **Resampled.05.(05).ep**.

In the **(2) Groups of Files to be Fitted** section, click **Add New Group of Files** and find your original spatially-filtered EEG data. Select all of the files (here we have 55) and click **Open**.

Do not do anything in the **(3) Epochs to fit** section.

In the **(4) Output Options** section, click **Browse** to set the path of where you want to save the results of Stage 3.

<img width="400" alt="stage_3_1" src="https://github.com/jamiegonzalez/idk/assets/131913466/a3a97cb1-d434-4ec4-b041-a7e396c6ddb4">

Click **Next**.

In the **File Presets** drop-down, select **EEG / Surface / Spontaneous**. This preset will back-fit the microstates on all time points. 

In **(1) Data Preprocessing**, de-select the *Spatial Filter, using XYZ file**, which is preselected. We already applied the spatial filter before we even began the microstate analysis, so we do not need to do it again. Leave everything else as is in this section and in the **(2) Labeling Parameters** section.

In the **(3) Temporal Postprocessing** section, select **Rejecting Small Segments** so that both **Segments Temporal Smoothing** and **Rejecting Small Segments** are selected. Now, the number you enter for both **Window Half Size** and **Shorter or equal to** boxes will be the same. In fact, when you change the first one, the second one should change too. This number will depend partially on your data's sampling rate and the minimum duration of time for which you believe a microstate is a microstate. For example, we believe a microstate is not a microstate if it is shorter than 30 ms. The number we enter in these two boxes is therefore 8 because our sampling rate is 250 Hz or 1 data point for every 4 ms. If we enter 8, that means microstates shorter than 32 ms will be rejected (the first half will go to the preceding microstate and the second half will go to the proceeding microstate). Also, the sliding window for temporal smoothing will be 32 ms as well. Leave the **Strength (Besag factor)** as is (should be automatically 10). Additional information about temporal postprocessing can be found in Cartool's Reference Guide. 

<img width="400" alt="stage_3_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/0ea323a0-7d1c-4c63-a975-f0a1486b682f">

Click **Next**.

In the **(1) Variables to Extract** section, select which temporal properties you want values for. 

We usually select:
* Mean GFP
* Mean Correlation
* GEV
* Mean Duration
* Time Coverage
* Segment Count Density (which is occurrence)

In the **(2) Markov Chains** section, select **Joint States Probabilities & Transition Matrices**. This will give you a spreadsheet with transition probabilities. 

You do not need to do anything in the **(3) Resting States** section.

<img width="400" alt="stage_3_3" src="https://github.com/jamiegonzalez/idk/assets/131913466/6bcba248-4ff9-4f84-96e4-d2492abf1624">

Click **Process**.

#### Stage 3 Outputs

After the computation is done, the location you specified will contain a folder with several files and folders. For this tutorial, we only care about the following:
* **Data Clusters** folder: Contains 5 files per participant. Each file represents all time points labeled with a particular microstate. This folder will be needed for source localization later.
* **Markov Chains** folder: Contains transition probabilities. Please see Cartool's Reference Guide for more information. 
* File ending in **.csv**: Spreadsheet with values for all temporal parameters
* File ending in **.ep**: The same microstate solution file as in Stage 2.
* File ending in **.vrb**: History file with input parameters.

_Note._ For all files, microstates are ordered in the same order as in the **.ep** file.

## Source localization

We are ready to perform source localization on our microstates. Source localization is important because it helps to determine the functional significance of microstates. Without source localization, it will be very hard to interpret any brain-behavior relationships your observe with the temporal properties of microstates; especially when working with populations that do not have much previous research to base findings on (e.g., infants).

### Step 1: Creating Inverse Solution Matricies 
_Note: Repeat these steps twice for each age. First for 6-month-olds, then for 9-month-olds._

1. Launch Cartool and locate the **Tools** option in the top left corner. 
<img width="349" alt="Screenshot 2023-06-03 at 12 39 23 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2ca46a63-86f2-4adf-bff7-bd3a2037314a">

2. Select **Inverse Solutions**. 
<img width="344" alt="Screenshot 2023-06-03 at 12 39 37 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a8ee6018-c874-4e4f-b014-ae61301472c3">

3. Choose **Creating Inverse Solution Matricies** from the submenu. 
<img width="392" alt="Screenshot 2023-06-03 at 12 39 46 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4c350fc9-7cc9-4152-96b8-7b300edd6f73">

4. In the newly opened window, under **MRIs Presets**, select **Skip MRI Preprocessing** from the dropdown menu.
<img width="667" alt="Screenshot 2023-06-03 at 12 40 05 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/bd84e597-0dff-42e7-867c-1bd34948c2b1">

5. Locate **Full Head MRI** and click the **Browse **button.
<img width="643" alt="Screenshot 2023-06-03 at 1 14 50 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/b321f3d5-1b51-4a4e-acf4-59f5d7453466">

6. On your desktop, find the files and select **Open**. 
<img width="900" alt="Screenshot 2023-06-03 at 12 40 35 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/dd5225a5-62f9-4384-8ada-8f255b9ba3f4">

<img width="895" alt="Screenshot 2023-06-03 at 12 41 01 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/20dd9e88-3ca6-443a-a76d-1bb581824061">

7. Next to **Electrodes Presets**, choose the **Coregistration already done / Just load the file already** option from the dropdown menu.
<img width="663" alt="Screenshot 2023-06-03 at 12 41 22 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/50c8a30e-0496-4828-9a8a-8dd46da4fb5f">

<img width="667" alt="Screenshot 2023-06-03 at 12 42 29 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c686e193-c737-4293-b4da-209f578d569f">

8. In the **Loading Electrodes Coordinates File** section, click **Browse** and find the coregistered electrode channel locations file, then click **Open**. 
<img width="658" alt="Screenshot 2023-06-03 at 1 16 49 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e4f9baaa-56c8-4c77-be80-25a4ac9d58ab">

<img width="897" alt="Screenshot 2023-06-03 at 12 43 10 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f646942e-a67a-42d0-8aa3-8afa678eba4a">

9. Under the **Solution Space** section, select **Using the Solution Points from the reloaded Lead Field below**. 
<img width="665" alt="Screenshot 2023-06-03 at 12 43 46 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/66917f42-d4e1-4e57-80c6-4d470863e4f2">

<img width="649" alt="Screenshot 2023-06-03 at 1 18 32 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e08921de-56b1-45b4-8e56-edfa96dbb1a0">

10. In the **Number / Resolution of Sol. Points** section, specify the desired resolution in either millimeters or solution points. 

_Note that entering a number below 10 will give you the resolution in millimeters, while a larger number will correspond to solution points. We recommend entering a value of 5._

<img width="656" alt="Screenshot 2023-06-03 at 12 47 17 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/17f27acb-f5ad-4a5d-a84b-b900007c9590">

11. Next to **Lead Field Presets**, choose the **LSMAC / 4-Shell / Exact Equations** option.
<img width="662" alt="Screenshot 2023-06-03 at 12 47 36 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c678d523-e3c6-4370-a3b0-ebf7af124ff6">

12. Specify the average age of your sample in the **Targeted Age** field. _In our case, it is 0.5_.
<img width="661" alt="Screenshot 2023-06-03 at 12 46 49 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/43609001-e6d6-47b3-9e1a-65b9e96ddb78">

13. To define the **Output Base File Name**, click the **Browse** button and choose the location where you want to save the file. Provide a name for the file and click **Ok**.
<img width="657" alt="Screenshot 2023-06-03 at 12 54 40 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c6eafea1-54a5-4319-9d0f-7b8fb06b7348">

<img width="894" alt="Screenshot 2023-06-03 at 12 57 20 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a9fb86f4-3d5e-4697-9dcb-be09f4e1d42e">


### Step 2: Computing Results of Inverse Solutions
1. Launch Cartool and locate the **Tools** option in the top left corner. From the options, select **Inverse Solutions**.
<img width="346" alt="Screenshot 2023-06-05 at 12 10 18 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/0e7169f8-7739-410d-a0cb-0224fd563f1f">

2. Select **Computing Results of Inverse Solutions**. 
<img width="395" alt="Screenshot 2023-06-05 at 12 10 38 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/02d5a21c-1d5f-4332-a8c5-2bcc3f2ab931">

3. Next to **EEG Presets**, select **Resting States -Clusters from Fitting output** from the dropdown menu.
<img width="657" alt="Screenshot 2023-06-05 at 12 11 02 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/6ad44b49-372e-40b8-9956-f8b615f933e4">

4. Under the **Groups of EEG files** section, click on **Add New Group of Files**. 
<img width="665" alt="Screenshot 2023-06-05 at 12 11 28 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/676c8535-a6a2-4a88-8536-2f1409374a81">

5. On your desktop, navigate to the results of _Stage 3_ of microstate analysis.
<img width="900" alt="Screenshot 2023-06-05 at 12 12 00 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/6404731d-1218-40a5-8568-01c11f157bfd">
- Open the Data Clusters folder:
<img width="899" alt="Screenshot 2023-06-05 at 12 12 13 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/8c50012c-34d0-4ec8-8abe-65d2205c9e3c">
- Since we have different source localization files for 6-month-olds and 9-month-olds, we have separated the data by clusters based on participant age:
<img width="901" alt="Screenshot 2023-06-05 at 12 12 30 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/41f8bfdc-2567-4f99-9fdd-7cc7ec1b4500">
- To the right of File name, select All EEG Files from the drop-down menu, then choose all the files and click Open.
<img width="896" alt="Screenshot 2023-06-05 at 12 14 27 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/5b9afc22-8d32-4d29-b462-6f9145c44396">

6. In the **EEG Preprocessing** section, unselect the option **EEG Spatial Filter, using XYZ file**. 
<img width="666" alt="Screenshot 2023-06-05 at 12 16 10 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f9092ec0-14ad-4e4b-a3e2-408faeb3b98d">

7. Browse for the _inverse matrix file_ on your desktop.
- Go to the folder you created in _Step 1_ of inverse solutions and select **LORETA**. Then click **Open** and proceed to click **Process** at the bottom of the window.
<img width="895" alt="Screenshot 2023-06-05 at 12 18 57 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/9469a40c-6d06-43f3-bceb-12890b08c02c">

### Step 3: Results of Inverse Solutions to Volumes
1. In the top left corner of your screen, click on **Tools** and select **EEG and Tracks**. 
<img width="346" alt="Screenshot 2023-06-05 at 12 47 57 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/392ce063-16ac-4acb-b4e5-4f82d2a42443">

2. Choose **Exporting / Reprocessing Tracks**. 
<img width="416" alt="Screenshot 2023-06-05 at 12 48 16 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/fb9138bf-23da-4153-9da1-dc9d51e2d3f2">

3. In the new window, navigate to the **Processing Parameters** section and select **Other Filters**.
<img width="667" alt="Screenshot 2023-06-05 at 12 48 51 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a21d52cf-ec97-4c97-8080-fd70845ba26a">

<img width="662" alt="Screenshot 2023-06-05 at 12 49 00 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4727197e-db55-40af-b5bb-be74ba2a955f">

4. Locate **Thresholding, keeping Above** and set the value to **0.95**. Then, click **Ok**.

- _This selection includes sources present in 95% of participants._
<img width="672" alt="Screenshot 2023-06-05 at 12 49 45 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/9d84071f-fa36-4033-9b49-e00e8ce75d38">

<img width="666" alt="Screenshot 2023-06-05 at 1 01 26 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/37f54aca-ff7d-4e7d-99f6-b8b88d37c7e8">

5. Under **Output File**, modify the **Filename Infix** to your desired name. Then, in the **Output File Type** section, choose the **.ris** file format from the dropdown menu.
<img width="644" alt="Screenshot 2023-06-05 at 12 50 33 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e1b0275e-e79b-40c3-9ad0-468424f8dfa0">

6. At the bottom of the window, click on **Batch process** and locate the output file from _Step 2_ _(you can either browse for the file or simply drag and drop it into the designated area)_. Finally, click **Open**.
<img width="888" alt="Screenshot 2023-06-05 at 12 54 17 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/767150bc-8640-4e96-94fb-d5b4293011bc">

### Step 4: Thresholding Results
1. In the top left corner of your screen, click on **Tools** and select **Inverse Solutions**.
<img width="346" alt="Screenshot 2023-06-05 at 1 14 46 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/987e3460-eb4b-47ff-b7d4-33eac89a48b5">

2. Choose **Results of Inverse Solutions To Volumes**. 
<img width="396" alt="Screenshot 2023-06-05 at 1 14 58 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f4b9fe96-a425-45ab-af38-a2634e4de762">

3. Under **Volume Parameters**, load the _provided_ **Grey Mask File** and the **Solution Points File** created in _Step 2_.
<img width="672" alt="Screenshot 2023-06-05 at 1 15 28 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c8edc772-aa4f-40d5-9e98-651d65dcaf10">

_The grey mask file is provided:_
<img width="898" alt="Screenshot 2023-06-05 at 1 16 08 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/1555ecc0-c9c8-4590-ab26-e40a1427a567">

4. Under **Temporal Parameters**, select **Processing All Data**. 
<img width="663" alt="Screenshot 2023-06-05 at 1 19 08 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a23077a7-ba2c-4aae-8b71-40fc8a27ad6c">

5. Click **Batch Process** and locate the file that was the output of the previous thresholding in _Step 3_.
<img width="664" alt="Screenshot 2023-06-05 at 1 19 29 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/75488f0b-e3ca-434a-9255-a19b271fab4c">
