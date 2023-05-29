<h1 align="center">MICROSTATE ANALYSIS STEP-BY-STEP GUIDE </h1>
<h5 align="center">
<br><br>
Tutorial written by [FILL THIS IN OR DELETE LATER] <br><br>
ERPLAB Toolbox core designed by [IDK WHAT THIS MEANS / DO WE NEED TO INCLUDE IT?] <br><br>
</h5>


[INSERT BACKGROUND INFO OR DESCRIPTION?]

The goal of this tutorial is to provide step-by-step instructions for...

[IDK IF WE WANNA HAVE SOMETHING SIMILAR TO THIS W ARMEN'S INFO?]

If you have bug reports, requests for features, questions about using the software, and comments of general interest, please post them to the ERPLAB Email List. To communicate privately with the developers, send an email to [erplabtoolbox@gmail.com](mailto:erplabtoolbox@gmail.com).

[DELETE?]
Please keep in mind that this is **FREE** software, and we do not have the resources to provide the level of support that commercial software vendors can provide.

<h1 align="center">STEPS</h1>

## Part 1: Data files 

#### Creating a channel locations file:
_We are providing this file for EGI 129 channel hydrocele geodesic sensor net for 6 to 9-month-old babies._


#### Coregistering channels to MRI:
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

#### Stage 1:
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



#### Stage 2:

#### Stage 3:

## Part 3: Source localization

#### Step 1:

#### Step 2:

#### Step 3:

#### Step 4:

