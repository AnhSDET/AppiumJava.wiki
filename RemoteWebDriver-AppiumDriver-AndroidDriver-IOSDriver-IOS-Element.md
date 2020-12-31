Difference Between AndroidDriver, IOSDriver, and AppiumDriver
The Differences are as follows:

**RemoteWebDriver**: This driver class comes directly from the upstream Selenium project. This is a pretty generic driver where initializing the driver means making network requests to a Selenium hub to start a driver session. Since Appium operates on the client-server model, Appium uses this to initialize a driver session. However, directly using the RemoteWebDriver is not recommended since there are other drivers available that offer additional features or convenience functions.

**AppiumDriver**: This driver class inherits from the RemoteWebDriver class, but it adds in additional functions that are useful in the context of a mobile automation test through the Appium server.

=> Please see this [Appium Driver Java Doc](https://javadoc.io/doc/io.appium/java-client/4.1.2/io/appium/java_client/AppiumDriver.html) for more information

**AndroidDriver**: This driver class inherits from AppiumDriver, but it adds in additional functions that are useful in the context of a mobile automation test on Android devices through Appium. Only use this driver class if you want to start a test on an Android device or Android emulator.

**IOSDriver**: This driver class inherits from AppiumDriver, but it adds in additional functions that are useful in the context of a mobile automation test on iOS devices through Appium. Only use this driver class if you want to start a test on an iOS device or iOS emulator.
As you can see, the drivers and their names tie in closely with what they do. When it comes to initializing a driver, only use the Android or IOS drivers.

**IOSElement**

public class IOSElement extends MobileElement implements FindsByIosNSPredicate<MobileElement>, FindsByIosClassChain<MobileElement> {
    public IOSElement() {
    }
}


[source](https://charithak.wordpress.com/2017/01/10/difference-between-androiddrive-iosdriver-and-appiumdriver/#:~:text=IOSDriver%3A%20This%20driver%20class%20inherits,iOS%20device%20or%20iOS%20emulator.)


### Code example
`driver = new IOSDriver<IOSElement>(url, capability);`
