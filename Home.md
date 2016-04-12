# Repository: custom_mod

## Purpose
Given the customized components that are maintained in this repository, I think that this is also a convenient place to locate notes regarding various system administration tasks that are related to the LMS' operation on the Digital Ocean platform. Please be aware that it may take some time before this wiki is comprehensive and complete, but it gives us a single, accessible, organized location to bring together information useful in the continuing operation of the West Bay LMS.

## Operations Stuff 

### Digital Ocean Overview
Digital Ocean is the cloud services provider that we use to host several platforms dedicated to supporting West Bay's applications. All of the platforms are created under the Augury Network Advisors account, and the monthly subscription costs are invoiced as pass-through charges with no uplift attached.

There are four platforms in use, with slight variations in their configurations.

| Hostname | Purpose | RAM | Disk | Region |
| --- | --- | --- | --- | --- |
| dev2wblms | Production instance of West Bay LMS | 2 GB | 40 GB | NYC3 |
| devwblms | Mirror to production LMS; development/testing | 1 GB | 30 GB | NYC2 |
| devtmri | West Bay website on Wordpress | 512 MB | 20 GB | NYC2 |
| wbrswordpress-2 | clone of WB on WP site | 512 MB | 20 GB | NYC2 |


### Automatic Droplet Backups
The host droplet *dev2wblms* has been configured to have a snapshot automatically taken every 7 days, and the last 4 backups are retained in a round-robin, giving us a restore point of up to 4 weeks. The automatic backup images can be used to create a new droplet instance as a clone of the backed-up host image through the Digital Ocean user interface.

### Creating An LMS Host Snapshot
You can create a new instance of the LMS host (initially named _dev2wblms_) by spinning it up from a snapshot image of the working host. This is a pretty fast way of restoring the LMS following some disaster, but it requires that you make a snapshot of the working LMS instance after any kind of substantive changes to the platform so that you're able to restore all of its functionality.

To make a snapshot image of the LMS host:
* ensure that there are no users on the LMS system (they'll be interrupted)
* make an ssh connection to the host and halt the system with the command `sudo shutdown -h now`
* after the platform's shut down, use the Digital Ocean user interface to generate the snapshot (after signing into DO, go to `Images >> Snapshots` and supply the droplet (i.e. platform) name, along with a name for the resulting snapshot file. Note that the creation process may take 1-2 hrs, and can't be interrupted once launched. To differentiate the snapshot images, I've been naming the files using the form:

     snap_hostname_yyyymmdd_hhss

### Updating the LMS Database

Since the West Bay LMS installation is complete on a single platform, a snapshot image is a complete clone of the system _at the time the snapshot is made_, including the state of the database at that moment. Remember, though, that if you reconstitute the LMS from a snapshot image, although the functionality will be completely restored, the data in the database may not be as up-to-date, and you'll need to apply some sort of database update to ensure its accuracy and timeliness.

