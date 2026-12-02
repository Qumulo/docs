NFS over TLS encrypts NFSv3 and NFSv4.1 traffic in transit by using Transport Layer Security (TLS) 1.3, according to {% include rfc.html rfc='9289' %}. This section explains how to configure your Qumulo cluster and your Linux clients to encrypt NFS traffic by using NFS over TLS and how to require TLS for specific hosts.

In Qumulo Core 7.11.0 (and higher), Linux NFS clients can mount NFS exports over TLS, which a Qumulo cluster permits by default.

{{site.data.alerts.important}}
<ul>
  <li>To use NFS over TLS, you must <a href="../authentication-qumulo-core/installing-signed-ssl-certificate.html">install your own cluster certificate</a>.</li>
  <li>A new Qumulo cluster has a self-signed certificate for <code>localhost</code>. No NFS client trusts this certificate and no client mounts by the name <code>localhost</code>. Until you install your own certificate, every TLS mount fails.</li>
  <li>An NFSv4.1 client can mount with a <a href="../kerberos/kerberos-with-qumulo-core.html">Kerberos</a> security flavor and the <code>xprtsec=tls</code> option. However, because NFS over TLS encrypts the same traffic, we don't recommend combining it with Kerberos by using the <code>sec=krb5p</code> option.</li>
</ul>
{{site.data.alerts.end}}

## How Qumulo Core Refuses Plaintext NFS Calls
When [a host access rule requires TLS](configuring-troubleshooting-host-access-rules-nfs-exports.html#require-tls), Qumulo Core refuses the plaintext NFS calls of the hosts that the rule matches.

{{site.data.alerts.important}}
<ul>
  <li>On NFSv4.1, because writes into the client's page cache and the <code>close()</code> system call still succeed, the client can lose any writes that it hasn't yet sent to the cluster.</li>
  <li>If a host access rule refuses a plaintext mount, mount the export by using the <code>xprtsec=tls</code> option, or change the host access rule that matches the client.</li>
  <li>
    <p>Host access rules that require TLS never refuse Mount Protocol (MOUNT), Network Lock Manager (NLM), Network Status Monitor (NSM), or <em>port mapper calls</em> (<code>rpcbind</code> requests). Even for a TLS mount, the Linux client sends MOUNT calls and NLM lock calls over separate plaintext connections.</p>
    <p>Because refusing these calls can break every NFSv3 TLS mount, the <code>showmount -e</code> command still lists the export and the MOUNT call of a plaintext NFSv3 mount succeeds before its first NFS call fails.</p>
  </li>
  <li>Because NFSv3 calls over RDMA or UDP can't use TLS, a host access rule that requires TLS refuses all of them. If your Qumulo cluster doesn't support NFS over TLS, no client can enable TLS and host access rules that require TLS refuse every NFS call from any host that they match.</li>
</ul>
{{site.data.alerts.end}}

* **NFSv3:** Qumulo Core answers each plaintext NFS call with the `NFS3ERR_ACCES` error code, which the Linux client reports as `Permission denied`. A new plaintext mount of the export fails with an error message similar to the following example:

  ```
  mount.nfs: access denied by server while mounting cluster.example.com:/data
  ```

  On a plaintext mount that is already open, the next `close()`, `fsync()`, or `stat()` system call fails with the `Permission denied` error message.

* **NFSv4.1:** Qumulo Core answers each plaintext NFS call with the `NFS4ERR_WRONGSEC` error code. A new plaintext mount of the export fails with an error message similar to the following example:

  ```
  mount.nfs: Operation not permitted for cluster.example.com:/data on /mnt/data
  ```

  On a plaintext mount that is already open, reads and the `fsync()` and `stat()` system calls fail with the `Operation not permitted` error message.

### What TLS Protects in Qumulo Core
{% include important.html content="To protect a directory, you must require TLS from each export through which clients can reach it." %}

When a host access rule that requires TLS matches a host, TLS protects the NFSv3 and NFSv4.1 calls and replies that carry your data and metadata. The following traffic remains in plaintext:

* MOUNT calls and the export's root file handle within the MOUNT reply

* NLM `LOCK`, `TEST`, and `UNLOCK` calls and the file handles within them

* NLM callbacks and NSM notifications that the cluster sends to clients

* The export names that the NFSv4.1 pseudo-root lists

As with every setting of a host access rule, a TLS requirement applies to the export that the client mounts. If an export without the TLS requirement contains the directory of another export that requires TLS, a client that mounts the outer export reaches the inner export's files in plaintext. Similarly, a second export of the same directory serves its files under its own host access rules.


## Prerequisites
This section lists the prerequisites for enabling and using NFS over TLS.

* Qumulo Core 7.11.0 (or higher)

* Linux NFS clients that meet the following criteria:
  {: #client-requirements}

  * RPC-with-TLS support in the kernel, for example in:

    * Debian 13 (or higher)

    * Linux 6.5 (or higher)

    * Red Hat Enterprise Linux (RHEL) 9.4 (or higher)

    * Ubuntu 24.04 (or higher)

  * The `tls` kernel module

    {% include note.html content="Ubuntu 24.04 loads this kernel module automatically when a client starts a TLS mount." %}

  * The `tlshd` d&aelig;mon from the `ktls-utils` package, installed and running.

    {% include important.html content="To mount by IP address, ensure that a reverse DNS lookup of the address returns a hostname that the cluster certificate lists. The `tlshd` d&aelig;mon from the `ktls-utils` 0.9 package (the version in Ubuntu 24.04) checks the certificate against this hostname but ignores the address." %}

    To install the package and start the d&aelig;mon, run the command for your client's operating system:

    * **Debian and Ubuntu:** `sudo apt install ktls-utils && sudo systemctl enable --now tlshd`

    * **RHEL:** `sudo dnf install ktls-utils && sudo systemctl enable --now tlshd`

* A cluster certificate that meets the [cluster certificate requirements](../encryption-in-transit/cluster-certificate-requirements.html) and lists, in a Subject Alternative Name (SAN) entry, a hostname that resolves to the Qumulo cluster

  To view your cluster certificate, run the <code>openssl x509 -in cluster.pem -noout -text</code> command.

  {{site.data.alerts.note}}
  <ul>
    <li>Because a single cluster certificate serves every tenant on your cluster, the certificate must list every hostname that any tenant's clients use for mounts and every tenant's clients can read all of these hostnames.</li>
    <li>
      When you replace the cluster certificate:
      <ul>
        <li>A client that doesn't trust the new certificate continues to work only until its connection reopens. Its next operation then fails immediately with the <code>Permission denied</code> error message. NFSv4.1 clients retry the handshake in the background about once a second and the next operation succeeds without a remount as soon as the client trusts the new certificate.</li>
        <li>All nodes in the cluster begin to use the new certificate as soon as the {% include qq.html command="ssl_modify_certificate" %} command completes. New TLS handshakes use the new certificate and connections that already use TLS keep the previous certificate until they close.</li>
        <li>The new certificate applies to FTP, NFS over TLS, the Qumulo Core Web UI, the Qumulo REST API, and the S3 API.</li>
        <li>To check that a client trusts the new certificate, mount an NFS export over TLS from the client.</li>
      </ul>
    </li>
    <li>For information about installing a cluster certificate, see <a href="../authentication-qumulo-core/installing-signed-ssl-certificate.html">Installing a Signed SSL Certificate on a Qumulo Cluster</a>.</li>
  </ul>
  {{site.data.alerts.end}}

* The certificate of the certificate authority (CA) that signed the cluster certificate (the _cluster CA certificate_), in each client's system trust store
  {: #add-cert-to-trust-store}

  To add the cluster CA certificate to the system trust store, take the step for your client's operating system:

  * **Debian and Ubuntu:** Copy the PEM certificate with the `.crt` extension to `/usr/local/share/ca-certificates/` and then run the `update-ca-certificates` command.

  * **RHEL:** Copy the PEM certificate to `/etc/pki/ca-trust/source/anchors/` and then run the `update-ca-trust` command.

  To check that the cluster CA certificate verifies the cluster certificate, run the <code>openssl verify -CAfile ca.pem cluster.pem</code> command.

  {% include note.html content="If a different CA signs a replacement cluster certificate, add the new cluster CA certificate to each client's system trust store before you install the replacement certificate." %}

  
## To Mount an NFS Export Over TLS
1. To mount the export, run the `mount` command with the `xprtsec=tls` option and then specify the hostname that the cluster certificate lists. For example:

   ```bash
   sudo mount -t nfs \
     -o nfsvers=4.1,xprtsec=tls \
     cluster.example.com:/data \
     /mnt/data
   ```

   For NFSv3, use the `nfsvers=3` option. You can combine the `xprtsec=tls` option with other mount options, such as `nconnect=16`.

1. To check that the mount uses TLS, run the `findmnt` command. For example:

   ```bash
   findmnt -t nfs,nfs4 -o TARGET,SOURCE,OPTIONS
   ```

   {{site.exampleOutput}} In the following example, `xprtsec=tls` indicates that the mount uses TLS.

   ```
   TARGET     SOURCE                     OPTIONS
   /mnt/data  cluster.example.com:/data  rw,relatime,vers=4.1,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,xprtsec=tls,clientaddr={{site.exampleIP5}},local_lock=none,addr={{site.exampleIP1}}
   ```


## To Repair a Failed TLS Mount
Begin by checking the error message that the `mount` command returns.

<table>
  <thead>
    <tr>
      <th style="width:30%">Error Message</th>
      <th style="width:20%">Cause</th>
      <th style="width:50%">Resolution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>mount.nfs: access denied by server while mounting cluster.example.com:/data</code></td>
      <td>The client rejects the cluster certificate or the cluster refuses the mount.</td>
      <td>
        On the client, run the <code>journalctl -u tlshd</code> command. {{site.exampleOutput}}
<pre><code>tlshd[11334]: Certificate signer not found.
tlshd[11334]: Handshake with 'cluster.example.com' ({{site.exampleIP1}}) failed</code></pre>
        {{site.data.alerts.note}}
        <ul>
          <li>Because the <code>mount.nfs</code> command reports every <code>Permission denied</code> error from the kernel as <code>access denied by server</code> (even when the client itself rejects the cluster certificate), you must examine the <code>tlshd</code> d&aelig;mon's log for the actual cause.</li>
          <li>If the <code>tlshd</code> d&aelig;mon logs a successful handshake, the cluster refuses the mount for another reason (for example, because of a host access rule). For information about host access rules, see <a href="configuring-troubleshooting-host-access-rules-nfs-exports.html">Configuring and Troubleshooting Host Access Rules for NFS Exports in Qumulo Core</a>.</li>
        </ul>
        {{site.data.alerts.end}}
        The following error messages indicate that the client rejects the cluster certificate:
        <ul>
          <li><code>Certificate owner unexpected.</code> The client mounts the export by using a hostname that the cluster certificate doesn't list. When the log shows the <code>'unknown'</code> name, the client mounts the export by using an IP address and a reverse DNS lookup of the address returns no hostname. Add this hostname to the cluster certificate or mount the export by using a hostname that the certificate lists.</li>
          <li><code>Certificate signature failure.</code> The client might trust an older certificate with the same name (for example, the cluster's original self-signed certificate). Add the cluster CA certificate to the client's system trust store.</li>
          <li><code>Certificate signer not found.</code> The client's system trust store doesn't contain the cluster CA certificate. <a href="#add-cert-to-trust-store">Add the cluster CA certificate to the client's system trust store</a>.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><code>mount.nfs: an incorrect mount option was specified</code></td>
      <td>The client's kernel doesn't recognize the <code>xprtsec</code> option.</td>
      <td>Use a kernel that meets the <a href="#client-requirements">client requirements</a>.</td>
    </tr>
    <tr>
      <td><code>mount.nfs: Protocol not supported for cluster.example.com:/data on /mnt/data</code></td>
      <td>The client or the cluster can't start TLS.</td>
      <td>
        <ol>
          <li>On the client, to check that the <code>tls</code> kernel module is loaded and that the <code>tlshd</code> d&aelig;mon is running, run the <code>lsmod | grep tls</code> and <code>systemctl status tlshd</code> commands.</li>
          <li>If the <code>lsmod</code> command shows no <code>tls</code> module, to load the module now and at every boot, run the <code>sudo modprobe tls && echo tls | sudo tee /etc/modules-load.d/tls.conf</code> command and then mount the export again.</li>
          <li>
            <p>If the <code>tls</code> kernel module is loaded and the <code>tlshd</code> d&aelig;mon is running, your cluster might not offer NFS over TLS. In this scenario, no handshake starts and the <code>tlshd</code> d&aelig;mon logs nothing.</p>
            <p>To find out whether your cluster offers NFS over TLS, {{site.contactQumuloCare}}.</p>
          </li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>


## To Move a Client from Plaintext NFS to NFS over TLS
{{site.data.alerts.important}}
<ul>
  <li>Because Qumulo Core doesn't keep a list of the clients that still mount in plaintext, you must check each client before you require TLS.</li>
  <li>To undo the move, clear the TLS requirement from the host access rules and then remount the clients without the <code>xprtsec=tls</code> option. If you remount the clients first, the cluster refuses each client that you remount in plaintext.</li>
  <li>For information about requiring TLS only for the clients that have already moved, see <a href="configuring-troubleshooting-host-access-rules-nfs-exports.html#to-require-nfs-over-tls-while-permitting-some-clients-to-mount-in-plaintext">To Require NFS over TLS while Permitting Some Clients to Mount in Plaintext</a>.</li>
</ul>
{{site.data.alerts.end}}

1. On the client, unmount every plaintext mount of the cluster (regardless of the name or IP address that the mount uses) and then mount each export again by using the `xprtsec=tls` option.

1. To check that each mount uses TLS, run the `findmnt` command on the client. Each mount of the cluster must show the `xprtsec=tls` option.

1. In the host access rules of each NFS export, [require TLS](configuring-troubleshooting-host-access-rules-nfs-exports.html#require-tls) for the hosts that you moved.


## To Allow Plaintext and TLS Mounts on the Same Client
{{site.data.alerts.important}}
<ul>
  <li>To avoid sending TLS traffic in plaintext, mount all of a client's NFSv4.1 mounts of a cluster in the same way: either all with TLS or all in plaintext.</li>
  <li>A Linux client can send the traffic of an NFSv4.1 TLS mount in plaintext without reporting an error.</li>
  <li>Only <a href="configuring-troubleshooting-host-access-rules-nfs-exports.html#require-tls">host access rules that require TLS</a> cause the cluster to refuse this plaintext traffic.</li>
  <li>NFSv3 mounts use their own connections and never share connections.</li>
</ul>
{{site.data.alerts.end}}

When a Linux client mounts the same cluster node more than once over NFSv4.1, every mount uses the connection of the first mount, regardless of its `xprtsec` option. Qumulo has observed this behavior on Linux kernel 7.0.

* **A plaintext mount after a TLS mount:** Because the mount uses the TLS connection, its traffic is encrypted. If the client later can't use TLS (for example, because it no longer trusts the cluster certificate), both mounts fail when the connection reopens.

* **A TLS mount after a plaintext mount:** The TLS handshake completes, but the mount sends its traffic over the plaintext connection. The `findmnt` command doesn't show the `xprtsec=tls` option for this mount.


## Known Limits
Qumulo's implementation of NFS over TLS currently supports:

* Linux clients that meet the [client requirements](#client-requirements)

  {% include note.html content="We've tested Ubuntu 24.04 with kernel 6.8 or 7.0." %}

* NFS over TLS with NFSv3

* NFS over TLS with NFSv4.1

Qumulo Core doesn't currently support:

* Linux clients with default TLS negotiation

  {% include note.html content="Linux clients don't negotiate TLS by default, even when your cluster supports NFS over TLS. To use NFS over TLS, a client must mount by using the `xprtsec=tls` option." %}

* Mutual TLS (where the cluster also authenticates the client)

* NFS over TLS with NFS over RDMA

* NFS over TLS with NFSv3 over UDP
