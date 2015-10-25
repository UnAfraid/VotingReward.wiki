In order to setup the project you gonna need some tools.

If you use Eclipse you have to install this plugin:
Go to Help -> Eclipse Marketplace: In the search type in: Gradle

Install this plugin: **Gradle IDE Pack 3.6.x+0.17**

![Plugin](http://i.imgur.com/cBuHBxr.png)

After you installed the plugin and restarted your Eclipse, clone the project from Git.

Once you have it cloned, import the project from File -> Import -> Gradle -> Gradle Project.

![](http://i.imgur.com/f1orO6v.png)

Select the **Root folder** of the git repository that you cloned and press '**Build Model**' once you do that you should see this:

![](http://i.imgur.com/Bqza0NA.png)

Select all projects and click '**Finish**'

When process finish you should see this:

![](http://i.imgur.com/fpf8Lpq.png)

In order to get 'Gradle Tasks' window go to Window -> Show View -> Other -> Gradle -> Gradle Tasks.

In order to build the projects use Gradle Tasks, select 'Voting Reward' as **Project** and then double click on 'distZip'

![](http://i.imgur.com/ZHdvIeM.png)