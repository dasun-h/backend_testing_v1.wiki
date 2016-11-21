# References:

* Official Website: https://saucelabs.com/
* Sauce labs wiki: https://wiki.saucelabs.com/display/DOCS/The+Sauce+Labs+Cookbook+Home
* Introduction: https://www.youtube.com/watch?v=kCJwwRXUTdo
* Sauce Labs configuration options: https://wiki.saucelabs.com/display/DOCS/Test+Configuration+Options
* Policy - https://saucelabs.com/support/policy
* Pricing - https://saucelabs.com/pricing

# Pre-conditions:

* Navigates to the saucelabs.com
* Sign Up for a Free Trial by providing a valid username and a password.

# Business Problem:

Nowadays, it is a crying need to find an easy way to test (unit and functional) the front-end code in several real browsers and different operating systems without the hassle of managing multiple environments.
1. Time consuming Node setup.
2. Node issues that need daily manual node management. (Ultimately VM maintenance cost become high) 
3. Test suite execution takes longer time.

# Why Sauce Lab ? 

1. Why a scenario should wait for execution of other test cases even if it does not depend upon any test cases?
2. Why should a test code base resides on every node?

# What is Sauce Lab?

* Sauce Labs is an cloud-hosted, web and mobile application automated testing platform, where we can use freely for open source software projects. 
* Sauce Labs is a tool that distributes the tests across multiple virtual machines so that we can execute scripts in parallel (simultaneously). It dramatically accelerates the testing process across browsers and across platforms by giving us quick and accurate feedback.
* It is also a cross-browser automation tool built on top of the famous Selenium Web-driver.
* Sauce Labs claims to be trusted by customers across a broad spectrum of industries and service providers, including Salesforce.com, Liberty Mutual, Bank of America, Twitter,PayPal, Yahoo!, Etsy, IHG, Intuit and many others. 
* In 2013, Sauce Labs was recommended by Adobe after it closed its BrowserLab testing platform for web applications. 
* It also supports the Firebug plug-in for Mozilla Firefox. Sauce Labs is also the first platform to support Automated Testing for Microsoft Edge

![saucelabs](https://github.com/dasun-h/backend_testing_v1/blob/master/target/What%20is%20Sauce%20Lab.jpg)
 

# Major difference between Selenium Grid and Sauce Labs

Instead of setting up and maintaining the Selenium Grid infrastructure, Sauce labs handle that for us. With Sauce Labs’ cloud, we can point our tests to saucelabs.com at port 80 and we instantly spin up as many browser/OSs we’d like to test against without any extra work on our end. This replaces the need not only for testing hardware, but also the personnel costs associated with maintaining such infrastructure.

Sauce Labs’ architecture is also slightly different compared with selenium grid since everything happens in sauce lab's custom built cloud. Housed in a data center in Mountain View, the Sauce cloud is completely secure. Every time we run a test in sauce lab cloud, it spins up a pristine VM that is specific  to us and has full control of. A brand-new machine guarantees security and repeatability for every test, as it’s
* Free of settings from previous browser sessions
* Free of cached information and cookies
* A fresh, tamper-free machine state: You are the first user of each VM!


# Features:

1. Over 700 browser and OS combinations available on demand in seconds.
Sauce Labs allows users to run tests in the cloud on more than 700 different browser platform, operating system and device combinations, providing a comprehensive test infrastructure for automated and manual testing of desktop and mobile applications using Selenium, Appium and JavaScript unit testing frameworks.

2. Leverage existing tools
It allows users to integrate with the most popular CI servers including - Bamboo, Jenkins, VSTS and others. Using Sauce Labs APIs, user can configure, and start their tests all from within their CI server. 

3. Scalability Option – Spin up as many VMs as you need, on demand, and run them in parallel speeding your testing by up to 10x. It allows users to spin up a new VM for every test in seconds and destroy it, and any data, right afterwards so they can be sure that no one will see their data.

4. Test securely in the cloud
It allows to test apps, data and use resources behind their firewall with Sauce Connect Proxy - out secure tunneling app. With testing secure tunneling for testing behind their firewall, and a host of analysis tools, Sauce Labs makes running, scaling, and debugging apps easier than ever.

5. Pinpoint issues easily
It provides Debugging option, video playback and screenshots of each test help you quickly identify any issues with your apps.

6. It provides unlimited minutes of both manual and automated testing.
Manual testing refers to the point-and-click manner of testing whereas automated in the sauce labs world means passing a set of tests to a Selenium server to run against the browsers. It supports automated cross-browser by easily scale to speed up test cycles and boost capacity without the hassle of managing infrastructure.

7. Code need NOT be present on the system they execute

8. Reduces batch processing time

9. Access time-saving tools and reports
While your tests are running, you have access to a live remote desktop session. You can manually take control of the VM or “breakpoint” the test to stop the test session and investigate a problem. After your tests are completed we provide a full report of the run with metadata, Selenium and console logs, and a complete list of commands and responses. You can also flip through screenshots taken after every page-altering command or watch a video recording of the whole test.


# Getting Deeper

Let's try out by implementing a sauce labs to an existing java project (selenium based, BDT project) to verify sauce labs features.

## Setting Up a Sauce Labs Project

1. Navigate to the saucelabs.com and sign in to your account
2. Open up your IDE and then open your sample project.
3. In MainRunner.java class apply below sauce labs related implementations.

## Define a public static variable

***
public static boolean useSaucelabs;

Here it will be true if executing through sauce labs. It will Checks for a valid sauce labs URL in "saucelabs" env variable

***

## After that implement the Sauce Labs URL being used

***
public static String sauceUrl = "http://ztaf:39f182ee-8618-4ef7-965e-b5679b788fe2@ondemand.saucelabs.com:80/wd/hub";

***

### In the above url:

* ztaf - Username used to login to your sauce labs account
 
![login](https://github.com/dasun-h/backend_testing_v1/blob/master/target/Username%20used%20to%20login%20to%20your%20sauce%20labs%20account.jpg)


* 39f182ee-8618-4ef7-965e-b5679b788fe2 - Access key

Go to your user settings section in your sauce labs account and retrieve your access key by confirming your password
 
![access key](https://github.com/dasun-h/backend_testing_v1/blob/master/target/saucelabs-3.jpg)


## Setting up browser desired capabilities

***
private static DesiredCapabilities initCapabilities() {
    switch (MainRunner.browser) {
        case "chrome":
            DesiredCapabilities capabilities = DesiredCapabilities.chrome();
            ChromeOptions chrome = new ChromeOptions();
            chrome.addArguments("test-type");
            capabilities.setCapability(ChromeOptions.CAPABILITY, chrome);
            return disabledProxyCap(capabilities);
        default:
            return disabledProxyCap(DesiredCapabilities.firefox());
    }
}

***

## Initialize the WebDriver

***
private static WebDriver initDriver(DesiredCapabilities capabilities) {
	if (capabilities == null)
    	    capabilities = initCapabilities();

	if (useSaucelabs)
    	   driver = initSauceLabs(capabilities);

}

***

## Initializing the sauce labs

***
private static WebDriver initSauceLabs(DesiredCapabilities capabilities) {
    try {
        // remove quoted chars
        remoteOS = remoteOS.replace("\"", "");
        remoteOS = remoteOS.replace("'", "");

        capabilities.setCapability("platform", remoteOS);
        capabilities.setCapability("version", browserVersion);
        capabilities.setCapability("idleTimeout", 240);
        capabilities.setCapability("maxDuration", 3600);
        // need to increase res or we get tablet layout
        // not supported on win10 and mac OSX El Capitan (10.11)
        if (!remoteOS.matches("^Windows 10|(.*?)10.11$")) {
            capabilities.setCapability("screenResolution", "1280x1024");
        }
        return new RemoteWebDriver(new URL(sauceUrl), capabilities);

    } catch (Exception e) {
        System.err.println("Could not create remove web driver: " + e);
    }
    return null;
}

***


## Retrieve environment variables pass during the tests execution

***
public static void main(String[] argv) throws Throwable {

// use specified OS
remoteOS = getExParams("remote_os");
if (remoteOS == null) {
    System.out.println("Remote OS not specified.  Using default: Windows 7");
    remoteOS = "Windows 7";
}

// use sauce labs
sauceUrl = getExParams("saucelabs");
useSaucelabs = sauceUrl != null && sauceUrl.contains(".saucelabs.com");

}

***


## Now you can execute your tests by using the sauce labs. In here your project is in your local machine but tests is running in the sauce labs

![saucelabs-start](https://github.com/dasun-h/backend_testing_v1/blob/master/target/saucelab-1.jpg)
 
![saucelabs-running](https://github.com/dasun-h/backend_testing_v1/blob/master/target/saucelab-2.jpg)


## Conclusion

A theoretical comparison of Current Setup Vs sauce labs setup.

![conclusion](https://github.com/dasun-h/backend_testing_v1/blob/master/target/conclusion.jpg)

FAQs:
N/A
