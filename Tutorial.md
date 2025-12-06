# Android Studio Health Connect / Google Fit Tutorial


## Overview
For My Semester Project, The Area of Focus I had, was with Google Fit, up until, I realized that Google Fit API's will be deprecated in 2026. Along With that as of May 1, 2024 Developers were no Longer Able to sign Up to use these APIs for any published apps. Welcome Google Health Connect

Google Health Connect is the New API that is Replacing the Google Fit API, and it's functionality for the Upcoming Year. Google Health Connect Plans On implementing a lot of the Same, Such as Read and Write Fitness Data. Track your Health Activities. It has data, on Users Activity, Body Measurments, Nutrition, Wellness, and So Much More. Along with that Health Connect is able to extend to is use to reading and Write Basic Medical Records Data. The Medical Records API part is still in the early phase so they are Marked as Experimental but it would be able to hold data such as Lab Results, and/or Vaccines Info. 

Throughout My App My Big Focus was on access the Users Sleep, Steps, and Miles Walked Data, and use that as a currency in a game the incentivies healthy Activity. 

<img width="145" height="158" alt="Screenshot 2025-12-05 at 6 52 14 PM" src="https://github.com/user-attachments/assets/bbd79522-ba34-4aad-9050-b65d6c611060" /> 
<img width="148" height="156" alt="Screenshot 2025-12-05 at 6 52 20 PM" src="https://github.com/user-attachments/assets/1f76954e-4f7c-477d-9f3b-5377276d2c24" />

<img width="146" height="154" alt="Screenshot 2025-12-05 at 6 52 25 PM" src="https://github.com/user-attachments/assets/7689c54c-e9a5-4fa7-9813-b53ad01010b8" />

In total Google Health Connect API, aims to give you the oppurtunity to use Users Medical and Health Data, to create experiences, that benefit both you and them in positive ways.

<img width="225" height="225" alt="image" src="https://github.com/user-attachments/assets/1b4f4f44-af7b-4c4b-9174-ee0e16c5bffd" />


## Getting Started

When it comes to getting started developing Mobile Applications with the Google health Connect API, We need some basic things first, before we begin coding.

**IDE:**
The Best IDE to make Mobile Apps would have to Be Android Studio. Below are Versions that support Health Connect API. 

- Android Studio Narwhal Feature Drop (What I used)
- Android Studio Koala Feature Drop 
- Android Studio Meerkat 
- Android Studio Otter 

**JDK:**
When it Comes to the JDK that you would need, JDK's 11, 17, and 21 Are the best ones To Use

**SDK:**
You will need API 34+ or Higher

**Language Versions:**
- Java 17+  or
- Kotlin 1.9+

**Android Gradle Version:**
- 8.5+

**Dependencies**
The Following Is the Dependency of the current verision of the Health connect API

```Kotlin
dependencies {
  ...
  implementation "androidx.health.connect:connect-client:1.2.0-alpha02"
  ...
}
```
This is the One I Used in My App However.

```Kotlin
dependencies {
  ...
  implementation "androidx.health.connect:connect-client:1.1.0"
  ...
}

```

In Summary whatever the Latest Stable Release of Android Studio give you the best experience when trying to Use the Android Studio Connect API. However, there are still some older versions, that are capable, but the experience may differ.

Below is a Video as Well that will help Give you a Brief Introduction to what Health Connect is, and also some starter coder. However some of the Code, I will go Over in the Following Instructions. But Do watch, as It will give small explanation, to getting started with the API as well. 

https://www.youtube.com/watch?v=k4kX3wQ0U6Q


## Instructions

Now we will begin to go over the code you will need to include to Use the Health Connect API. First though Make sure you include the dependencies into your Gradle that we talked about, in the Getting Started Section. 

**Depedencies:**  We Did that Already in Getting Started : )

**Permissions PT 1:**

We Need to get the users Permissions in order to be able to use the Data. This Is Normal as the Data the API uses can be considered very sensitive, and personal especially with handling Data such Medical Records. However its good standard to only get permissions that you are using. That way If anything bad were to happen to your app, you cannot be blamed for data, that users didn't know was being used. 

We cannot get permission though without Declaring them. The Code below is what you need to include to specify what permissions you will need to ask later throughout the usage of your app. 

The Beloiw Codes Goes into your AndroidManifest.xml .
```
//Permissoins
 <uses-permission android:name="android.permission.health.READ_STEPS"/>
    <uses-permission android:name="android.permission.health.READ_SLEEP"/>
    <uses-permission android:name="android.permission.health.READ_DISTANCE"/>

//Makes the Pop Up For Permssions
    <queries>
        <package android:name="com.google.android.apps.healthdata" />
        <intent>
            <action android:name="androidx.health.connect.action.REQUEST_PERMISSIONS" />
        </intent>
    </queries>
```
The First part of my code above specifies the specific data you want.
The Second Part Handles the Connection to the Google Health Connection App, so you don't have to. I tied it to a button so that it when you press the button brings to "Pop Up" or "Redirect".  If include the second part then you don't have to worry about handling any of the "Redirect" Logic. Then the User Select What Permissions they will let you Use.

**Health Connect Client:**

You will need a HealthConnectClient. It is what allows the app to use the datastore for the Health Connect App. This will you don't worry about managing any of the connections.

The Second Part of the Code From Above has one of the queries that handles this though already. That is this line: 

```
<queries>
    <package android:name="com.google.android.apps.healthdata" />
</queries>
``` 

I just included above just to Keep things that were in the AndroidManifest all together and for readability. 

However in your apps you will need to check if Health Connect is Installed. Then you will be able to obtain a HealthConnectClient. Below is the function I used check the avalibility of the Health Connect Client. I choose to handle of this a file of its Owned named HealthDataManager. 

You will See below that my functions Has Logs. This is not Necessary For fuctionality. However it's a Way to Debug your code, as you can read in your Log Cat What errors may be occuring, if you code isn't working. I would definitly recommed using it if you are debugging code that uses API's Just in Genera;

```
val client: HealthConnectClient? = initHealthConnectClient(context)

    private fun initHealthConnectClient(context: Context): HealthConnectClient? {
        return when (HealthConnectClient.getSdkStatus(context)) {
            HealthConnectClient.SDK_AVAILABLE -> {
                Log.i(TAG, "Health Connect SDK is available")
                HealthConnectClient.getOrCreate(context)
            }
            HealthConnectClient.SDK_UNAVAILABLE -> {
                Log.e(TAG, "Health Connect is not supported on this device")
                null
            }
            else -> {
                Log.w(TAG, "Health Connect status is not SDK_AVAILABLE. May need installation or update.")
                null
            }
        }
    }
```

Here is Code that The Docs use though as well for reference. If I am being Honest though the Code isn't the nicest to use for debuging or just functional use. I would only use it as a starting point for getting an instance of the HealthConnectClient

```val availabilityStatus = HealthConnectClient.getSdkStatus(context, providerPackageName)
if (availabilityStatus == HealthConnectClient.SDK_UNAVAILABLE) {
  return // early return as there is no viable integration
}
if (availabilityStatus == HealthConnectClient.SDK_UNAVAILABLE_PROVIDER_UPDATE_REQUIRED) {
  // Optionally redirect to package installer to find a provider, for example:
  val uriString = "market://details?id=$providerPackageName&url=healthconnect%3A%2F%2Fonboarding"
  context.startActivity(
    Intent(Intent.ACTION_VIEW).apply {
      setPackage("com.android.vending")
      data = Uri.parse(uriString)
      putExtra("overlay", true)
      putExtra("callerId", context.packageName)
    }
  )
  return
}
val healthConnectClient = HealthConnectClient.getOrCreate(context)
// Issue operations with healthConnectClient
```

**Permissions PT 2** 
Now it is time to Request Permission from the User. The way Android studio has it work is that you must allow users to grant or deny permissions at any time. 

```
val REQUIRED_PERMISSIONS = setOf(
    HealthPermission.getReadPermission(StepsRecord::class),
    HealthPermission.getReadPermission(DistanceRecord::class),
    HealthPermission.getReadPermission(SleepSessionRecord::class),
)
```
Its very simple, and just uses that permissions you already added into your Manifest. If you get an Error here, the first thing to do would be to Check the Manifest. Now Above just has Read Permissions. Thankfully though the docs prived an example of what it would look like if you needed both: 

```
// Create a set of permissions for required data types
val PERMISSIONS =
    setOf(
  HealthPermission.getReadPermission(HeartRateRecord::class),
  HealthPermission.getWritePermission(HeartRateRecord::class),
  HealthPermission.getReadPermission(StepsRecord::class),
  HealthPermission.getWritePermission(StepsRecord::class)
)
```

* This Function below is not needed but can be good for debug. I made this function to see if all of my permissions were granted or if one or more weren't. I implemneted this function into my button as well as my app needed all the permissions to able to display the information I wanted. I was having Errors as well So the Log.e Helped let me know what step things may have been going wrong

```
suspend fun hasAllPermissions(): Boolean {
        val client = client ?: return false
        return try {
            val granted = client.permissionController.getGrantedPermissions()
            granted.containsAll(REQUIRED_PERMISSIONS)
        } catch (e: Exception) {
            Log.e(TAG, "Failed to check permissions", e)
            false
        }
    }
```

**Reading and Writing Data**
When it comes to reading or writing data, it gets a little more simplar as you functions begin to look like code you may have had experience with already.

For My App I only read Data. If you want a better Idea on How I did I would check my GitHub Repo and Find the HealthDataManager.kt file. I only say this I read all of my Data at once in one singular Function. But for a tutorial It may be better if I just show it reading one value at a time. The big thing is you need to use readRecords. The syntax is similar to calling data from API's Using Javascript. 

```
suspend fun readHeartRateByTimeRange(
    healthConnectClient: HealthConnectClient,
    startTime: Instant,
    endTime: Instant
) {
    try {
        val response = healthConnectClient.readRecords(
            ReadRecordsRequest(
                HeartRateRecord::class,
                timeRangeFilter = TimeRangeFilter.between(startTime, endTime)
            )
        )
        for (record in response.records) {
            // Process each record
        }
    } catch (e: Exception) {
        // Run error handling here
    }
}
```

I did not write data however, it is a common usuage that apps that utilize the Health Connect API may want. You will want to structure that data into a record.The you can uses Insert Records.

```
val stepsRecord = StepsRecord(
    count = 120,
    startTime = START_TIME,
    endTime = END_TIME,
    startZoneOffset = START_ZONE_OFFSET,
    endZoneOffset = END_ZONE_OFFSET,
)

suspend fun insertSteps(healthConnectClient: HealthConnectClient) {
    val endTime = Instant.now()
    val startTime = endTime.minus(Duration.ofMinutes(15))
    try {
        val stepsRecord = StepsRecord(
            count = 120,
            startTime = startTime,
            endTime = endTime,
            startZoneOffset = ZoneOffset.UTC,
            endZoneOffset = ZoneOffset.UTC,
            metadata = Metadata.autoRecorded(
                device = Device(type = Device.TYPE_WATCH)
            ),
        )
        healthConnectClient.insertRecords(listOf(stepsRecord))
    } catch (e: Exception) {
        // Run error handling here
    }
}
```

Below Is a Tutorial Though to explain the Writing Data, as it will likely give you a better idea of what to do, as didn't use the Write Data Feature in my Application. It includes ways for reading Agrregate Data as well.

https://www.youtube.com/watch?v=NAx7Gv_Hk7E

*Last Thoughts 
The Above Code should help you get started with Incorporating the Health Connect API into your code. What you do with it now is limitless. 

For my app, once again, I just used a button to ensure I get the permission I wanted. The button just called my function that Gets alls the permission by opening the Permission on Google Health Connect App. I recommend storing them though into variable inside of other variables in your view model. It is easier to call those variables, then going through the process of reading the variable again each time you may need it. 

## Conclusions

In total before every think of where to put the data into your app its best to: 

- Ensure You Update the Dependecies
- Update the Manifest to include what permission you will need to call
- Handle how to get an Instance of the HealthConnectClient
- Have functions to read or write your data

* Use Logs to your advantage they will save you so much time when it comes to debugging. 

* Laslty I would use the Latest Stable verision of Health Connect. The System is still new, and so using Experimental Features can lead to things be inconsistent or different for you app later down he line. This could potential make development very hard so I recommend using the Stable Version over the New Version

If you want to see how I implemented the code in my project here is a link to the GitHub Page: 

https://github.com/mabaddomm/FitGame

## Other Resources to See
[Android Studio Healtch Connect Docs](https://developer.android.com/health-and-fitness/health-connect/get-started)

[Docs with Health Connect Data Types](https://developer.android.com/health-and-fitness/health-connect/data-types?jetpack=alpha10plus)

This Below Example Give you an Idea of how to use more than just three bits of data. May Be useful If you want to see a wider Variety Of Data Being Used. It provides good code and Explanations: 

[Excersise Data Article](https://medium.com/@yusufyildiz0441/integrating-healthconnect-to-access-exercise-data-in-mobile-apps-2ee91f500fac)

This Video Goes Over How to handle Permission with Android Health Connect

[Permissions Video](https://www.youtube.com/watch?v=C2I4OymO3S4)

Lasltly One of My Favorite Resources is Stack OverFlow. Here is a Page with questions about Health Connect. If you need help you can ask others on here. This link just has new question but you can search if anyone has had problems that you may be experience as well
[Stack OverFlow Health Connect Questions](https://stackoverflow.com/questions/tagged/healthconnect?tab=Newest)