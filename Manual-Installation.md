### iOS

1. In XCode, in the project navigator, right click `Libraries` ➜
   `Add Files to [your project's name]`
2. Go to `node_modules` ➜ `react-native-razorpay` and add `RazorpayCheckout.xcodeproj`
3. In XCode, in the project navigator, select your project. Add
   `libRazorpayCheckout.a` to your project's `Build Phases` ➜ `Link Binary With Libraries`
4. Run your project (`⌘+R`)
5. In case you get a symbols not found error , go to settings of the main project , find framework search paths
   and add the following $(PROJECT_DIR)/../node_modules/react-native-razorpay/ios/
6. Also make sure the razorpay framework is added in the embedded binaries section and you have Always Embed Swift 
   Standard Binaries set to yes in build settings. 

### Android

1. Open up `android/app/src/main/java/[...]/MainApplication.java`
  - Add `import com.razorpay.rn.RazorpayPackage;` to the imports at the top of
  the file
  - Add `new RazorpayPackage()` to the list returned by the `getPackages()` method
2. Append the following lines to `android/settings.gradle`:
    ```gradle
    include ':react-native-razorpay'
    project(':react-native-razorpay').projectDir = new File(rootProject.projectDir,   '../node_modules/react-native-razorpay/android')
    ```
3. Insert the following lines inside the dependencies block in
`android/app/build.gradle`:
    ```gradle
    compile project(':react-native-razorpay')
    ```