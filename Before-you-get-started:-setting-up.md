Distributed-CellProfiler runs many parallel jobs in EC2 instances that are automatically managed by ECS. To get jobs started, a control node to submit jobs and monitor progress is needed. This section describes what you need in AWS and in the control node to get started.

# AWS Configuration

* Create a bucket and upload your images to it
* Create a VPC, and at least one public subnet and the appropriate security groups
* Create an ecsInstanceRole with appropriate permissions (An S3 bucket access policy CloudWatchFullAccess,CloudWatchActionEC2Access,AmazonEC2ContainerServiceforEC2Role policies, ec2.amazonaws.com as a Trusted Entity)
* Create an aws-ec2-spot-fleet-role with appropriate permissions (just needs AmazonEC2SpotFleetRole)
* Create an SQS queue for unprocessable-messages to be dumped into (aka a DeadLetterQueue)
* Anything else?

# The Control Node
The control node can be your local machine if it is configured properly, or it can also be a small instance in AWS. The control node needs the following tools to successfully run Distributed-CellProfiler. Here we assume you are using the command line in a Linux machine, but you are free to try in other operating systems too. Install the following packages in the control node.

## Clone this repo
You will need the scripts in Distributed-CellProfiler locally available in your control node.
<pre>
    git clone https://github.com/jccaicedo/Distributed-CellProfiler.git
    cd Distributed-CellProfiler/
    git pull
</pre>

## Python 2.7 or higher:
Most scripts are written in Python, so you need to make sure your control node runs it without trouble. The following instructions are useful to install Python in Ubuntu:

<pre>
    sudo apt-get update
    sudo apt-get install build-essential checkinstall
    sudo apt-get install python python-dev python-setuptools python-dev build-essential
    sudo easy_install pip
</pre>

After Python has been installed, you need to install the requirements for Distributed-CellProfiler following this steps:

<pre>
    cd Distributed-CellProfiler/files
    sudo pip install -r requirements.txt
</pre>

## AWS CLI
The command line interface is the main mode of interaction between the local node and the resources in AWS. You need to install [awscli](http://docs.aws.amazon.com/cli/latest/userguide/installing.html) for Distributed-CellProfiler to work properly:

<pre>
    sudo pip install awscli --ignore-installed six
</pre>

## Parallel (optional)
Parallel is an optional tool that you can get installed in your control node for generating job files. There is another way of generating job files based on Python, so if you prefer to use that tool, installing parallel is optional.
<pre>
    sudo apt-get install parallel
</pre>


## Preconfigured Control Node AMI

Instructions to find the AMI

## Somewhere...
* Create an SSH key - Does this need to be explicitly associated to AWS in some way?  Is best practice to make one just for this purpose or to use one of your own? Etc.

## On your machine to launch jobs:
* Git clone this repository
* Install awscli (How?)
* Install S3FS (optional? Other than it being nice to be able to see inside the bucket, is this needed?)
* Install fabric
* Install python
* Put your ssh key in the right place
* Anything else?
