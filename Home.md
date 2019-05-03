## Remote file uploads

1. Make sure AWS CLI executable is available on your `$PATH`:
   * on Odyssey: `export PATH=/n/hsphS10/hsphfs1/hsci/stemcellcommons/sw/bin:$PATH`
   * on Orchestra: `export PATH=/n/data1/cores/bcbio/stemcellcommons/sw/bin:$PATH`
1. Follow instructions on the data set import page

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
Requirements: local deployment and Terraform v0.11.13 with AWS provider v1.60.0
```shell
aws s3 mb s3://stemcellcommons --region us-east-1
cd deployment/terraform/live
terraform init -upgrade \
  -backend-config="bucket=stemcellcommons" \
  -backend-config="region=us-east-1"
```

### Refinery Platform
Creating Refinery Platform application stack on AWS (v1.6.9):
1. Check out appropriate branch, e.g.: `git checkout master`
1. Switch to deployment virtualenv: `workon refinery-deployment`
1. `cd deployment/terraform/live`
1. Switch to the correct workspace: `terraform workspace select {dev-scc,test-scc,prod-scc}` (or create one if necessary: `terraform workspace new {dev-scc,test-scc,prod-scc}`)
1. Edit `terraform.tfvars` as necessary
1. Build/update storage infrastructure: `terraform apply` (check that proposed actions are correct)
1. Optional: copy the contents of an existing S3 user data bucket using AWS CLI, for example: `aws s3 sync s3://prod-scc-media s3://test-scc-media`; it should take 10 - 15 minutes per terabyte (in `~/.aws/config` set `max_concurrent_requests = 200` and `max_queue_size = 10000` to improve performance)
1. Open Route 53 dashboard in AWS console, switch to `aws.stemcellcommons.org` hosted zone and point the A record (`{dev,test,prod}-refinery.aws.stemcellcommons.org`) to the corresponding ELB address
1. SSH into the app server EC2 instance as user `ubuntu` and run:
   1. Manual deployment steps for the current Refinery release (if any)
   1. Django database migrations in interactive mode to make sure stale [ContentType](https://docs.djangoproject.com/en/1.8/ref/contrib/contenttypes/) instances are deleted: `workon refinery-platform` followed by `manage.py migrate`
   1. Solr index update (`manage.py update_index`) if the name of the S3 user data bucket has been changed (otherwise, all file URLs will point to the old bucket)
1. Shut down the Django dev server since it is not used in production on AWS: `supervisorctl stop runserver`

Updating stack Refinery Platform application stack on AWS (for example, when upgrading to a new version):
1. Stop the app server EC2 instance
1. Take a snapshot of the app server EBS data volume
1. Update `terraform.tfvars` with the EBS volume snapshot ID
1. `terraform apply`
1. Delete the EBS volume if it was detached from the app server and replaced by a new one
1. Delete EBS volume snapshot if not necessary as a backup

Deleting Refinery Platform application stack on AWS (only if this was a temporary installation):
1. Empty user data and log S3 buckets (e.g., `dev-scc-{media,log}`)
1. `terraform destroy` (check that proposed actions are correct)
1. Delete EBS volume that was detached from the app server
1. Delete RDS snapshot

## DNS

### Namecheap
* `NS` records for `aws.stemcellcommons.org` subdomain (AWS Route 53 hosted zone)
* `{dev,test,hsci}.stemcellcommons.org CNAME {dev,test,prod}-refinery.aws.stemcellcommons.org`
* URL redirects from `{@,beta,www}.stemcellcommons.org` to `https://hsci.stemcellcommons.org`

### AWS Route 53
* `{dev,test,prod}-refinery.aws.stemcellcommons.org ALIAS <ELB name>`
* `{dev,test,prod}-galaxy.aws.stemcellcommons.org CNAME <Galaxy Cloudman master node hostname>`

## AWS account setup
* Region: `us-east-1`
* Terraform state bucket: `stemcellcommons`

### Rotating EBS backups
[Setup instructions](https://github.com/refinery-platform/refinery-platform/wiki/AWS-backups#ebs)

### Failover site
Note: only works over HTTP (not HTTPS)

Route 53 settings:
* `prod-refinery.aws.stemcellcommons.org ALIAS <ELB name>`
  * Routing Policy: Failover
  * Failover Record Type: Primary
  * Evaluate Target Health: Yes
* `prod-refinery.aws.stemcellcommons.org ALIAS s3-website-us-east-1.amazonaws.com.`
  * Routing Policy: Failover
  * Failover Record Type: Secondary
  * Evaluate Target Health: No

S3 bucket with failover site contents:
* `hsci.stemcellcommons.org`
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
* `prod-refinery.aws.stemcellcommons.org` - a placeholder bucket for Route 53 (Alias Target: S3 website endpoint `.s3-website-us-east-1.amazonaws.com`); has to be configured to serve a static website in properties
