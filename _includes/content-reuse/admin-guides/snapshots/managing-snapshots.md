{% include important.html content="Creating a single snapshot policy at the root level (/) can potentially cause an issue when Qumulo Core attempts to remove data which no snapshots reference to reclaim space when the Qumulo cluster's capacity is used fully. We recommend creating multiple snapshot policies for individual directories. If your organization has a requirement for creating a single root-level snapshot policy, make sure that your cluster always has some free space available." %}

## Managing Snapshots by Using the Qumulo Core Web UI
This section explains how to create on-demand snapshots and snapshot policies, view and search for existing snapshots, and delete snapshots by using the Qumulo Core Web UI.

### To Create an On-Demand Snapshot
1. {{site.logIntoWebUI}}

{{page.varSaved}}

1. On the **Saved Snapshots** page, in the upper right, click **Take Snapshot**.

1. In the **On Demand Snapshot** dialog box, take the following steps:

   1. Enter the **Snapshot Name**.

   1. For **Apply to Directory**, enter the directory to snapshot.

   1. For **Delete Snapshot**, specify whether Qumulo Core should never delete the snapshot or delete it after a specified time period.
 
   1. Click **Save**.

### To Create a Snapshot Policy
1. {{site.logIntoWebUI}}

1. Click **Data > Snapshot Policies**.

1. On the **Snapshot Policies** page, in the upper right, click **Create Policy**.

1. On the **Create Snapshot Policy** page:

   1. Enter the **Policy Name**.
   
   1. For **Apply to Directory**, enter the directory to snapshot.
   
   1. In the **Run Policy on the Following Schedule** section, specify the snapshot frequency and when to delete snapshots.

   1. Click **Enable policy upon creation**.
 
   1. Click **Create Policy**.

### To Associate a Lock Key with a Snapshot Policy
You can use a single _lock key_ (private key) with multiple snapshot policies, or use a unique lock key for each snapshot policy.

1. {{site.logIntoWebUI}}

1. Click **Data > Snapshot Policies**.

1. On the **Snapshot Policies** page, next to a policy, click {% include shared_inline_image.html alt="Pagination controls" file="shared-images/admin-guides/vertical-ellipsis.png" max-width="40" %} **&gt; Edit Policy**.

1. On the **Edit Snapshot Policy** page, in the **Enable Snapshot Locking by Using a Lock Key** section, select **Enable snapshot locking with lock key &lt;your-key-name&gt; (ID: &lt;N&gt;)** and then click **Save**.

   Qumulo Core begins to lock all new snapshots that the policy creates with the specified lock key.

   {% include note.html content="Snapshots created prior to this configuration remain unlocked." %}

For more information, see <a href="../cryptographic-key-management/managing-security-keys.html">Managing Security Keys in the Qumulo File System Key Store</a>. {{site.protectingData.lockKeyPolicyExamples}}

### To View Existing Snapshots
The **Snapshots** page lets you navigate a large number of snapshots.

1. {{site.logIntoWebUI}}

{{page.varSaved}}

1. {{page.var433Only}} if you have more than 50 snapshots, use {% include shared_inline_image.html alt="Pagination controls" file="shared-images/admin-guides/snapshots/managing-snapshots-pagination.png" max-width="40" %} to navigate the snapshot pages.

   You can also use the controls at the bottom of the table to navigate to a specific page or change the number of rows for each page.

### To Find a Specific Snapshot
{{page.var433Only}} you can search for a specific snapshot by name, creation time, and so on.

1. {{site.logIntoWebUI}}

{{page.varSaved}}

1. At the top of the table, click **enable filters**.

   The **Search...** field appears.

1. Enter a search query.

   The table rows match your query as you type.

1. (Optional) To disable filtering, click **disable filters**.

### To Delete a Single Snapshot
1. {{site.logIntoWebUI}}

{{page.varSaved}}

1. On the right side of a snapshot's row, click {% include shared_inline_image.html alt="Delete icon" file="shared-images/admin-guides/snapshots/managing-snapshots-delete.png" max-width="25" %}.

### To Delete Multiple Snapshots
{{page.var433Only}} you can delete multiple snapshots at once.

1. {{site.logIntoWebUI}}

{{page.varSaved}}

1. On the left side of the table, select every snapshot to delete.

   When you select more than one row, the **Bulk Delete** button appears.

1. When you finish selecting snapshots, click **Bulk Delete**.

{% include note.html content="Because all selection and deletion controls operate only on the current page, it isn't possible to delete a snapshot accidentally if it isn't listed on the current page." %}


## Managing Snapshots by Using the qq CLI
This section explains how to create snapshots on a schedule, create a snapshot with an expiration time, and modify a snapshot's expiration time by using the `qq` CLI.

{% include important.html content="Creating and modifying snapshot policies with an associated lock requires the `SNAPSHOT_LOCK` permission in addition to policy permissions." %}

### Creating Snapshots on a Schedule by Using a Snapshot Policy {#create-snapshot-with-policy}
Run the {% include qq.html command="snapshot_create_policy" %} command to create a snapshot policy and specify one of the following intervals at which Qumulo Core takes and deletes snapshots:

* `hourly_or_less`
* `daily`
* `monthly`
* `yearly`

In the following example, we create a policy named `every_day` that takes a snapshot every midnight in the Pacific time zone and retains the snapshot for two days. Every new snapshot that this policy creates is locked with a key named `my-key-name`.  {{page.varSeeLockUnlock}}

{% include note.html content="The `timezone` flag uses values from the [tz database](https://en.wikipedia.org/wiki/Tz_database). If you don't specify a time zone, the snapshot policy uses UTC time." %}

```bash
qq snapshot_create_policy daily \
  --name every_day \
  --days-of-week all \
  --at 00:00 \
  --timezone America/Los_Angeles \
  --time-to-live 7days
  --lock-key my-key-name
```

Run the {% include qq.html command="snapshot_modify_policy" %} command and specify one of the following actions for modifying an existing snapshot scheduling policy:

* `change_to_hourly_or_less`
* `change_to_daily`
* `change_to_monthly`
* `change_to_yearly`
* `modify_non_schedule_fields`

In the following example, we change a previously created policy with ID `1` to a policy named `hourly` that takes a snapshot every hour, but only during business hours (Monday to Friday, 8am to 6pm in the Pacific time zone), and retains snapshots for two days. Every new snapshot that this policy creates is unlocked (previously created snapshots remain locked). {{page.varSeeLockUnlock}}

```bash
qq snapshot_modify_policy change_to_hourly_or_less \
  -i 1 \
  --name hourly \
  --period 1hours \
  --days-of-week MON,TUE,WED,THU,FRI \
  --start-time 08:00 \
  --end-time 18:00 \
  --timezone America/Los_Angeles \
  --time-to-live 2days
  --clear-lock-key
```

{% include tip.html content="To view the arguments specific to individual schedules, run any command with the `-h` flag." %}

### Creating an On-Demand Snapshot with an Expiration Time
Run the `qq_snapshot_create_snapshot` command to specify an expiration date or expiration time before Qumulo Core deletes the snapshot.

{% include note.html content="If you don't specify an expiration date or expiration time before deletion, Qumulo Core never deletes the snapshot." %}

In the following example, the snapshot expires on December 31, 2030, at midnight, in UTC time.

```bash
qq snapshot_create_snapshot \
  --expiration 2030-12-31T00:00:00Z
```

In the following example, Qumulo Core deletes the snapshot in one year from the snapshot's creation time.

```bash
qq snapshot_create_snapshot \
  --time-to-live 12months
```

### Modifying a Snapshot's Expiration Time
Run the {% include qq.html command="snapshot_modify_snapshot" %} command and specify the snapshot ID from the **Saved Snapshots** page in the Qumulo Core Web UI (for example, for the `1234567_replication_from_prod` snapshot, the ID is `1234567`).

In the following example, the snapshot with ID `1234567` never expires.

```bash
qq snapshot_modify_snapshot \
  -i 1234567
  -e ''
```
