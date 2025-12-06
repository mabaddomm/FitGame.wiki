# Android Studio Health Connect / Google Fit Tutorial


## Overview
For My Semester Project, The Area of Focus I had, was with Google Fit, up until, I realized that Google Fit API's will be deprecated in 2026. Along With that as of May 1, 2024 Developers were no Longer Able to sign Up to use these APIs for any published apps. Welcome Google Health Connect

Google Health Connect is the New API that is Replacing the Google Fit API, and it's functionality for the Upcoming Year. Google Health Connect Plans On implementing a lot of the Same, Such as Read and Write Fitness Data. Track your Health Activities. It has data, on Users Activity, Body Measurments, Nutrition, Wellness, and So Much More. Along with that Health Connect is able to extend to is use to reading and Write Basic Medical Records Data. The Medical Records API part is still in the early phase so they are Marked as Experimental but it would be able to hold data such as Lab Results, and/or Vaccines Info. 

Throughout My App My Big Focus was on access the Users Sleep, Steps, and Miles Walked Data, and use that as a currency in a game the incentivies healthy Activity. 

<img width="145" height="158" alt="Screenshot 2025-12-05 at 6 52 14 PM" src="https://github.com/user-attachments/assets/bbd79522-ba34-4aad-9050-b65d6c611060" /> 
<img width="148" height="156" alt="Screenshot 2025-12-05 at 6 52 20 PM" src="https://github.com/user-attachments/assets/1f76954e-4f7c-477d-9f3b-5377276d2c24" />

<img width="146" height="154" alt="Screenshot 2025-12-05 at 6 52 25 PM" src="https://github.com/user-attachments/assets/7689c54c-e9a5-4fa7-9813-b53ad01010b8" />

Into Google Health Connect API, aims to give you the oppurtunity to use Users Medical and Health Data, to create experiences, that benefit both you and them in positive ways.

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

## Conclusions

## Other Resources to See