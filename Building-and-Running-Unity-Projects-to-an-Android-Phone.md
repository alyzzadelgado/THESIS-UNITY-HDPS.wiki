Instructions listed down below are for Android Nougat smartphones and macOS computers only. All required 

**Prepare the phone**

Go to Settings -> Developer Options -> and turn on USB Debugging.
(https://technosamigos.com/enable-usb-debugging-on-android-nougat-phones/)

**Build and Run in Unity**

**_Required tools: Android Studio, Latest JDK_**

1. Plug your Android phone to your machine.
2. Open Unity -> Preferences
   2.1 To add SDK, open Android Studio -> Preferences -> System Settings -> Android SDK. Copy the Android SDK 
       Location. On Unity, paste the location to the text box for SDK.
   2.2 To add JDK, on Unity click Browse, then go to Library -> Java -> JavaVirtualMachines -> *insert whatever   
   Java version you have* -> Contents. Click Choose.
3. On Unity, click Build and Run. If the Android device has been detected, the built app will run on the phone.