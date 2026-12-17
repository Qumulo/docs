---
title: "Deploying Cloud Native Qumulo on AWS with the Qumulo Terraform Provider"
summary: "This section explains how to deploy Cloud Native Qumulo (CNQ) on AWS by preparing your infrastructure, environment, and authentication; deploying and configuring your Qumulo cluster; mounting the Qumulo file system; and performing post-deployment actions such as adding and removing nodes."
permalink: /cloud-native-aws-administrator-guide/getting-started/terraform.html
redirect_from:
  - /aws-administrator-guide/getting-started/terraform.html
  - /aws-administrator-guide/getting-started/deploying-instance-terraform.html
sidebar: cloud_native_aws_administrator_guide_sidebar
---

For an overview of {{site.aws.cnqAWSshort}}, its prerequisites, and limits, see [How Cloud Native Qumulo Works](how-cloud-native-qumulo-works.html).

{{site.data.alerts.important}}
New {{site.cnqShort}} deployments use the Qumulo Terraform Provider.
<ul>
  <li>The Terraform Provider doesn't require downloading a Terraform bundle or staging an installer in an S3 bucket.</li>
  <li>Persistent storage and compute resources deploy in a single Terraform workspace and don't require configuring a cross-workspace remote state.</li>
  <li>Node addition and removal, soft capacity limit increases, and EC2 instance type changes deploy with one variable change and <code>terraform apply</code> command and don't require multi-stage sequences or a second Terraform workspace for cluster replacement.</li>
</ul>
{{site.data.alerts.end}}

## Prerequisites {#prerequisites}
This section explains the prerequisites to deploying {{site.aws.cnqAWSshort}}.

### Qumulo Core
* **Deployment Version:** This deployment requires Qumulo Core 7.9.2 (or higher), which includes the required Ubuntu kernel and software upgrades and fixes.

  {% include tip.html content="To deploy the latest release, leave the `cluster_version` variable empty." %}

* **Metrics:** To allow your Qumulo cluster to report metrics to Qumulo, your AWS VPC must have outbound Internet connectivity through a [NAT gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) or a firewall. Your cluster shares no file data during this process.

  {{site.data.alerts.important}}
  Connectivity to the following endpoints is required to successfully deploy a Qumulo cluster and form a quorum:
  <ul>
    <li><code>api.missionq.qumulo.com</code></li>
    <li><code>api.nexus.qumulo.com</code></li>
  </ul>
  {{site.data.alerts.end}}

### Qumulo Nexus {#qumulo-nexus}
* **Nexus API Token:** Release v7.9 (and higher) of the `Qumulo-terraform-aws` repository and version 1.4.25 (and higher) of the Qumulo Terraform Provider require a Qumulo Nexus API token from a Nexus user with the **Client View** role in the organization that your cluster joins. For more information, see [Creating a Qumulo Nexus API Token](/qumulo-nexus-configuration-guide/authorization/creating-nexus-api-tokens.html).

  {{site.data.alerts.important}}
  <ul>
    <li>To mark your cluster as decommissioned in Nexus when you delete the cluster, the token's user also requires the <strong>Admin</strong> or <strong>Cluster Management Admin</strong> role.</li>
    <li>To deploy <a href="#configuring-neuralprotect">NeuralProtect</a>, the token's user also requires the <strong>Threat Detection System Configurer</strong> role.</li>
  </ul>
  {{site.data.alerts.end}}

### AWS
* **VPC:** Configure your VPC to use the [S3 gateway VPC endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html), attached to the route table that serves your cluster subnet.

  {% include important.html content="It isn't possible to complete deployment without this configuration." %}

* **AWS Region:** Your Region must have a sufficient EC2 On-Demand vCPU quota for your node count and for a temporary Provisioner instance.

  {% include tip.html content="Because a quota shortage can look identical to a capacity shortage, we recommend checking your service quotas before beginning deployment." %}

### Tools and authentication
* Install the following tools:
  * Terraform 1.11 (or higher)
  * Git CLI
  * AWS CLI

* Authenticate to the AWS API

  {{site.data.alerts.important}}
  Unless you use the <code>AdministratorAccess</code> managed IAM policy for your user or role, your custom IAM role or user must include the following AWS services:
  <ul class="three-columns">
    <li><code>ec2:*</code></li>
    <li><code>elasticloadbalancing:*</code></li>
    <li><code>iam:*</code></li>
    <li><code>kms:*</code></li>
    <li><code>logs:*</code></li>
    <li><code>s3:*</code></li>
    <li><code>secretsmanager:*</code></li>
    <li><code>ssm:*</code></li>
    <li><code>sts:*</code></li>
  </ul>
  
  For role definitions and ready-to-use policy statements, see <a href="https://qumulo.github.io/terraform-provider-qumulo-cloud/aws-byo-iam/">AWS Bring Your Own IAM Roles</a> in the Qumulo Terraform Provider documentation.
  {{site.data.alerts.end}}

### Working with the Qumulo-terraform-aws Repository
{% include note.html content="Existing clusters that used the previous deployment provisioning remain operational. For information about migrating your cluster to the new Terraform deployment method, see the [Import Guide](https://qumulo.github.io/terraform-provider-qumulo-cloud/import-guide/) in the Qumulo Terraform Provider documentation. To manage these clusters with their original Terraform configurations, see [Deploying Cloud Native Qumulo on AWS with Legacy Terraform Configurations (Deprecated)](terraform-legacy.html)." %}

The [Qumulo-terraform-aws](https://github.com/Qumulo/Qumulo-terraform-aws) repository contains Terraform configurations that let you deploy the persistent storage and the compute cluster, with 1 or 3&ndash;24 nodes. These resources form the {{site.cnqShort}} cluster, which adheres to the [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) and has fully elastic compute and capacity.

This deployment uses the [Qumulo Terraform Provider](https://qumulo.github.io/terraform-provider-qumulo-cloud/), which greatly simplifies Terraform operations by ensuring that:
* Persistent storage and compute deploy together in a single Terraform workspace
* Node operations use a single variable and a single `terraform apply` command

### Working with the terraform apply Command
This section explains the most common scenarios that cause the `terraform apply` command to fail.

<table>
  <thead>
    <tr>
      <th>Symptom</th>
      <th>Potential Resolution</th>
    </tr>
</thead>
<tbody>
  <tr>
    <td>The command waits for a long time for EC2 capacity</td>
    <td>This is normal behavior. For more information, see <a href="#create-the-necessary-resources">Create the Necessary Resources</a>.</td>
  </tr>  
  <tr>
    <td>The command fails early in the process with an S3 access error</td>
    <td>
      The cluster subnet has no S3 gateway VPC endpoint. <a href="https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html">Add a VPC endpoint</a> and then associate it with the subnet's route table.
      {% include note.html content="It isn't possible to use a NAT gateway in this scenario." %}
    </td>
  </tr>
  <tr>
    <td>The command fails completely and removes the resources that it has created</td>
    <td>This is expected cleanup behavior. To resolve the issue, inspect <a href="#working-with-the-provisioner">the Provisioner's</a> logs, make any changes, and then run the <code>terraform apply</code> command again.</td>
  </tr>
</tbody>
</table>

{{site.data.alerts.tip}}
If the <code>terraform apply</code> command fails for a reason not listed in this section, {{ site.contactQumuloCare }} and include the following items with your request:
<ul>
  <li>AWS Region</li>
  <li>Terraform version</li>
  <li><code>Qumulo-terraform-aws</code> repository release version</li>
  <li>Any relevant CloudWatch logs</li>
</ul>
{{site.data.alerts.end}}

### Working with the Provisioner {#working-with-the-provisioner}
The Provisioner is a temporary EC2 instance (`m5.xlarge` by default) that configures your Qumulo cluster. The Terraform Provider launches it during cluster creation, scaling, and node replacement operations, and stops it when an operation completes.

To monitor the Provisioner's status, watch the Terraform operations in your terminal or inspect the Provisioner's entries in your CloudWatch Logs, for your deployment's AWS Region.

{% include tip.html content="The logs remain available after the Provisioner terminates. To find the log group, filter for your deployment's unique name or use the link in the Terraform command's output." %}


## Part 1: Deploying Your Qumulo Cluster {#deploy-your-qumulo-cluster}
This section explains how to prepare the required files, configure your deployment, and create the resources necessary for your Qumulo cluster.

### Step 1: Prepare the Required Files {#prepare-the-required-files}
During the following process, Terraform downloads the Qumulo Terraform Provider from Qumulo's registry. Later, the Terraform Provider installs Qumulo Core on your cluster's nodes.

1. Clone the `Qumulo-terraform-aws` repository, then check out the branch for a specific release.

1. To understand the deployment variables, review the `terraform.tfvars.example` and `README` files.

### Step 2: Configure the Deployment {#configure-the-deployment}
1. Edit the `backend.tf` file, add the name of an S3 bucket for the Terraform state, and specify the Region for the deployment. For example:

   ```
   terraform {
     backend "s3" {
       bucket               = "my-bucket-for-tf-state"
       key                  = "tf-state/cnq/terraform.tfstate"
       region               = "us-west-2"
       use_lockfile         = true
       workspace_key_prefix = "tf-state-workspace"
     }
   }
   ```

   {{site.data.alerts.important}}
   <ul>
     <li>We don't recommend making further changes to this part of the configuration.</li>
     <li>{{site.cnq.dontRecommendLocalState}}</li>
   </ul>
   {{site.data.alerts.end}}

1. Run the `terraform init` command.

   Terraform prepares the environment, downloads the Qumulo Terraform Provider from Qumulo's registry, verifies its GPG-signed checksums, and displays the message `Terraform has been successfully initialized!`

   {{site.data.alerts.note}}
   <ul>
     <li>The <code>terraform init</code> command reports that the Qumulo Terraform Provider is self-signed. This is expected for instances of the Terraform Provider which are hosted outside <code>registry.terraform.io</code> and isn't a security issue; Terraform still performs full signature and checksum verification. For more information, see <a target="_blank" href="https://qumulo.github.io/terraform-provider-qumulo-cloud/installation-trust/">Installation and Trust</a> in the Qumulo Terraform Provider documentation.</li>
     <li>If the <code>terraform init</code> command can't reach the Terraform Provider's registry, allow outbound HTTPS to <code>qumulo-terraform-registry.s3.us-east-1.amazonaws.com</code>.</li>
   </ul>
   {{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and specify the following required values for your deployment:

   * **Basic Details:** `deployment_name`, `ec2_key_pair`, and the `region` for your cluster

   * **Networking:** `vpc_id` and `subnet_ids`

      * **Single-AZ (Availability Zone) Deployment:** Specify 1 private subnet

      * **Multi-AZ Deployment:** Specify 3 (or more) subnets, one for each AZ.

        {% include note.html content="Because 2 AZs can't form a majority quorum, it isn't possible to deploy across 2 AZs." %}

   * **Cluster Configuration:** `instance_type` and `node_count` (1, or 3&ndash;24). See [Recommended EC2 Instance Types](#recommended-ec2-instance-types).

     {{site.data.alerts.note}}
     <ul>
       <li>A 4-node cluster can support only a single-AZ deployment.</li>
       <li>Because a 2-node cluster is unsupported and a 4-node cluster is single-AZ only, a multi-AZ deployment requires 3 nodes, or 5 or more nodes.</li>
     </ul>
     {{site.data.alerts.end}}

   * **Soft Capacity Limit:** If you don't use the default limit, specify `soft_capacity_limit_tb` to set the initial capacity limit of your Qumulo cluster (in TB).

     {% include note.html content="It is possible to increase this limit at any time, but not to decrease it." %}

   * **Cluster / Active Directory Name:** `cluster_name`

   * **Qumulo Core Version:** `cluster_version`

     * **Specific Release:** Specify `7.9.2.1` (or higher)
       
     * **Latest Release:** Don't enter a value

1. Specify the administrator password for the `admin_pwd_or_secrets_arn` variable. This variable accepts a plain-text value or an AWS Secrets Manager ARN. For more information, see [Storing Credentials in AWS Secrets Manager](#storing-credentials-aws-secrets-manager).

   {% capture sensPass %}The system treats the administrator password as sensitive: It never writes it to Terraform states and reads it anew for every Terraform run.{% endcapture %}
   {{site.data.alerts.important}}
   <ul>
     <li>{{ sensPass }}</li>
     <li>We strongly recommend passing a <a href="https://docs.aws.amazon.com/secretsmanager/latest/userguide/create_secret.html">Secrets Manager ARN</a> by rotating the secret in your store and allowing the next Terraform run to pick it up. Because secret handling functionality is located outside the Terraform Provider, you can also source the password from a HashiCorp Vault or another pipeline-integrated secrets store.</li>
   </ul>
   {{site.data.alerts.end}}

1. Specify the [Nexus API token](#qumulo-nexus) for the `nexus_api_token_or_secrets_arn` variable. This variable accepts a plain-text value or an AWS Secrets Manager ARN. For more information, see [Storing Credentials in AWS Secrets Manager](#storing-credentials-aws-secrets-manager).

1. (Optional) To deploy NeuralProtect or NeuralSearch together with your cluster, configure the variables that [Configuring NeuralProtect](#configuring-neuralprotect) and [Configuring NeuralSearch](#configuring-neuralsearch) describe.

#### Recommended EC2 Instance Types {#recommended-ec2-instance-types}
{% capture fullList %}<a target="_blank" href="https://qumulo.github.io/terraform-provider-qumulo-cloud/aws-basic/">full list of supported instance families and sizes</a>{% endcapture %}
The following table lists recommended _EC2 instance types_ (combinations of _EC2 instance families_ and _EC2 instance sizes_, such as `i7i.2xlarge`) that the Qumulo Terraform Provider accepts. For more information, see the {{ fullList }} in the Qumulo Terraform Provider documentation.

{{site.data.alerts.important}}
<ul>
  <li>Any <em>EC2 instance type</em> outside of the {{ fullList }} causes plan validation to fail.</li>
  <li>Although the Terraform Provider accepts instance sizes lower than <code>2xlarge</code>, we don't recommend using these instance sizes in production.</li>
  <li>Changing the <code>instance_type</code> after deployment replaces the cluster's nodes within the existing deployment. For more information, see <a href="#changing-the-ec2-instance-type">Changing the EC2 Instance Type of a CNQ on AWS Cluster</a>.</li>
</ul>
{{site.data.alerts.end}}

<table>
  <thead>
    <tr>
      <th>EC2 Instance Category</th>
      <th>EC2 Instance Family</th>
      <th>EC2 Instance Sizes</th>
      <th>Availability Considerations</th>      
      <th>Performance and Deployment Considerations</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="5">Storage Optimized</td>
      <td><code>i3en</code></td>
      <td>
        From <code>2xlarge</code><br>
        to <code>24xlarge</code>
      </td>
      <td>Use only when all other instance families are unavailable</td>
      <td>Works best on older CPUs and with lower-performing EBS</td>
    </tr>    
    <tr>
      <td><code>i4i</code></td>
      <td>
        From <code>2xlarge</code><br>
        to <code>32xlarge</code>
      </td>
      <td>
        <ul>
          <li>Use when the <code>i7i</code> instance family isn't available</li>          
          <li>Broadly available across many AWS Regions</li>       
        </ul>
      </td>
      <td>Provides a good balance of performance and price</td>      
    </tr>    
    <tr>
      <td><code>i7i</code></td>
      <td>
        From <code>2xlarge</code><br>
        to <code>24xlarge</code>
      </td>
      <td>Regional availability is currently expanding</td>
      <td>
        <ul>
          <li>Provides the best balance of performance and price</li>
          <li>The newest storage-optimized EC2 instance family</li>          
        </ul>
        {% include tip.html content="We recommend this instance family for typical deployments." %}        
      </td>
    </tr>
    <tr>
      <td><code>i7ie</code></td>
      <td>
        From <code>2xlarge</code><br>
        to <code>24xlarge</code>
      </td>
      <td>Available in fewer AWS Regions than the <code>i7i</code> instance family</td>
      <td>Provides the highest performance for each node at a higher price</td>
    </tr>
    <tr>
      <td><code>m6idn</code></td>
      <td>
        From <code>2xlarge</code><br>
        to <code>16xlarge</code>
      </td>
      <td>Use when the <code>i4i</code> and <code>i7i</code> instance families are unavailable</td>
      <td>Works best with small-capacity clusters that require high throughput</td>
    </tr>    
    <tr>
      <td>General Purpose</td>
      <td>
        <ul>
          <li><code>m6i</code></li>
          <li><code>m7i</code></li>
        </ul>
      </td>
      <td>
        From <code>xlarge</code><br>
        to <code>16xlarge</code>
      </td>
      <td>Use only in AWS Local Zones and other locations that don't offer storage-optimized instance categories</td>
      <td>
        Provides reduced performance and adds EBS costs
        {% include important.html content="Because this instance family has no local NVMe drives, the Qumulo Terraform Provider must build the read cache on <code>gp3</code> EBS volumes, which requires Qumulo Core 7.4.3 (or higher)." %}
      </td>
    </tr>    
  </tbody>
</table>

#### Storing Credentials in AWS Secrets Manager {#storing-credentials-aws-secrets-manager}
The `admin_pwd_or_secrets_arn` and `nexus_api_token_or_secrets_arn` variables accept the ARN of an AWS Secrets Manager secret. Store each credential in its own secret, as a key/value pair that uses the key in the following table.

{% include important.html content="Use the exact key names. If a secret's JSON value doesn't contain the expected key, the `Qumulo-terraform-aws` repository uses the entire secret string as the credential." %}

<table>
  <thead>
    <tr>
      <th>Variable</th>
      <th>Secret Key</th>
      <th>Secret Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>admin_pwd_or_secrets_arn</code></td>
      <td><code>password</code></td>
      <td>The administrator password for your Qumulo cluster</td>
    </tr>
    <tr>
      <td><code>nexus_api_token_or_secrets_arn</code></td>
      <td><code>token</code></td>
      <td>Your <a href="#qumulo-nexus">Nexus API token</a></td>
    </tr>
  </tbody>
</table>

To create the secrets by using the AWS CLI, run the `aws secretsmanager create-secret` command for each credential. For example:

```bash
aws secretsmanager create-secret \
  --name my-deployment/admin-password \
  --secret-string '{"password":"<my-admin-password>"}'
```

```bash
aws secretsmanager create-secret \
  --name my-deployment/nexus-api-token \
  --secret-string '{"token":"<my-nexus-api-token>"}'
```

The output of each command includes the secret's `ARN`. Specify each ARN for the corresponding variable in the `terraform.tfvars` file. For example:

```
admin_pwd_or_secrets_arn       = "arn:aws:secretsmanager:us-west-2:<aws-account-id>:secret:my-deployment/admin-password-<suffix>"
nexus_api_token_or_secrets_arn = "arn:aws:secretsmanager:us-west-2:<aws-account-id>:secret:my-deployment/nexus-api-token-<suffix>"
```

#### Configuring NeuralProtect {#configuring-neuralprotect}
NeuralProtect detects ransomware and other threats in near real time. The `Qumulo-terraform-aws` repository can deploy the NeuralProtect appliance as a single EC2 instance in your cluster's VPC and first subnet. You configure and monitor NeuralProtect in Qumulo Nexus. For more information, see [NeuralProtect in Qumulo Nexus](/qumulo-nexus-configuration-guide/neuralprotect/neuralprotect-in-qumulo-nexus.html).

{{site.data.alerts.important}}
<ul>
  <li>Additional charges apply for NeuralProtect.</li>
  <li>Because Terraform creates a role-based access control (RBAC) role on your Qumulo cluster for NeuralProtect, the machine that runs Terraform must be able to connect to your cluster. If the machine can reach only the AWS APIs, the NeuralProtect deployment fails.</li>
  <li>The user of your <a href="#qumulo-nexus">Nexus API token</a> requires the <strong>Threat Detection System Configurer</strong> role, in addition to the <strong>Client View</strong> role.</li>
  <li>The appliance requires outbound HTTPS connectivity to the Qumulo Nexus API and to the AWS APIs. At first boot, the appliance downloads and installs its software.</li>
</ul>
{{site.data.alerts.end}}

To deploy NeuralProtect, edit the `terraform.tfvars` file and specify the following values:

* **Deployment:** Set `np_provision` to `true`.

* **Instance Type:** Specify the EC2 instance type for the NeuralProtect appliance in `np_instance_type`, for example `m8a.4xlarge`.

* **Deletion Protection:** To enable EC2 termination protection for the appliance, set `np_deletion_protection` to `true`.

  {% include note.html content="To delete a protected appliance, set `np_deletion_protection` to `false` and run the `terraform apply` command before you run the `terraform destroy` command." %}

After deployment, to view the NeuralProtect dashboard, log in to Qumulo Nexus, select your cluster, and then click the **Threat Detection** tab.

#### Configuring NeuralSearch {#configuring-neuralsearch}
NeuralSearch indexes the files on your Qumulo cluster and provides a Web UI for searching them. The `Qumulo-terraform-aws` repository can deploy the NeuralSearch appliance as a single EC2 instance in your cluster's VPC and first subnet.

{{site.data.alerts.important}}
<ul>
  <li>At first boot, the appliance subnet requires outbound HTTPS connectivity (for example, through a NAT gateway) to the following endpoints. If any endpoint is unreachable, the <code>terraform apply</code> command waits until the <code>provider_timeout_minutes</code> value elapses.
    <ul>
      <li><code>qumulo-neuralsearch.s3.us-west-2.amazonaws.com</code></li>
      <li><code>get.docker.com</code></li>
      <li><code>download.docker.com</code></li>
      <li><code>public.ecr.aws</code></li>
      <li>Ubuntu package mirrors</li>
      <li><code>ssm.&lt;region&gt;.amazonaws.com</code> (or an AWS Systems Manager interface VPC endpoint)</li>
    </ul>
  </li>
  <li>The appliance must be able to reach your cluster on TCP port 8000 and over NFS. The default <code>allow_cidrs</code> configuration permits this traffic because it always includes your VPC CIDR. If you use your own cluster security group (<code>cluster_security_group_id</code>), you must add these rules yourself.</li>
  <li>The appliance uses a 1 TiB <code>gp3</code> OS disk provisioned at 80,000 IOPS and 2,000 MiB/s. AWS bills IOPS and throughput above the <code>gp3</code> baseline.</li>
  <li>It isn't possible to import a NeuralSearch appliance by using the <code>terraform import</code> command.</li>
</ul>
{{site.data.alerts.end}}

{% include note.html content="NeuralSearch follows the `deletion_protection` variable for your cluster because NeuralSearch stores its index on your Qumulo cluster." %}

To deploy NeuralSearch, edit the `terraform.tfvars` file and specify the following values:

* **Deployment:** Set `ns_provision` to `true`.

* **Instance Type:** Specify the EC2 instance type for the NeuralSearch appliance in `ns_instance_type`. If you don't specify a value, the Qumulo Terraform Provider uses `m6a.4xlarge`.

* **Web UI Access:** Specify the CIDR blocks that can reach the NeuralSearch Web UI on TCP port 443 in `ns_allow_cidrs`. If you don't specify a value, only your cluster's VPC CIDR can reach the Web UI. To reach the Web UI from outside the VPC, add your peered VPC, VPN, or AWS Direct Connect ranges.

After deployment, take the following steps to access NeuralSearch:

1. In a browser, open the URL from the `neuralsearch_ui_url` Terraform output.

   {% include note.html content="The appliance uses a self-signed certificate. Your browser displays a certificate warning." %}

1. Enter the address of your cluster:

   * **Single-AZ Deployment:** A floating IP address or your cluster's DNS name

   * **Multi-AZ Deployment:** The DNS name of the Network Load Balancer (NLB)

1. Sign in by using a Qumulo cluster account with the Administrators or Observers role.


### Step 3: Create the Necessary Resources {#create-the-necessary-resources}
{{site.data.alerts.important}}
<ul>
  <li>If EC2 capacity is unavailable in your Availability Zones, the Qumulo Terraform Provider continues retrying the operation in the Availability Zones that you configured until capacity becomes available.</li>
  <li>The Terraform Provider doesn't move your deployment to different Availability Zones or Region.</li>
  <li>To relocate your deployment by replacing the cluster, change either the <code>subnet_ids</code> or <code>region</code> variable and re-run the <code>terraform apply</code> command.</li>
  <li>Alternatively, you can deploy your cluster in multiple AZs, or increase the resource creation timeout.</li>
</ul>
{{site.data.alerts.end}}

1. To authenticate to your AWS account, use the `aws` CLI.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

   Terraform creates resources according to the execution plan and displays:

   * The names of the created S3 buckets

   * Your deployment's unique name

   * The floating IP addresses for your Qumulo cluster (single-AZ deployments)

   * The primary (static) IP addresses

   * The Qumulo Core Web UI endpoint

   {% capture backSlashes %}The four backslashes (`\\\\`) in the `smb` endpoint in the following example are intentional because Terraform escapes backslashes when it prints string values; a doubled backslash in the output represents a single backslash. The path that clients use in this example is `\\{{site.exampleIP1}}\<SMB Share Name>`{% endcapture %}
   {% include note.html content=backSlashes %}
   
   ```
   cluster_soft_capacity_limit_tb = 500
   cluster_uuid = "{{site.exampleUUID41}}"
   deployment_unique_name = "{{site.cnq.deploymentUniqueNameExampleAWS}}"
   endpoint_ips = tolist([
     "{{site.exampleIP1}}",
     "{{site.exampleIP2}}",
     "{{site.exampleIP3}}",
   ])
   endpoints = {
     "api" = "https://{{site.exampleIP1}}:8000"
     "nfs" = "{{site.exampleIP1}}:/<NFS Export Name>"
     "smb" = "\\\\{{site.exampleIP1}}\\<SMB Share Name>"
     "web_ui" = "https://{{site.exampleIP1}}"
   }
   primary_ips = tolist([
     "{{site.exampleIP5}}",
     "{{site.exampleIP6}}",
     "{{site.exampleIP7}}",
   ])
   provisioner_log = "https://us-west-2.console.aws.amazon.com/cloudwatch/..."
   ```


## Part 2: Mounting the Qumulo File System {#mounting-the-qumulo-file-system}
1. To log in to your cluster's Web UI, use the endpoint from the Terraform output and the username and password that you have configured.

   {{site.data.alerts.important}}
   <ul>
     <li>{{ sensPass }}</li>
     <li>If you change the administrator password by using the Qumulo Core Web UI, Qumulo REST API, or <code>qq</code> CLI after deployment, although Terraform configuration remains unaffected, we recommend keeping your secrets store up to date with your cluster's settings, so that future modifications made with Terraform use the correct value.</li>
   </ul>
   {{site.data.alerts.end}}

   You can use the Qumulo Core Web UI to create and manage the following:
   * [NFS exports](../nfs/creating-nfs-export.html)
   * [SMB shares](../smb/creating-smb-share.html)
   * [Snapshots](../snapshots/managing-snapshots.html)
   * [Continuous replication relationships](../replicating-data/creating-managing-continuous-replication-relationship.html)
   
   You can also [join your cluster to Active Directory](../authentication-qumulo-core/configuring-ad.html) and [configure LDAP](../authentication-qumulo-core/configuring-ldap.html).

1. Mount your Qumulo file system by using NFS or SMB and your cluster's DNS name or an IP address from the Terraform output.

   
## Part 3: Performing Post-Deployment Actions {#part-3-perform-post-deployment-actions}
This section describes the common actions you can perform on a {{site.cnqShort}} cluster after deploying it.

{{site.data.alerts.important}}
<ul>
  <li>After you create your Qumulo cluster, the deployed version (and the <code>cluster_version</code> variable) becomes immutable in the Terraform configuration. It isn't possible to upgrade Qumulo Core by changing this variable or by performing a Terraform operation.</li>
  <li>To upgrade Qumulo Core, use the Qumulo Core Web UI or the <code>qq</code> CLI. For more information, see <a href="../upgrading-qumulo-core/performing-upgrades.html">Performing Upgrades</a>.</li>
  <li>For all node addition and EC2 instance type change operations, the Qumulo Terraform Provider deploys the same Qumulo Core version as the one that your cluster is currently running.</li>
  <li>If you upgrade Qumulo Core outside of Terraform, don't change the <code>cluster_version</code> variable. Changing it to match the upgraded version causes the next <code>terraform apply</code> command to fail.</li>  
</ul>
{{site.data.alerts.end}}

### Adding Nodes to an Existing CNQ on AWS Cluster {#adding-node-to-existing-cluster}
1. Edit the `terraform.tfvars` file and set `node_count` to a higher value.

1. {{site.cnq.runTFapply}}

1. Review the Terraform execution plan, confirm that it shows an in-place update, and then enter `yes`.

Terraform adds the nodes to your cluster and displays the additional primary (static) IP addresses.

### Removing Nodes from an Existing CNQ on AWS Cluster {#removing-node-from-existing-cluster}
Removing nodes is a single Terraform operation. The Qumulo Terraform Provider handles the separate quorum removal and resource cleanup steps.

{{site.data.alerts.important}}
<ul>
  <li>It isn't possible to choose which specific nodes the Terraform Provider removes from a cluster. To retire a specific node, you must replace the entire cluster.</li>
  <li>Lowering the value of the <code>node_count</code> variable removes the highest-numbered nodes. For example, to reduce a 4-node cluster to 3-node cluster, the Terraform Provider removes node <code>4</code>. In this scenario, it isn't possible to remove node 2 and keep node 4.</li>
</ul>
{{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and set `node_count` to a lower value.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

Terraform removes the highest-numbered nodes from your cluster.

### Increasing the Soft Capacity Limit for an Existing CNQ on AWS Cluster {#increasing-soft-capacity-limit-existing-cluster}
{{site.data.alerts.important}}
<ul>
  <li>A single operation can increase the soft capacity limit by any amount under 5,000 TB.</li>
  <li>To increase the soft capacity limit by 5,000 TB or more, apply the increase in incremental steps.</li>
  <li>The maximum soft capacity limit is 50,000 TB.</li>
  <li>It isn't possible to decrease the soft capacity limit.</li>
</ul>
{{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and set `soft_capacity_limit_tb` to a higher value.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

{{site.cnq.tfCreatesNewBuckets}}, updates the IAM roles and S3 bucket policies, and increases the soft capacity limit.

### Changing the EC2 Instance Type of a CNQ on AWS Cluster {#changing-the-ec2-instance-type}
The Qumulo Terraform Provider performs the replacement natively within the existing deployment.

{% include important.html content="Changing the EC2 instance type creates new instances of the specified type, joins them to the cluster quorum, then removes the existing instances." %}

1. Edit the `terraform.tfvars` file and specify the new `instance_type`.

1. {{site.cnq.runTFapply}}

1. Review the Terraform execution plan, and then enter `yes`.

### Deleting an Existing CNQ on AWS Cluster {#deleting-existing-cluster}
{{site.data.alerts.caution}}
<ul>
  <li>When you no longer need your cluster, you must back up all important data on the cluster safely before deleting the cluster. Deleting the cluster deletes its compute and cache resources and its persistent storage.</li>
  <li>The system won't run the <code>terraform destroy</code> command unless you disable deletion protection for your cluster, Network Load Balancer (if present), and NeuralProtect appliance (if present) and then apply this change.</li>
</ul>
{{site.data.alerts.end}}

1. After you back up your data safely, edit your `terraform.tfvars` file and set the `deletion_protection` variable to `false`.

1. If your deployment has a Network Load Balancer (NLB), set the `nlb_deletion_protection` variable to `false`.

   {% include note.html content="NLB configuration is present for every multi-AZ deployment and for single-AZ deployments with the `nlb_provision` variable set to `true`." %}

1. If your deployment includes a [NeuralProtect](#configuring-neuralprotect) appliance, set the `np_deletion_protection` variable to `false`.

1. Run the `terraform apply` command, review the Terraform execution plan, and then enter `yes`.

1. {{site.cnq.runTFdestroy}}

1. {{site.cnq.reviewExecPlan}}

   Terraform deletes all of your cluster's resources, including the persistent storage, and displays the `Destroy complete!` message with a count of destroyed resources.
