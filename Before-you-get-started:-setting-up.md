Distributed-CellProfiler runs many parallel jobs in EC2 instances that are automatically managed by ECS. To get jobs started, we need a control node to submit jobs and monitor progress. The control node can be your local machine if it is configured properly, or it can also be a small instance in AWS. This section discusses how to configure the control node, independently of it being your local computer or an EC2 instance in the cloud.

# Requirements
The control node needs the following tools to successfully run Distributed-CellProfiler. Here we assume you are using the command line in a Linux machine, but you are free to try in other operating systems.

Install the following packages in the control node.
* Python 2.7 or higher.
* fab 
* aws-cli
* Parallel (optional).

# Installation instructions:

## Python:
The following instructions are useful to install Python in Linux Ubuntu
`
sudo apt-get update
sudo apt-get install build-essential checkinstall
sudo apt-get install python python-dev python-setuptools python-dev build-essential
sudo easy_install pip
`

## Fabric
http://www.fabfile.org/installing.html
sudo pip install fabric

## Parallel
sudo apt-get install parallel

## AWS CLI
http://docs.aws.amazon.com/cli/latest/userguide/installing.html
sudo pip install awscli --ignore-installed six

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

## On AWS
* Create a bucket and upload your images to it
* Create a VPC, and at least one public subnet and the appropriate security groups
* Create an ecsInstanceRole with appropriate permissions (An S3 bucket access policy CloudWatchFullAccess,CloudWatchActionEC2Access,AmazonEC2ContainerServiceforEC2Role policies, ec2.amazonaws.com as a Trusted Entity)
* Create an aws-ec2-spot-fleet-role with appropriate permissions (just needs AmazonEC2SpotFleetRole)
* Create an SQS queue for unprocessable-messages to be dumped into (aka a DeadLetterQueue)
* Anything else?