# Create a policy for Snapshots
## Where to start
In the AWS console, under the Elastic Block Store section, you will find Lifecycle Manager. From here you can go to the "Create a lifecycle policy" button
![](https://zupimages.net/up/22/24/bge2.jpg)

## Choose the policy type
The next step is to choose the resources. In this case, we want to create a policy for snapshots, so it's "EBS snapshot policy".
![](https://zupimages.net/viewer.php?id=22/24/m2d6.jpg)

## Define the settings
Now we need to define the specific parameters of our policy.
You must first define whether you want to do volume or instance snapshots. Then choose one or more tags. The policy will apply to all resources specified containing this tag.
![](https://zupimages.net/up/22/24/6lm0.jpg)

Next you need to give a description to your policy.
![](https://zupimages.net/up/22/24/ijub.jpg)

Then you need to associate the policy with an IAM role that has the necessary permissions.
![](https://zupimages.net/up/22/24/85c7.jpg)

After that, you can add tags to your **policy**, if you wish.
![](https://zupimages.net/up/22/24/7sxo.jpg)

And finally, you can define whether it will be enabled or not.
![](https://zupimages.net/up/22/24/dwno.jpg)


## Add schedule
This section allows you to decide when snapshots will be created and deleted. A policy can have up to 4 schedules. 
You can of course name your plans.
The big question is how often you want to create them. For this you have different scales: daily, weekly, monthly or yearly. 

Then you have to choose the type of retention you want. There are two possibilities.
The first is the total number of Snapshots you want to keep from this schedule. So if you make a snapshot every 4 hours, and you decide to keep 3, as soon as you need to make a fourth one, the first one will be deleted, so you won't have any snapshot older than 12 hours.

The other possibility is to define an age, and as soon as a snapshot is older than this, X days/weeks/months/years, it will be deleted
![](https://zupimages.net/up/22/24/8lj2.jpg)

### Advanced settings - optional

For our test we did not use them, but there are optional parameters. They allow you to add tags to the created snapshots, copy the snapshots to other regions, share them with other users, or that the volume created by them instantly deliver all of their provisioned performance.