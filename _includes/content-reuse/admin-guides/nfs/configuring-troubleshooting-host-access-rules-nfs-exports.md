## How Host Access Rules for NFS Exports Work in Qumulo Core
This section explains the three types of host access rules for NFS exports.

### Restricting Access by IP Address or Hostname
{% include important.html content="If you don't specify a host access rule, Qumulo Core allows access to all IP addresses." %}

In Qumulo Core 6.2.0.1 (and higher), you can add a host access rule to an NFS export to restrict the export by IP address or hostname.
{: #host-access-rule}

The following examples show the elements that a host access rule can include:

* **Hostnames**

  * With a wildcard (`*.example.com`)

  * Without a wildcard (`name.example.com`)

* **IP Addresses**

  * IP address ranges (`{{site.exampleIPrange1}}` or `{{site.exampleIPrange2}}`)

  * Single IP addresses (`{{site.exampleIP0}}`)

* **Network Segments**

  * With a subnet mask (`{{site.exampleNetworkSegment2}}`)

  * Without a subnet mask (`{{site.exampleNetworkSegment1}}`)

### Restricting Access by the NFS Client's Kerberos Security Flavor
In Qumulo Core 7.7.1.1 (and higher), you can also restrict access to NFSv4.1 clients by [Kerberos security flavor](../kerberos/kerberos-with-qumulo-core.html#choosing-a-kerberos-security-flavor):

* **KRB5:** Allows access to clients that use any Kerberos security flavor for authentication

* **KRB5I:** Allows access only to clients that use a Kerberos security flavor with message integrity or encryption for authentication

* **KRB5P:** Allows access only to clients that use a Kerberos security flavor with encryption for authentication

* **None:** No authentication restrictions

### Restricting Access by the NFS Client's TLS Connectivity {#require-tls}
{{site.data.alerts.caution}}
<ul>
  <li>To avoid potential data loss, move your clients to NFS over TLS first.</li>
  <li>If a host access rule that requires TLS matches clients that still mount the export in plaintext, their mounts fail at the next NFS call and the clients lose any writes that they have cached but haven't yet sent to the cluster.</li>
  <li>On NFSv4.1, a client with files open at that moment can't close or unlock them on the cluster. The client's opens and byte-range locks remain on the cluster until the client unmounts the export or restarts the client. Until that time, other clients can't lock those byte ranges.</li>
</ul>
{{site.data.alerts.end}}

In Qumulo Core 7.11.0 (and higher), you can require the hosts that a host access rule matches to use NFS over TLS for an NFS export. When a host access rule requires TLS, Qumulo Core refuses NFS calls that arrive in plaintext from the hosts that the rule matches and it serves the same calls when they arrive over TLS. For information about configuring your cluster and your clients for NFS over TLS, see [Enabling and Using NFS over TLS in Qumulo Core](nfs-over-tls-enabling-using.html).

{{site.data.alerts.note}}
<ul>
  <li>Because Qumulo Core applies only the first host access rule that matches a client, and a rule that requires TLS takes effect for a client only when it is the first rule that matches the client, you must place more specific rules above broader ones.</li>
  <li>When a rule that requires TLS refuses a plaintext client, Qumulo Core doesn't use the rules below it.</li>
  <li>The TLS requirement is separate from the other settings of a host access rule (such as read-only access and the required authentication mode).</li>
  <li>A host access rule can require both TLS and a Kerberos security flavor.</li>
</ul>
{{site.data.alerts.end}}


## Prerequisites
To use hostnames in host access rules, you must:

* Enable and configure reverse DNS lookups on your DNS server.

* [Optimize your system for reverse DNS lookups](#optimize-for-reverse-dns).

* Use fully qualified domain names (FQDNs).

* Use wildcards carefully because they match only one hostname level. For example, `*.accounting.example.com` matches `user1.accounting.example.com` but not `machine.user1.accounting.example.com`.


## Adding a Host Access Rule to an Existing NFS Export
This section explains how to add a host access rule to an existing NFS export by using the Qumulo Core Web UI or the `qq` CLI.

### To Add a Host Access Rule by Using the Qumulo Core Web UI

1. {{site.logIntoWebUI}}

1. Click **Protocols > NFS > Exports**.

1. For an NFS export, in the **Actions** column, click {% include shared_inline_image.html alt="Edit" file="shared-images/admin-guides/edit.png" max-width="40" %}.

1. On the **NFS Export** page, in the **Host Access Rules** section:

   1. For **Allowed Hosts**, enter a comma-separated [host access rule](#host-access-rule).

   1. (Optional) To give the allowed hosts read-only access to the NFS export, click **Read-only**.

   1. (Optional) To require the allowed hosts to use NFS over TLS, click **Require TLS**.

      For more information, see [Restricting Access by the NFS Client's TLS Connectivity](#require-tls).

   1. (Optional) Select the **Required Authentication Mode**.

   1. (Optional) For **User mapping**, select one of the following:

      * **Map all to...:** Qumulo Core associates all users that access the NFS export with a specific user in your Qumulo cluster.

      * **Map root to...:** Qumulo Core associates the root user that accesses the NFS export with a specific user in your Qumulo cluster.

      * **No mapping:** Qumulo Core doesn't apply a user mapping when it accesses the NFS export and relies on default NFS protocol behavior.

   1. To add a new rule, click **+ Add a Host Access Rule**.

   1. Click **Save**.

Qumulo Core applies the host access rule to the NFS export. On the **NFS Exports** page, the **Require TLS** column shows the exports that require TLS.


### To Add a Host Access Rule by Using the qq CLI

1. Prepare a list of host access rules in JSON format. The following is an example of the contents of `root_restrictions.json`.

   ```json
   {
     "restrictions": [{
       "host_restrictions": [
         "user1.accounting.example.com",
         "*.eng.example.com",
         "{{site.exampleIP0}}"
       ],
       "required_authentication_mode": "AUTHENTICATION_MODE_KRB5"
     }]
   }
   ```

1. Run the {% include qq.html command="nfs_modify_export" %} command and specify the export path and the file with the host access rules. For example:

   ```bash
   qq nfs_modify_export \
     --export-path / \
     --restrictions root_restrictions.json
   ```

   {{site.exampleOutput}}

   ```json
   {
     "description": "",
     "export_path": "/",
     "fields_to_present_as_32_bit": [],
     "fs_path": "/",
     "id": "1",
     "restrictions": [{
       "host_restrictions": [
         "user1.accounting.example.com",
         "*.eng.example.com",
         "{{site.exampleIP0}}"
       ],
       "read_only": false,
       "required_authentication_mode": "AUTHENTICATION_MODE_KRB5",
       "require_privileged_port": false,
       "require_tls": false,
       "user_mapping": "NFS_MAP_NONE"
     }],
     "tenant_id": 1
   }
   ```

### To Add an NFS over TLS Host Access Rule by Using the qq CLI
{{site.data.alerts.important}}
<ul>
  <li>When you replace all of an export's host access rules by using the <code>--restrictions</code> flag of the {% include qq.html command="nfs_modify_export" %} command or the <a href="https://docs.qumulo.com/rest-api-guide/nfs-methods-v3/v3_nfs_exports_export_id.html"><code>/v3/nfs/exports/{export_id}</code></a> Qumulo REST API endpoint, you must include <code>require_tls</code> for each rule that must require TLS.</li>
  <li><code>qq</code> CLI from a Qumulo Core version lower than 7.11.0 disables the TLS requirement of every host access rule when it creates an export or replaces an export's host access rules, even if the rules file specifies <code>require_tls</code>. To manage exports that require TLS, use <code>qq</code> CLI from Qumulo Core 7.11.0 (or higher).</li>
</ul>
{{site.data.alerts.end}}

1. To add a TLS requirement for an existing host access rule, run the {% include qq.html command="nfs_modify_export_host_access" %} command with the `modify_entry` subcommand, specify the export path and the rule's position, and then use the `--require-tls` flag. For example:

   ```bash
   qq nfs_modify_export_host_access \
     --export-path /data \
     modify_entry \
     --position 1 \
     --require-tls
   ```

   {{site.data.alerts.tip}}
   <ul>
      <li>To add a new host access rule that requires TLS, use the <code>add_entry</code> subcommand with the <code>--require-tls</code> flag.</li>
      <li>To remove the TLS requirement from a host access rule, use the <code>--no-require-tls</code> flag.</li>
   </ul>
   {{site.data.alerts.end}}

1. To check the export's host access rules, run the {% include qq.html command="nfs_get_export" %} command and specify the export path. For example:

   ```bash
   qq nfs_get_export --export-path /data
   ```

   {{site.exampleOutput}} In the following example, `xprtsec=tls` in the `Access Options` column indicates that the rule requires TLS.

   ```
   ID:          2
   Export Path: /data
   Tenant ID:   1
   FS Path:     /data
   Description:
   32bit-mapped fields: None
   Host Access:
   ID  Hosts           Authentication Mode       Access Options
   ==  ==============  ========================  =========================================
   1   {{site.exampleNetworkSegment1}}  AUTHENTICATION_MODE_NONE  rw, insecure, xprtsec=tls, no_root_squash
   ```

### To Require NFS over TLS while Permitting Some Clients to Mount in Plaintext
{% include note.html content="An NFSv4.1 TLS mount&mdash;that a client makes while it has a plaintext NFSv4.1 mount of the same node open&mdash;sends its traffic in plaintext, and a host access rule that requires TLS refuses that traffic. For this reason, you should count a host as moved only when it has no plaintext NFSv4.1 cluster export mounts left and the `findmnt` command shows `xprtsec=tls` for each of its mounts of the cluster. For more information, see [Allowing Plaintext and TLS Mounts on the Same Client](nfs-over-tls-enabling-using.html#allowing-plaintext-and-tls-mounts-on-the-same-client)." %}

When you move clients to NFS over TLS, you can require TLS _only_ from specific hosts that have already moved. Because Qumulo Core applies the first rule that matches a client, you must add a rule that requires TLS for the moved hosts and put it above the rule that matches the other hosts. For example:

| Position | Hosts                                            | Require TLS |
|----------|--------------------------------------------------|-------------|
| 1        | `{{site.exampleNetworkSegment1}}` (moved to TLS) | Yes         |
| 2        | `*`                                              | No          |

To add a rule to the top of the list, run the {% include qq.html command="nfs_modify_export_host_access" %} command with the `add_entry` subcommand and then specify `0` for the `--insert-after` flag. For example:

```bash
qq nfs_modify_export_host_access \
  --export-path /data \
  add_entry \
  --hosts {{site.exampleNetworkSegment1}} \
  --insert-after 0 \
  --require-tls
```

As more hosts move, you can expand the first rule. When most hosts have moved, you can reverse the configuration as follows:

1. Place a rule without the TLS requirement for the hosts that continue to mount in plaintext.

1. Below the first rule, place a rule that requires TLS for all hosts (`*`).

## To Troubleshoot Host Access Rules for an NFS Export
This section explains how to troubleshoot an NFS client that can't mount or access an NFS export.

{% capture multiDNS %}If you use multiple DNS servers, the {% include qq.html command="dns_resolve_hostnames" %} and {% include qq.html command="dns_resolve_ips" %} commands aren&apos;t tenant-aware and might not return the same results as the DNS resolution mechanism in NFS.{% endcapture %}
{% include note.html content=multiDNS %}

1. To view the NFS export's host access rules, run the {% include qq.html command="nfs_get_export" %} command and specify the export path. For example:

   ```bash
   qq nfs_get_export --export-path /
   ```

   {{site.exampleOutput}}

   ```
   ID:          1
   Export Path: /
   Tenant ID:   1
   FS Path:     /
   Description: 
   32bit-mapped fields: None
   Host Access:
   ID  Hosts                          Access Options
   ==  =============================  ============================
   1   user1.accounting.example.com   rw, insecure, no_root_squash
   ```

   In this example, only the `user1.accounting.example.com` host can access the NFS export at `/`.

1. To find the client's IP address, check your Qumulo cluster's logs for a message such as the following:

   ```
   Client {{site.exampleIP2}} is not authorized to use export ExportId(1)
   ```

1. To find the client's hostname, run the {% include qq.html command="dns_resolve_ips" %} command and specify the client's IP address. For example:

   ```bash
   qq dns_resolve_ips --ips {{site.exampleIP2}}
   ```

   {{site.exampleOutput}}

   ```json
   [{
     "hostname": "user2.accounting.example.com",
     "ip_address": "{{site.exampleIP2}}",
     "result": "OK"
   }]
   ```

   In this example, the `{{site.exampleIP2}}` IP address maps to `user2.accounting.example.com`.

1. To troubleshoot the NFS client, you can take one or more of the following steps:

   * Ensure that the NFS client configuration entry is correct.

   * Ensure that your Qumulo cluster's DNS cache isn't out of date (for example, if `{{site.exampleIP2}}` should resolve to `user1.accounting.example.com`). To clear your Qumulo cluster's DNS cache, run the {% include qq.html command="dns_clear_cache" %} command.

   * If the NFS client can access the NFS export but shouldn't be able to, remove the client's IP address from the export's host access rules.

   * If the NFS client can't access the NFS export but should be able to, add the client's IP address to the export's host access rules.

   * To look up `user1.accounting.example.com`, run the {% include qq.html command="dns_resolve_hostnames" %} command and specify the hostname.

     {{site.exampleOutput}}

     ```json
     [{
       "hostname": "user1.accounting.example.com",
       "ip_addresses": ["{{site.exampleIP1}}"],
       "result": "OK"
     }]
     ```

   * Update the host access rules for `user2.accounting.example.com`.


## Optimizing Your System for Reverse DNS Lookups {#optimize-for-reverse-dns}
Qumulo Core checks hostnames by performing a reverse DNS lookup on the cluster. Because continuous reverse DNS lookups can affect system performance, Qumulo Core caches the results on the cluster. Because the cache follows the DNS time to live (TTL), a low TTL can cause cache entries to expire frequently and require new queries.

By increasing the TTL, you can reduce the number of DNS requests that your cluster makes. However, a higher TTL can also cause your cluster to keep outdated results for longer. For the best performance, list your organization's DNS servers first in your DNS configuration.

To bypass DNS, you can set explicit IP address-to-hostname mappings for your cluster by using the {% include qq.html command="dns_set_lookup_overrides" %} command. If Qumulo Core finds an override for an IP address or host, it uses the override instead of the DNS cache.

In the following JSON example, the IP address `{{site.exampleIP2}}` binds to the host `user3.accounting.example.com` explicitly.

```json
{
  "lookup_overrides": [{
    "aliases": ["user3.accounting.example.com"],
    "ip_address": "{{site.exampleIP2}}"
  }]
}
```
