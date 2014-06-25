Intern uses the [Selenium WebDriver protocol](https://code.google.com/p/selenium/wiki/JsonWireProtocol) to drive remote browsers. To create your own Selenium installation that supports all browsers on a given platform, you will need to download the following:

* All platforms: [Selenium server standalone](http://selenium-release.storage.googleapis.com/index.html)
* Firefox & Safari: (bundled with Selenium server)
* Chrome & Chrome for Android: [ChromeDriver](http://chromedriver.storage.googleapis.com/index.html)
* Internet Explorer: [IEDriver server](http://selenium-release.storage.googleapis.com/index.html)
* Android Browser: [Selendroid server with dependencies](https://github.com/selendroid/selendroid/releases/)
* Mobile Safari: [ios-driver server standalone](http://ios-driver-ci.ebaystratus.com/userContent/)

## Selenium Standalone

To run a standalone Selenium server that will allow you to access all of the browsers installed on the local machine, simply run:

```bash
java -jar selenium-server-standalone-2.xx.x.jar
```

The server will then be accessible from `http://localhost:4444/wd/hub`. Intern is preconfigured to use this location by default.

To use ChromeDriver and IEDriver with a Selenium server, the driver executables must either be placed somewhere in the environment PATH or their locations must be specified explicitly to the Selenium server using the `-Dwebdriver.chrome.driver` (ChromeDriver) and `-Dwebdriver.ie.driver` (IEDriver) flags upon starting the Selenium server.

## Selenium Grid

The Selenium server can also act as a Selenium Grid hub by running:

```bash
java -jar selenium-server-standalone-2.xx.x.jar -role hub
```

Running a hub allows you to specify a single WebDriver host within your Intern configuration that will then redirect Intern to use any Selenium servers matching the requested environment that have registered themselves with the hub and are available for use.

Once a grid hub has been started, each Selenium server node then needs to be started and registered with the hub:

```bash
java -jar selenium-server-standalone-2.xx.x.jar -hub http://hub-server:4444/grid/register
```

Creating a grid that works with Selendroid and ios-driver requires that additional [selendroid-grid-plugin](http://search.maven.org/#browse%7C-14789988) and [ios-grid-plugin](http://ios-driver-ci.ebaystratus.com/userContent/) plugins be downloaded and added to the Java classpath when starting the grid hub:

```bash
java -Dfile.encoding=UTF-8 -cp "selendroid-grid-plugin-0.x.x.jar:ios-grid-plugin-0.x.x.jar:selenium-server-standalone-2.xx.x.jar" org.openqa.grid.selenium.GridLauncher -capabilityMatcher io.selendroid.grid.SelendroidCapabilityMatcher -role hub
```

*Note that when running on Windows, the colons (:) in the `-cp` argument must be replaced with semicolons (;).*

Firefox, Safari, Chrome, Chrome for Android, and Internet Explorer will all be available using a standard Selenium server node. Selendroid and ios-driver, in contrast, use their own custom Selenium servers (`selendroid-standalone-0.x.x-with-dependencies.jar` and `ios-server-standalone-0.x.x.jar`), which must be run and registered separately with the hub. ios-driver uses the same hub registration method as the standard Selenium server (`-hub http://hub-server…`); Selendroid requires [manual registration](http://selendroid.io/scale.html#start) to the hub.

## Drivers

More information on installation and configuration of browser drivers can be found on the following sites:

* [FirefoxDriver](https://code.google.com/p/selenium/wiki/FirefoxDriver)
* [SafariDriver](https://code.google.com/p/selenium/wiki/SafariDriver)
* [ChromeDriver](https://sites.google.com/a/chromium.org/chromedriver/home)
* [IEDriver](http://code.google.com/p/selenium/wiki/InternetExplorerDriver)
* [Selendroid](http://selendroid.io)
* [ios-driver](http://ios-driver.github.io/ios-driver/)
