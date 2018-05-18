https://stackoverflow.com/questions/50117626/conflict-with-dependency-com-android-supportsupport-annotations-in-project

https://stackoverflow.com/questions/43817004/android-dependency-conflict-error

what does @+id/btnAddItem mean?
https://stackoverflow.com/questions/4293192/what-does-id-mean


Issues with R and menu
You should have a main.xml file in your res folder to point to. If you have that and it's still not working then it might be a problem with the R file. That has been known to cause issues. You shouldn't need to import R since it builds automatically.

Chances are there is an error in your xml file. This will cause the R file to not build. Fix that issue and rebuild your project and you should be fine

Because you use R.menu.main so your program will find in the res/menu folder for a file main.xml. So all you need is to create a new file main.xml in res/menu. And don't import android.R to your class.

If you want to find the generated file in your project, it should be under the gen directory. If your project compiles properly, the R file should get generated and placed there automatically. If this doesn't happen, this is when the Project Clean is recommended.

https://stackoverflow.com/questions/8117236/res-menu-and-res-xml-are-not-there
https://stackoverflow.com/questions/17196556/how-to-fix-r-menu-main-in-java-when-first-developing-an-android-app/17196609