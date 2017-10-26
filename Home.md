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
