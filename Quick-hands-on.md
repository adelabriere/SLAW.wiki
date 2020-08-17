To quickly process some LC-MS you need to accomplish the following steps.

1. First setup the last version of the workflow  
    1. If necessary install docker [(here)](https://www.docker.com/get-started)
    2. Once docker is installed open the terminal on mac and Linux or the Powershell (Not the ISE powershell)
    3. Pull the workflow from the DockerHub `docker pull adelabriere/lcms_workflow_zamboni:stable`

2. Pick your demo data, some demo data are provided here (https://github.com/adelabriere/SLAW/tree/master/test/mzML). If you want to pick your own data, go to step 3. If not you can jump to step 4.

3. (Optional do only if you use your own data) 

The input of SLAW is centroided LC-MS mzML files. They can be centroided using [MSconvert](http://proteowizard.sourceforge.net/download.html) software. 

The mzML files that you want to process all need to be stored in the same folder. Information about the sample need to be provided in a CSV file called summary.csv. This .csv file should only contain 2 columns, _path_ and a _type_ column. _path_ should contain the unique name of the mzML files. _type_ should contain informations about the sample class:
    * __QC__: Pooled QC. all QCs files are supposed to be exactly identical in theory. 
    * __blank__: Any blank which should be subtracted.
    * __MS2__: Any file which should not be peak picked and from which only the MS2 needs to be extracted.
    * __sample__: File for which MS1 peak picking need to be extracted and MS2 spectra need to be extracted.

4. Create an empty directory in which you want to store the output of the processing. For a demonstration from scratch, this folder should contain only the mzML files and the summary.csv files.

5. Generate a parameters file. The workflow can be run using the following command line:
```
docker run -v INPUT_DIR:/input -v OUTPUT_DIR:/output -e NCORES=2 -e MEMORY=2 adelabriere/slaw:crunch
```



Your .mzML files need to be split into two classes depending on the information that you want to extract:
* featureMS: these files will go through the classical peakpicking/alignment/ compoundization in the data. The MS-MS spectra which can be mapped to chromatographic features will be extracted.
* MS2: Files containing MS-MS spectra for the same features than featureMS. Only the MS2 information will be extracted from these files and they will be mapped back on to the features after ther featureMS folder has been processed.

Then put the featureMS files in a folder using the majority of the data.

