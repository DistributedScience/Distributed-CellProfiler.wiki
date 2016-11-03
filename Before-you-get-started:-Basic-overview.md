# What is Distributed-CellProfiler?

* Distributed-CellProfiler is a series of scripts designed to help you run CellProfiler on [Amazon Web Services](https://aws.amazon.com/) using AWS's file storage and computing systems.  

    * Images and pipelines are stored in S3 buckets

    * CellProfiler is run on "SpotFleets" of computers (or "instances") in the cloud.   

# Why would I want to use this?

* Using AWS allows you to create a flexible, on-demand computing infrastructure where you only have to pay for the resources you use.  This can give you access to far more computing power than you may have available at your home institution, which is great when you have large image sets to run.  

* Each piece of the infrastructure has to be added and configured separately, which can be time-consuming and confusing.

* Distributed-CellProfiler tries to leverage the power of the former, while minimizing the problems of the latter.

# What do I need to have to run this?

* Essentially just an AWS account and a terminal program; see our [[page on getting set up|Before-you-get-started:-setting-up]] for all the specific steps you'll need to take.

# What does this look like? 

![Distributed-CellProfiler](https://drive.google.com/file/d/0B2gufhfpw-ggZWRXQ1J0Zl9KenM/view?usp=sharing)