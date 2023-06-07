Tutorial EEG data were preprocessed using a custom pipeline, developed with microstate analysis in mind. Since microstate analysis is an analysis of scalp potential topographies, careful caution must be taken when removing or cleaning topographies. As such, this pipeline tries to strike a balance between removing noise and retaining topographic variance. While it was tested with developmental EEG data, it can be used to preprocess EEG data from most human populations with modifications to the parameters. Further, this preprocessing pipeline - all included scripts - is tailored to our data. However, it can be modified to meet the needs of your data.

***
[INSERT TABLE OF CONTENTS WITH LINKS]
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
> * Delorme, A., & Makeig, S. (2004). EEGLAB: an open source toolbox for analysis of single-trial EEG dynamics including independent component analysis. *Journal of Neuroscience Methods*, 134(1), 9-21. [https://doi.org/10.1016/j.jneumeth.2003.10.009](https://doi.org/10.1016/j.jneumeth.2003.10.009)

You will also need to add / download the following EEGLAB plugins (not included in the EEGLAB download):
* CleanLine
> * Mullen, T. (2012). NITRC: CleanLine: Tool/Resource Info. [https://www.nitrc.org/projects/cleanline](https://www.nitrc.org/projects/cleanline)
* TBT
> * Ben-Shachar, M. S. (2018). TBT: Reject and interpolate channels on a epoch by epoch basis (2.6.1). [https://doi.org/10.5281/zenodo.1241518](https://doi.org/10.5281/zenodo.1241518)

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

You should open each script in order, read the instructions that are commented in the script, and follow along below. Also, make sure EEGLAB, data, and scripts are in your MATLAB path.

***

### Script 1: Preparation

Script File Name: **preparation.m**

This script is not automated, and each part must be executed by hand. There is a reason for this. Our infant EEG data was recorded while infants watched 10, 90-second videos, each preceded by a 3-second attention grabber. The data has markers for when each trial started, but not when it ended (silly us for not including this as a tag when recording). So, we have to insert end markers ourselves (i.e., an end marker 93 seconds after each trial began).

Also, sometimes a trial was recorded even though some or all of it should not be used in analyses. Reasons for this include: 1) baby was fussy and crying, 2) baby was not paying attention, or 3) baby was moving / wiggling around too much. We logged this information in a run log for each EEG session, but it is not marked in the actual EEG data. So, we must remove these trials (or parts of them) by hand.

But first we perform a few quick preprocessing steps:
1. Remove 24 outer ring channels which contain a large amount of artifact given their location near the base of the skull or on the neck or face (green channels below).

     <img width="400" alt="channels_105" src="https://github.com/jamiegonzalez/idk/assets/131913466/9e15391d-d955-46f3-92d8-e43056828971">
2. Downsample the data from 1000 to 250 Hz (i.e., from 1 sample every ms to 1 sample every 4 ms)

Now, we can insert events using **Script 2: Inserting Events (Script File Name: create_events.m)**. This script is a function embedded within Script 1 (Script File Name: **preparation.m**). Details about this script are found in the next section below. 

Data between trials (i.e., during breaks) are automatically removed based on event information that was added in the previous step.

Lastly, based on our run log (where we recorded whether a recorded trial or part of it should be thrown out), we delete trials by hand in EEGLAB using the data scroll function. The run log can be found here [INSERT LINK].

The file is saved as a **.set** file in the **1_prep** folder.

_Note._ If you are preprocessing your own data, you will not need to remove trials by hand or insert events (if you do you will have to write your own code because our **create_events.m** script is unlikely to work for you). In this case, you can copy and paste the removing channels and downsampling data part of the code from **Script 1** into **Script 3A**, which will make the entire pipeline automatic. Here, we actually did this for you [INSERT LINK TO ADDITIONAL SCRIPT]. Now, you can skip **Script 1** and **Script 2**.

***

### Script 2: Inserting Events

Script File Name: **create_events.m**

You do not need to do anything with this script. You do not even have to open it if you are preprocessing our data because it is a function that is already embedded within Script 1.

This script adds _start_ and _end_ events to the EEG data, marking when each video began and ended. 

***

### Script 3A: Preprocessing Single Subject 

Script File Name: **baby_rest_process_subject.m**





***

### Script 3B: Automatic Preprocessing Loop 

Script File Name: **baby_rest_process_loop.m**

***

### Script 4A: Trim Single Subject 

Script File Name: **baby_rest_trim_subject.m**

***

### Script 4B: Automatic Trim Loop

Script File Name: **baby_rest_trim_loop.m**

***