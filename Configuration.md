## DNS

### Namecheap
* `NS` records for `aws.stemcellcommons.org` subdomain (AWS Route 53 hosted zone)
* `{dev,test,hsci}.stemcellcommons.org CNAME {dev,test,prod}-refinery.aws.stemcellcommons.org`
* URL redirects from `{@,beta,www}.stemcellcommons.org` to `https://hsci.stemcellcommons.org`

### AWS Route 53
* `{dev,test,prod}-refinery.aws.stemcellcommons.org ALIAS <ELB name>`
* `{dev,test,prod}-galaxy.aws.stemcellcommons.org CNAME <Galaxy Cloudman master node hostname>`

## AWS account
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
