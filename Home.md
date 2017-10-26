## Operations

### Refinery Platform
Creating Refinery Platform application stack on AWS:
1. Edit `deployment/aws-config/tags.yaml` and `deployment/aws-config/config.yaml`
1. Switch to deployment virtualenv: `workon refinery-deployment`
1. Create storage stack (if doesn't exist): `python deployment/stack-s3.py`
1. Create main stack: `python deployment/stack.py create`
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the A record (refinery-{dev,test,beta}.aws.stemcellcommons.org) to the corresponding ELB address

Deleting Refinery Platform application stack on AWS:
1. Open AWS Console
1. Stop EC2 instance that was created by main stack (WebInstance under stack Resources)
1. Delete main CloudFormation stack (e.g., DevStemCellCommons)
1. If this was a temporary installation:
   1. delete both EBS and RDS snapshots that were created automatically when main stack was deleted
   1. delete storage stack (e.g., DevStemCellCommonsStorage)
   1. delete all S3 buckets that were created by storage stack

### Galaxy CloudMan
[CloudMan release 16.03](https://github.com/galaxyproject/cloudman/releases/tag/16.03) (AMI 16.03) with Galaxy release 16.01

Creating a new cluster:
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
  * Access key
  * Secret key
  * Cluster name - _Specify a new name_ (will be used to name EC2 instances used by the cluster)
  * Password (for access to CloudMan Admin Console)
  * Cluster type - _Do not set cluster type now_
  * Show advanced startup options:
    * EBS-optimized: _select_
    * Key pair - _click to fetch_ (select your SSH key pair)
    * Shared cluster string: `cm-656633c6a81b5f6e5d1d9e79233e680a/shared/2017-10-25--22-50`
1. Click _Create a cluster_ button
1. On the next screen click the IP address to access the cluster when it becomes available
1. Add cluster name to the newly created Galaxy EBS volume using AWS console
1. In the new window or tab, log in with the username `ubuntu` and the password you have chosen previously
1. It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use
1. Set the name of the Galaxy EBS volume to the name of the cluster using the AWS console (this makes it a lot easier to identify them later)
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the CNAME record (galaxy-{dev,test,prod}.aws.stemcellcommons.org) to the hostname of the master node (to avoid data egress charges)
1. SSH in to the master node and perform the following additional steps (temporarily required due to a [problem starting CloudMan process](https://github.com/galaxyproject/cloudman/issues/74)):
```bash
sudo su -
. /opt/cloudman/boot/.venv/bin/activate
pip install -U pip setuptools
pip install -r /mnt/cm/requirements.txt
sh /mnt/cm/run.sh --daemon --log-file=/var/log/cloudman/cloudman.log
```

Configuring worker nodes:
1. In CloudMan console click on _Add worker nodes_ then set:
   * Number of nodes to start: `1`
   * Type of underlying instance(s) - _Custom instance type_
   * Enter a desired instance type: `m4.2xlarge`
1. Click _Start Additional Nodes_
1. When the worker node finishes boot process perform additional steps as described above in the last item of "Creating a new cluster" section
