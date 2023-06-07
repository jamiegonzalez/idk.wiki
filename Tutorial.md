<h1 ">Microstate Analysis in Cartool: A Step-By-Step Tutorial </h1>
<h5>

[INSERT SOMETHING HERE]

## Part 1: Data Preparation 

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
To perform source localization, we also have to co-register the channel locations file to the MRI head file. Essentially, we “glue” the EEG net to the skull. Cartool has a neat tool for doing this.

Go to **Tools** -> **Electrodes Coordinates and Solution Points** -> Coregistering Electrodes to MRI Head. Leave the preset as is if starting from scratch (which you are if you have not performed a coregistration before). Go to **Source XYZ file** and **Browse** for your channel locations file. Go to the T**arget MRI Head file** and **Browse** for the MRI head file. Then, both will appear in your Cartool window. Now use the **Actions** to get the EEG net in place. It should represent as close as possible the way the net was placed on each participant. Of course, there will be error as each participant’s head is shaped differently and the net was likely not perfectly placed each time. Play around which each function (**Rescale, Translate, Rotate**). The net will hover, but when you press **Glue to Scalp** it will get as close to the skull as possible. If you are happy with the coregistration, click **Browse**, rename the file, and find the folder where you want to save it. Then press Ok. If you are not happy with it, press **Glue to Scalp** again and keep playing around until you get it right.

Note: If you have fiducial channels (i.e., nasion, right and left preauricular points), you can use them to guide the placement. However, after you save the file, open it again in a text editor, and remove the fiducial channels (because they do not contain any recorded EEG data). 

We provide the coregistered channel locations files for each provided set of MRI files (one for the 5-8-month-olds and another for 8-11-month-olds). 

<img src="https://github.com/jamiegonzalez/idk/assets/131913466/9b6a3d5f-f880-46b5-ab1a-d78718c9e366" width=50% height=50%>

_If using **6 to 9 month-olds and our MRI and channel locations files**, this is already done for you and provided._
1. Start by launching Cartool on your desktop and navigate to the top left corner where you will find the **Tools** option.
<img width="353" alt="Screenshot 2023-05-26 at 7 12 05 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/b383c74d-76d4-4b12-b209-65bc99030511">

2. Select **Electrode Coordinates and Solution Points** from the dropdown menu. 
<img width="320" alt="Screenshot 2023-05-26 at 7 12 58 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/5e881e87-c274-4ca6-97c1-effd9589c0f3">

3. Choose **Co-registering electrodes to MRI head** from the available options. 
<img width="341" alt="Screenshot 2023-05-26 at 7 13 51 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/258e17c4-4b5e-4ad4-9c50-ebd6560a0f42">

4. This action will open a pop-up window for you. Ensure that the presets are set to **Interactive Coregistration - Starting from scratch**.
<img width="672" alt="Screenshot 2023-05-26 at 7 15 55 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4843c4a8-d32c-4bd9-94a1-d28374e7adf9">

5. Locate the **Browse** button next to **Source XYZ file** and click on it. 
<img width="668" alt="Screenshot 2023-05-26 at 7 17 22 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a64b52d8-900b-4e8a-9382-91bbd8005985">

6. On your desktop, find and select the channel locations file that you created earlier.
<img width="941" alt="Screenshot 2023-05-26 at 7 17 08 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a3c07190-eb40-40e3-a549-fbe64c7bb715">

7. Directly below **Source XYZ file**, there is a **Target MRI Head file** option with another **Browse** button. Click on it.
<img width="671" alt="Screenshot 2023-05-26 at 7 18 36 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e380752b-899e-42a2-b49f-0c3d93a70294">

8. Locate and open the **MRI head file**. 
<img width="943" alt="Screenshot 2023-05-26 at 7 17 55 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e9a2869a-bee4-4845-8806-8061edea5cd1">

9. Your screen should now display the following:
<img width="653" alt="Screenshot 2023-05-26 at 7 19 16 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/38489be1-7fe6-4c87-873f-726d00f3d182">

10. In the **Actions** section, adjust the EEG cap to properly fit the head. 
<img width="656" alt="Screenshot 2023-05-26 at 7 27 18 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/b7440897-a111-434b-85b6-7b9da429dd37">

11. Once adjusted correctly, it should resemble the image shown below:
<img width="692" alt="Screenshot 2023-05-26 at 7 29 54 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/574c0745-8577-4ac7-ae23-6f15369b3ad4">

11. Finally, click on **Browse** in the **Output** section to save the file.
_You will need this file for source localization later on._ 
<img width="669" alt="Screenshot 2023-05-26 at 7 30 35 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/23e9a54a-935a-4bb8-89ad-ad00a5278b11">
<img width="662" alt="Screenshot 2023-05-26 at 7 31 06 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2f269220-41a7-4b20-97a2-6e296e703d96">


## Part 2: Microstate analysis

### Stage 1: Individual-Level
1. Launch Cartool on your desktop and locate the **Tool** button positioned at the top left corner of your screen 
<img width="354" alt="Screenshot 2023-05-27 at 1 34 08 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f09b250a-c657-4c44-bb8e-5e4c47db2eb5">

2. From the list of options, choose **EEG and Tracks**.
<img width="347" alt="Screenshot 2023-05-27 at 1 34 28 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/68c2ac16-a3c5-4bd0-a8f0-52ae6326cb8d">

3. A new menu will appear. Select **Segmentation of EEG files**.
<img width="425" alt="Screenshot 2023-05-27 at 1 34 53 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/84318076-8bbf-48dd-9324-ae23bc17881d">

4. You should now see this window displayed on your screen. 
<img width="670" alt="Screenshot 2023-05-27 at 1 35 15 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4563d0f5-270b-438b-9bf0-a404a073c3d5">
 
5. Beside **File Presets**, you will find an arrow. Click on the arrow and select **Resting States / First Stage of Individual(s) / Resampling** from the dropdown menu options.
<img width="671" alt="Screenshot 2023-05-27 at 1 36 04 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/b13cf6a8-9547-44c2-971d-f478fd20d0b1">

6. Within the **File Presets** section, find the **Segmenting Groups of Files** area. Click on the **Add New Group of Files** button. 
<img width="672" alt="Screenshot 2023-05-27 at 1 37 06 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/b503c744-16cc-4226-81c8-40290cfb6ee6">

7. On your desktop, locate and click on the filtered files, then press the **Open** button.
<img width="897" alt="Screenshot 2023-05-27 at 1 40 33 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/139dc962-c3a3-4354-9531-5f76a5e2d228">
<img width="898" alt="Screenshot 2023-05-27 at 1 37 56 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4c783074-3621-41b6-9e4f-fbb6bcd0680e">

8. In the **Epochs** section, locate **Resampled Epochs**.
<img width="660" alt="Screenshot 2023-05-27 at 1 42 15 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/39464f96-f9d3-4fa4-937e-fd26628f5fa7">


9. Adjust the values in this section. Set the **Epochs** to 50, and modify the **of** value so that it covers above 95% of the data, preferably closer to 99%. _(Hint: When you change the **of** number, you will notice the corresponding **Covering _% data** number changing)._
<img width="665" alt="Screenshot 2023-05-27 at 1 42 47 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/3fd26619-2612-41f7-b5a3-2a312f1adccd">


10. In the **File Options** section, click on **Browse**.
<img width="662" alt="Screenshot 2023-05-27 at 1 43 38 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/d4ba0e2f-fca8-4d6f-bf2d-25a3e6087879">

11. Navigate to a desired folder and save the file as "Stage 1" or choose a name of your preference. Then, click **Open**.
<img width="895" alt="Screenshot 2023-05-27 at 1 44 16 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/1d6fecf4-dec7-4b28-83cc-a8bdfcaab8f1">

12. Now, return to the **Epochs** section and make adjustments if the numbers you modified in _Step 9_ have changed.
<img width="660" alt="Screenshot 2023-05-27 at 1 44 38 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/eaeb6c27-9853-4d18-80d0-189849b9889a">


13. Proceed by clicking **Next**. 
<img width="660" alt="Screenshot 2023-05-27 at 1 47 44 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/9491a6fc-b3c9-4fb2-8cec-61369a6cd44b">


14. To the right of **Computation Presets**, you will find an arrow button. Click on it.
<img width="664" alt="Screenshot 2023-05-27 at 1 49 05 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/176f9dfa-c74e-43dd-b850-86a435508d34">


15. From the dropdown menu, select the _third_ option, which is **EEG / Surface / Rest. States / Individuals / K-Means (recommended)**.
<img width="653" alt="Screenshot 2023-05-27 at 1 50 08 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/066b9a32-4658-40c4-892b-d9699f874496">

16. Under **Data Processing**, deselect the **Spatial Filter, using XYZ file** option. Additionally, unselect **But excluding bad epochs**.  _Note: Your spatial filter has already been applied._
<img width="664" alt="Screenshot 2023-05-27 at 1 49 05 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/9b2499a6-ab50-4979-b281-a1c91ba5b7b6">

17. Finally, click **Process** to initiate the computation.
<img width="666" alt="Screenshot 2023-05-27 at 1 56 12 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e8ce1254-de9e-487c-b3c0-3b3fe6545994">



### Stage 2: Group-Level
1. Begin by launching Cartool and locating the **Tools** option in the top left corner of your screen.
<img width="319" alt="Screenshot 2023-05-31 at 8 33 26 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/eaca3d66-55aa-4641-ba29-c0bf6c7e235b">

2. From there, navigate to **EEG and tracks**. 
<img width="342" alt="Screenshot 2023-05-31 at 8 34 10 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/6c0fe0d3-dff8-4b3f-8d0b-c79aaa282201">

3. Select **Segmentation of EEG Files**.
<img width="421" alt="Screenshot 2023-05-31 at 8 34 41 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/dad16674-b5d9-4f36-93c1-96c7d7930541">

4. This will open a window that looks like this:
<img width="669" alt="Screenshot 2023-05-31 at 8 35 13 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c855d12c-6326-473c-b5fd-82c6d2aa56d4">

5. Proceed by clicking the arrow to the right of **File Presets** and choose **Resting States / Second Stage of Group(s) / Resampling** from the dropdown menu.
<img width="671" alt="Screenshot 2023-05-31 at 8 35 49 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/7ed00654-1b75-4f92-ad02-469069ed752c">

6. Within the **Segmenting Groups of Files** section, select **Add New Group of Files**. 
<img width="669" alt="Screenshot 2023-05-31 at 8 36 17 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4df8e369-25f3-41b5-9edf-86ffacb8a560">

7. Now, on your desktop, access the folder where you saved the files from _Stage 1 of Microstate Analysis_. 
<img width="898" alt="Screenshot 2023-05-31 at 8 37 02 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2c4c2adf-9e00-418e-a299-890ce15bd8cd">

8. Choose all the _EEG files_ in that folder and click **Open**. 
<img width="895" alt="Screenshot 2023-05-31 at 9 32 45 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f19c4700-e9f5-470c-90b9-14894174a89c">

9. In the **Epochs** section, locate **Resampled Epochs** 
<img width="662" alt="Screenshot 2023-05-31 at 8 41 00 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/ffb644c7-504f-495a-aae4-4b6a981260dc">

10. Adjust the values in this section. Set the **Epochs** to 100, and modify the **of** value so that it covers above 95% of the data, preferably closer to 99%.
_(Hint: When you change the **of** number, you will notice the corresponding Covering % data number changing)._
<img width="663" alt="Screenshot 2023-05-31 at 8 41 29 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/c6c0ce24-6a97-484c-a9e3-827594209548">

11. Proceed to the **File Options** section, and next to **Output Base File Name**, select **Browse**. 
<img width="663" alt="Screenshot 2023-05-31 at 8 41 42 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2af190d1-12fd-46d9-b8d8-bac862909f6a">

12. Select your output location and label it as **Stage 2**. 
<img width="889" alt="Screenshot 2023-05-31 at 8 42 06 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/5c877392-758d-48cc-af23-77c8271f403b">

13. Click **Next**. 
<img width="672" alt="Screenshot 2023-05-31 at 8 42 25 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/93a4e8e7-8775-49da-984a-3287a19694b7">

14. You should now see this pop-up screen:
<img width="672" alt="Screenshot 2023-05-31 at 8 42 25 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/29ff868e-2c98-4fb9-b0dc-981bd3ace9e3">

15. Next to **Computation Presets** select **EEG / Surface / Rest. States / Grand Clust. / K-Means** from the dropdown menu. 
<img width="653" alt="Screenshot 2023-05-31 at 8 43 17 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2ef89c1e-e315-4469-8cac-293ce2221e4b">

16. Finally, click **Process**. 
<img width="672" alt="Screenshot 2023-05-31 at 8 43 34 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/f8d0f4cc-a76d-4d40-aa17-cb853d045c77">

_Once you have completed the aforementioned steps, navigate to the output folder for **Stage 2**. Locate the error file and open it. The highlighted segmentation within this file will be required for **Stage 3**._

### Stage 3: Backfitting
1. Launch Cartool and locate the **Tools** option in the top left corner
<img width="347" alt="Screenshot 2023-06-01 at 4 05 04 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e9872cac-5340-4464-bf76-195f137a50d7">

2. Select **EEG and Tracks** from the menu.
<img width="341" alt="Screenshot 2023-06-01 at 4 05 41 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/d8c66368-a34b-4146-b2f3-a0e234520d38">

3. In the new window that appears, choose **Fitting templates to EEG files**. 
<img width="419" alt="Screenshot 2023-06-01 at 4 05 59 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/453ebd66-3194-4e48-ba30-eea473841379">

4. A new window will open. Navigate to the **Templates to Fit** section and click on **Browse**.
<img width="669" alt="Screenshot 2023-06-01 at 4 07 45 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/7af46510-7cb1-40ae-84d6-5411f9a75f95">

5. Locate your output file from _Stage 2_ on your desktop and click **Open**.
<img width="902" alt="Screenshot 2023-06-01 at 4 08 40 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/decde438-a15b-4546-bd9b-d405ed4e24c8">

<img width="898" alt="Screenshot 2023-06-01 at 4 09 07 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/9f9cb5f0-bc51-4265-b070-3efb7d793a30">

6. Under the **Groups of Files to be Fitted** section, click on **Add New Group of Files**. 
<img width="669" alt="Screenshot 2023-06-01 at 4 09 43 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/2f7b5e64-7f1b-4d10-9b4f-564173db2931">

7. Open the original files from _Stage 1 of Microstate Analysis_ on your desktop after the _spatial filter_ was applied. 
<img width="898" alt="Screenshot 2023-06-01 at 4 10 25 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/4345dd07-031d-4563-a416-4bcd59654b88">

<img width="902" alt="Screenshot 2023-06-01 at 4 10 39 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/99361182-bd8e-4889-a49c-4c254c877b5b">

8. In the **Output Options** section, click the **Browse** button next to **Output Base File Name**.
<img width="666" alt="Screenshot 2023-06-01 at 4 11 58 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/515b134f-584a-4880-b0fb-5bb51e027192">

9. Name the output file as **Stage 3** and click **Open**, then proceed by clicking **Next**. 
<img width="899" alt="Screenshot 2023-06-01 at 4 12 12 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/01085391-6fa9-4b44-8064-0cc0f7d58c37">

10. You should now see this new window on your screen:
<img width="670" alt="Screenshot 2023-06-01 at 4 12 34 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/a517691f-8a47-447b-a1d9-934a3449de7e">

11. Next to **Presets**, choose **EEG / Surface / Spontaneous** from the dropdown menu.
<img width="657" alt="Screenshot 2023-06-01 at 4 12 55 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/fba15757-4c32-404c-88e6-e71bc2017836">

12. Locate the **Data Processing** section and UNSELECT **Spatial Filter, using XYZ file**. 
<img width="663" alt="Screenshot 2023-06-01 at 4 13 36 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/ac66679a-8315-4a14-b1a7-b8f2f53cb153">

_Hint: When it's unselected, it will appear greyed out like this:_
<img width="667" alt="Screenshot 2023-06-01 at 4 13 47 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/8a87fe57-1287-477c-a76e-98a88d084b47">

13. In the **Temporal Postprocessing** section, select **Rejecting small segments**. 
<img width="670" alt="Screenshot 2023-06-01 at 4 14 07 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/6d739b3c-5030-4e9e-a129-bac62dc99661">

14. Then, modify the** Window Half Size** to X and click **Next**.
<img width="665" alt="Screenshot 2023-06-01 at 4 14 28 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/3340f55d-e8ed-4d5a-bf5d-16ffcc52287a">

15. You will now see the following on your screen:
<img width="667" alt="Screenshot 2023-06-01 at 4 15 19 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/d628299c-5827-4e72-92bb-7cdf58563a6e">

16. If you want to include _transition probabilities_, select **Joint States Probabilities & Transition Matrices**. Finally, click **Process**.
<img width="664" alt="Screenshot 2023-06-01 at 4 15 31 PM" src="https://github.com/jamiegonzalez/idk/assets/112637885/e03d8b4d-8911-4dda-99a1-b30696bc81b3">





## Part 3: Source localization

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
