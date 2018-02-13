## Operations

### Refinery Platform
Creating Refinery Platform application stack on AWS:
1. Check out appropriate branch, e.g.: `git checkout master`
1. Switch to deployment virtualenv: `workon refinery-deployment`
1. `cd deployment/terraform/live`
1. Switch to the correct workspace (or create one if necessary): `terraform workspace select <workspace-name>`
1. Edit `terraform.tfvars`
1. Build/update storage infrastructure: `terraform apply` (check that proposed actions are correct)
1. `cd ../../`
1. Edit `aws-config/tags.yaml` and `aws-config/config.yaml`
1. Create main stack: `python stack.py create`
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the A record (`refinery-{dev,test,beta}.aws.stemcellcommons.org`) to the corresponding ELB address
1. SSH into the EC2 instance as user `ubuntu` and run Django database migrations in interactive mode to make sure stale [ContentType](https://docs.djangoproject.com/en/1.7/ref/contrib/contenttypes/) instances are deleted: `workon refinery-platform` followed by `manage.py migrate`

Deleting Refinery Platform application stack on AWS:
1. Open AWS Console
1. Stop EC2 instance that was created by main stack (WebInstance under stack Resources)
1. Delete main CloudFormation stack (e.g., DevStemCellCommons)
1. If this was a temporary installation:
   1. delete both EBS and RDS snapshots that were created automatically when main stack was deleted
   1. delete storage infrastructure: `terraform destroy` (check that proposed actions are correct)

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
     * Shared cluster string: `cm-656633c6a81b5f6e5d1d9e79233e680a/shared/2017-11-03--18-35`
1. Click _Create a cluster_ button
1. On the next screen click the IP address to access the cluster when it becomes available
1. Add cluster name to the newly created Galaxy EBS volume using AWS console
1. In the new window or tab, log in with the username `ubuntu` and the password you have chosen previously
1. It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use
1. Set the name of the Galaxy EBS volume to the name of the cluster using the AWS console (this makes it a lot easier to identify them later)

The following steps are temporarily required due to a [problem starting CloudMan process](https://github.com/galaxyproject/cloudman/issues/74):
1. SSH into the master node and run:
```bash
sudo su -
. /opt/cloudman/boot/.venv/bin/activate
pip install -U pip setuptools
pip install -r /mnt/cm/requirements.txt
sh /mnt/cm/run.sh --daemon --log-file=/var/log/cloudman/cloudman.log
```
2. Shut down the cluster
3. Replace `cm.tar.gz` with `https://cloudman.s3.amazonaws.com/cm16.tar.gz` in the cluster bucket
4. Re-launch the cluster by following instructions below
5. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the CNAME record (galaxy-{dev,test,prod}.aws.stemcellcommons.org) to the hostname of the master node (to avoid data egress charges)

Launching an existing cluster:
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
   * Access key
   * Secret key
   * Cluster name - _Choose a saved cluster_ (select the name of a cluster you've created previously)
   * Password (for access to CloudMan Admin Console)
   * Show advanced startup options:
    * EBS-optimized: _select_
    * Key pair - _click to fetch_ (select your SSH key pair)
1. Click _Create a cluster_ button
1. Open Route 53 dashboard in AWS console, switch to aws.stemcellcommons.org hosted zone and point the CNAME record (galaxy-{dev,test,prod}.aws.stemcellcommons.org) to the hostname of the master node (to avoid data egress charges)

Configuring worker nodes:
1. In CloudMan console click on _Add worker nodes_ then set:
   * Number of nodes to start: `1`
   * Type of underlying instance(s) - _Custom instance type_
   * Enter a desired instance type: `m4.2xlarge`
   * Check _Use Spot instances_
   * Enter max spot instance price: 0.40
1. Click _Start Additional Nodes_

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
