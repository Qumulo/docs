In Qumulo Core 7.11.1 (and higher), the **Explain Access** page of the Qumulo Core Web UI shows whether a user or group can open a file or directory, and if not, what stops them. The page checks each _protocol mount point_ that reaches the file: each SMB share, NFS export, and the REST API.

{% include important.html content="Although the **Explain Access** page lists S3 buckets and FTP servers, Qumulo Core doesn't currently support explaining access for these protocols. For information about access to S3 buckets, see [Managing Access Policies for S3 Buckets in a Qumulo Cluster](../s3-api/managing-access-policies-for-s3-buckets.html)." %}

## Prerequisites
{{site.data.alerts.important}}
<ul>
  <li>To check SMB shares and NFS exports, you must also have the <code>PRIVILEGE_SMB_SHARE_READ</code> and <code>PRIVILEGE_NFS_EXPORT_READ</code> privileges.</li>
  <li>Without the <code>PRIVILEGE_SMB_SHARE_READ</code> privilege, the <strong>Explain Access</strong> page shows SMB shares as <strong>Withheld</strong>.</li>
  <li>Without the <code>PRIVILEGE_NFS_EXPORT_READ</code> privilege, the <strong>Explain Access</strong> page shows NFS exports as <strong>Withheld</strong>.</li>
</ul>
{{site.data.alerts.end}}

To check access, your user must have membership in a Qumulo role with the following privileges.

* `PRIVILEGE_IDENTITY_READ`: Use Qumulo's identity lookup and translation APIs

* `PRIVILEGE_FILE_READ_ACCESS` or `PRIVILEGE_FILE_FULL_ACCESS`: Read the access control lists (ACLs) on the path


## How Explain Access Functionality Works
Qumulo Core runs the same checks that every protocol runs, in the same order:

1. **Identity:** The user and groups that the checks run as

1. **Admission:** Whether the share or export admits the client

1. **Traverse:** Whether the user can traverse each directory on the way to the file

1. **File rights:** The rights that the user has to the file, after any limit (such as a share's permissions) removes some of them

Qumulo Core also lists changes that the cluster refuses for every user, such as writes under a full quota.


## Checking User or Group Access by Using the Qumulo Core Web UI
This section explains how to check user or group access from the **Explain Access** page, from the **Files** page, and as an SMB session.

### To Check a User or Group Access from the Explain Access Page
1. {{site.logIntoWebUI}}

1. Click **Access > Explain Access** and then take the following steps:

   1. In the **Path** section, enter a path (for example, `/Engineering/reports/q3.xlsx`) or a UNC path.

   1. To choose a file or directory, click **Browse&hellip;**.

      {% include note.html content="For a UNC path, Qumulo Core checks only the SMB share in the path." %}

   1. Click **Show protocol mount points**.

      The page lists the protocol mount point that reaches each path.

   1. To check a single protocol mount point, click its name.

   1. In the **Person** section, for **User or trustee**, enter a user or group (for example, `ad:alice`, `alice`, or `uid:1001`).

      {% include note.html content="For a group, Qumulo Core checks a member who belongs to no other groups. An actual member's other groups can give the member more or less access." %}

   1. (Optional) To describe the client (for example, its IP address or its NFS user ID and group IDs), click **More options**.

   1. Click **Explain**.

      The page shows the user's or group's access through each protocol mount point. For information about the results, see [Reading the Results of Explain Access](#reading-the-results-of-explain-access).

### To Check User or Group Access from the Files Page
1. {{site.logIntoWebUI}}

1. Click **Data > Browse Files**.

1. Select a file or directory and click **Explain access**.

   The **Explain Access** page opens and shows your own access.

1. (Optional) To check another user or group, in the **Person** section, enter the user or group and click **Explain**.

### To Check User Access as an SMB Session
An SMB session keeps the groups and privileges that the user has when the session begins. After a change to the user's group membership, an existing session can have different access from the user's current access.

1. [Check the user's access](#to-check-a-user-or-group-access-from-the-explain-access-page).

   The **&lt;user&gt;'s SMB sessions** panel lists the user's open sessions and whether each session's groups and privileges still match the user's.

1. Next to a session, select **Explain as this session**.

   The page shows the access that the session has.


## Reading the Results of Explain Access
The banner at the top of the results summarizes user access. For example:

> `alice` can open `q3.xlsx` through Engineering (SMB)

Below the banner, the **Access for &lt;user&gt;** table has one row for each protocol mount point and protocol. The **Access** column shows one of the following results.

<table>
  <thead>
    <tr>
      <th style="width: 30%;">Result</th>
      <th style="width: 70%;">Meaning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Can read and write</strong></td>
      <td>The user can read and write the file.</td>
    </tr>
    <tr>
      <td><strong>Can read, not write</strong></td>
      <td>The user can read the file, but not write it.</td>
    </tr>
    <tr>
      <td><strong>Limited</strong></td>
      <td>The file grants the user rights that a limit (such as the share's permissions) removes.</td>
    </tr>
    <tr>
      <td><strong>Not admitted</strong></td>
      <td>The share or export doesn't admit the client. The <strong>Why</strong> column gives the reason.</td>
    </tr>
    <tr>
      <td><strong>Stopped at a folder</strong></td>
      <td>The user can't traverse a directory on the path. The <strong>Why</strong> column names the directory.</td>
    </tr>
    <tr>
      <td><strong>No rights at the file</strong></td>
      <td>The user reaches the file but can't read it.</td>
    </tr>
    <tr>
      <td>
        <ul>
          <li><strong>Needs a uid</strong></li>
          <li><strong>Needs an address</strong></li>
        </ul>
      </td>
      <td>
        <ul>
          <li>The NFS check requires a user ID (UID) for the user. Under <strong>More options</strong>, enter the UID.</li>
          <li>A rule depends on the client's address. Under <strong>More options</strong>, enter the address.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><strong>Doesn't reach</strong></td>
      <td>The path isn't under this share or export.</td>
    </tr>
    <tr>
      <td><strong>Withheld</strong></td>
      <td>Because you lack the privilege to read this kind of protocol mount point, the user's access is unknown.</td>
    </tr>
  </tbody>
</table>

To see each check for a row, click the row. To change the permissions or settings that block the user's access, click the {% include shared_inline_image.html alt="Edit" file="shared-images/admin-guides/edit.png" max-width="40" %} icon next to the directory, share, or export.
