Here are few things that can go wrong:

- Your output folder already has files in them. In this case, `EXPECTED_NUMBER_FILES` will not work ask expected (it will count the files that already exist in the folder)

- When creating the `groups` variable, you used a different upper case for specifying the well columns, but the load_data CSV uses lower case (i.e. `A01` vs `a01`). You won't be able to figure out this problem from the CellProfiler error log, so make sure that the `groups` variable matches the load_data exactly.

- The SSH_KEY_NAME in the config.py file contains the name of the key pair used to access AWS. This field is the name of the file with the `.pem` extension (`SSH_KEY_NAME = "MyKeyPair.pem"`). The same name is used in the fleet configuration file (e.g. exampleFleet.json) but without using the `.pem` extension (`"KeyName": "MyKeyPair"`).