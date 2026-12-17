---
title: "Creating a Qumulo Nexus API Token"
summary: "This section explains how to create a Qumulo Nexus API token, which Nexus roles the token's user requires, and how the Qumulo Terraform Provider uses the token to deploy and manage Cloud Native Qumulo (CNQ) clusters."
permalink: /qumulo-nexus-configuration-guide/authorization/creating-nexus-api-tokens.html
sidebar: qumulo_nexus_configuration_guide_sidebar
---

## How Nexus API Tokens Work {#how-nexus-api-tokens-work}
The Qumulo Terraform Provider requires a Nexus API token for every Terraform command that configures the provider, including the `terraform plan`, `terraform apply`, `terraform destroy`, `terraform import`, and `terraform refresh` commands. The Terraform Provider uses the token to register your cluster with Nexus and to download Qumulo Core packages from Nexus. Creating a cluster, scaling it, and replacing its nodes require connectivity to Nexus, and deleting a cluster marks its Nexus registration as decommissioned.

A Nexus API token belongs to a Nexus user. The Terraform Provider can perform only the operations that the user's roles permit in the Nexus organization that your cluster joins. Because the token is a long-lived credential, we recommend storing it in a secrets store rather than in your Terraform configuration files.

{% include important.html content="The machine that runs Terraform must be able to reach `api.nexus.qumulo.com` on TCP port 443." %}

## Nexus Roles for Terraform Operations {#nexus-roles-for-terraform-operations}
The following table lists the [Nexus roles](managing-user-access.html#how-user-roles-work-in-qumulo-nexus) that the token's user requires for each Terraform operation.

{{site.data.alerts.important}}
<ul>
  <li>If the token's user doesn't have the <strong>Admin</strong> or <strong>Cluster Management Admin</strong> role, the <code>terraform destroy</code> command deletes all cloud resources for the cluster, displays a warning, and leaves the cluster active in Nexus. In this scenario, a Nexus administrator must mark the cluster as decommissioned.</li>
  <li>To assign roles to a user, see <a href="managing-user-access.html#to-assign-a-nexus-role-to-a-user">To Assign a Nexus Role to a User</a>.</li>
</ul>
{{site.data.alerts.end}}

<table>
  <thead>
    <tr>
      <th>Terraform Operation</th>
      <th>Required Nexus Roles</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Any Terraform command that configures the Qumulo Terraform Provider</td>
      <td><strong>Client View</strong></td>
    </tr>
    <tr>
      <td>Creating, scaling, updating, or replacing the nodes of a cluster</td>
      <td><strong>Client View</strong></td>
    </tr>
    <tr>
      <td>Deleting a cluster, or cleaning up after a failed cluster creation</td>
      <td><strong>Admin</strong> or <strong>Cluster Management Admin</strong></td>
    </tr>
    <tr>
      <td>Deploying or managing NeuralProtect (threat detection) resources</td>
      <td><strong>Threat Detection System Configurer</strong>, in addition to <strong>Client View</strong></td>
    </tr>
  </tbody>
</table>

## Creating a Nexus API Token {#creating-a-nexus-api-token}
This section explains how to create a Nexus API token in the Nexus organization that your cluster joins.

### Prerequisites
* A Nexus user account in the organization that your cluster joins

* The [Nexus roles](#nexus-roles-for-terraform-operations) for the Terraform operations that you plan to run

### To Create a Nexus API Token
1. {{site.cnq.logIntoNexus}}.

1. If your user belongs to more than one Nexus organization, click **Manage Organizations** and then select the organization that your cluster joins.

1. Navigate to **User Settings > API Tokens**.

1. Create a token and then copy its value.

1. Store the token in your secrets store.

## Using a Nexus API Token with the Qumulo Terraform Provider {#using-a-nexus-api-token}
The Qumulo Terraform Provider reads the token from the `nexus_api_token` argument of the `provider "qumulo"` block or from the `QUMULO_NEXUS_API_TOKEN` environment variable.

{% include note.html content="If your configuration has more than one `provider \"qumulo\"` block, for example an aliased provider, set the `nexus_api_token` argument on every block." %}

* **CNQ on AWS:** The `Qumulo-terraform-aws` repository passes the token to the Terraform Provider through the `nexus_api_token_or_secrets_arn` variable, which accepts the token value or an AWS Secrets Manager ARN. For more information, see [Deploying Cloud Native Qumulo on AWS with the Qumulo Terraform Provider](/cloud-native-aws-administrator-guide/getting-started/terraform.html#storing-credentials-aws-secrets-manager).

* **Your Own Terraform Configuration:** Set the `nexus_api_token` argument, or set the environment variable before you run Terraform. For example:

  ```bash
  export QUMULO_NEXUS_API_TOKEN="<my-nexus-api-token>"
  ```

  For more information, see [Provider Configuration](https://qumulo.github.io/terraform-provider-qumulo-cloud/provider-configuration/) in the Qumulo Terraform Provider documentation.

## Resolving Nexus API Token Errors {#resolving-nexus-api-token-errors}
<table>
  <thead>
    <tr>
      <th>Message</th>
      <th>Potential Resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Error: Missing Nexus API token</code></td>
      <td>Set the <code>nexus_api_token</code> argument on the <code>provider "qumulo"</code> block or set the <code>QUMULO_NEXUS_API_TOKEN</code> environment variable, and then run the Terraform command again.</td>
    </tr>
    <tr>
      <td><code>Error: Insufficient Nexus permissions</code></td>
      <td>The token's user lacks the permissions necessary for registering a cluster, and Terraform doesn't create any cloud resources. Use a token from a user with the <strong>Client View</strong> role in the organization that your cluster joins, and then run the <code>terraform apply</code> command again.</td>
    </tr>
    <tr>
      <td><code>Warning: Cluster registration in Nexus may be orphaned - insufficient permissions to decommission</code></td>
      <td>The token's user lacks the <strong>Admin</strong> or <strong>Cluster Management Admin</strong> role. Ask a Nexus administrator to mark the cluster as decommissioned in Nexus, or to assign one of these roles to the user.</td>
    </tr>
  </tbody>
</table>
