## Overview

After your jobs have been submitted to the queue, it is time to start your cluster.  Once you have configured your spot fleet request per the instructions below, you may run
`python run.py startCluster files/{YourFleetFile}.json` 

When you enter this command, the following things will happen (in this order):

* Your spot fleet request will be sent to AWS.  Depending on their capacity and the price that you bid, it can take anywhere from a couple of minutes to several hours for your machines to be ready.
* Distributed-CellProfiler will create the APP_NAMESpotFleetRequestId.json file, which will allow you to [[start your progress monitor|Step-4:-Monitor-your-progress]] even before your spot fleet is ready.  This will allow you to walk away and just let things run even if your spot fleet won't be ready for some time.

Once the spot fleet is ready:

* Distributed-CellProfiler will create the log groups (if they don't already exist) for your log streams to go in.  
* Distributed-CellProfiler will ask AWS to place Docker containers onto the instances in your spot fleet.  Your job will begin shortly!

***
## Configuring your spot fleet request
Definition of many of these terms and explanations of many of the individual conifguration paramaters of spot fleets are covered [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-fleet.html) and [here](http://docs.aws.amazon.com/cli/latest/reference/ec2/request-spot-fleet.html).  
You may also configure your spot fleet request through Amazon's web interface and simply download the JSON file at the "review" page to generate the configuration file you want, though we do not recommend this as Distributed-CellProfiler assumes a certain fleet request structure and has only been tested on certain Amazon ami's.  Looking at the output of this automatically generated spot fleet request can be useful though for obtaining values like your VPC's subnet and security groups, as well the arn ID's of your roles.

Among the parameters you should/must update:

* **The IamFleetRole, IamInstanceProfile, KeyName, SubnetId, and Groups:** These are account specific and you will have configure these based on the [[previous setup work that you did|Before-you-get-started:-setting-up]].  Once you've created your first complete spot fleet request, you can save a copy as a local template so that you don't have to look these up every time.

  * The KeyName used here should be the same used in your config file but **without** the `.pem` extension.

* **ImageId and SnapshotId** These refer to the OS and pre-installed programming that will be used by your spot fleet instances.  We use the Amazon ECS-Optimized Amazon Linux AMI.  While we will endeavor to maintain up-to-date example fleet files for our most recently tested version in multiple regions, should you find that your region is not represented you can search the [AWS marketplace](https://aws.amazon.com/marketplace/) to find the right AMI for your region.  If you begin an instance launch for that ami, on `Step 4: Add Storage` it will give you the associated SnapshotId for that AMI.  As with the 5 account-specific configuration steps above, once you have a working version of these parameters you may include them in your local template.  
If you have a good working configuration for a region that isn't represented or for a more up-to-date version of the AMI than we've had time to test, please feel free to create a pull request and we'll include it in the repo!

* **TargetCapacity:**  The number of instances you want.  
* **InstanceType:** The type of instances you want.

    **Note:** Make sure the TargetCapacity and InstanceType you designate here align with the specifications from your [[config file|Step-1:--Configuration]], or some or all of your Docker containers may not be placed and you may end up not fully utilizing the capabilities of the instances you're paying for.

* **SpotPrice:** The maximum price per hour you're willing to pay for each instance.  AWS has a handy [price history tracker](https://console.aws.amazon.com/ec2sp/v1/spot/home) you can use to make a reasonable estimate of how much to bid.  If your jobs complete quickly and/or you don't need the data immediately you can reduce your bid accordingly; jobs that may take many hours to finish or that you need results from immediately may justify a higher bid.