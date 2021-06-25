Here are few things that can go wrong:

- If using the CHECK_IF_DONE_BOOL option to avoid reprocessing old jobs, make sure to account for any files that may already exist in the output folder.  IE if your pipeline creates 5 files, but there are already 6 files in your output folder, make sure to set the `EXPECTED_NUMBER_FILES` to 11 (6+5), not 5.

- When creating the `groups` variable, you used a different upper case for specifying the well columns, but the load_data CSV uses lower case (i.e. `A01` vs `a01`). You won't be able to figure out this problem from the CellProfiler error log, so make sure that the `groups` variable matches the load_data exactly.

- The SSH_KEY_NAME in the config.py file contains the name of the key pair used to access AWS. This field is the name of the file with the `.pem` extension (`SSH_KEY_NAME = "MyKeyPair.pem"`). The same name is used in the fleet configuration file (e.g. exampleFleet.json) but without using the `.pem` extension (`"KeyName": "MyKeyPair"`).

- Pipelines must not contain the CreateBatchFiles module.

- In the LoadData module (if used), make sure the "Base image location" is set to None, not Default Input Directory

- Attempts to run CSVs of more than a certain size (>100,000 image sets or more) may fail with only a 'Done file does not exist) warning.

- Avoid using web-browser to create folders directly on S3 site console.aws.amazon.com/s3/. This would result in inaccessible folders for the script.

- Setting `# SQS QUEUE INFORMATION:` in `config.py` : SECONDS_TO_START is the delay between individual CP processes starting up in the Docker container- 5 minutes is reasonable.  SQS_MESSAGE_VISIBILITY is the one that user should match to the length of processing job- for analysis it's usually between 30-90 minutes, for illumination correction it should be set to the max 12 hour limit (720*60). If set too short, it would result in a single plate being processed multiple time, wasting the resource.

- Input: With multi-well plate (e.g. 384-well plate), it is often better to use `LoadData` module in CellProfiler pipeline. Pipelines that use `LoadData` don't need to worry about setting the `input` field in `exampleJob_PlateID.json` UNLESS something in the pipeline (such as FlagImage, FilterObjects, SaveImages, etc) references the "Default Input Folder".

- Output: at module `ExportDataToSpreadsheet` in CellProfiler pipeline, use "Default Output Folder sub-folder" with care, the resulted .csv could be potentially nested. In the file `exampleJob_PlateID.json`, make sure to specify output directory "output": "path/to/parent/location".

- Be careful creating the CSVs with a script; accidentally having an extra comma somewhere (looks like ",,") will be invisible in Excel but generate the CP error : `ValueError: no name (Invalid arguments to routine: Bad value)` in CellProfiler 2 or `ValueError: No name (no name)` in CellProfiler 4

- Metadata values of 0 OR that have leading zeros (ie `MetadataSite=04`, rather than `MetadataSite=4`) are not handled well- jobs utilizing that as a grouping variable come back with a CP error: `IndexError: index 0 is out of bounds for axis 0 with size 0`

- Likewise, Metadata values that are numbers aren't always handled as expected- plate names with leading 0's, for instance (ie Metadata_Plate = 000123) have those leading 0's dropped internally by CellProfiler (Metadata_Plate = 123).  We are working on fixing this, but where possible this should be avoided.

- If CellProfiler hangs for a long time without starting, check if your input directory is set to a folder with a large number of files- CellProfiler may be trying to read the whole directory before running.  This can also happen if you are trying to load images that are very large.

- Make sure if you are grouping based on multiple variables there are no spaces between them in your listing- ie "Metadata_Plate=Plate1,Metadata_Well=A01" is correct, "Metadata_Plate=Plate1, Metadata_Well=A01" is incorrect.  If you use the latter, you may get an error message that looks something along the lines of the below. 
```
Traceback (most recent call last):
File "/usr/local/bin/cellprofiler", line 9, in <module>
load_entry_point('CellProfiler', 'console_scripts', 'cellprofiler')()
File "/usr/local/src/CellProfiler/cellprofiler/__main__.py", line 171, in main
exit_code = run_pipeline_headless(options, args)
File "/usr/local/src/CellProfiler/cellprofiler/__main__.py", line 708, in run_pipeline_headless
groups = dict(kvs)
ValueError: dictionary update sequence element #1 has length 1; 2 is required
```