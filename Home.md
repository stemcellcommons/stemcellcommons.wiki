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
Requirements: local deployment and Terraform v0.11.7 with AWS provider v1.16.0
```shell
aws s3 mb s3://stemcellcommons --region us-east-1
cd deployment/terraform/live
terraform init \
    -backend-config="bucket=stemcellcommons" \
    -backend-config="region=us-east-1"
```

### Refinery Platform
Creating Refinery Platform application stack on AWS:
1. Check out appropriate branch, e.g.: `git checkout master`
1. Switch to deployment virtualenv: `workon refinery-deployment`
1. `cd deployment/terraform/live`
1. Switch to the correct workspace (or create one if necessary): `terraform workspace select {scc-dev,scc-test,scc-beta}`
1. Edit `terraform.tfvars`
1. Build/update storage infrastructure: `terraform apply` (check that proposed actions are correct)
1. `cd ../../`
1. Edit `aws-config/tags.yaml` and `aws-config/config.yaml`
1. Create main stack: `python stack.py create`
1. Add [cleanup incomplete multipart uploads policy](https://docs.aws.amazon.com/AmazonS3/latest/dev/mpuoverview.html#mpu-abort-incomplete-mpu-lifecycle-config) to the S3 upload bucket
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the A record (`refinery-{dev,test,beta}.aws.stemcellcommons.org`) to the corresponding ELB address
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

### Galaxy CloudMan
[Release 17.05](https://github.com/galaxyproject/cloudman/releases/tag/17.05), CloudLaunch v0.2 (using template cluster `galaxy-1705-base`)

To start a cluster:
1. Deploy Refinery first to create a VPC
1. Open https://launch.usegalaxy.org/catalog/appliance/galaxy-cloud in your web browser
1. On **Select Target Cloud** screen use the following fields:
   * Which version of this appliance would you like to launch?
     * _17.05_
   * On which cloud would you like to launch your appliance?
     * _Amazon US East 1 - N. Virginia_
   * What type of credentials would you like to use?
     * _Temporary Credentials_
   * Amazon Web Services access key ID
   * Amazon Web Services secret key
1. Click **TEST AND USE THESE CREDENTIALS**
1. Click **NEXT**
1. On **Select Appliance Settings** screen:
   * Provide a name for your deployment
     * Enter a name, for example: `galaxy-1705-test` (will be used to name EC2 instances used by the cluster)
   * What password would you like to use for this CloudMan instance?
     * Enter a password
   * Click the toggle to show _Advanced CloudMan options_
   * Change _SLURM cluster with Galaxy_ to _Do not set up cluster type now_
   * Shared cluster string:
     * `cm-28d680029604c47e24c3a123ca3164aa/shared/2018-09-04--22-23`
   * What type of virtual hardware would you like to use?
     * _c4.xlarge_
   * Click the toggle to show _Advanced cloud launch options_
   * Which keypair would you like to use for this Virtual Machine?
     * Select your keypair
   * In which network would you like to place this Virtual Machine?
     * Select the VPC created for Refinery instance that will use this cluster (example: _scc-test (terraform)_)
   * In which subnet would you like to place this Virtual Machine?
     * Select a public subnet (example: _scc-test (terraform public subnet)_)
   * Which internet gateway would you like to use for internet connectivity?
     * Select the gateway (there should be only one available, example: _scc-test (terraform) (igw-7144f909)_)
   * Select _EBS Optimized_
   * Click **LAUNCH**
1. On the **Launch!** screen wait until the **Status** column shows: _RUNNING_
1. Click the URL in the **Access address** column to access your cluster (you may have to wait a minute or two for it to become available)
1. Enter username `ubuntu` and the password you have previously chosen into the authentication dialog box
1. It will take a few minutes for all the applications to get setup and once that is done a message popup will inform you that the cluster is ready for use
1. Click _on_ link under _Autoscaling is off. Turn on?_
1. In the _Autoscaling Configuration_ dialog box:
   * Minimum number of worker nodes to maintain: `0`
   * Maximum number of worker nodes to maintain: `2`
   * Type of Nodes(s): _Custom instance type_
   * Enter a desired instance type (eg, c3.xlarge): `m4.2xlarge`
   * Click _Turn autoscaling on_ button
1. Click _Admin_ link to open the CloudMan Admin Console
1. Click _Switch master to not run jobs_ link
1. Add cluster name to the newly created Galaxy EBS volume using AWS console (for easier identification later)
1. Open Route 53 dashboard in AWS console
1. Switch to _aws.stemcellcommons.org_ hosted zone
1. Point the CNAME record (example: `galaxy-test.aws.stemcellcommons.org`) to the hostname of the master node (to avoid data egress charges)

## Configuration
Note: Django management commands must be executed from `/srv/refinery-platform/refinery` directory using `refinery-platform` virtualenv. Activate virtualenv by running: `workon refinery-platform`.

### Refinery Platform
Galaxy connection:
1. Add a _Galaxy_Connector_ instance via Django admin UI (/admin/galaxy_connector/instance/):
   * Base URL: `http://galaxy-{dev,test,prod}.aws.stemcellcommons.org`
   * Data URL: `datasets`
   * API URL: `api`
   * API key: obtain from the Galaxy instance web UI after logging in
   * Description: <name of the CloudMan cluster>
1. Create a workflow engine: `manage.py create_workflowengine <instance_id> <group_name>` (where `instance_id` is the Galaxy_Connector instance ID from above and `group_name` is usually `Public`)

Importing Galaxy workflows:
1. Delete existing workflows
1. SSH into the web instance and run: `./manage.py load_tools --workflows`

If any workflows are skipped because they already exists then either remove ToolDefinition object using the Django admin console (`/admin/tool_manager/tooldefinition/`) and repeat the last step above or run `./manage.py load_tools --workflows --force` (that should do the same thing) [source](https://github.com/refinery-platform/refinery-platform/pull/2374)

### Galaxy
Setting up a new template cluster from scratch:
1. Launch a new cluster using an existing image and flavor in SCC CloudLaunch instance or use the main instance to use a new image and flavor (see Cloud Launch notes for details)
1. Register `refinery @ stemcellcommons.org` user and add to the admin list (via CloudMan Admin Console)
1. Disable user account registrations (`allow_user_creation = False`) in `/mnt/galaxy/galaxy-app/config/galaxy.ini`
1. Create an image and flavor with the custom genome volume snapshot ID in SCC CloudLaunch instance
1. Install tools (with dependencies) for all the workflows
1. Install and import workflows (install tools automatically into the Stem Cell Commons section; might need to add it first):
   * [Refinery test](https://testtoolshed.g2.bx.psu.edu/view/refinery-platform/refinery_test_workflows)
   * [FastQC](https://toolshed.g2.bx.psu.edu/view/stemcellcommons/fastqc_workflow)
   * [ChIP-seq](https://toolshed.g2.bx.psu.edu/view/stemcellcommons/chipseq_workflows) for hg19, mm10, danRer7
   * [RNA-seq](https://toolshed.g2.bx.psu.edu/view/stemcellcommons/rnaseq_workflows) single end and paired end for hg19, mm10
1. Load sample data and test all workflows

Setting up a new shared cluster (from an existing template cluster):
1. Purge all histories, libraries and data sets; recalculate data usage for refinery@stemcellcommons.org user
1. Turn autoscaling off and remove all worker nodes (optional?)
1. Make sure that the data volume is not in use before creating the snapshot (log out from master instance)
1. Share the cluster
1. Update Github wiki with the new info (shared string, etc)

Updates for `/mnt/galaxy/galaxy-app/config/job_conf.xml` (using m4.2xlarge workers):
```
        <destination id="slurm_multicore" runner="slurm">
            <param id="nativeSpecification">--ntasks=8 --nodes=1</param>
        </destination>
        <destination id="slurm_io" runner="slurm"/>
        <destination id="slurm_multicore_io" runner="slurm">
            <param id="nativeSpecification">--ntasks=8 --nodes=1</param>
        </destination>
        <destination id="slurm_memory" runner="slurm">
            <param id="nativeSpecification">--mem=25000</param>
        </destination>
    <limits>
        <limit type="destination_total_concurrent_jobs" id="slurm_io">1</limit>
        <limit type="destination_total_concurrent_jobs" id="slurm_multicore_io">1</limit>
    </limits>
    <tools>
        <tool id="upload1" destination="slurm_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/devteam/fastqc/fastqc" destination="slurm_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/kevyin/fastq_groomer_parallel/fastq_groomer_parallel" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/devteam/bowtie_wrappers/bowtie_wrapper" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/devteam/sam_to_bam/sam_to_bam" destination="slurm_multicore_io"/>
        <tool id="wig_to_bigWig" destination="slurm_memory"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/devteam/bowtie2/bowtie2" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/pjbriggs/trimmomatic/trimmomatic" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/scottx611x/tophat2_with_gene_annotations/tophat2" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/devteam/tophat2/tophat2" destination="slurm_multicore_io"/>
        <tool id="toolshed.g2.bx.psu.edu/repos/yhoogstrate/featurecounts/featurecounts" destination="slurm_multicore"/>
    </tools>
```

Tool config customizations:

Bowtie

`tool-data/shed_tool_data/toolshed.g2.bx.psu.edu/repos/devteam/bowtie_wrappers/df86f29bedee/bowtie_indices.loc`:
```
hg19    hg19    Human (hg19)    /mnt/galaxyIndices/hg19/bowtie_index/hg19
mm10    mm10    Mouse (mm10)    /mnt/galaxyIndices/mm10/bowtie_index/mm10
danRer7 danRer7 Zebrafish (danRer7)     /mnt/galaxyIndices/danRer7/bowtie_index/danRer7
```

Tophat2
* add Tophat2 gene annotations using Galaxy admin UI (Local Data -> Gene Annotation Fetch)
* `tool-data/shed_tool_data/toolshed.g2.bx.psu.edu/repos/scottx611x/data_manager_fetch_gene_annotation/16e961b2f35c/gene_annotation.loc`:
```
Human (hg19) UCSC - http://data.cloud.refinery-platform.org.s3.amazonaws.com/data/reference/hg19_genes.gtf
Human (hg19) Ensembl - http://data.cloud.refinery-platform.org.s3.amazonaws.com/data/reference/hg19_transcriptome.gff
Mouse (mm10) UCSC - http://data.cloud.refinery-platform.org.s3.amazonaws.com/data/reference/mm10_genes.gtf
Mouse (mm10) Ensembl - http://data.cloud.refinery-platform.org.s3.amazonaws.com/data/reference/mm10_transcriptome.gff
```

FeatureCounts

`tool-data/shed_tool_data/toolshed.g2.bx.psu.edu/repos/yhoogstrate/featurecounts/e04fbcc4e91a/gene_sets.loc`:
```
Human (hg19) UCSC    hg19-ucsc       /mnt/galaxy/indices/gene_annotations/hg19_genes.gtf     ucsc    http://genome.ucsc.edu/
Human (hg19) Ensembl    hg19-ensembl    /mnt/galaxy/indices/gene_annotations/hg19_transcriptome.gff     ensembl http://www.ensembl.org/info/data/ftp/index.html
Mouse (mm10) UCSC       mm10-ucsc       /mnt/galaxy/indices/gene_annotations/mm10_genes.gtf     ucsc    http://genome.ucsc.edu/
Mouse (mm10) Ensembl    mm10-ensembl    /mnt/galaxy/indices/gene_annotations/mm10_transcriptome.gff     ensemble        http://www.ensembl.org/info/data/ftp/index.html
```

## DNS

### Namecheap
* `NS` record for `aws.stemcellcommons.org` subdomain
* `{dev,test,beta}.stemcellcommons.org CNAME refinery-{dev,test,beta}.stemcellcommons.org`
* URL redirects from `{@,hsci,www}.stemcellcommons.org` to `https://beta.stemcellcommons.org`

### AWS Route 53
* `refinery-{dev,test,beta}.aws.stemcellcommons.org ALIAS <ELB name>`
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
