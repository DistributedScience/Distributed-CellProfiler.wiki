## Overview

The first step in setting up any job is editing the values in the config.py file.  Once the config file is created, simply type `python run.py setup` to set up your resources based on the configurations you've specified.

***

## Components of the config file

* **APP_NAME:** This will be used to tie your clusters, tasks, services, logs, and alarms together.  It need not be unique, but it should be descriptive enough that you can tell jobs apart if you're running multiple analyses (ie "NuclearSegmentation_Drosophila" is better than "CellProfiler").


***

* **DOCKERHUB_TAG:** This is the encapsulated version of Distributed-CellProfiler your analyses will be running- the default listed in the unedited config.py file runs the current CellProfiler stable 4.0.6, though you can check out other tags [here](https://hub.docker.com/r/cellprofiler/distributed-cellprofiler/tags).  See [[Advanced configuration|Advanced-configuration:-adapting-Distributed-CellProfiler-to-suit-your-needs-better]] for information on creating your own version of the Distributed-CellProfiler Docker container.

***

### AWS GENERAL SETTINGS
These are settings that will allow your instances to be configured correctly and access the resources they need- see [[Setting up|Before-you-get-started:-setting-up]] for more information.

***

### EC2 AND ECS INFORMATION

* **ECS_CLUSTER:** Which ECS cluster you'd like the jobs to go into.  All AWS accounts come with a "default" cluster, but you may add more clusters if you like.  Distinct clusters for each job are not necessary, but if you're running multiple analyses at once it can help avoid the wrong Docker containers (such as the ones for your "NuclearSegmentation_Drosophila" job) going to the wrong instances (such as the instances that are part of your "NuclearSegmentation_HeLa" spot fleet).  
* **CLUSTER_MACHINES:** How many EC2 instances you want to have in your cluster.
* **TASKS_PER_MACHINE:** How many Docker containers to place on each machine.
* **MACHINE_TYPE:** A list of what type(s) of machines your spot fleet should contain.
* **MACHINE_PRICE:** How much you're willing to pay per hour for each machine launched.
* **EBS_VOL_SIZE:**  The size of the temporary hard drive associated with each EC2 instance.  The minimum allowed is 22; if you have multiple Dockers running per machine, each Docker will have access to (EBS_VOL_SIZE/TASKS_PER_MACHINE)-2 GB of space.
* **DOWNLOAD_FILES** Whether or not to download the image files to the EBS volume before processing, as opposed to accessing them all from S3FS; this typically requires a larger EBS volume (depending on the size of your image sets, and how many sets are processed per group), but avoids occasional issues with S3FS that can crop up on longer runs.

***

### DOCKER INSTANCE RUNNING ENVIRONMENT
* **DOCKER_CORES:** How many copies of CellProfiler to run in each Docker container.
* **CPU_SHARES:** How many CPUs each Docker container may have.
* **MEMORY:** How much memory each Docker container may have.
* **SECONDS_TO_START:** The time each Docker core will wait before it starts another copy of CellProfiler.  This can safely be set to 0 for pipelines that don't require much memory or execute quickly; for slower and/or more memory intensive pipelines we advise you to space them out by roughly the length of your most memory intensive step to make sure CellProfiler doesn't crash due to lack of memory.

***

### SQS QUEUE INFORMATION

* **SQS_QUEUE_NAME:** The name of the queue where all of your jobs will be sent.
* **SQS_MESSAGE_VISIBILITY:**  How long each job is hidden from view before being allowed to be tried again.  We recommend setting this to slightly longer than the average amount of time it takes an individual job to process- if you set it too short, you may waste resources doing the same job multiple times; if you set it too long, your instances may have to wait around a long while to access a job that was sent to an instance that stalled or has since been terminated.
* **SQS_DEAD_LETTER_QUEUE:** The name of the queue to send jobs to if they fail to process correctly multiple times; this keeps a single bad job (such as one where a single file has been corrupted) from keeping your cluster active indefinitely.  See [[Setting up|Before-you-get-started:-setting-up]] for more information.

***

### LOG GROUP INFORMATION

* **LOG_GROUP_NAME:** The name to give the log group that will monitor the progress of your jobs and allow you to check performance or look for problems after the fact.  

***

### REDUNDANCY CHECKS

If an analysis fails partway through (due to some of the files being in the wrong place, an AWS outage, a machine crash, etc), setting this to 'True' this allows you to resubmit the whole analysis but only reprocess jobs that haven't already been done. This saves you from having to try to parse exactly which jobs succeeded vs failed or from having to pay to rerun the entire analysis.  If Distributed-CellProfiler determines the correct number of files are already in the output folder it will designate that job as completed and move onto the next one.

If you actually do want to overwrite files that were previously generated (such as when you have improved a pipeline and no longer want the output of the old version), set this to 'False' to process jobs whether or not there are already files in the output folder.

* **CHECK_IF_DONE_BOOL:**  Whether or not to check the output folder before proceeding.  Case-insensitive.
* **EXPECTED_NUMBER_FILES:**  How many files need to be in the output folder in order to mark a job as completed.
* **MIN_FILE_SIZE_BYTES:** What is the minimal number of bytes an object should be to "count"? Useful when trying to detect jobs that may have exported smaller corrupted files vs larger, full-size files.
* **NECESSARY_STRING:** This allows you to optionally set a string that must be included in your file to count towards the total in EXPECTED_NUMBER_FILES; this can be helpful if your pipeline puts out a mixture of images and CSVs, and you want to count only how many images produced, for example.

### PLUGINS

***

### EXAMPLE CONFIGURATIONS

[[images/sample_DCP_config_1.png|alt="Sample_Distributed-CellProfiler_Configuration_1"]]

This is an example of one possible configuration. It's a fairly large machine that is able to process 64 jobs at the same time.

The Config settings for this example are:  
**TASKS_PER_MACHINE** = 16  (number of Dockers)  
**EBS_VOL_SIZE** = 165
**MACHINE_TYPE** = ['m4.16xlarge']  

**DOCKER_CORES** = 4        (copies of CellProfiler to run inside a docker)  
**CPU_SHARES** = 4096       (number of cores for each Docker * 1024)  
**MEMORY** = 15000          (MB for each Docker)    

[[images/sample_DCP_config_2.png|alt="Sample_Distributed-CellProfiler_Configuration_2"]]

This is an example of another possible configuration. When we run Distributed CellProfiler we tend to prefer running a larger number of smaller machine. This is an example of a configuration we often use. We might use a spot fleet of 100 of these machines (**CLUSTER_MACHINES** = 100).

The Config settings for this example are:  
**TASKS_PER_MACHINE** = 1   (number of Dockers)  
**EBS_VOL_SIZE** = 22  
**MACHINE_TYPE** = ['m4.xlarge']

**DOCKER_CORES** = 4        (copies of CellProfiler to run inside a docker)  
**CPU_SHARES** = 4096       (number of cores for each Docker * 1024)  
**MEMORY** = 15000          (MB for each Docker)    
