# What is Distributed-CellProfiler?

* Distributed-CellProfiler is a series of scripts designed to help you run CellProfiler on [Amazon Web Services](https://aws.amazon.com/) using AWS's file storage and computing systems.  

    * Images and pipelines are stored in S3 buckets.

    * CellProfiler is run on "SpotFleets" of computers (or "instances") in the cloud.   

# Why would I want to use this?

* Using AWS allows you to create a flexible, on-demand computing infrastructure where you only have to pay for the resources you use.  This can give you access to far more computing power than you may have available at your home institution, which is great when you have large image sets to run.  

* Each piece of the infrastructure has to be added and configured separately, which can be time-consuming and confusing.

* Distributed-CellProfiler tries to leverage the power of the former, while minimizing the problems of the latter.

# What do I need to have to run this?

* Essentially just an AWS account and a terminal program; see our [[page on getting set up|Before-you-get-started:-setting-up]] for all the specific steps you'll need to take.

# What does this look like? 

![Distributed-CellProfiler](wiki/images/sample_DCP_config_1.png)

This is an example of one possible configuration.

This is one m4.16xlarge EC2 instance (64 CPUs, 250GB of RAM) with a 165 EBS volume mounted on it. A spot fleet could contain many such instances.

It has 16 tasks (individual Docker containers).

Each Docker container uses 10GB of hard disk space and is assigned 4 CPUs and 15 GB of RAM (which it does not share with other Docker containers).

Each container shares its individual resources among 4 copies of CellProfiler. Each copy of CellProfiler runs a pipeline on one "job", which can be anything from a single image to an entire 384 well plate or timelapse movie.

You can optionally stagger the start time of these 4 copies of CellProfiler, ensuring that the most memory- or disk-intensive steps aren't happening simultaneously, decreasing the likelihood of a crash.

Read more about this and other configurations in [[Step 1: Configuration|Step-1%3A--Configuration]].

# How do I determine my configuration?

* To some degree, it's trial and error.  
    * Looking at the resources CellProfiler uses on your local computer when it runs your images can give you a sense of roughly how much hard drive and memory space each image requires, which can help you determine your group size and what machines to use.  
    * Prices of different machine sizes fluctuate, so the choice of which type of machines to use in your spot fleet is best determined at the time you run it. How long a job takes to run and how quickly you need the data may also affect how much you're willing to bid for any given machine. 
    * Running a few large Docker containers (as opposed to many small ones) increases the amount of memory all the copies of CellProfiler are sharing, decreasing the likelihood you'll run out of memory if you stagger your CellProfiler start times, but means you're at a greater risk of of running out of hard disk space.  

* Keep an eye on all of the logs the first few times you run any pipeline, and you'll get a sense of whether your resources are being utilized well or if you need to do more tweaking.

# Can I contribute code to Distributed-CellProfiler?

* Feel free!  We're always looking for ways to improve.

# Who made this?

* Distributed-CellProfiler is a project from the [Carpenter Lab](https://personal.broadinstitute.org/anne/index.html) at the Broad Institute in Cambridge, MA, USA.  