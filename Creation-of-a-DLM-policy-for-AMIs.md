# Create a policy for AMIs
## Where to start
In the AWS console, under the Elastic Block Store section, you will find Lifecycle Manager. From here you can go to the "Create a lifecycle policy" button
![](https://zupimages.net/up/22/24/bge2.jpg)

## Choose the policy type
The next step is to choose the resources. In this case, we want to create a policy for AMIs, so it's "EBS-backed AMI policy".
![](https://zupimages.net/up/22/24/xsfc.jpg)

## Define the settings
Now we need to define the specific parameters of our policy.
First you have to specify which tag should contain the resources concerned by the policy. The policy will apply to them.

![](https://zupimages.net/up/22/24/4ihd.jpg)

Next you need to give a description to your policy.
![](https://zupimages.net/up/22/24/ijub.jpg)

Then you need to associate the policy with an IAM role that has the necessary permissions.
![](https://zupimages.net/up/22/24/85c7.jpg)

After that, you can add tags to your **policy**, if you wish.
![](https://zupimages.net/up/22/24/7sxo.jpg)

You can define whether it will be enabled or not.
![](https://zupimages.net/up/22/24/dwno.jpg)

Finally you have to choose if the instances concerned by the policy will reboot or not when AMI is created. Having them reboot will bring better consistency but will reboot them at the same time, which can lead to accessibility problems
![](https://zupimages.net/up/22/24/van3.jpg)

## Add schedule
This section allows you to decide when AMIs will be created and deleted. A policy can have up to 4 schedules. 
You can of course name your plans.
The big question is how often you want to create them. For this you have different scales: daily, weekly, monthly or yearly. 

Then you have to choose the type of retention you want. There are two possibilities.
The first is the total number of AMIs you want to keep from this schedule. So if you make a AMI every 4 hours, and you decide to keep 3, as soon as you need to make a fourth one, the first one will be deleted, so you won't have any AMIs older than 12 hours.

The other possibility is to define an age, and as soon as a AMI is older than this, X days/weeks/months/years, it will be deleted
![](https://zupimages.net/up/22/24/8lj2.jpg)

### Advanced settings - optional

For our test we did not use them, but there are optional parameters. 
You can define tags for the AMIs created by this policy. These tags can be copies of the source. They can be variable (e.g. contain the id of the original instance), or simple tags.

You can decide that AMIs created by this policy should be automatically deprecated once their retention period is over. This will cause them to no longer be returned to the AWS command line tools and they will be on their way to being deregistered. 

Finally you can make copies to other regions.