Make sure you've installed the plugin mentioned here https://github.com/UnAfraid/VotingReward/wiki/%5B1%5D-Project-setup

In order to integrate the voting reward API with L2J Server:
* Build the Voting Reward API.
* Extract **VotingRewardL2jInterface.zip** and copy the files over project
* Files from L2J_Server goes to the core project, L2J_DataPack to datapack project
* Refresh gradle projects by hitting Ctrl + F5 on each of the projects.

You must see this:
```
[sts] -----------------------------------------------------
[sts] Starting Gradle build for the following tasks: 
[sts]      :L2J_Server:cleanEclipse
[sts]      :L2J_Server:eclipse
[sts] -----------------------------------------------------
:L2J_Server:cleanEclipseClasspath
:L2J_Server:cleanEclipseJdt
:L2J_Server:cleanEclipseProject
:L2J_Server:cleanEclipse
:L2J_Server:eclipseClasspath
:L2J_Server:eclipseJdt
:L2J_Server:eclipseProject
:L2J_Server:eclipse

BUILD SUCCESSFUL

Total time: 0.738 secs
[sts] -----------------------------------------------------
[sts] Build finished succesfully!
[sts] Time taken: 0 min, 0 sec
[sts] -----------------------------------------------------
```
Same for DataPack project.

Make sure you've copied the contents of the Zips, you should have on core project those libs:

![](http://i.imgur.com/zpuNU4A.png)

And you are ready to build and deploy!