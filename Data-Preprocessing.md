Tutorial EEG data were preprocessed using a custom pipeline, developed with microstate analysis in mind. Since microstate analysis is an analysis of scalp potential topographies, careful caution must be taken when removing or cleaning topographies that explain significant topographic variance. As such, this pipeline tries to strike a balance between removing noise (e.g., eye and muscle artifacts) and retaining topographic variance. While it was tested with developmental EEG data (i.e., infants and young children), it can be used to preprocess EEG data from most human populations with modifications to its parameters. Further, this preprocessing pipeline is tailored to the current tutorial's recording system (i.e., EGI) and data structure (i.e., multiple segments of video-watching). However, it can be modified to work with most other recording systems and data structures. 

*** 

## Table of Contents

[1. Getting Started with Preprocessing](#getting-started-with-preprocessing)

[2. Preprocessing Steps](#preprocessing-steps)

[3. Preprocessing Log & Quality Checks](#preprocessing-log--quality-checks)

***


## Getting Started with Preprocessing

**Data**

Tutorial EEG data can be downloaded here [INSERT LINK]. Our manuscript [INSERT LINK] includes EEG data acquisition information. 
* Infants watched up to 10, 90-second videos (i.e., they watched as much as they could before getting fussy)
* Before each video, an attention grabber appear for 3 seconds
* In between each video, infants were allowed to take a break
* EEG recording system: 128-channel HydroCel Geodesic Sensor Net ([Electrical Geodesics](https://www.egi.com/), Eugene, OR)
* EEG recording parameters: 1000 Hz sampling frequency, vertex (Cz/E129) reference, impedances maintained below 50 kilohms

**Required Software**
* [MATLAB](https://www.mathworks.com/products/matlab.html) (MathWorks, Natick, MA)
* [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php)
> Delorme, A., & Makeig, S. (2004). EEGLAB: an open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. *Journal of Neuroscience Methods*, 134(1), 9-21. [https://doi.org/10.1016/j.jneumeth.2003.10.009](https://doi.org/10.1016/j.jneumeth.2003.10.009)

You will also need to add / download the following EEGLAB plugins (not included in the EEGLAB download):
* CleanLine
> Mullen, T. (2012). NITRC: CleanLine: Tool/Resource Info. [https://www.nitrc.org/projects/cleanline](https://www.nitrc.org/projects/cleanline)
* TBT
> Ben-Shachar, M. S. (2018). TBT: Reject and interpolate channels on a epoch by epoch basis (2.6.1). [https://doi.org/10.5281/zenodo.1241518](https://doi.org/10.5281/zenodo.1241518)

**Recommended Folder Structure**

We suggest creating the following folder structure:

![prep_folder_structure](https://github.com/jamiegonzalez/idk/assets/131913466/9f2a2c88-d89d-49f0-9cc5-3f4bf9e808e4)

* **0_raw_data** (for raw EEG data)
* **1_prep** (for saved data from **Script 1/2**)
* **2_bad_chan_plots** (for plots of identified noisy channels from **Script 3A/3B**)
* **3_ica_plots** (for ICA decomposition plots from **Script 3A/3B**)
* **4_removed_ics_plots** (for ICA components marked for removal from **Script 3A/3B**)
* **5_chan_spectra** (for plotted power spectra of preprocessed data from **Script 3A/3B**)
* **6_complete_set** (for saved preprocessed data from **Script 3A/3B**)
* **7_log** (for preprocessing log of saved items from **Script 3A/3B**)
* **8_trim** (for trimmed data in Cartool-accepted format from **Script 4A/4B**)

## Preprocessing Steps

You will need six scripts that we wrote in MATLAB and provide here [LINK].
* preparation.m
* create_events.m
* baby_rest_process_subject.m
* baby_rest_process_loop.m
* baby_rest_trim_subject.m
* baby_rest_trim_loop.m

**Open each script in order, read each script and all comments, and follow along below. Also, make sure EEGLAB, data, and scripts are in your MATLAB path.**

***

### Script 1: Preparation

Script File Name: **preparation.m**

This script is not automated, and each part must be executed by hand. There is a reason for this. Our infant EEG data was recorded while infants watched 10, 90-second videos, each preceded by a 3-second attention grabber. The data has markers for when each trial started, but not when each trial ended (silly us for not including proper tags when recording). So, we have to insert the end markers ourselves (i.e., an end marker 93 seconds after each trial started).

Also, sometimes a trial was recorded even though some or all of it should not be used in analyses. Reasons for this include: 1) baby was fussy and crying, 2) baby was not paying attention, or 3) baby was moving / wiggling around too much. We logged this information in a run log for each EEG session, but it is not marked in the actual EEG data. So, we must remove these trials (or parts of them) by hand.

1. Import the data.

<img width="500" alt="scrip5_1_2" src="https://github.com/jamiegonzalez/idk/assets/131913466/c4f32b2c-8d47-4888-9980-6b4af95ba5f6">

<br/>
<br/>

2. Remove 24 outer ring channels which contain a large amount of artifact given their location near the base of the skull or on the neck or face (green channels below).

<img width="400" alt="channels_105" src="https://github.com/jamiegonzalez/idk/assets/131913466/8670ba6c-d7f8-4f3c-b7d1-a327334ca757">

3. Downsample the data from 1000 to 250 Hz.

4. Insert start and end events.

* This calls **Script 2: Inserting Events (Script File Name: create_events.m)**, which is a function embedded in this script. 

5. Automatically remove data between trials (i.e., during breaks) based on event information that was added in the previous step.

6. Based on run log (where we recorded whether a trial or part of it should be thrown out), delete trials by hand in EEGLAB. The run log can be found here [INSERT LINK].

![script_1_2](https://github.com/jamiegonzalez/idk/assets/131913466/7eb858bf-bb40-4728-a47a-0f2e8e6be1a0)

7. Save file in **.set** format in the **1_prep** folder.

_Note._ If you are preprocessing your own data, you will not need to remove trials by hand or insert events (if you do you will have to write your own code because our **create_events.m** script is unlikely to work for you). In this case, you can copy and paste the removing channels and downsampling data part of the code from **Script 1** into **Script 3A**, which will make the entire pipeline automatic. Here, we actually did this for you [INSERT LINK TO ADDITIONAL SCRIPT]. Now, you can skip **Script 1** and **Script 2**.

***

### Script 2: Inserting Events

Script File Name: **create_events.m**

You do not need to do anything with this script. You do not even have to open it if you are preprocessing our data because it is a function that is already embedded within Script 1. Just makes sure it is on your path or it might not be able to call it.

This script adds _start_ and _end_ events to the EEG data, marking when each video started and ended. 

***

### Script 3A: Preprocessing Single Subject 

Script File Name: **baby_rest_process_subject.m**

This script provides all of the preprocessing steps that will be performed for each subject. You will never run this script, but you will edit data paths and, if needed (if processing your own data), parameters.

1. Filter data (1 to 40 Hz bandpass; Hamming windowed sinc finite impulse response (FIR) filter)

2. Remove electrical line noise. Despite the 40 Hz low-pass filter, electrical line noise was still present for some participants using CleanLine. 

3. Remove bad channels. Criteria: 1) flat for more than 5 seconds, 2) contained more than 4 standard deviations of line noise relative to its signal (based on the total channel population), or 3) correlated at less than .8 to an estimate based on nearby channels.

4. Interpolate bad channels using spherical splines.

5. Re-reference data to the average.

6. Create a copy of the data, remove artifacted portions with Artifact Subspace Reconstruction (ASR), and re-reference the data again. For ASR: Burst criterion or maximum acceptable 0.5 second window standard deviation set conservatively to 20. Data are removed, not reconstructed, and on a copy of the data. Mark additional periods of data as bad if a channel’s power exceeds 7 standard deviations; remove periods only if more than 25% of channels during a given period are marked as bad.

7. Perform extended infomax ICA with PCA dimension reduction on data (50 PCA components) resulting from previous step and flag components related to eye or muscle artifacts. PCA needed given large number of channels and relatively small number of data points. Flag components with >= 70% of being related to eye or muscle artifacts using ICLabel.

8. Copy ICA fields to full-length data and remove flagged components. Full-length data = data just before ASR removed portions containing artifacts. All following steps are performed on this full-length data set. In this way, ASR is only used to feed ICA clean data to maximize its performance.

9. Segment data into non-overlapping 1-second epochs.

10. Epoch-level artifact rejection and epoch-level channel interpolation with TBT plugin (Ben-Shachar, 2018). Epochs are removed if they have: At least 10 channels with 1) amplitudes greater than 150 μV or less than -150 μV, or 2) joint probabilities (i.e., probabilities of activity) above 3 standard deviations for local or global thresholds. If less than 10 channels meet rejection criteria, the epoch is not removed, but the channels are interpolated for that epoch only. 

***

### Script 3B: Automatic Preprocessing Loop 

Script File Name: **baby_rest_process_loop.m**

This script runs Baby Preprocessing Script 3A: Preprocessing Single Subject (Script File Name: **baby_rest_process_subject.m**) for each subject, and at the end of looping through all subjects, it saves a preprocessing log with important information. All you have to do with this script is edit the data paths and press Run.

***

### Script 4A: Trim Single Subject 

Script File Name: **baby_rest_trim_subject.m**

Similar to Script 3A, you will never run this script. But you may need to modify the parameters. This script trims the data to a desired duration and saves each file in a format that is compatible with Cartool.

***

### Script 4B: Automatic Trim Loop

Script File Name: **baby_rest_trim_loop.m**

Similar to Script 3B, this script runs Script 4A: Trim Single Subject (Script File Name: **baby_rest_trim_subject.m**) for each subject in a loop. All you need to do is edit the data paths and press Run.


***

## Preprocessing Log & Quality Checks

The preprocessing log is a CSV spreadsheet that is created after all subjects have been preprocessed with Scripts 3A and 3B. 

* Column 1 (currentId): Subject's ID
* Column 2 (bad_chans): Specific channels that were marked as bad
* Column 3 (n_bad_chans): Number of channels that were marked as bad
* Column 4 (post_ASR_data_length): Duration of data was remaining after ASR removed artifacted data
* Column 5 (var_retained): Variance retained after removal of flagged ICA components 
* Column 6 (ics_removed): Specific ICA components that were removed
* Column 7 (n_ics_removed): Number of ICA components that were removed 
* Column 8 (n_epochs): Number of epochs or seconds of data remaining after preprocessing was done

**Quality Criteria**
1. Bad Channels
* Number of bad channels must not exceed 15 (approximately 15% of 105 total channels
* Visualization of bad channel plots must not show clusters of bad channels
2. ASR
* Data length after ASR must exceed 60 seconds (otherwise, ICA may not be reliable)
3. ICA
* Visualization of decomposition must appear “normal” and “appropriate”
* Visualization of flagged components must appear eye- or muscle-related
* Retained variance after removal of flagged components must exceed 50%
4. Channel Power Spectra
* Visualization of channel power spectra must appear “normal” and “appropriate”
5. Data Duration
* At least X seconds of data must be available (X = your desired duration)
