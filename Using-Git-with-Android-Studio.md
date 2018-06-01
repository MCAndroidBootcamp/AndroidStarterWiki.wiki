https://stackoverflow.com/questions/16736856/what-should-be-in-my-gitignore-for-an-android-studio-project/18454251#18454251

https://intellij-support.jetbrains.com/hc/en-us/articles/206544839


Directory based project format (.idea directory)
This format is used by all the recent IDE versions by default. Here is what you need to share:

All the files under .idea directory in the project root except the workspace.xml and tasks.xml files which store user specific settings
All the .iml module files that can be located in different module directories (applies to IntelliJ IDEA)
Be careful about sharing the following:

Android artifacts that produce a signed build (will contain keystore passwords)
In IDEA 13 and earlier dataSources.ids, datasources.xml can contain database passwords. IDEA 14 solves this problem.
You may consider not to share the following:
* gradle.xml file, see this discussion
* user dictionaries folder (to avoid conflicts if other developer has the same name)
* XML files under .idea/libraries in case they are generated from Gradle project
* Legacy project format (.ipr/.iml/.iws files)
* Share the project .ipr file and all the .iml module files, don't share the .iws file as it stores user specific settings


While these instructions are for IntelliJ IDEA, they hold true 100% for Android Studio.

## Here is a .gitignore snippet that incorporates all of the above rules:

#### Android Studio / IntelliJ IDEA 
```console 
*.iws
.idea/libraries
.idea/tasks.xml
.idea/vcs.xml
.idea/workspace.xml
```