A Qumulo cluster uses a single _cluster certificate_ for every service that encrypts its connections by using Transport Layer Security (TLS): FTP, NFS over TLS, the Qumulo Core Web UI, the Qumulo REST API, and the S3 API. When you replace the cluster certificate, the new certificate applies to all of these services.

Each Qumulo cluster is preconfigured with a self-signed certificate. Because browsers and clients don't trust this certificate, we recommend installing your own. For information about installing a certificate, see [Installing a Signed SSL Certificate on a Qumulo Cluster](../authentication-qumulo-core/installing-signed-ssl-certificate.html).

## Requirements for Installing a Cluster Certificate
In Qumulo Core 7.11.0 (and higher), when you install a cluster certificate, Qumulo Core checks it and refuses a certificate that doesn't meet the following requirements:

* The certificate file and the private key file are in PEM format and the private key isn't password-protected.

* The certificate file contains:
  
  1. The cluster certificate
  
  2. The certificates of the certificate authorities (CAs) that issued it, up to and including the root CA
  
  {% include note.html content="The file can contain at most 10 certificates (including the cluster certificate) and at most 64,000 bytes." %}

* The chain is complete and each certificate in it is within its validity period.

* The validity dates use the encoding that {% include rfc.html rfc='5280' %} requires.

* The private key matches the cluster certificate.

* The key of the cluster certificate is one of the following types:

  * ECDSA on the NIST P-256, P-384, or P-521 curve

  * Ed25519

  * Ed448

  * RSA, 2048 bits or larger

  {% include note.html content="Qumulo Core refuses any other key, such as an RSA key smaller than 2048 bits, an ECDSA key on the P-192 or P-224 curve, or a DSA key." %}

## Requirements that Clients Place on a Cluster Certificate
Because each browser or client that connects to your cluster by using TLS validates the cluster certificate, the certificate must list, in a Subject Alternative Name (SAN) entry, every hostname and IP address that clients use to connect to the cluster. For information about certificate validation, see {% include rfc.html rfc='5280' %}.

For more information about the requirements that NFS clients place on the cluster certificate, see [the Prerequisites section of Enabling and Using NFS over TLS in Qumulo Core](../nfs/nfs-over-tls-enabling-using.html#prerequisites).
