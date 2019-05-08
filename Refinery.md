### Deployment

#### Local config
Requirements: Python 2.7 with virtualenvwrapper, and Git
```shell
git clone git@github.com:refinery-platform/refinery-platform.git
cd refinery-platform
mkvirtualenv -a $(pwd) refinery-deployment
pip install -r deployment/requirements.txt
```

#### AWS config
Requirements: local config and Terraform v0.11.13 with AWS provider v1.60.0
```shell
aws s3 mb s3://stemcellcommons --region us-east-1
cd deployment/terraform/live
terraform init -upgrade \
  -backend-config="bucket=stemcellcommons" \
  -backend-config="region=us-east-1"
```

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
