# Some notes on implementation

By default the program would try to execute 1 test at a time, i.e., it works in single-threaded mode by default. If you use a service provider, you might have different limits in the number of concurrent browser sessions depending on the account. Single-threaded mode can be overriden by specifying ['noOfThreads': N] within a test as illustrated below.

# Details on configuration file

Here you have a quite comprehensive example configuration file, that can be used as template
```
{
  "name": "Internal selenium grid example",
  "callback": "http://localhost:8080/kiteweb/datacenter",
  "remotes": [
    {
      "type": "local",
      "remoteAddress": "http://localhost:4444/wd/hub"
    },
    {
      "type": "saucelabs",
      "username": "username",
      "accesskey": "Access Key"
    },
    {
      "type": "browserstack",
      "username": "Username",
      "accesskey": "Access Key"
    },
    {
      "type": "testingbot",
      "username": "Key",
      "accesskey": "Secret"
    }
  ],
  "tests": [
    {
      "name": "IceConnectionTest",
      "tupleSize": 2,
      "testImpl": "org.webrtc.kite.IceConnectionTest",
      "noOfThreads": 5
    }
  ],
  "browsers": [
    {
      "browserName": "chrome",
      "version": "55.0",
      "platform": "LINUX"
    },
    {
      "browserName": "firefox",
      "version": "50.0",
      "platform": "MAC"
    },
    {
      "browserName": "MicrosoftEdge",
      "version": "15.14986",
      "platform": "WINDOWS"
    }
  ]
}
```
### Name and callback

- **name** entry at the top of the config file represents an identifier for the configuration.
- **callback** entry is optional. It is the accessible URL for posting the result json string to. You can setup your own consumer for processing or use kiteweb. If you use kiteweb, set http://localhost:8080/kiteweb/datacenter if you have setup kiteweb locally.

### Supported BaaS and the selection algorithm

You can run the tests either on a local Selenium grid/Standalone, [SauceLabs](https://saucelabs.com/), [BrowserStack](https://www.browserstack.com/), [TestingBot](https://testingbot.com/) or a combination of all or some of them. In case of local grid, the hub address should be specified in the config file as illustrated above.

Type names of the supported Selenium grids are casesensitive and are tightly coupled with the software as follows:
- local
- saucelabs
- browserstack
- testingbot

BaaS selection algorithm is as follows:
1) If there is only one BaaS provided then set that for every browser configuration.
2) If there are more than one BaaS then query them against the provided browsers in sequential order to check if one can spawn the browser.
3) If a browser is not supported by any of the provided BaaS then assign it to 'local' if given otherwise assign it to the first BaaS from the remotes array in the config file.

### Possible values of browserName

* firefox
* MicrosoftEdge
* chrome
* safari

> Microsoft Web Driver and Safari Web Driver can only spawn 1 browser instance on a single machine. For local testing with these browsers, you need at least two Selenium nodes running on two separate machines to make the sample IceConnectionTest work.

> WebDriver bindings for Firefox on Windows prior to Firefox 57 have some limitations (Firefox profile with fake media stream) 

### Possible values of platform

* UNIX (solaris, bsd)
* LINUX (linux)
* XP (Windows Server 2003, xp, windows, winnt)
* VISTA (windows vista, Windows Server 2008, window 7, win7)
* WIN8 (Windows Server 2012, windows 8, win8)
* WIN8_1 (windows 8.1, win8.1)
* WIN10 (windows 10, win10)
* SNOW_LEOPARD (snow leopard, os x 10.6, OS X 10.6)
* MOUNTAIN_LION (mountain lion, os x 10.8, OS X 10.8)
* MAVERICKS (mavericks, os x 10.9, OS X 10.9)
* YOSEMITE (Yosemite, os x 10.10, OS X 10.10)
* EL_CAPITAN (el capitan, os x 10.10, OS X 10.11)
* SIERRA (sierra, macOS 10.12)

# Included sample IceConnectionTest test 

IceConnectionTest algorithm is as follows:
1) Open the 2 browsers with https://appr.tc/r/xxx.
2) Click 'confirm-join-button' for both of the browsers in sequence.
3) Do the following every 1 second for 1 minute for both the browsers:
  a) Retreive iceConnectionState.
  b) Checks whether both the browsers'iceConnectionState is either 'completed' or 'connected'.
4) The test is considered as successful if all the browsers either returns 'completed' or 'connected' within 1 minute.

