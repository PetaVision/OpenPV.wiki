Welcome to the cloud. Here's everything you need to know about how to get your favorite run on Amazon's AWS.
Most of this information is meant for internal PetaVision Lab use, but might be generally useful.

# Introduction

Amazon AWS is a suite of tools to provide a virtual computing environment for end users. Here are the services we'll be using.

- EC2: Elastic Compute Cloud
   + Allows you to create a virtual instance that run on Amazon hardware.
- EBS: Elastic Block Store
   + The virtual hard drive that EC2 requires to do file I/O
- Snapshots
   + A snapshot of an EBS is essentially a copy of that hard drive.
- AMI: Amazon Machine Image
   + Snapshots can be converted to AMIs, which contain the operating system, tools, and in our case, the OpenPV toolbox.
- IAM: Identity and Access Management
   + Amazon's user account control that allows for user accounts for one AWS account.
- S3: Simple Storage Service
   + Long term shared storage. We don't have direct file io access to S3; everything must be downloaded/uploaded through https or AWS CLI. Databases and checkpoints will be stored here.

# Overview

Here's a quick overview of how our instance is set up.
- GPU spot instance might be more affordable than an on demand instance.
- 10GB root EBS that contains the OS, OpenPV and all software.
- 50 - 100GB personal EBS that will store sandboxes and output files.
- S3 for storing databases and checkpoints.

Services that cost money:
- GPU On Demand Instance: $.65/hr (small), $2.60/hr (large)  
- GPU Spot Instance: Market price, fluctuates quite a bit.
- EBS usage: $.10 per GB per Month
- S3 usage: $.03 per GB per Month
- Internet to EBS/S3 transfer: Free
- EBS/S3 transfer to Internet: cents per GB
- S3 to EBS and EBS to S3 transfers in the same region: Free

The PetaVision team is currently using the Oregon region.

# First time initialization
This section explains how to get a new user set up with an aws account to do runs.

## Activate your account 
To create an AWS account, go to [Amazon's AWS page](http://aws.amazon.com) and click on Products.

If you are in Kenyon Lab, contact an account administrator to create and set up your account. You should get a user name and a
temporary password starting up. Follow [these instructions](https://github.com/PetaVision/OpenPV/wiki/AWS-Account-Creation) for setting up a user in the PetaVision account on AWS.

## Create your ssh key pair
Each instance must have an ssh key for security. Here's how to generate your own.

Open a terminal and enter the following commands

	cd ~/.ssh #Create it if it doesn't exist
	ssh-keygen -t rsa

Follow the instructions on the screen. Note the filename in which you saved the key, ex: username_aws.
	
	ssh-add ~/.ssh/username_aws
    # Copies contents of username_aws.pub to your clipboard for macs:
	pbcopy < ~/.ssh/username_aws.pub
    # On Linux, you can use xsel, xclip, or copy from an editor.

Go to the EC2 management page, and find the option Key Pairs under Network and Security in the left tab.
Click Import Key Pair and paste the public key contents in. Click import.

Note that you may have to run ssh-add again if you get a public key error. To solve this, add this line to your `~/.bashrc` or `~/.profile`, replacing your private key name with username_aws
	
	ssh-add ~/.ssh/username_aws


# Starting an Instance
An AWS Instance allows the user to create a virtual environment to perform computations. Instances can be stopped and started to save money while maintaining an environment. For more information on spot instances, go to http://aws.amazon.com/ec2/purchasing-options/spot-instances/.

## Creating a Spot Instance
If you intend to create a MPI Cluster of Instances jump to the bottom section

- Go to the EC2 management page. Click Instances under Instances in the left tab.
- Step 1: Choose an Amazon Machine Image (AMI)
    - Click Launch Instance.
    - If you are in the PetaVision Lab, we have AMI's that have all of the OpenPV dependencies installed.
    - Click My AMI's if you are in the PV Lab, otherwise choose your desired AMI. 
- Step 2: Choose an Instance Type
    -  Pick a GPU instance (g2.2xlarge). Click next.
- Step 3: Configure Instance Details
    - If you are making only one instance, keep the number of instances at 1.  (Note that there are additional steps involved if you are launching an mpi cluster of instances on this screen under the MPI Clusters section)
    - Check Request Spot Instances under Purchasing option
    - Pricing for an hour of an AWS instance comes from the dynamic market price determined by how many available spot instances there are and the lowest bid that still gets an instance. For more information about spot instances, you can read more here:[EC2 Spot Instance Pricing Information](http://aws.amazon.com/ec2/purchasing-options/spot-instances/)
    -  You will see three different regions (a, b, c). We recommend you pick the least expensive region in Subnet. Next, enter your Maximum Price you are willing to pay to keep your instance. We recommend approximately $0.15 - $0.20 above the current price to insulate you from typical fluctuations in price. Remember that even if your bid is higher than the current price you will only pay the current price not your maximum price. 
    - NOTE: If you want to see how the price typically fluctuates, you'll need to leave your current configuration or open a new tab, navigate back to EC2 > Instances > Spot Requests > Pricing History. Select your instance type (eg. g2.2xlarge) and review the history.
    - Note the subnet since any EBS volume you attach has to be in the same subnet region
    - All of the remaining default values can be kept the same
    - Click next.
- Step 4: Add Storage
    -  No additional storage is required. Make sure Delete on Termination is checked. Click next.
- Step 5: Tag Instance
    - Give your instance a name in the Value text box next to the Key name.
    - Click next.
    - (Note that there are additional steps involved if you are launching an mpi cluster of instances on this screen under the MPI Clusters section)
- Step 6: Configure Security Group
    - Check *Select an existing security group*.
    - Select the default security group. Click Review and Launch.
- Step 7: Review Spot Instance Request
    - After reviewing, click launch.
    - Select Choose an existing key pair, and select your key pair that you created earlier.
     - This is important. If you don't have the corresponding private key on your local machine, you won't be able to connect to the instance you just created.
    - Check the acknowledgement, and click Request Spot Instance.

Spot instances will take a few minutes to fulfill. Looking under Instances in the left tab, you can see the status of your request.
If you did not name your instance on Step 5, name the instance something relevant once the instance is started.

The process is the same for starting an on demand instance, but pricing is fixed. Leave "Request Spot Instance" unchecked to start an on demand instance.

# Working with a running instance
Now that you have an instance up, let's connect to it!

## SSH into your running instance
To start working with your instance, you need to know the IP address of your instance:
+ Go to the EC2 management page. Click Instances under Instances in the left tab.
+ Find your instance in the list and note the Public IP address of the instance.
+ To connect use the following command:
    
    # For an ubuntu instance:
	ssh ubuntu@public_ip_address
    # For an Amazon Linux instance:
	ssh ec2-user@public_ip_address

+ NOTE: ubuntu/ec2-user is NOT a placeholder for you user name. 

## Copy data to your instance
To start running experiments, you'll probably want some data to work with.
If you have a dataset on your local machine you can use the following command in a new terminal window:

	scp sourceFile [ec2-user/ubuntu]@public_ip_address:\~/destinationFile

Datasets hosted online can also be grabbed using wget. For example, the following command will download the CIFAR dataset:
	
	wget "http://www.cs.toronto.edu/~kriz/cifar-10-matlab.tar.gz"

## Creating an EBS persistent volume
AWS Spot Instances can die at any time. We will need an EBS persistent volume to store any data we would like to persist after an instance is shutdown.

### Create your volume
- Go to the EC2 management page. On the left, click Volumes under Elastic Block Store. Click Create Volume.
- Adjust the size of the volume. 50 to 100 GB should be more than enough, depending on your run.
- Select the same subnet availability zone as your running instance.
- Click create.
- It will take a few minutes to create the volume. Name it something appropriate.

### Mounting your new volume to a running instance
In order to use this volume in a running instance, we must mount it to a running instance.
- Go to the EC2 management page. On the left, click Volumes under Elastic Block Store.
- Select the volume you want to attach. The state of the volume should say available.
- Click actions, and select attach volume.
- Click on the Instance box and select your running instance.
- Make sure the device is set to `/dev/sdf`. This is the default value.

A new EBS volume is completely blank. That means we need to format the volume to our instance filesystem. Note that this needs to be done only once per new volume.
- Connect to your running instance.
	
	sudo mkfs -t ext4 /dev/sdf

- NOTE: sdf might not be where the volume was attached. Take a look at /dev to identify the attached volumes. Ubuntu usually mounts a volume at /dev/xvdf.


## Setting up OpenPV
If the instance was booted using an OpenPV AMI, all of OpenPV should already exist in the home directory. If the instance is using a clean install of Ubuntu, please see [the Ubuntu installation page.](Ubuntu-Installation)

### Accessing your mounted volume in a running instance
- Connect to your running instance
- Run the file `~/startup.sh`
   + This will do 2 things: mount your data to the directory `~/mountData` and update OpenPV.
   + Make sure you followed the steps for attaching and formatting a drive listed above, otherwise your EBS volume will not attach correctly

### Checking Out and Building OpenPV
To [build OpenPV and run the system tests](Building-and-Executing-PetaVision),
please see [this page](Building-and-Executing-PetaVision).

# Optional Configuration Details 
You've reached the end of the main installation instructions. If you want to store you data on an S3 server or set up MPI-linked instances, follow the instructions below. 

## S3
S3 is long term storage for amazon's cloud. S3 objects (files, images) can only be accessed through http, but is much cheaper than ebs volumes. For the most part, you can skip this step to get started, but you can save a lot of money if you keep your datasets and results on S3

### Create your access key ############
- Go to the Identity & Access Management page from the main AWS dashboard. On the left, click users.
- Select your account and click user actions.
- Select Manage Access Keys.
- Click create access key. Click Download Credentials and open the file. You will need the access key and secret access key.

### Create your bucket ##################
- Go to the S3 management page.
- See if your database is already there (such as kitti or neovision2heli datasets). If they are, you are done.
- On the top, click Create Bucket.
- Name your bucket something appropriate.
- Make sure your region is the same as your ec2 users. Transferring from region to region costs money.
- Click create.

### S3 Setup ##################
- SSH into your running instance.
- Enter the following command:
	aws configure
- Enter your access key and secret access key. The rest can be left blank.


## S3 Transfer
There are several ways to upload data to S3 to an existing bucket.

### EBS Volume to S3 (preferred) #######################
- Getting your database on S3:
- Download your database, most likely to mountData. Make sure your EBS volume is big enough to store all of the database.
- cd to the outer directory of your database.
	
	aws s3 cp --recursive myDatabaseFolder s3://yourBin/myDatabaseFolder

- Note that you must put myDatabaseFolder on both the destination and source to keep the directory structure on s3.
- Optional: Make sure you have all of your database on s3. Run the same command as above except for sync instead of cp.
- Once the data is on s3, you can delete the local data off the EBS volume.

### Local to S3 ###########################
- Go to the S3 management page.
- Click an existing bucket that you would like your dataset to be, or create one and enter the bucket.
- Click upload.
- Drag the folder you would like to upload to the window.
- Click start upload.

Once you have your data on S3, you can specify a list of urls to feed to OpenPV Movie layer.
As an example:
	
	s3://myBin/myDatabaseFolder/img00.png
	s3://myBin/myDatabaseFolder/img01.png
	s3://myBin/myDatabaseFolder/img02.png


### OpenPV Parameter Changes
Here are the changes you need to make to your parameter file.
- In your movie layers, make sure your list of filenames is a list of s3 urls.
- Change your output directory to somewhere in mountData.
- Future work will be done to get checkpoints on s3.


## MPI Clusters
This section explains how to set up a cluster of instances to do a OpenPV run across multiple instances. Most of the instructions are the same, with several difference when launching instances:

### Configure Instance Details screen #########
- Set number of instances to the number of instances you would like to use in the cluster.
- Under Placement Group, create or select a placement group. All instance under one placement group have extra bandwidth between the nodes.
   + Note: If you chose an existing placement group, it must be in the same availability zone that you are requesting for the instance (e.g., "us-west-2a"). 

### Configure Security Group screen #############
When selecting an existing security group, use MPI_security instead of the default security group. This allows each instance to accept inbound data from other instances using this security group ID.

### Specific MPI cluster setup #############
- On your local machine, navigate to `OpenPV/pv-core/docs/AWS/`
- Edit the file `hosts`
- Leave the first line alone. Add the external ip address for every node in your cluster. node0 will be your root node, the instance you will be launching everything from.
- Edit the file nodefile. Add each additional node you added to hosts, with the number of mpi processes you would like to run on as `slots`
- Run setup.sh in this directory on your local machine. This will move all the nessessary ssh keys to the clusters, as well as adding every node in the cluster into hosts.
   + This script will update and build OpenPV.
- ssh into your root node (node0).
- Follow the instructions to mount your EBS drive to your root node. Note that only the root node does any file io, so the root node is the only node that you need to attach and mount your volume to.
- Build your sandbox executable on the root node. Copy and move your sandbox executable somewhere *NOT* in your attached EBS volume (for example, in your home directory).
- Copy your executable to all nodes to your cluster. To do this, run the following from your home directory:

	sh cpCluster.sh path_to_executable

To run from your root node, use the following command:

	mpirun -np num_processors -hostfile ~/nodefile --bind-to none path_to_executable -p OpenPV_parameters

The `--bind-to none` flag is nessessary to get full threading utilization on aws.
