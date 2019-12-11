# Understanding React Native Deployments 
It's important to understand there are two parts that goes into a React Native app. 
  1. The native code (manages the native stuff, usually written in Objective-C (iOS) or Java (Android).
  2. The JavaScript code 

What React Native does is take your JavaScript and use that logic to interact with the native code. In short: React Native exposes many native APIs to us. 

## Two ways to update your app 

### Over-the-Air (OTA)
Basically you send an update out, the user downloads it, and the app updates. OTAs updates are an advantage of React Native, because the developers write out the logic in JavaScript, which doesn't have to be compiled and installed. The user will have the updated logic once they downloads the bundle; there is no waiting required.

### App Store 
This uses regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk. The developer is re-compiling the native code and re-bundling the JavaScript. You're shipping 100% new code. 

#### Some Considerations when Deploying React Native to Production 
- Thoroughly test your app. Uploading a new version of your app isn't quite as fast as it is on the web so you really want to make sure your app works well and doesn't crash.
- Add basic offline support. A network connection isn't guaranteed, so test things on a disconnected device or at least one with a slow connection.
- Spend time on your release management. Checkout tools such as Fastlane and CodePush. 

