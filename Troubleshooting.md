Here are few things that can go wrong:

- If using the CHECK_IF_DONE_BOOL option to avoid reprocessing old jobs, make sure to account for any files that may already exist in the output folder.  IE if your pipeline creates 5 files, but there are already 6 files in your output folder, make sure to set the `EXPECTED_NUMBER_FILES` to 11 (6+5), not 5.

- When creating the `groups` variable, you used a different upper case for specifying the well columns, but the load_data CSV uses lower case (i.e. `A01` vs `a01`). You won't be able to figure out this problem from the CellProfiler error log, so make sure that the `groups` variable matches the load_data exactly.

- The SSH_KEY_NAME in the config.py file contains the name of the key pair used to access AWS. This field is the name of the file with the `.pem` extension (`SSH_KEY_NAME = "MyKeyPair.pem"`). The same name is used in the fleet configuration file (e.g. exampleFleet.json) but without using the `.pem` extension (`"KeyName": "MyKeyPair"`).

- Pipelines must not contain the CreateBatchFiles module.

- Attempts to run CSVs of more than a certain size (>100,000 image sets or more) may fail with only a 'Done file does not exist) warning.  