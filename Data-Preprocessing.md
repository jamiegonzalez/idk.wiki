Tutorial EEG data were preprocessed using a custom pipeline, developed with microstate analysis in mind. Since microstate analysis is an analysis of scalp potential topographies, careful caution must be taken when removing or cleaning topographies that explain significant topographic variance. As such, this pipeline tries to strike a balance between removing noise (e.g., eye and muscle artifacts) and retaining topographic variance. While it was tested with developmental EEG data (i.e., infants and young children), it can be used to preprocess EEG data from most human populations with modifications to its parameters. Further, this preprocessing pipeline is tailored to the current tutorial's recording system (i.e., EGI) and data structure (i.e., multiple segments of video-watching). However, it can be modified to work with most other recording systems and data structures. 

All preprocessing is performed in [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) in [MATLAB](https://www.mathworks.com/products/matlab.html).

*** 

## Table of Contents

[1. Getting Started with Preprocessing](#getting-started-with-preprocessing)
* [1.1 Data Details](#data-details)
* [1.2 Required Software](#required-software)
* [1.3 Recommended Folder Structure](#recommended-folder-structure)

[2. Preprocessing Steps](#preprocessing-steps)
* [2.1 Script 1 Preparation](#script-1-preparation)
* [2.2 Script 2 Inserting Events](#script-2-inserting-events)
* [2.3 Script 3A Preprocessing Single Subject](#script-3a-preprocessing-single-subject)
* [2.4 Script 3B Automatic Preprocessing Loop](#script-3b-automatic-preprocessing-loop)
* [2.5 Script 4A Trim Single Subject](#script-4a-trim-single-subject)
* [2.6 Script 4B Automatic Trim Loop](#script-4b-automatic-trim-loop)

[3. Preprocessing Log & Quality Checks](#preprocessing-log--quality-checks)
* [3.1 Preprocessing Log Explained](#preprocessing-log-explained)
* [3.2 Quality Control Criteria](#quality-control-criteria)
***


## Getting Started with Preprocessing

### Data Details

Tutorial EEG data can be downloaded from the [Files](https://github.com/jamiegonzalez/idk/wiki/Files) tab of this Wiki. 

This tutorial's manuscript [INSERT CITATION WITH LINK] includes EEG data acquisition details. Briefly... 
* Infants watched up to 10, 90-second videos (i.e., they watched as much as they could before getting fussy).
* Before each 90-second video, an attention grabber appear for 3 seconds.
* In between each video, infants were allowed to take a break. Data during these periods was recorded, but should not be used.
* EEG recording system: 128-channel HydroCel Geodesic Sensor Net ([Electrical Geodesics](https://www.egi.com/), Eugene, OR).
* EEG recording parameters: 1000 Hz sampling frequency, vertex (Cz/E129) reference, impedances maintained below 50 kilohms throughout paradigm.

### Required Software
* [MATLAB](https://www.mathworks.com/products/matlab.html) (MathWorks, Natick, MA)
* [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php)
> Delorme, A., & Makeig, S. (2004). EEGLAB: an open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. *Journal of Neuroscience Methods*, 134(1), 9-21. [https://doi.org/10.1016/j.jneumeth.2003.10.009](https://doi.org/10.1016/j.jneumeth.2003.10.009)

You may also need to download the following EEGLAB plugins:
* CleanLine
> Mullen, T. (2012). NITRC: CleanLine: Tool/Resource Info. [https://www.nitrc.org/projects/cleanline](https://www.nitrc.org/projects/cleanline)
* TBT
> Ben-Shachar, M. S. (2018). TBT: Reject and interpolate channels on a epoch by epoch basis (2.6.1). [https://doi.org/10.5281/zenodo.1241518](https://doi.org/10.5281/zenodo.1241518)

### Recommended Folder Structure

The following folder structure is recommended:

![prep_folder_structure](https://github.com/jamiegonzalez/idk/assets/131913466/9f2a2c88-d89d-49f0-9cc5-3f4bf9e808e4)

* **0_raw_data** (for raw EEG data)
* **1_prep** (for saved data from **Script 1/2**)
* **2_bad_chan_plots** (for plots of identified noisy channels from **Script 3A/3B**)
* **3_ica_plots** (for ICA decomposition plots from **Script 3A/3B**)
* **4_removed_ics_plots** (for ICA components marked for removal from **Script 3A/3B**)
* **5_chan_spectra** (for plotted power spectra of preprocessed data from **Script 3A/3B**)
* **6_complete_set** (for saved preprocessed data from **Script 3A/3B**)
* **7_log** (for preprocessing log of saved items from **Script 3A/3B**)
* **8_trim** (for trimmed data in format compatible with Cartool from **Script 4A/4B**)

## Preprocessing Steps

Scripts can be downloaded from the [Files](https://github.com/jamiegonzalez/idk/wiki/Files) tab of this Wiki. 

Six scripts are included:
* Script 1: **preparation.m**
* Script 2: **create_events.m**
* Script 3A: **baby_rest_process_subject.m**
* Script 3B: **baby_rest_process_loop.m**
* Script 4A: **baby_rest_trim_subject.m**
* Script 4B: **baby_rest_trim_loop.m**

Scripts contain comments for each line (or chunk of lines) of code. Read through all script before preprocessing your data as modification to parameters may need adjustment. Also, before getting started, make sure EEGLAB, data, and scripts are in your MATLAB path.

***

### Script 1: Preparation

Script File Name: **preparation.m**

This script is not automated, and each part or chunk of code within it must be executed by hand. This tutorial's EEG data was recorded while infants watched several videos, preceded by an attention grabber and separated by breaks. The data contains markers for when each trial started, but not when each trial ended (silly us for not including end tags when recording data). Therefore, end markers must be inserted. Further, sometimes a trial was recorded even though some or all of it should not be used in analyses. Some reasons for this include: 1) baby was fussy and crying, 2) baby was not paying attention, or 3) baby was wiggling too much. This information was logged for each EEG session in a spreadsheet, but not on the actual EEG recording. Thus, these trials (or parts of them) must be removed by hand.

1. Import the data. This tutorial's raw data is in EGI's **.mff format**.

<img width="500" alt="scrip5_1_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/c4f32b2c-8d47-4888-9980-6b4af95ba5f6">

<br/>
<br/>

2. Remove 24 outer ring channels which typically contain a large amount of artifact in developmental data given their location near the base of the skull or on the neck or face. Green channels below are removed.

<img width="400" alt="channels_105" src="https://github.com/jamiegonzalez/idk/assets/131913466/8670ba6c-d7f8-4f3c-b7d1-a327334ca757">

3. Downsample the data from 1000 to 250 Hz. This reduces computation speed for other processes here and microstate analysis later. 

4. Insert start and end markers. **Script 2: Inserting Events (Script File Name: create_events.m)** is called.

5. Automatically remove data between trials (i.e., during breaks) based on event information that was added in the previous step.

6. Delete trials that should not be included in analyses. This is done by hand in the EEGLAB GUI based on information logged in a spreadsheet.
* Recall from earlier: _Sometimes a trial was recorded even though some or all of it should not be used in analyses._
* Spreadsheet can be downloaded from the [Files](https://github.com/jamiegonzalez/idk/wiki/Files) tab of this Wiki. 

![script_1_2](https://github.com/jamiegonzalez/idk/assets/131913466/7eb858bf-bb40-4728-a47a-0f2e8e6be1a0)

7. Save file in **.set** format in the **1_prep** folder.

_Note._ If preprocessing your own EEG data, it is likely that you will not need to remove trials by hand or insert events (if you do you will have to write your own code or modify the current code because the **create_events.m** script is unlikely to work perfectly for you). In this case, you may want to copy and paste the code from steps 2 and 3 above (removing channels and downsampling) into **Script 3A**. This will make the entire preprocessing pipeline automatic. If you do this, you can skip **Script 1** and **Script 2**, and move right to **Script 3A**

***

### Script 2: Inserting Events

Script File Name: **create_events.m**

You do not need to do anything with this script. You do not even have to open it if you are preprocessing this tutorial's data because it is a function that is already embedded within **Script 1**. Just makes sure it is on your path or **Script 1** will not be able to call it. **Script 2** marks when each video started and ended with event tags. 

***

### Script 3A: Preprocessing Single Subject 

Script File Name: **baby_rest_process_subject.m**

This script provides all of the preprocessing steps that will be performed for each subject. You will never run this script, but you will edit data paths and, if needed (if processing your own data), parameters. This script will be called when you run **Script 3B**.

1. Filter data (1 to 40 Hz bandpass; Hamming windowed sinc finite impulse response (FIR) filter). This bandpass is commonly used in microstate analysis, and helps ICA and ASR below.

2. Remove electrical line noise. Despite the 40 Hz low-pass filter, electrical line noise may still be present for some participants in this tutorial's data. It is cleaned using CleanLine. 
* If you are not in the USA, you may need to modify some values in this line of code. 
* If you are processing your own data and electrical line noise is not a concern of yours, you may remove this part of the code. 

3. Remove bad channels. Criteria: 1) flat for more than 5 seconds, 2) contains more than 4 standard deviations of line noise relative to its signal (based on the total channel population), or 3) correlates at less than .8 to an estimate based on nearby channels.

4. Interpolate bad channels using spherical splines.

5. Re-reference data to the average.

6. Create a copy of the data, remove artifacted portions with Artifact Subspace Reconstruction (ASR), and re-reference the data again. 
* For ASR, burst criterion or maximum acceptable 0.5 second window standard deviation is set conservatively to 20.
* Data are removed, not reconstructed, and on a copy of the data. 
* Additional periods of data are marked as bad if a channel’s power exceeds 7 standard deviations; periods are removed only if more than 25% of channels during a given period are marked as bad.

7. Perform extended infomax ICA with PCA dimension reduction (50 PCA components) on resulting data from previous step and flag components related to eye or muscle artifacts. 
* PCA is needed given the large number of channels and relatively small number of data points. Rule-of-thumb from [SCCN](https://sccn.ucsd.edu/wiki/Makoto%27s_preprocessing_pipeline#Is_using_PCA_absolutely_bad_for_ICA.3F_.2812.2F03.2F2021_updated..29): To estimate minimum data length for ICA... (number of electrodes)^2 * k, where k is minimum 20 to 30. If processing your own data, you may need to change the number of PCA components from 50 to something else. 
* Components with >= 70% of being related to eye or muscle artifacts are flagged using ICLabel. [See here](https://labeling.ucsd.edu/tutorial) for more info on how ICLabel works. If processing your own data, you may want to change the threshold or types of ICA components that are removed. 

8. Copy ICA fields to full-length data and remove flagged components. Full-length data = data just before ASR removed portions containing artifacts. All following steps are performed on this full-length data set. In this way, ASR is only used to feed ICA clean data to maximize its performance, but otherwise full length data is retained. 

9. Segment data into non-overlapping 1-second epochs.

10. Epoch-level artifact rejection and epoch-level channel interpolation with TBT plugin. Epochs are removed if they have: At least 10 channels with 1) amplitudes greater than 150 μV or less than -150 μV, or 2) joint probabilities (i.e., probabilities of activity) above 3 standard deviations for local or global thresholds. If less than 10 channels meet rejection criteria, the epoch is not removed, but the channels are interpolated for that epoch only. 
* If processing your own data, you may want to change some values here. For example, 150 μV/-150 μV may be too conservative for adults. 

***

### Script 3B: Automatic Preprocessing Loop 

Script File Name: **baby_rest_process_loop.m**

This script runs **Script 3A: Preprocessing Single Subject** (Script File Name: **baby_rest_process_subject.m**) for each participant in a loop and saves preprocessed data (as well as some plots) in **.set** format. At the end of the loop, a preprocessing log with important information for each participant will be saved (discussed later). All you have to do with this script is edit the data paths and press Run, which will execute **Script 3A**.

***

### Script 4A: Trim Single Subject 

Script File Name: **baby_rest_trim_subject.m**

Similar to **Script 3A**, you will never run this script. You may, however, need to modify its parameters. This script trims each participant's data to a desired duration and saves each **.set** file in a format that is compatible with Cartool. If you do not wish to trim each participant's data to the same duration, delete this part of the code. 

***

### Script 4B: Automatic Trim Loop

Script File Name: **baby_rest_trim_loop.m**

Similar to **Script 3B**, this script runs **Script 4A: Trim Single Subject** (Script File Name: **baby_rest_trim_subject.m**) for each participant in a loop. All you need to do is edit the data paths and press Run, which will execute **Script 4A**.

***

## Preprocessing Log & Quality Control

### Preprocessing Log Explained

The preprocessing log is a **.csv** spreadsheet created after all subjects have been preprocessed with **Script 3A** and **Script 3B**. 

* Column 1 (**currentId**): Participant identifier 
* Column 2 (**bad_chans**): Specific channels marked as bad
* Column 3 (**n_bad_chans**): Number of channels marked as bad
* Column 4 (**post_ASR_data_length**): Duration of data remaining after ASR removed artifacted portions
* Column 5 (**var_retained**): Variance retained after removal of flagged ICA components 
* Column 6 (**ics_removed**): Specific ICA components removed
* Column 7 (**n_ics_removed**): Number of ICA components removed 
* Column 8 (**n_epochs**): Number of epochs (seconds) of clean artifact-free data after all preprocessing

### Quality Control Criteria

Five themes of criteria (mix of subjective and objective) are used to assess data quality in this tutorial:

1. **Bad Channels**
* Number of bad channels must not exceed 15 (approximately 15% of 105 total channels). _Objective_
* Visualization of bad channel plots must not show clusters of bad channels (a cluster would be bad for interpolation later). _Subjective_

2. **Data Length post-ASR**
* Data length after ASR must exceed 60 seconds (otherwise, following ICA decomposition may not be reliable). _Objective_

3. **ICA Decomposition**
* Visualization of decomposition must appear “normal” and “appropriate" (should be done by someone familiar with ICA). _Subjective_
* Visualization of flagged components must appear eye- or muscle-related (should be done by someone familiar with ICA). _Subjective_
* Retained variance after removal of flagged components must exceed 50% (if retained variance is < 50%, too much data was thrown out and may not be a good representation of the participant's brain activity) . _Objective_

4. **Channel Power Spectra**
* Visualization of channel power spectra must appear “normal” and “appropriate” (should be done by someone familiar with power spectra). _Subjective_

5. **Final Data Duration**
* At least X seconds of data must be available (you set X based on your analysis). This tutorial requires at least 300 seconds of clean, artifact-free data per participant. _Objective_

Data that do not meet ALL criteria are removed from further analyses.
