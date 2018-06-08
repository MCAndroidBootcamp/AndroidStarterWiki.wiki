First, check the Android manifest to make sure your activity is listed.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.mcandroid.bmicalculator">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity android:name=".BMIResultsScreen">
            <intent-filter>
                <action android:name="com.mcandroid.bmicalculator.BMIResultsScreen" />
                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

Change this code

```kotlin
    fun setCheckAgainListener(){
        btnCheckAgain.setOnClickListener{
            val intent = Intent("com.mcandroid.bmicalculator.MainActivity")
            startActivity(intent)
        }
    }
```

to this code: 
```kotlin
 fun setCheckAgainListener(){

        startActivity(Intent(this, MainActivity::class.java))
    }
```

### More Details:

To start an Activity in java we wrote ```Intent(this, Page2.class)```, basically you have to define Context in first parameter and destination class in second parameter. According to Intent method in source code -

```java
 public Intent(Context packageContext, Class<?> cls)
```
As you can see we have to pass Class<?> type in second parameter.

By writing Intent(this, Page2) we never specify we are going to pass class, we are trying to pass class type which is not acceptable.

Use ::class.java which is alternative of .class in kotlin. Use below code to start your Activity

Intent(this, Page2::class.java)
Example -

val intent = Intent(this, NextActivity::class.java)
// To pass any data to next activity
intent.putExtra("keyIdentifier", value)
// start your next activity
startActivity(intent)