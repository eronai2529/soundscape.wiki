### iPhone setup

Turn on developer mode at the bottom of iPhone settings. The iPhone will restart and ask for a passcode

### Building in Xcode
Click on the top level project in the left-hand bar, bringing you to a build settings page. 
Under on targets on the left-hand side of the page and choose "Soundscape".
Click on "Signing and Capabilities" tab at the top.
Click on team and either sign into your Apple Developer Account or follow [these](https://github.com/soundscape-community/soundscape/wiki/build-tips) instructions to setup a team without one.
Change the bundle identifier to a unique string

### Build to iPhone
Connect iPhone via USB to computer. If iPhone asks to trust this device, do so.
In the center top of the screen (on the same vertical level as the play button) there should be a device option that says (iPhone) with an iPhone symbol next to it. click on this and choose the iPhone option that should come up in blue, symbolizing your physical device.
Build the app.
When the app is built a notification will come stating that the developer is untrusted if you have not built an app to your iPhone before. To fix this open the iPhone and open general under settings. Click on VPN and Device management. Find the account you used to develop the app and click on it. Click Trust (your developer name).
The app should now be built to your iPhone and can now be run with your device disconnected. You will need to reconnect your phone to make any updates to the app on your phone.