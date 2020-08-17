To quickly process some LC-MS you need to accomplish the following steps.

First setup the last version of the workflow  
1. If necessary install docker [docker](https://www.docker.com/get-started)
2. One docker is installed open the terminal on mac and Linux or the Powershell (Not the ISE powershell)
3. Pull the workflow from the DockerHub docker pull `adelabriere/lcms_workflow_zamboni:stable`

Second, convert your files to centroided .mzML format using the [MSconvert](http://proteowizard.sourceforge.net/download.html).

Your .mzML files need to be split in two classes depending of the information that you want to extract:
* featureMS: these files will go through the classical peakpicking/alignment/ compoundization in the data. The MS-MS spectra which can be mapped to chromatographic feature will be extracted.
* MS2: Files containing MS-MS spectra for the same features than featureMS. Only the MS2 information will be extracted from these files and they will be mapped back on to the features after ther featureMS folder has been processed.

Then put the featureMS files in a folder using the majority of the data.

