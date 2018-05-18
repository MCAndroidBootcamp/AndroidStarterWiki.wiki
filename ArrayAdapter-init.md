* https://stackoverflow.com/questions/47139248/kotlin-property-must-be-initialized-or-be-abstract-even-if-there-is-an-init
* https://medium.com/@Sudhagar/android-array-adapters-what-most-of-the-tutorials-don-t-tell-you-90f898fb54a2
* https://stackoverflow.com/questions/36623177/kotlin-property-initialization-using-by-lazy-vs-lateinit?rq=1
* https://github.com/codepath/android_guides/wiki/Using-an-ArrayAdapter-with-ListView

### Before using lateinit, you must understand what that means.
Your variables are not initialized properly. Various ways to solve that problem:
* Initialize the variables inside the constructor or a proper init block (not a private function as you declared it)
* Initialize the variables at the same time as you declare them
* Initialize the variables later and let Kotlin know that (this is the lateinit keyword)
Those 3 options are not equivalent, and depending on your code, the two first ones may be more appropriate than the third one.

lateinit will make your app crash if you access the variables before they are actually initialized.

