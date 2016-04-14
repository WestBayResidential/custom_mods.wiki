### Digital Ocean Overview
Digital Ocean (D/O) is the cloud services provider that we use to host several platforms dedicated to supporting some of West Bay's cloud-based applications. In D/O, an instance of a virtual platform is referred to as a **droplet**.

All of the D/O droplets are created under the Augury Network Advisors account, and the monthly subscription costs are invoiced as pass-through charges with no uplift attached.

As of this writing (2016-04-14) there are four droplets in use, with slight variations in their configurations.

| Hostname | Purpose | RAM | Disk | Region |
| --- | --- | --- | --- | --- |
| dev2wblms | Production instance of West Bay LMS | 2 GB | 40 GB | NYC3 |
| devwblms | Mirror to production LMS; development/testing | 1 GB | 30 GB | NYC2 |
| devtmri | West Bay website on Wordpress | 512 MB | 20 GB | NYC2 |
| wbrswordpress-2 | clone of WB on WP site | 512 MB | 20 GB | NYC2 |

### Backup Strategy - Droplet Snapshots

We can create a new, but identical, instance of the LMS host (**dev2wblms**) by spinning it up from a snapshot image that's made from an existing working host. This gives us a pretty efficient way of restoring the LMS to operation, if we encounter a problem that prevents the production LMS site from working.

### Automatic LMS Host Snapshots

The host droplet **dev2wblms** has been configured to have a snapshot automatically taken every 7 days. Furthermore, the last 4 backups are retained in a round-robin queue, giving us a restore point of up to 4 weeks. The automatic backup images can be used to create a new droplet instance as a clone of the backed-up host image through the Digital Ocean user interface.

### Manually Creating An LMS Host Snapshot

To ensure that a _restored_ instance of the LMS is an accurate replicate of the original site -- with all of its functionality -- we must make a snapshot of the working LMS instance after any kind of substantive change is made to the LMS host's software or configuration.

To make a snapshot image of the LMS host:
* ensure that there are no users on the LMS system (they'll be interrupted)
* make an ssh connection to the host and halt the system with the command `sudo shutdown -h now`
* after the platform's shut down, use the Digital Ocean user interface to generate the snapshot (after signing into DO, go to `Images >> Snapshots` and supply the droplet name, along with a name for the resulting snapshot file. Note that the creation process may take 1-2 hrs, and can't be interrupted once launched. To differentiate the snapshot images, I've been naming the files using the form:

`     snap_hostname_yyyymmdd_hhss`

### LMS Database Backups

It is important to understand that the entire West Bay LMS installation in the cloud is completely contained on a single droplet. Consequently, whenever a snapshot is made, it is a complete clone of the system _at the time the snapshot is made_, and that includes the state of the database _at that moment_.

If there's any subsequent activity in the LMS *after* the snapshot is made, it will result in changes to the LMS' database that will *not be captured* in the snapshot's image, or at least until the _next_ snapshot image is created. 

We'll need to remember, then, that if we restore the LMS to operation from a snapshot image, although the functionality will be completely restored, the data in the database may not be as up-to-date. To restore the database as well, in a restored LMS instance, we'll need to separately apply a database update from a backup copy.

### Automatic Backups of LMS Databases

The utility `automysqlbackup` is installed on **dev2wblms** and is run as a cron job nightly, at 11:00PM.

The utility makes incremental backups of _all_ of the schema that are included in the **mysql** database installed there, including:
* information_schema
* moodle
* performance_schema
* test
