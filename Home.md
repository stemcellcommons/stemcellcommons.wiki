## Operations

### Installation

#### Local deployment
Requirements: Python 2.7 with virtualenvwrapper, and Git
```shell
git clone git@github.com:refinery-platform/refinery-platform.git
cd refinery-platform
mkvirtualenv -a $(pwd) refinery-deployment
pip install -r deployment/requirements.txt
```

#### AWS deployment
Requirements: local deployment and Terraform v0.11.10 with AWS provider v1.16.0
```shell
aws s3 mb s3://stemcellcommons --region us-east-1
cd deployment/terraform/live
terraform init -upgrade \
    -backend-config="bucket=stemcellcommons" \
    -backend-config="region=us-east-1"
```

### Refinery Platform
Creating Refinery Platform application stack on AWS:
1. Check out appropriate branch, e.g.: `git checkout master`
1. Switch to deployment virtualenv: `workon refinery-deployment`
1. `cd deployment/terraform/live`
1. Switch to the correct workspace (or create one if necessary): `terraform workspace select {scc-dev,scc-test,scc-prod}`
1. Edit `terraform.tfvars`
1. Build/update storage infrastructure: `terraform apply` (check that proposed actions are correct)
1. `cd ../../`
1. Edit `aws-config/tags.yaml` and `aws-config/config.yaml`
1. Create main stack: `python stack.py create`
1. Add [cleanup incomplete multipart uploads policy](https://docs.aws.amazon.com/AmazonS3/latest/dev/mpuoverview.html#mpu-abort-incomplete-mpu-lifecycle-config) to the S3 upload bucket
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the A record (`refinery-{dev,test,prod}.aws.stemcellcommons.org`) to the corresponding ELB address
1. SSH into the EC2 instance as user `ubuntu` and run:
   1. manual deployment steps for the current Refinery release (if any)
   1. Django database migrations in interactive mode to make sure stale [ContentType](https://docs.djangoproject.com/en/1.7/ref/contrib/contenttypes/) instances are deleted: `workon refinery-platform` followed by `manage.py migrate`
1. Shut down the Django dev server since it is not used in production on AWS: `supervisorctl stop runserver`

Deleting Refinery Platform application stack on AWS:
1. Open AWS Console
1. Stop EC2 instance that was created by main stack (WebInstance under stack Resources)
1. Delete main CloudFormation stack (e.g., `DevStemCellCommons`)
1. Empty static file and upload S3 buckets (e.g., scc-dev-`{static,upload}`)
1. If this was a temporary installation:
   1. delete both EBS and RDS snapshots that were created automatically when main stack was deleted
   1. stop or terminate CloudMan cluster (if one was launched in this VPC)
   1. delete storage infrastructure: `terraform destroy` (check that proposed actions are correct)

## DNS

### Namecheap
* `NS` record for `aws.stemcellcommons.org` subdomain
* `{dev,test,prod}.stemcellcommons.org CNAME refinery-{dev,test,prod}.stemcellcommons.org`
* URL redirects from `{@,hsci,www}.stemcellcommons.org` to `https://prod.stemcellcommons.org`

### AWS Route 53
* `refinery-{dev,test,prod}.aws.stemcellcommons.org ALIAS <ELB name>`
* `galaxy-{dev,test,prod}.aws.stemcellcommons.org CNAME <Galaxy Cloudman master node hostname>`

## AWS account setup
* Region: `us-east-1`
* Terraform state bucket: `stemcellcommons`

### Rotating EBS backups
[Setup instructions](https://github.com/refinery-platform/refinery-platform/wiki/AWS-backups#ebs)

### Failover site
DNS:
* `refinery-prod.aws.stemcellcommons.org ALIAS <ELB name>`
  * Routing Policy: Failover
  * Failover Record Type: Primary
  * Evaluate Target Health: Yes
* `refinery-prod.aws.stemcellcommons.org ALIAS s3-website-us-east-1.amazonaws.com.`
  * Routing Policy: Failover
  * Failover Record Type: Secondary
  * Evaluate Target Health: No

S3 bucket with failover site contents:
* `hsci.stemcellcommons.org.s3-website-us-east-1.amazonaws.com`
  * Enable static website hosting
  * Bucket Policy:
```json
{
     "Version": "2012-10-17",
     "Statement": [
          {
               "Sid": "Allow Public Access to All Objects",
               "Effect": "Allow",
               "Principal": "*",
               "Action": "s3:GetObject",
               "Resource": "arn:aws:s3:::hsci.stemcellcommons.org/*"
          }
     ]
}
```
* `refinery-prod.aws.stemcellcommons.org.s3-website-us-east-1.amazonaws.com` (empty placeholder bucket for Route 53 record, need to be configured to serve static website in properties)
  * Enable static website hosting (?)
