Welcome to the VIR1_BACKUP wiki!

[Lifecycle Policy for Snapshot and AMI PoC](wiki/Lifecycle-Policy-for-Snapshot-and-AMI-PoC)


## To find instance from an AMI
We have not found a direct way provided by AWS to find the source of an AMI.

The solution was to store the ID of the instance in a "source" tag for our AMI. In this way it is possible to apply a filter by indicating the instance ID
![image](https://user-images.githubusercontent.com/89458518/174477382-69e30d19-bd31-4ea4-b9ce-ff3887697c14.png)

