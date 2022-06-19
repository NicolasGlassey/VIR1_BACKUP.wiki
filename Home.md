Welcome to the VIR1_BACKUP wiki!

# Dev Team Backup and Archive

[Lifecycle Policy for Snapshot and AMI PoC](wiki/Lifecycle-Policy-for-Snapshot-and-AMI-PoC)

## Purpose
Your development team will have the goal of archiving an existing infrastructure, both for legal and practical reasons. Example of features to develop:

* Archive all instances of a vpc.
* Extract images for import into vm ware.
* Perform a backup rotation (beyond a certain duration, delete the backup).
* Delete a whole vpc.

## Technical aspect

### AMI
**Find instance from an AMI**
We have not found a direct way provided by AWS to find the source of an AMI.

The solution was to store the ID of the instance in a "source" tag for our AMI. In this way it is possible to apply a filter by indicating the instance ID
![image](https://user-images.githubusercontent.com/89458518/174477382-69e30d19-bd31-4ea4-b9ce-ff3887697c14.png)

**Side effect**

During the process of creating an AMI, a snapshot is automatically taken by AWS.
On deleting an AMI with "DeregisterImageCommand", the AMI is deleted but not the snapshot linked to it.

### VIR1_CORE

The VIR1_CORE package is currently only implemented in AMIHelper and InstanceHelper. The Exists method and the logger are well used


