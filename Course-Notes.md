What is Kotlin?
references:
http://kotlinbyexample.org/
https://learnxinyminutes.com/docs/kotlin/
https://try.kotlinlang.org/#/Kotlin%20in%20Action/Chapter%201/1.1/1.1_ATasteOfKotlin.kt
Kotlin is a new programming language which was released in February 2016. It has become the accepted programming language for Android, along with Java and C++
Kotlin is 100% interoperable with Java. It runs on the Java Virtual Machine (JVM) so any platform that runs Java will run Kotlin
Kotlin requires 40% less code than Java. 
Kotlin is fully interoperable with Java code, allowing companies to make a gradual migration from Java to Kotlin.
Semicolons are optional as a statement terminator; in most cases a newline is sufficient for the compiler to deduce that the statement has ended.
Class members are public by default, and the classes themselves are sealed by default meaning that creating a derived class is disabled unless explicit keywords in the base class are present to enable it
Kotlin variable declarations and parameter lists have the data type come after the variable name and a colon separator
Variables can be immutable or mutable – they can change if you define them with var or they can be read-only if you define them with val.
Variables in Kotlin can be inferred from the data so you don’t need to specify the data type. 
slides: https://christinalee.github.io/Slides/slides-master/kotlin/#/
Setting up Android Studio
https://developer.android.com/studio/
Android Studio is the official Integrated Development Environment (IDE) for Android app development, based on IntelliJ IDEA
A flexible Gradle-based build system
A fast and feature-rich emulator
A unified environment where you can develop for all Android devices
Instant Run to push changes to your running app without building a new APK
Extensive testing tools and frameworks
Android Studio Interface: https://developer.android.com/studio/intro/
What is Gradle?
See the accepted answer on SO: https://stackoverflow.com/questions/16754643/what-is-gradle-in-android-studio
Here's how most developers build a project
Open the IDE
Load the solution
Get latest version of code
Press F5 (or CTRL+SHIFT+B)
This works fine when your machine is up-to-date with the expected files, file structure, and libraries
Here’s how Gradle improves the process
Create a Gradle script
you've created a form of living documentation: here's how you build this crazy thing
And naturally this artifact is checked into source control, right alongside the files necessary to build it
You have now separated the build process from the IDE
Why is this important?
You’ve documented your build process
You’ve created a repeatable, predictable, verifiable build process
You no longer have the issue: “I don’t know why you can’t run it… it works on my machine”
Conclusion:
A sane software development project has automatic daily builds, performed on a neutral build server. 
If your team is in the habit of producing those kind of daily builds, it's difficult to accumulate deep technical debt enumerated in a bunch of emails and other side conversations about how to get things working
Source: https://blog.codinghorror.com/the-f5-key-is-not-a-build-process/
A build.gradle file: https://commonsware.com/Android/previews/gradle-and-tasks
teaches Gradle how to execute tasks, such as how to compile an Android project. 
Outside of a Gradle-aware IDE like Android Studio, you use Gradle itself to run these tasks
If you have installed your own copy of Gradle, you would use the gradle command; 
if you are relying upon a trusted copy of the Gradle Wrapper, you would use the ./gradlew script in your project root
Migrating projects from Eclipse to Android Studio
https://developer.android.com/studio/intro/migrate
Workflow for developing an application
https://developer.android.com/studio/workflow
Steps to Create an Android Project
Click File, New, New Project
Fill in the Application name, domain and location and 
select Include Kotlin
Select the Target devices
Select the API
Select an activity for the application
For a simple application just select ‘Empty Activity’
Check ‘Generate Layout File’
Check ‘Backwards Compatibility’
Switch to project view 
click on ‘1:Project’ button on left sidebar of Android Studio
Select ‘Project’ from the drop-down list
In the design view 
You can toggle between the XML code of the design and the actual design view of the app in the bottom menu
You can drag components
You can set properties
Use camelCase and Java naming conventions for naming things
You can set the height and width and margins
You can add constraints to the layout
Click and drag the circles of the selected object’s outline
Android Directory Structure: https://github.com/codepath/android_guides/wiki/Android-Directory-Structure
Within an Android project structure, the most frequently edited folders are
src - Java source files associated with your project. This includes the Activity "controller" files as well as your models and helpers.
res - Resource files associated with your project. All graphics, strings, layouts, and other resource files are stored in the resource file hierarchy under the res directory.
res/layout - XML layout files that describe the views and layouts for each activity and for partial views such as list items.
res/values - XML files which store various attribute values. These include strings.xml, dimens.xml, styles.xml, colors.xml, themes.xml, and so on.
res/drawable - Here we store the various density-independent graphic assets used in our application.
res/drawable-hdpi - Series of folders for density specific images to use for various resolutions.
The most frequently edited files are
res/layout/activity_foo.xml - This file describes the layout of the activity's UI. This means the placement of every view object on one app screen.
src/.../FooActivity.java - The Activity "controller" that constructs the activity using the view, and handles all event handling and view logic for one app screen.
AndroidManifest.xml - This is the Android application definition file. It contains information about the Android application such as minimum Android version, permission to access Android device capabilities such as internet access permission, ability to use phone permission, etc.
Other less edited folders include
gen - Generated Java code files, this library is for Android internal use only
assets - Uncompiled source files associated with your project; Rarely used.
bin - Resulting application package files associated with your project once it’s been built.
libs - Before the introduction of Gradle build system, this directory was used for any secondary libraries (jars) you might want to link to your app.
Programming Android in Kotlin
Programming code is written in the MainActivity.kt file
Adding Libraries 
What is Anko?
https://github.com/Kotlin/anko
https://www.kotlindevelopment.com/why-should-use-anko/
Anko is a Kotlin library 
makes Android application development faster and easier.
makes your code clean and easy to read
lets you forget about rough edges of the Android SDK for Java
Anko consists of several parts
Anko Commons: a lightweight library full of helpers for intents, dialogs, logging and so on
Anko Layouts: a fast and type-safe way to write dynamic Android layouts
Anko SQLite: a query DSL and parser collection for Android SQLite
Anko Coroutines: utilities based on the kotlinx.coroutines library.
To add Anko to your project
Determine your anko version from their GitHub site
Copy the following line to the build.gradle file
Insert the line under the dependencies method
Compile “org.jetbrains.anko:anko-commons:0:10.4
You may need to Sync the project before you can proceed
Adding functions
You can add functions in the MainActivity.kt file and call them from your activity’s events
Now you can click the green Play button in Android studio to run your application
Adding images
Adding lists 
Using libraries to scaffold user interface design
toasts
snackbars
alerts
Using lambda functions in Kotlin
You can write lambda functions to determine the code that will run when an event occurs
This way, you do not have to override the function in your class. 
Type the lambda function between the parentheses of the method call, within curly braces
Activities, intents and bundles
Activities are forms for user interaction
intents are events that contain code to be executed
bundles are data carried by an intent
Intents
the communication channel between components; description of an action
intents are the binding between sections of code
Bundle
data carried by an intent is referred to as a bundle
Layout
Activity
An activity represents a single screen with a user interface just like window or frame of Java.
An activity is a single, focused thing that the user can do. 
Almost all activities interact with the user, so the Activity class takes care of creating a window for you in which you can place your UI with setContentView(View). 
While activities are often presented to the user as full-screen windows, they can also be used in other ways: 
as floating windows (via a theme with windowIsFloating set) or 
embedded inside of another activity (using ActivityGroup). 
There are two methods almost all subclasses of Activity will implement
onCreate(Bundle) is where you initialize your activity. Most importantly, here you will usually call setContentView(int) with a layout resource defining your UI, and using findViewById(int) to retrieve the widgets in that UI that you need to interact with programmatically
onPause() is where you deal with the user leaving your activity. Most importantly, any changes made by the user should at this point be committed (usually to the ContentProvider holding the data)
To be of use with Context.startActivity(), all activity classes must have a corresponding <activity> declaration in their package's AndroidManifest.xml.



An activity has essentially four states:
If an activity is in the foreground of the screen (at the top of the stack), it is active or running.
If an activity has lost focus but is still visible (that is, a new non-full-sized or transparent activity has focus on top of your activity), it is paused. A paused activity is completely alive (it maintains all state and member information and remains attached to the window manager), but can be killed by the system in extreme low memory situations.
If an activity is completely obscured by another activity, it is stopped. It still retains all state and member information, however, it is no longer visible to the user so its window is hidden and it will often be killed by the system when memory is needed elsewhere.
If an activity is paused or stopped, the system can drop the activity from memory by either asking it to finish, or simply killing its process. When it is displayed again to the user, it must be completely restarted and restored to its previous state.



Intent
An intent is an abstract description of an operation to be performed. It can be used with startActivity to launch an Activity, broadcastIntent to send it to any interested BroadcastReceiver components, and startService(Intent) or bindService(Intent, ServiceConnection, int) to communicate with a background Service.
An Intent provides a facility for performing late runtime binding between the code in different applications. Its most significant use is in the launching of activities, where it can be thought of as the glue between activities. It is basically a passive data structure holding an abstract description of an action to be performed.




Topics to cover
Overview of Kotlin
Application structure
Connect to sqlite
How to create an app (step by step explanation)
Applications to Create
Hello Kotlin
FizzBuzz in Kotlin
Kotlin Movie List with SQLite
Hello Android
Basic To Do List app
Magic 8 ball
Multiple activities
Using toasts
Simple calculator
Simple MP3 Player
Newsfeed API
Consume image hosting site such as Instagram or cloudinary
SQLite App
SQLite by example
http://javasampleapproach.com/android/kotlin-sqlite-example-crud-operations-with-listview-android
http://javasampleapproach.com/android/kotlin-sqlite-example-search-with-listview-android
Sugar ORM https://github.com/xudeheng/ORM-sugar
Anko 
Designing for different screen orientations
Setting properties and constraints
Build an app from scratch
Build an app with multiple activities
Build a base app and put it in GitHub; then reuse it each time
Building layouts and constraint layouts
Create different activities for your apps
Link different activities together
Send data between activities
Understand and use constraints with different elements
Use images in your app
Write your own Kotlin function
Develop apps for different screen orientations
Create and change app icons
Features of Anko (plugin for UI development)  
https://github.com/Kotlin/anko - we're already using it in our apps, but a link to the documentation would be helpful for some. 
Themes
Custom icons 
Logging 
I haven't looked at this, but it comes with Anko and might be interesting for more advanced students
Using Spring with Android
REST API (horoscope, weather, bitcoin price, windchill calculator)
What is Gradle
How to use Sugar
How to use SQLite
Using Toast
Widgets
Publishing your app

Goals:
demystify the environment … ie: android studio features and project structure and also how to use gradle and github. Show how you can pull down a project from github and build it with gradle without installing android studio and push it to a device.
explain and understand anko as an example of all libraries
https://www.kotlindevelopment.com/why-should-use-anko/

https://simplemobiletools.github.io/
https://github.com/SimpleMobileTools

https://guides.codepath.com/android/Book-Search-Tutorial
https://github.com/codepath/intro_android_exercises (outdated but useful)
https://github.com/android/kotlin-guides
https://github.com/KotlinBy/awesome-kotlin
https://www.toptal.com/android/kotlin-boost-android-development


misc repos to check out:
https://github.com/Talentica/AndroidWithKotlin
https://github.com/amanjeetsingh150/kotlin-android-examples/tree/master/UsingSugar
https://github.com/PacktPublishing/Android-Development-with-Kotlin

https://github.com/abhinav272/NewsApp
https://github.com/abhinav272/TicTacToe  (kotlin, not android)
https://android.jlelse.eu/a-kotlin-crypto-currency-tracker-sort-of-8fd7a632a9a9

