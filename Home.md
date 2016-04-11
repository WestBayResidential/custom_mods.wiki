# Wiki West Bay 

## Repository: custom_mod

## Deployment Stuff
### Creating A New LMS Host
You can create a new instance of the LMS host (initially named _dev2wblms_) by spinning it up from a snapshot image of the working host. 

To make a snapshot image of the LMS host:
* ensure that there are no users on the LMS system (they'll be interrupted)
* make an ssh connection to the host and halt the system with the command `sudo shutdown -h now`
* after the platform's shut down, use the Digital Ocean user interface to generate the snapshot. 

Note that the creation process may take 1-2 hrs, and can't be interrupted once launched.

To differentiate the snapshot images, I've named them using the form:

     snap_hostname_yyyymmdd_hhss

Since the West Bay LMS installation is complete on a single platform, the snapshot image is a complete clone of the system _at the time the snapshot is made_, including the state of the database at that moment. If you reconstitute the LMS from a snapshot image, remember that while the functionality will be completely restored, the data in the database may not be as up-to-date, and you'll need to apply some sort of database update to ensure its accuracy and timeliness.