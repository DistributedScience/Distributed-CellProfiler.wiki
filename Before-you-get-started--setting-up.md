Distributed-CellProfiler is designed to be run from a small Linux instance (Can people just do this from their own computers/terminals? Do we really even need this?  If so, machine and AMI selection instructions?)

# Current setup instructions:

## On your local machine:
* Git clone this repository
* Install awscli (How?)
* Install S3FS (optional? Other than it being nice to be able to see inside the bucket, is this needed?)
* Install fabric
* Install python
* Anything else?

## On AWS
* Create a bucket and upload your images to it
* Create a VPC, and at least one public subnet
* Create an access role with appropriate permissions (AmazonS3FullAccess, CloudWatchFullAccess,CloudWatchActionEC2Access,AmazonEC2ContainerServiceforEC2Role policies, ec2.amazonaws.com as a Trusted Entity)
* Anything else?