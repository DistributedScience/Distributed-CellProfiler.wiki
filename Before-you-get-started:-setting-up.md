Distributed-CellProfiler is designed to be run from a small Linux instance (Can people just do this from their own computers/terminals? Do we really even need this?  If so, machine and AMI selection instructions?)

# Current setup instructions:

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