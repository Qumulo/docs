---
title: "Deploying Cloud Native Qumulo on GCP with Legacy Terraform Configurations (Deprecated)"
summary: "This section explains how to deploy Cloud Native Qumulo (CNQ) on GCP by creating the persistent storage and the cluster compute and cache resources by using the legacy Terraform configurations. It also provides recommendations for Terraform deployments and information about post-deployment actions and optimization for clusters that use these configurations."
permalink: /cloud-native-gcp-administrator-guide/getting-started/terraform-legacy.html
sidebar: cloud_native_gcp_administrator_guide_sidebar
varRepoLink: <code>qumulo-terraform-gcp-&lt;x.y&gt;.zip</code> file (the version in the file name corresponds to the provisioning scripts, not to the Qumulo Core version)
deployment: tf
---

{{site.data.alerts.caution}}
<ul>
  <li>This page documents the legacy <code>qumulo-terraform-gcp-&lt;x.y&gt;.zip</code> Terraform configurations, which the Qumulo Terraform Provider replaces, and is deprecated. It remains available for clusters that use these configurations.</li>
  <li>For new deployments, see <a href="terraform.html">Deploying Cloud Native Qumulo on GCP with the Qumulo Terraform Provider</a>.</li>
  <li>To manage an existing cluster with the Qumulo Terraform Provider, see <a href="https://qumulo.github.io/terraform-provider-qumulo-cloud/adopt-legacy-cnq-cluster/">Adopt a Cluster Built by the Legacy CNQ Modules</a> in the Qumulo Terraform Provider documentation.</li>
</ul>
{{site.data.alerts.end}}

{% include content-reuse/cnq-guide-gcp/deployment-agnostic-preamble-prerequisites-provisioner.md %}

{% include content-reuse/cnq-guide-gcp/deployment-agnostic-cluster-persistent-storage.md %}

{% include content-reuse/cnq-guide-gcp/deployment-agnostic-cluster-compute-cache-resources.md %}

{% include content-reuse/cnq-guide-gcp/deployment-agnostic-post-deployment-actions.md %}
