Here are few things that can go wrong:

- Your output folder already has files in them. In this case, `EXPECTED_NUMBER_FILES` will not work ask expected (it will count the files that already exist in the folder)

- When creating the `groups` variable, you used a different upper case for specifying the well columns, but the load_data CSV uses lower case (i.e. `A01` vs `a01`). You won't be able to figure out this problem from the CellProfiler error log, so make sure that the `groups` variable matches the load_data exactly.