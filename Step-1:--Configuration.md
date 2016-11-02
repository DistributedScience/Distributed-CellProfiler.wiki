# Step 1: Configuration

The first step in setting up any job is editing the values in the config.py file

***

* APP_NAME: This will be used to tie your clusters, tasks, services, logs, and alarms together.  It need not be unique, but it should be descriptive enough that you can tell which job is which if you're running multiple analyses (ie "NuclearSegmentation_Drosophila" is better than "CellProfiler")


***

* DOCKERHUB_TAG - This is the encapsulated version of Distributed-CellProfiler your analyses will be running- the default listed here runs the current CellProfiler stable 2.2.0, though we hope to be able to add more CellProfiler versions in the future.  See Advanced configuration for information on creating your own version of Distributed-CellProfiler.

***
