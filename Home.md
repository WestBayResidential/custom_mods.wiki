# Wiki West Bay 

## For Repository: custom_mod

### Creating An LMS Host Snapshot
You can create a new instance of the LMS host (initially named _dev2wblms_) by spinning it up from a snapshot image of the working host. This is a pretty fast way of restoring the LMS following some disaster, but it requires that you make a snapshot of the working LMS instance after any kind of substantive changes to the platform so that you're able to restore all of its functionality.

To make a snapshot image of the LMS host:
* ensure that there are no users on the LMS system (they'll be interrupted)
* make an ssh connection to the host and halt the system with the command `sudo shutdown -h now`
* after the platform's shut down, use the Digital Ocean user interface to generate the snapshot (after signing into DO, go to `Images >> Snapshots` and supply the droplet (i.e. platform) name, along with a name for the resulting snapshot file. Note that the creation process may take 1-2 hrs, and can't be interrupted once launched. To differentiate the snapshot images, I've been naming the files using the form:

     snap_hostname_yyyymmdd_hhss

### Updating the LMS Database

Since the West Bay LMS installation is complete on a single platform, a snapshot image is a complete clone of the system _at the time the snapshot is made_, including the state of the database at that moment. Remember, though, that if you reconstitute the LMS from a snapshot image, although the functionality will be completely restored, the data in the database may not be as up-to-date, and you'll need to apply some sort of database update to ensure its accuracy and timeliness.

