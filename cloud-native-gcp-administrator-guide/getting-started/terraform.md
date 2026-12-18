---
title: "Deploying Cloud Native Qumulo on GCP with the Qumulo Terraform Provider"
summary: "This section explains how to deploy Cloud Native Qumulo (CNQ) on GCP by preparing your infrastructure, environment, and authentication; deploying and configuring your Qumulo cluster; mounting the Qumulo file system; and performing post-deployment actions such as adding and removing nodes."
permalink: /cloud-native-gcp-administrator-guide/getting-started/terraform.html
sidebar: cloud_native_gcp_administrator_guide_sidebar
---

For an overview of {{site.gcp.cnqGCPshort}}, its prerequisites, and limits, see [How Cloud Native Qumulo Works](how-cloud-native-qumulo-works.html).

{{site.data.alerts.important}}
New {{site.cnqShort}} deployments use the Qumulo Terraform Provider.
<ul>
  <li>The Terraform Provider doesn't require downloading a Terraform bundle or staging an installer in a GCS bucket.</li>
  <li>Persistent storage and compute resources deploy in a single Terraform workspace and don't require configuring a cross-workspace remote state.</li>
  <li>Node addition and removal, soft capacity limit increases, and machine type changes deploy with one variable change and <code>terraform apply</code> command and don't require multi-stage sequences or a second Terraform workspace for cluster replacement.</li>
</ul>
{{site.data.alerts.end}}

## Prerequisites {#prerequisites}
This section explains the prerequisites to deploying {{site.gcp.cnqGCPshort}}.

### Qumulo Core
* **Deployment Version:** This deployment requires Qumulo Core 7.11.0 (or higher).

  {% include tip.html content="To deploy the latest release, leave the `cluster_version` variable empty." %}

* **Metrics:** To allow your Qumulo cluster to report metrics to Qumulo, your VPC must have outbound Internet connectivity through a [Cloud NAT gateway](https://cloud.google.com/nat/docs/overview). Your cluster shares no file data during this process. Because cluster nodes have no external IP addresses, they also use this route to download operating system packages.

  {{site.data.alerts.important}}
  Connectivity to the following endpoints is required to successfully deploy a Qumulo cluster and form a quorum:
  <ul>
    <li><code>api.missionq.qumulo.com</code></li>
    <li><code>api.nexus.qumulo.com</code></li>
  </ul>
  {{site.data.alerts.end}}

### Qumulo Nexus {#qumulo-nexus}
* **Nexus API Token:** Release v3.0 (and higher) of the `qumulo-terraform-gcp` repository requires a Qumulo Nexus API token from a Nexus user with the **Client View** role in the organization that your cluster joins. For more information, see [Creating a Qumulo Nexus API Token](/qumulo-nexus-configuration-guide/authorization/creating-nexus-api-tokens.html).

  {{site.data.alerts.important}}
  <ul>
    <li>To mark your cluster as decommissioned in Nexus when you delete the cluster, the token's user also requires the <strong>Admin</strong> or <strong>Cluster Management Admin</strong> role.</li>
    <li>To deploy <a href="#configuring-neuralprotect">NeuralProtect</a>, the token's user also requires the <strong>Threat Detection System Configurer</strong> role.</li>
    <li>The machine that runs Terraform must be able to reach <code>api.nexus.qumulo.com</code> on TCP port 443.</li>
  </ul>
  {{site.data.alerts.end}}

### GCP
* **Project:** Enable billing and the following APIs for your Google Cloud project.

  <ul class="two-columns">
    <li><code>compute.googleapis.com</code></li>
    <li><code>firestore.googleapis.com</code></li>
    <li><code>iam.googleapis.com</code></li>
    <li><code>secretmanager.googleapis.com</code></li>
    <li><code>storage.googleapis.com</code></li>
    <li><code>cloudkms.googleapis.com</code>: Required only if you use customer-managed encryption keys (CMEKs)</li>
  </ul>

  To enable the APIs, run the `gcloud services enable` command. For example:

  ```bash
  gcloud services enable compute.googleapis.com firestore.googleapis.com \
    iam.googleapis.com secretmanager.googleapis.com storage.googleapis.com \
    --project=<my-project-id>
  ```

* **Subnetwork:** You must have an existing subnetwork in your cluster's region, with [Private Google Access](https://cloud.google.com/vpc/docs/configure-private-google-access) enabled. The subnetwork can be in your cluster's own project or in a Shared VPC host project.

  {{site.data.alerts.important}}
  <ul>
    <li>It isn't possible to complete deployment without Private Google Access. The <code>qumulo-terraform-gcp</code> repository checks this configuration for every Terraform operation.</li>
    <li>A subnetwork from a Shared VPC host project has additional prerequisites. For more information, see <a href="#shared-vpc">Using a Shared VPC Subnetwork</a>.</li>
  </ul>
  {{site.data.alerts.end}}

  To enable Private Google Access, run the `gcloud compute networks subnets update` command. For example:

  ```bash
  gcloud compute networks subnets update <my-subnetwork-name> \
    --region=<my-region> \
    --enable-private-ip-google-access
  ```

* **Region:** Your region must have a sufficient Compute Engine quota for the machine family of your nodes and for a temporary Provisioner VM.

  {% include tip.html content="Because a quota shortage can look identical to a capacity shortage, we recommend checking your [quotas](https://cloud.google.com/compute/resource-usage) before beginning deployment." %}

#### Using a Shared VPC Subnetwork {#shared-vpc}
Release v3.0 (and higher) of the `qumulo-terraform-gcp` repository can deploy your cluster into a subnetwork of a Shared VPC host project. Your cluster's resources remain in your cluster's own project (the service project).

{{site.data.alerts.important}}
<ul>
  <li>The Qumulo Terraform Provider doesn't create firewall rules for a Shared VPC deployment. The firewall rules must exist in the host project before your cluster's nodes start. Otherwise, cluster creation fails.</li>
  <li>It isn't possible to deploy <a href="#configuring-neuralprotect">NeuralProtect</a> or <a href="#configuring-neuralsearch">NeuralSearch</a> for a cluster on a Shared VPC subnetwork.</li>
</ul>
{{site.data.alerts.end}}

Before you begin deployment, ensure that your environment meets the following prerequisites:

* **Service Project:** Shared VPC is enabled on the host project, and your cluster's project is attached to the host project as a service project.

* **Service Account:** Create the service account for your cluster's nodes before deployment and specify it for the `service_account_email` variable.

* **IAM Roles:** Grant the `roles/compute.networkUser` role on the subnetwork to the principal that runs Terraform and to the service account for your cluster's nodes.

* **Firewall Rules:** In the host project, create the firewall rules for your cluster. For the list of rules, see [GCP Project Prerequisites](https://qumulo.github.io/terraform-provider-qumulo-cloud/gcp-project-prerequisites/) in the Qumulo Terraform Provider documentation.

* **Connectivity:** Private Google Access is enabled on the host project's subnetwork, and the host project provides outbound Internet connectivity, for example through a Cloud NAT gateway.

* **IP Addresses:** The primary range of the subnetwork has enough available addresses for your cluster's nodes and floating IP addresses.

### Tools and authentication
* Install the following tools:
  * Terraform 1.11 (or higher)
  * Git CLI
  * gcloud CLI

* Authenticate to the GCP API by using Application Default Credentials, for example by running the `gcloud auth application-default login` command.

  {{site.data.alerts.important}}
  The principal that runs Terraform requires the following IAM roles:
  <ul>
    <li><code>roles/compute.admin</code> on the project</li>
    <li><code>roles/datastore.owner</code> on the project</li>
    <li><code>roles/resourcemanager.projectIamAdmin</code> on the project</li>
    <li><code>roles/secretmanager.admin</code> on the project</li>
    <li><code>roles/storage.admin</code> on the project</li>
    <li><code>roles/compute.networkUser</code> on the subnetwork: Required only if you use a <a href="#shared-vpc">Shared VPC subnetwork</a></li>
    <li><code>roles/iam.serviceAccountAdmin</code> on the project: Required only if you don't specify the <code>service_account_email</code> variable</li>
    <li><code>roles/cloudkms.cryptoKeyEncrypterDecrypter</code> on the KMS key: Required only if you specify the <code>kms_key_name</code> variable</li>
    <li><code>roles/compute.imageUser</code> on the image or its project: Required only if you specify a node or Provisioner image from a different project</li>
  </ul>

  For the full checklist and the roles of the node service account, see <a href="https://qumulo.github.io/terraform-provider-qumulo-cloud/gcp-project-prerequisites/">GCP Project Prerequisites</a> in the Qumulo Terraform Provider documentation.
  {{site.data.alerts.end}}

### Working with the qumulo-terraform-gcp Repository
{% include note.html content="Existing clusters that used the previous deployment provisioning remain operational. For information about migrating your cluster to the new Terraform deployment method, see [Adopt a Cluster Built by the Legacy CNQ Modules](https://qumulo.github.io/terraform-provider-qumulo-cloud/adopt-legacy-cnq-cluster/) in the Qumulo Terraform Provider documentation. To manage these clusters with their original Terraform configurations, see [Deploying Cloud Native Qumulo on GCP with Legacy Terraform Configurations (Deprecated)](terraform-legacy.html)." %}

The [qumulo-terraform-gcp](https://github.com/Qumulo/qumulo-terraform-gcp) repository contains Terraform configurations that let you deploy the persistent storage and the compute cluster, with 1 or 3&ndash;24 nodes. These resources form the {{site.cnqShort}} cluster, which has fully elastic compute and capacity.

This deployment uses the [Qumulo Terraform Provider](https://qumulo.github.io/terraform-provider-qumulo-cloud/), which greatly simplifies Terraform operations by ensuring that:
* Persistent storage and compute deploy together in a single Terraform workspace
* Node operations use a single variable and a single `terraform apply` command

For the full list of arguments, see the [qumulo_filesystem_gcp resource reference](https://qumulo.github.io/terraform-provider-qumulo-cloud/resources/qumulo_filesystem_gcp/) in the Qumulo Terraform Provider documentation.

### Working with the terraform apply Command
This section explains the most common scenarios that cause the `terraform plan` and `terraform apply` commands to fail.

{% include note.html content="Every Terraform execution plan for this repository shows that the `null_resource.private_google_access_is_false` resource must be replaced, and counts this replacement as `1 to add` and `1 to destroy`. This is expected behavior: The resource contains no infrastructure. The repository uses it to check Private Google Access on your subnetwork for every Terraform operation." %}

<table>
  <thead>
    <tr>
      <th>Symptom</th>
      <th>Potential Resolution</th>
    </tr>
</thead>
<tbody>
  <tr>
    <td>The plan fails with the <code>Private Google Access is required</code> error</td>
    <td>Your subnetwork doesn't have Private Google Access enabled. Enable it as the <a href="#prerequisites">Prerequisites</a> describe and then run the command again.</td>
  </tr>
  <tr>
    <td>The plan fails with the <code>Attempt to get attribute from null value</code> or <code>Missing map element</code> error for the <code>node_hooks_files</code> or <code>provisioner_hooks_files</code> variable</td>
    <td>The <code>terraform.tfvars</code> file must contain both variables, each with the <code>pre_run_file</code>, <code>post_run_file</code>, and <code>override_file</code> keys. If you don't use hooks, leave all three keys set to <code>null</code>, as in the <code>terraform.tfvars</code> file in the repository.</td>
  </tr>
  <tr>
    <td>The plan fails with the <code>Requested capacity exceeds instance capacity</code> error</td>
    <td>Lower the <code>soft_capacity_limit_tb</code> value, add nodes, or specify a larger machine type. For more information, see <a href="#supported-machine-types">Supported Machine Types</a>.</td>
  </tr>
  <tr>
    <td>The plan fails with the <code>Invalid node_count for multi-zone deployment</code> error</td>
    <td>For a multi-zone deployment, set <code>node_count</code> to <code>3</code>, or to <code>5</code> or more. Alternatively, deploy your cluster in a single zone.</td>
  </tr>
  <tr>
    <td>The command fails early in the process with an error that states that a service isn't enabled</td>
    <td>Enable the APIs that the <a href="#prerequisites">Prerequisites</a> list and then run the command again.</td>
  </tr>
  <tr>
    <td>The command fails with a permission error while it creates the service account for your cluster</td>
    <td>Grant the <code>roles/iam.serviceAccountAdmin</code> role to the principal that runs Terraform, or specify an existing service account for the <code>service_account_email</code> variable.</td>
  </tr>
</tbody>
</table>

{{site.data.alerts.tip}}
If the <code>terraform apply</code> command fails for a reason not listed in this section, {{ site.contactQumuloCare }} and include the following items with your request:
<ul>
  <li>Your deployment's unique name</li>
  <li>GCP project and region</li>
  <li>Terraform version</li>
  <li><code>qumulo-terraform-gcp</code> repository release version</li>
  <li>Any relevant Cloud Logging entries</li>
</ul>
{{site.data.alerts.end}}

### Working with the Provisioner {#how-the-provisioner-works}
The Provisioner is a temporary GCE VM (`e2-standard-4` by default) that configures your Qumulo cluster. The Terraform Provider launches it during cluster creation, scaling, and node replacement operations.

To monitor the Provisioner's status, watch the Terraform operations in your terminal or inspect the Provisioner's entries in Cloud Logging, for your deployment's project.

#### Viewing the Provisioner Log {#monitor-provisioner-status}
The `provisioner_log` output of the `terraform apply` command is a link to a Cloud Logging query for your deployment's Provisioner.

{% include tip.html content="To find your deployment's unique name, run the `terraform output deployment_unique_name` command." %}

1. Run the `terraform output provisioner_log` command and open the link, or log in to the GCP Console and click **Logging &gt; Logs Explorer**.

1. If the Logs Explorer doesn't show the query, enter the following query and specify your deployment's unique name.

   ```
   SEARCH("`<deployment_unique_name>-provisioner`")
   ```

1. Click **Run query**.


## Part 1: Deploying Your Qumulo Cluster {#deploy-your-qumulo-cluster}
This section explains how to prepare the required files, configure your deployment, and create the resources necessary for your Qumulo cluster.

### Step 1: Prepare the Required Files {#prepare-the-required-files}
During the following process, Terraform downloads the Qumulo Terraform Provider from Qumulo's registry. Later, the Terraform Provider installs Qumulo Core on your cluster's nodes.

1. Clone the `qumulo-terraform-gcp` repository, then check out the tag for a specific release.

   ```bash
   git clone https://github.com/Qumulo/qumulo-terraform-gcp.git
   cd qumulo-terraform-gcp
   ```

1. To understand the deployment variables, review the `terraform.tfvars` and `README` files.

### Step 2: Configure the Deployment {#configure-the-deployment}
1. Create a GCS bucket for the Terraform state and enable Object Versioning for the bucket. For example:

   ```bash
   gcloud storage buckets create gs://my-bucket-for-state \
     --project=<my-project-id> \
     --location=us-west1 \
     --uniform-bucket-level-access
   ```

   ```bash
   gcloud storage buckets update gs://my-bucket-for-state --versioning
   ```

1. Edit the `backend.tf` file and specify the name of the GCS bucket. For example:

   ```
   terraform {
     backend "gcs" {
       bucket = "my-bucket-for-state"
       prefix = "tf-state/cnq"
     }
   }
   ```

   {{site.data.alerts.important}}
   <ul>
     <li>We don't recommend making further changes to this part of the configuration.</li>
     <li>For production deployments, we don't recommend storing the Terraform state locally. Instead, use the GCS backend and enable Object Versioning for the state bucket. This configuration makes it possible to recover a previous state file if a particular state becomes corrupted or gets overwritten.</li>
     <li>Because the Terraform state for this repository can contain credentials, restrict access to the state bucket. For more information, see <a href="#storing-credentials-secret-manager">Storing Credentials in Secret Manager</a>.</li>
     <li>To use a local state instead, comment out the entire <code>terraform</code> block.</li>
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

   * **Basic Details:** `deployment_name` (2&ndash;16 characters: letters, digits, and interior hyphens), `project_id`, and the `region` for your cluster

   * **Networking:** `subnetwork` and `availability_zones`

      * **Single-Zone Deployment:** Specify 1 zone

      * **Multi-Zone Deployment:** Specify 3 unique zones in your cluster's region.

        {% include note.html content="Because 2 zones can't form a majority quorum, it isn't possible to deploy across 2 zones." %}

      * **Shared VPC Deployment:** Specify your cluster's project (the service project) for `project_id` and specify `subnetwork` in the `projects/<host-project-id>/regions/<region>/subnetworks/<subnetwork-name>` format. For more information, see [Using a Shared VPC Subnetwork](#shared-vpc).

   * **Cluster Configuration:** `machine_type` and `node_count` (1, or 3&ndash;24). See [Supported Machine Types](#supported-machine-types).

     {{site.data.alerts.note}}
     <ul>
       <li>A 4-node cluster can support only a single-zone deployment.</li>
       <li>Because a 2-node cluster is unsupported and a 4-node cluster is single-zone only, a multi-zone deployment requires 3 nodes, or 5 or more nodes.</li>
     </ul>
     {{site.data.alerts.end}}

   * **Floating IP Addresses:** To use the default configuration, leave `floating_ip_count` at `12`. Alternatively, specify a value from `3` to `100`, or specify `0` to deploy without floating IP addresses.

     {% include note.html content="If the value that you specify is lower than your `node_count` value, the repository creates one floating IP address for each node." %}

   * **Soft Capacity Limit:** If you don't use the default limit (2,000 TB for each node, up to 10,000 TB), specify `soft_capacity_limit_tb` (50&ndash;10,000) to set the initial capacity limit of your Qumulo cluster (in TB).

     {% include note.html content="It is possible to increase this limit at any time, but not to decrease it." %}

   * **Cluster / Active Directory Name:** `cluster_name` (2&ndash;15 characters)

   * **Product Type:** `cluster_product_type`

     * **Frequently Accessed Data:** Specify `HOT`

     * **Archival Data:** Specify `COLD`

       {% include note.html content="It isn't possible to change the product type after you create your cluster." %}

   * **Client Access:** `allow_cidrs`

     * **Cluster Subnetwork Only:** Don't enter a value

     * **Additional Networks:** Specify the CIDR blocks of your client and management networks. The repository always adds the CIDR block of your cluster's subnetwork.

   * **Labels:** In `labels`, replace the example values with your own, or specify `null`. Label keys and values can contain only lowercase letters, numbers, hyphens, and underscores.

   * **Qumulo Core Version:** `cluster_version`

     * **Specific Release:** Specify `7.11.0` (or higher)

     * **Latest Release:** Don't enter a value

1. Specify the administrator password for the `admin_pwd_or_secrets_name` variable. This variable accepts a plain-text value or the resource name of a Secret Manager secret. For more information, see [Storing Credentials in Secret Manager](#storing-credentials-secret-manager).

   {% include note.html content="The password must have 8&ndash;128 characters and include at least one uppercase letter, one lowercase letter, and one number or special character." %}

1. Specify the [Nexus API token](#qumulo-nexus) for the `nexus_api_token_or_secrets_name` variable. This variable accepts a plain-text value or the resource name of a Secret Manager secret. For more information, see [Storing Credentials in Secret Manager](#storing-credentials-secret-manager).

1. (Optional) To deploy NeuralProtect or NeuralSearch together with your cluster, configure the variables that [Configuring NeuralProtect](#configuring-neuralprotect) and [Configuring NeuralSearch](#configuring-neuralsearch) describe.

#### Supported Machine Types {#supported-machine-types}
{% capture fullList %}<a target="_blank" href="https://qumulo.github.io/terraform-provider-qumulo-cloud/gcp-instance-types/">full list of supported machine types and their capacity for each node</a>{% endcapture %}
The following table lists the _machine types_ (combinations of a _machine family_ and a _machine size_, such as `z3-highmem-8-highlssd`) that the Qumulo Terraform Provider accepts for the `machine_type` variable. For more information, see the {{ fullList }} in the Qumulo Terraform Provider documentation.

{% include tip.html content="We recommend the `z3-highmem` machine family. The `terraform.tfvars` file in the repository uses `z3-highmem-8-highlssd`." %}

{{site.data.alerts.important}}
<ul>
  <li>Any <em>machine type</em> outside of the {{ fullList }} causes plan validation to fail.</li>
  <li>The soft capacity limit of your cluster can't exceed the capacity for each node multiplied by your node count.</li>
  <li>Changing the <code>machine_type</code> after deployment replaces the cluster's nodes within the existing deployment. For more information, see <a href="#changing-the-machine-type">Changing the Machine Type of a CNQ on GCP Cluster</a>.</li>
</ul>
{{site.data.alerts.end}}

<table>
  <thead>
    <tr>
      <th>Machine Family</th>
      <th>Machine Types</th>
      <th>Local SSD Read-Cache Disks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>z3-highmem</code></td>
      <td>
        <ul>
          <li><code>z3-highmem-8-highlssd</code></li>
          <li><code>z3-highmem-14-standardlssd</code></li>
          <li><code>z3-highmem-16-highlssd</code></li>
          <li><code>z3-highmem-22-standardlssd</code></li>
          <li><code>z3-highmem-22-highlssd</code></li>
          <li><code>z3-highmem-32-highlssd</code></li>
          <li><code>z3-highmem-44-standardlssd</code></li>
          <li><code>z3-highmem-44-highlssd</code></li>
          <li><code>z3-highmem-88-standardlssd</code></li>
          <li><code>z3-highmem-88-highlssd</code></li>
        </ul>
      </td>
      <td>None attached separately (the machine type includes local SSD)</td>
    </tr>
    <tr>
      <td><code>n2-highmem</code></td>
      <td>
        <ul>
          <li><code>n2-highmem-8</code></li>
          <li><code>n2-highmem-16</code></li>
          <li><code>n2-highmem-32</code></li>
          <li><code>n2-highmem-48</code></li>
        </ul>
      </td>
      <td rowspan="2">From <code>4</code> to <code>24</code> disks that the Terraform Provider attaches, depending on the machine size</td>
    </tr>
    <tr>
      <td><code>n2d-highmem</code></td>
      <td>
        <ul>
          <li><code>n2d-highmem-8</code></li>
          <li><code>n2d-highmem-16</code></li>
          <li><code>n2d-highmem-32</code></li>
          <li><code>n2d-highmem-48</code></li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### Storing Credentials in Secret Manager {#storing-credentials-secret-manager}
The `admin_pwd_or_secrets_name` and `nexus_api_token_or_secrets_name` variables accept the resource name of a Secret Manager secret, in the `projects/<project-id>/secrets/<secret-id>` format. Store each credential in its own secret.

{{site.data.alerts.important}}
<ul>
  <li>Store only the credential itself as the value of each secret. The <code>qumulo-terraform-gcp</code> repository uses the entire value of the secret as the credential and doesn't read key/value pairs or JSON.</li>
  <li>Don't include a trailing newline character in the value of the secret.</li>
  <li>The repository reads the latest version of each secret for every Terraform operation. To use a specific version, append <code>/versions/&lt;version&gt;</code> to the resource name.</li>
  <li>The Qumulo Terraform Provider never writes the administrator password to the Terraform state. However, when you specify the resource name of a secret, Terraform reads the secret by using a data source and records the value of the secret in the Terraform state. Restrict access to your Terraform state bucket.</li>
</ul>
{{site.data.alerts.end}}

<table>
  <thead>
    <tr>
      <th>Variable</th>
      <th>Secret Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>admin_pwd_or_secrets_name</code></td>
      <td>The administrator password for your Qumulo cluster</td>
    </tr>
    <tr>
      <td><code>nexus_api_token_or_secrets_name</code></td>
      <td>Your <a href="#qumulo-nexus">Nexus API token</a></td>
    </tr>
  </tbody>
</table>

To create the secrets by using the gcloud CLI, run the `gcloud secrets create` command for each credential. For example:

```bash
printf '%s' '<my-admin-password>' | gcloud secrets create my-deployment-admin-password \
  --project=<my-project-id> \
  --replication-policy=automatic \
  --data-file=-
```

```bash
printf '%s' '<my-nexus-api-token>' | gcloud secrets create my-deployment-nexus-api-token \
  --project=<my-project-id> \
  --replication-policy=automatic \
  --data-file=-
```

Specify the resource name of each secret for the corresponding variable in the `terraform.tfvars` file. For example:

```
admin_pwd_or_secrets_name       = "projects/<my-project-id>/secrets/my-deployment-admin-password"
nexus_api_token_or_secrets_name = "projects/<my-project-id>/secrets/my-deployment-nexus-api-token"
```

#### Configuring NeuralProtect {#configuring-neuralprotect}
NeuralProtect detects ransomware and other threats in near real time. The `qumulo-terraform-gcp` repository can deploy the NeuralProtect appliance as a single GCE VM in your cluster's subnetwork. You configure and monitor NeuralProtect in Qumulo Nexus. For more information, see [NeuralProtect in Qumulo Nexus](/qumulo-nexus-configuration-guide/neuralprotect/neuralprotect-in-qumulo-nexus.html).

{{site.data.alerts.important}}
<ul>
  <li>Additional charges apply for NeuralProtect.</li>
  <li>Because Terraform creates a role-based access control (RBAC) role on your Qumulo cluster for NeuralProtect, the machine that runs Terraform must be able to connect to your cluster on TCP port 8000. If the machine can reach only the GCP APIs, the NeuralProtect deployment fails.</li>
  <li>NeuralProtect requires a stable address for your cluster: Deploy your cluster with floating IP addresses, or specify a DNS name for your cluster in the <code>cluster_dns_name</code> variable.</li>
  <li>The user of your <a href="#qumulo-nexus">Nexus API token</a> requires the <strong>Threat Detection System Configurer</strong> role, in addition to the <strong>Client View</strong> role.</li>
  <li>It isn't possible to deploy NeuralProtect for a cluster on a <a href="#shared-vpc">Shared VPC subnetwork</a>.</li>
  <li>The appliance requires outbound HTTPS connectivity to the Qumulo Nexus API and to the GCP APIs. At first boot, the appliance downloads and installs its software.</li>
</ul>
{{site.data.alerts.end}}

To deploy NeuralProtect, edit the `terraform.tfvars` file and specify the following values:

* **Deployment:** Set `np_provision` to `true`.

* **Machine Type:** Specify the GCE machine type for the NeuralProtect appliance in `np_machine_type`, for example `n4d-standard-16`.

* **Deletion Protection:** To enable deletion protection for the appliance VM, leave `np_deletion_protection` set to `true`.

  {% include note.html content="To delete a protected appliance, set `np_deletion_protection` to `false` and run the `terraform apply` command before you run the `terraform destroy` command." %}

After deployment, to view the NeuralProtect dashboard, log in to Qumulo Nexus, select your cluster, and then click the **Threat Detection** tab.

#### Configuring NeuralSearch {#configuring-neuralsearch}
NeuralSearch indexes the files on your Qumulo cluster and provides a Web UI for searching them. The `qumulo-terraform-gcp` repository can deploy the NeuralSearch appliance as a single GCE VM in your cluster's subnetwork.

{{site.data.alerts.important}}
<ul>
  <li>At first boot, the appliance requires outbound HTTPS connectivity (for example, through a Cloud NAT gateway) to the following endpoints. If any endpoint is unreachable, the <code>terraform apply</code> command waits until the <code>provider_timeout_minutes</code> value elapses.
    <ul>
      <li><code>qumulo-neuralsearch.s3.us-west-2.amazonaws.com</code></li>
      <li><code>get.docker.com</code></li>
      <li><code>download.docker.com</code></li>
      <li><code>public.ecr.aws</code></li>
      <li>Ubuntu package mirrors</li>
      <li>The Google APIs (through a Cloud NAT gateway or Private Google Access)</li>
    </ul>
  </li>
  <li>The appliance must be able to reach your cluster on TCP port 8000 and over NFS. The default <code>allow_cidrs</code> configuration permits this traffic because it always includes the CIDR block of your cluster's subnetwork.</li>
  <li>The appliance uses a 1 TiB boot disk: <code>hyperdisk-balanced</code> for fourth-generation (and newer) machine series such as <code>n4d</code>, and <code>pd-ssd</code> for earlier machine series such as <code>n2d</code>. GCP bills this disk for as long as the appliance exists.</li>
  <li>It isn't possible to deploy NeuralSearch for a cluster on a <a href="#shared-vpc">Shared VPC subnetwork</a>.</li>
  <li>It isn't possible to import a NeuralSearch appliance by using the <code>terraform import</code> command.</li>
</ul>
{{site.data.alerts.end}}

{% include note.html content="NeuralSearch follows the `deletion_protection` variable for your cluster because NeuralSearch stores its index on your Qumulo cluster." %}

To deploy NeuralSearch, edit the `terraform.tfvars` file and specify the following values:

* **Deployment:** Set `ns_provision` to `true`.

* **Machine Type:** Specify the GCE machine type for the NeuralSearch appliance in `ns_machine_type`. The `terraform.tfvars` file in the repository uses `n4d-standard-16`. If you specify `null`, the Qumulo Terraform Provider uses `n2d-standard-16`.

* **Web UI Access:** Specify the CIDR blocks that can reach the NeuralSearch Web UI on TCP port 443 in `ns_allow_cidrs`. If you don't specify a value, only the CIDR block of your cluster's subnetwork can reach the Web UI. To reach the Web UI from outside the subnetwork, add the ranges of your other subnetworks, peered VPCs, Cloud VPN, or Cloud Interconnect.

After deployment, take the following steps to access NeuralSearch:

1. In a browser, open the URL from the `neuralsearch_ui_url` Terraform output.

   {% include note.html content="The appliance uses a self-signed certificate. Your browser displays a certificate warning." %}

1. In the first-boot setup wizard, enter your cluster's REST API endpoint (for example, `https://<cluster-ip>:8000`), an API key, and the NFS export host.

   {% include note.html content="Terraform doesn't pass cluster credentials to the appliance. NeuralSearch stores its index on your cluster, in the `/.neuralsearch` NFS export." %}

1. Sign in by using a Qumulo cluster account with the Administrators or Observers role.


### Step 3: Create the Necessary Resources {#create-the-necessary-resources}
{{site.data.alerts.important}}
<ul>
  <li>The repository applies the <code>provider_timeout_minutes</code> value to the creation, update, and deletion of your cluster. The default value is <code>30</code>.</li>
  <li>If an operation requires more time, increase the <code>provider_timeout_minutes</code> value and re-run the <code>terraform apply</code> command.</li>
  <li>The Terraform Provider doesn't move your deployment to different zones or to a different region. To relocate your deployment by replacing the cluster's nodes, change the <code>availability_zones</code> variable and re-run the <code>terraform apply</code> command.</li>
</ul>
{{site.data.alerts.end}}

1. To authenticate to your GCP project, use the `gcloud` CLI.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

   Terraform creates resources according to the execution plan and displays:

   * The release version of the `qumulo-terraform-gcp` repository that you applied

   * The name, soft capacity limit, and UUID of your cluster

   * Your deployment's unique name

   * The endpoint IP addresses for your Qumulo cluster (floating IP addresses when configured, otherwise the primary IP addresses)

   * The primary (static) IP addresses

   * The Qumulo Core Web UI endpoint

   * The link to the Provisioner's entries in Cloud Logging

   {% capture backSlashes %}The four backslashes (`\\\\`) in the `smb` endpoint in the following example are intentional because Terraform escapes backslashes when it prints string values; a doubled backslash in the output represents a single backslash. The path that clients use in this example is `\\{{site.exampleIP1}}\<SMB Share Name>`{% endcapture %}
   {% include note.html content=backSlashes %}

   ```
   applied_wrapper_version = "3.0"
   cluster_name = "CNQ-GCP"
   cluster_soft_capacity_limit_tb = 6000
   cluster_uuid = "{{site.exampleUUID41}}"
   deployment_unique_name = "{{site.cnq.deploymentUniqueNameExampleGCPTF}}"
   endpoint_ips = tolist([
     "{{site.exampleIP1}}",
     "{{site.exampleIP2}}",
     "{{site.exampleIP3}}",
     ...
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
   provisioner_log = "https://console.cloud.google.com/logs/query;query=..."
   ```


## Part 2: Mounting the Qumulo File System {#mounting-the-qumulo-file-system}
1. To log in to your cluster's Web UI, use the endpoint from the Terraform output and the username and password that you have configured.

   {{site.data.alerts.important}}
   <ul>
     <li>The system applies the administrator password when it creates your cluster.</li>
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

   {% include note.html content="Clients must be inside a range that you specify in `allow_cidrs`, or inside your cluster's subnetwork." %}


## Part 3: Performing Post-Deployment Actions {#perform-post-deployment-actions}
This section describes the common actions you can perform on a {{site.cnqShort}} cluster after deploying it.

{{site.data.alerts.important}}
<ul>
  <li>After you create your Qumulo cluster, the deployed version (and the <code>cluster_version</code> variable) becomes immutable in the Terraform configuration. It isn't possible to upgrade Qumulo Core by changing this variable or by performing a Terraform operation.</li>
  <li>To upgrade Qumulo Core, use the Qumulo Core Web UI or the <code>qq</code> CLI. For more information, see <a href="../upgrading-qumulo-core/performing-upgrades.html">Performing Upgrades</a>.</li>
  <li>For all node addition and machine type change operations, the Qumulo Terraform Provider deploys the same Qumulo Core version as the one that your cluster is currently running.</li>
  <li>If you upgrade Qumulo Core outside of Terraform, don't change the <code>cluster_version</code> variable. Changing it to match the upgraded version causes the next <code>terraform apply</code> command to fail.</li>
</ul>
{{site.data.alerts.end}}

### Adding Nodes to an Existing CNQ on GCP Cluster {#adding-node-to-existing-cluster}
1. Edit the `terraform.tfvars` file and set `node_count` to a higher value.

1. {{site.cnq.runTFapply}}

1. Review the Terraform execution plan, confirm that it shows an in-place update for your cluster, and then enter `yes`.

Terraform adds the nodes to your cluster and displays the additional primary (static) IP addresses.

### Removing Nodes from an Existing CNQ on GCP Cluster {#removing-node-from-existing-cluster}
Removing nodes is a single Terraform operation. The Qumulo Terraform Provider handles the separate quorum removal and resource cleanup steps.

{{site.data.alerts.important}}
<ul>
  <li>It isn't possible to choose which specific nodes the Terraform Provider removes from a cluster. To retire a specific node, you must replace the cluster's nodes.</li>
  <li>Lowering the value of the <code>node_count</code> variable removes the highest-numbered nodes. For example, to reduce a 4-node cluster to a 3-node cluster, the Terraform Provider removes node <code>4</code>. In this scenario, it isn't possible to remove node 2 and keep node 4.</li>
</ul>
{{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and set `node_count` to a lower value.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

Terraform removes the highest-numbered nodes from your cluster.

### Increasing the Soft Capacity Limit for an Existing CNQ on GCP Cluster {#increasing-soft-capacity-limit-existing-cluster}
{{site.data.alerts.important}}
<ul>
  <li>A single operation can increase the soft capacity limit by any amount under 5,000 TB.</li>
  <li>To increase the soft capacity limit by 5,000 TB or more, apply the increase in incremental steps.</li>
  <li>The maximum soft capacity limit is 10,000 TB. The soft capacity limit also can't exceed the capacity for each node of your <a href="#supported-machine-types">machine type</a> multiplied by your node count.</li>
  <li>It isn't possible to decrease the soft capacity limit.</li>
</ul>
{{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and set `soft_capacity_limit_tb` to a higher value.

1. {{site.cnq.runTFapply}}

1. {{site.cnq.reviewExecPlan}}

{{site.cnq.tfCreatesNewGCSBuckets}} and increases the soft capacity limit.

### Changing the Machine Type of a CNQ on GCP Cluster {#changing-the-machine-type}
The Qumulo Terraform Provider performs the replacement natively within the existing deployment.

{{site.data.alerts.important}}
<ul>
  <li>Changing the machine type creates new nodes of the specified type, moves the cluster membership to the new nodes, and then deletes the existing nodes. Your cluster remains in service during this operation.</li>
  <li>The operation preserves the identity and data of your cluster. However, the primary IP addresses of the nodes change.</li>
  <li>Changing the <code>availability_zones</code> variable (including a change from a single-zone to a multi-zone deployment) or any node image variable replaces the nodes in the same way.</li>
  <li>To replace your cluster's nodes without changing the machine type, change the value of the <code>node_replacement_when_changed</code> variable to any new string, for example the current date.</li>
</ul>
{{site.data.alerts.end}}

1. Edit the `terraform.tfvars` file and specify the new `machine_type`.

1. {{site.cnq.runTFapply}}

1. Review the Terraform execution plan, and then enter `yes`.

### Deleting an Existing CNQ on GCP Cluster {#deleting-existing-cluster}
{{site.data.alerts.caution}}
<ul>
  <li>When you no longer need your cluster, you must back up all important data on the cluster safely before deleting the cluster. Deleting the cluster deletes its compute and cache resources and its persistent storage.</li>
  <li>The system won't run the <code>terraform destroy</code> command unless you disable deletion protection for your cluster and NeuralProtect appliance (if present) and then apply this change.</li>
  <li>If the user of your <a href="#qumulo-nexus">Nexus API token</a> doesn't have the <strong>Admin</strong> or <strong>Cluster Management Admin</strong> role, the <code>terraform destroy</code> command deletes all cloud resources and displays a warning, and your cluster remains active in Nexus until an administrator marks it as decommissioned.</li>
</ul>
{{site.data.alerts.end}}

1. After you back up your data safely, edit your `terraform.tfvars` file and set the `deletion_protection` variable to `false`.

1. If your deployment includes a [NeuralProtect](#configuring-neuralprotect) appliance, set the `np_deletion_protection` variable to `false`.

1. Run the `terraform apply` command, review the Terraform execution plan, and then enter `yes`.

1. {{site.cnq.runTFdestroy}}

1. {{site.cnq.reviewExecPlan}}

   Terraform deletes all of your cluster's resources, including the persistent storage, and displays the `Destroy complete!` message with a count of destroyed resources.
