## Operations

### Refinery Platform
Deleting Refinery Platform application stack on AWS:
1. Open AWS Console
1. Terminate the EC2 instance that was created by main stack (WebInstance under stack Resources)
1. Delete main CloudFormation stack (e.g., DevStemCellCommons)
1. If this was a temporary installation:
   1. delete both EBS and RDS snapshots that were created automatically when main stack was deleted
   1. delete storage stack (e.g., DevStemCellCommonsStorage)
   1. delete all S3 buckets that were created when storage stack was created
