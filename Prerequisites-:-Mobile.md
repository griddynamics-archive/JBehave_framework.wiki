### Common (for both iOS & Android)

1. Install node.js<br>
[`http://nodejs.org`](http://nodejs.org)
<br>

2. Get Appium framework<br>
`cd ~`<br>
`git clone https://github.com/appium/appium.git -b v1.3.7`
<br>

3. Move Appium framework to /usr/local/<br>
`mv appium /usr/local/`
<br>


***


### iOS-specific

* Verify the latest Xcode is installed, by comparing your version with App Store version. If not:<br>
a) Rename current XCode to XCode-old<br>
b) Install latest Xcode version & install Command-Line tools<br>
`xcode-select --install` <b>— twice</b>
<br>

* Configure appium<br>
`cd /usr/local/appium`<br>
`mkdir -p ~/.npm`<br>
`sudo chown -RH $(whoami) ~/.npm`<br>
`./reset.sh --ios --verbose`<br>
`sudo node ./bin/authorize-ios.js`
<br>

#### iOS – device setup

1. Add iOS Developer Account to Xcode via its settings
<br>

2. Enable developer mode for the device:<br>
 a) connect the device<br>
 b) launch Xcode<br>
 c) navigate via menu: Windows > Devices (or Organizer if there's no Devices)<br>
 d) select the device and click 'Use for Development' button<br>


3. Enable UI automation on the device:<br>
 a) go to Settings > Developer > UI Automation > turn 'ON' (iOS 8 only)<br>
 b) go to Settings > Safari > Advanced > Web Inspector > turn 'ON'
<br>

4. Connect device, and pair it with `idevicepair pair` command<br>

5. Install brew and ideviceinstaller<br>
`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"`<br>
`brew update`<br>
`brew install ideviceinstaller`<br>

6. Install ios-webkit-debug-proxy (for testing WebViews)<br>
`brew install ios-webkit-debug-proxy`<br>


***



### Android-specific

1. Download Android SDK<br>
`https://developer.android.com/sdk/index.html`
<br>

2. Extract Android SDK to /usr/local/adt/<br>
`unzip -qo adt-bundle-*.zip -d /usr/local/adt`
<br>

3. Set ANDROID_HOME and JAVA_HOME environment variables<br>
`export JAVA_HOME=$(/usr/libexec/java_home)`<br>
`export ANDROID_HOME=/usr/local/adt/sdk`
<br>

4. Add ANDROID_HOME and JAVA_HOME to sh profile <i>(in order not to set them every time)</i><br>
`echo "export JAVA_HOME=$(/usr/libexec/java_home)" >> ~/.profile`<br>
`echo "export ANDROID_HOME=/usr/local/adt/sdk" >> ~/.profile`
<br>

5. Install Android build and platform tools<br>
`$ANDROID_HOME/tools/android update sdk --no-ui --obsolete --force`
<br>

6. Configure Appium for Android<br>
`cd appium`<br>
`/usr/local/appium/reset.sh --android --selendroid --verbose`
<br>


#### Android – device setup

* <b>Enable debugging via USB</b><br>
– On most devices running Android 3.2 or older, you can find the option under `Settings > Applications > Development`<br>
– On Android 4.0 and newer, it's in `Settings > Developer options`<br><br>
<i><b>Note</b>: On Android 4.2 and newer, Developer options is hidden by default.</i><br>
<i>To make it available, go to Settings > About phone and tap Build number seven times. Return to the previous screen to find Developer options.</i>
<br>


#### Android – emulator setup

1. Install VirtualBox Platform and VirtualBox Extension Pack<br>
`https://www.virtualbox.org/wiki/Downloads`
<br>

2. Install GenyMotion emulator<br>
`https://cloud.genymotion.com/page/launchpad/download/`
<br>

3. Download Android image<br>
`https://docs.google.com/a/griddynamics.com/file/d/0B0H0qQBF_S5pOHI3VHBlS0ZxU0E`
<br>

4. Extract Android image to ~/.Genymobile/Genymotion/deployed/<br>
`unzip -qo "Android 4.3 VD.zip" -d ~/.Genymobile/Genymotion/deployed`
<br>

5. Open Android image with Virtual Box<br>
`/Applications/VirtualBox.app/Contents/MacOS/VirtualBox "~/.Genymobile/Genymotion/deployed/Nexus One - 4.2.2 - API 17 - 480x800/Nexus One - 4.2.2 - API 17 - 480x800.vbox"`
<br>