
# Introduction


Thorough testing is crucial to the success of a software product. If your software doesn’t work properly, chances are strong that most people won’t buy or use it…at least not for long. But testing to find defects – or bugs – is time-consuming, expensive, often repetitive, and subject to human error. Automated testing, in which Quality Assurance teams use software tools to run detailed, repetitive, and data-intensive tests automatically, helps teams improve software quality and make the most of their always-limited testing resources. Test Automation tools help teams test faster, allows them to test substantially more code, improves test accuracy, and frees up QA engineers so they can focus on tests that require manual attention and their unique human skills.
Test Automation is an essential part of any software development and sustenance project. However, research shows that 80% of test automation projects fail while the other 20% do not give up enough ROI. (not yield maximum return on investment )


## 1. Treat Test Automation like a Software Development project
We have seen that Test Automation projects have greater success if they are treated with the same discipline and severity of software development. A successful testing automation project:
* Focuses on design (reusability, extensibility etc.)
* Takes a framework driven approach
* Has team members who are experts in writing code and not just testing or test automation tools.
* Has a clear cut development and governance plan
* Maintains detailed documentation
* Prepares a plan to track bugs and rectify them
* Identifies reusable functions in automation scripts


## 2. Set measurable goals for your Test Automation project
It is essential to set clear, quantifiable objectives for the test automation project. These goals should clearly bring out:
* Percentage of test cases to be automated in various Test Suites
* % Improvement in the test coverage
* % reduction in the time to release the build
* Reduction of test cycle time of new releases by improving their time-to-market (management-level goal)

For testing metrics like those above, tools such as Automated Execution Efficiency Ratio (AEER) could be used.


## 3. Hire a Dedicated Automation Engineer or Team

This is a basic thing to do. Don’t ask your manual testers to indulge in test automation. If you do want them to do test automation, then free them from manual testing work. Test automation is a full time job. For this you need dedicated resources.
Highly recommend to building a test automation team consisting at least one automation architect. You can hire multiple automation engineers to work under the guidance of the test automation architect. The number of automation engineers depends on the number and size of your products.


## 4. Choose a Testing tool that answers your Automation needs

Test automation tool selection is one of the most important steps before starting automation in any organization. It is important because the tool will greatly affect your whole automation effort. If the tool is good and gives you required features, the automation becomes easier and effective.
There are many things to consider while selecting the automation tool. Below listed questions are most important aspects to consider while selecting the test automation tool.
Ask the following questions whenever you are in a situation to select the automation tool for your organization:


### 4.1. What is the Budget of your organization for automation tool?

The most important thing to consider while selecting the automation tool. Why look for QTP/UFT and research on it when you cannot purchase the license? The QTP tool costs around $8000 (Approx.). If your organization can purchase the license and you are confirmed, then you should download the trial and make a pivot automation project on it to test its feature. Otherwise, you should not spend time researching on it. 


### 4.2. What is the actual Price of the tool?

Next is the price of automation tool. There is not only a license price, but also the price of add-ons (if needed), the support fee, the training fee and upgrade fee. Let’s talk about the license first. 

#### 4.2.1. There are following types of licenses.

##### 4.2.1.1. Node-Locked User License.

The Node-locked User license will support test automation tool to use on a single physical computer in your company network. You can only run one instance of the tool on the licensed computer at a time. This license is usually bound to machine’s host name.

##### 4.2.1.2. Concurrent Floating User License

A floating user license can be shared between different machines, but can only be used by one 	machine at a time. It is not bound to machine name or anything, instead it uses a license manager (installed on a server) to manage the same license across different machines. Basically, with Node-Locked license, you don’t have the liberty to install the tool on one machine, uninstall it and then install it again on any other machine. But with Floating user license, you are allowed to do that.

##### 4.2.1.3. Run Time License

The above mentioned two types of licenses are usually bought to “develop” the scripts. So these are “development” Licenses. To execute the scripts on different machines, you need to have the “execution” or “Runtime” license for each machine.

##### Example: 

if a tester needs to develop and execute test cases on the same machine, then one 	development license is enough. But if he needs to develop on one machine and execute the test cases on three different virtual or 	physical machines, he needs to buy one “development” license and three runtime licenses. Some vendors offer free run time licenses (Like Coded UI) and some offer with a price (like Test 	Complete, Ranorex etc.). So it all depends on vendor to vendor.

##### 4.2.1.4. Open Source License

It is your company’s choice to go for a commercial tool and pay a cost or go for any open source tool. Commercial tools are expensive, but they offer great support and are easy to use with lots of training 	material provided. Commercial tools are usually “one tool for all needs”. Open source tools are free, but are generally harder to learn. There is little official support, but you can find solutions by visiting different forums. Open source solutions are normally for specific needs.

#### 4.2.2. Support, Upgrade and Training Fee:

For support, training and an upgrade fee, you may need to call the company representative. Some companies offer special discounts on bulk purchase of licenses, so sometimes this information is not clearly mentioned on websites. You will get the information through call or emails only.


### 4.3. Does the tool support the Operating System/Browser or Device in which your application runs?

This question is normally dependent on the type of application you are using.

#### 4.3.1. If Desktop Based:

If you are working on a desktop application, you should outline that on how many operating systems you want to test that application.

Example:  Application under test is a desktop based one and requirement is to test it on windows 7 and windows 8.1. Therefore according to the requirement, tool going to chose is Coded UI, because it supports both.

#### 4.3.2. If Browser Based

If you are working on a web application, you should outline that on how many browsers you want to test this application. Let's say user wants to execute his/ her test cases on Firefox, Chrome and IE. Then he/ she should  chose selenium for their web application because it supports all these browsers. Do make sure that the tool you are going to choose should support both older and newer versions of your required browsers.

#### 4.3.3. If Mobile Based

If you are working on Mobile applications, you should know that on which mobile operating systems you have to run your test cases. If your application runs on both android and IOS, your tool should support that. Selenium has separate drivers to run scripts on Android, IOS, Windows Phone and BlackBerry. You can also use a separate tool for each of the Mobile OS. There is Robotium for android, Appium for both IOS and android and CodedUI for Windows phone apps. Again, this comes to the debate of open source vs. commercial. As you can see there are separate 	open source tools to test web based, mobile based and desktop based applications. But if you go for a commercial tool like Test complete, Ranorex or Test Studio, they can test all three types (Mobile, Desktop and Browser Based Applications). So in case of commercial tool, you need to learn only one 	tool to test web, desktop and mobile applications.


### 4.4. Does the tool support the technologies and third party controls used in your application?

This is a very important aspect while selecting the tool. You should know firsthand that what technologies are being used in your application. Consult your developers and write these down. If they are using HTML 5 or Silverlight in web applications, beware, there are not many automation tools to support them. If the tool claims support for these technologies, download the trial version of that tool and try to identify different objects in your application. If the tool fails to identify them, then their claim is false. That activity will save you from the afterwards misery.

### Tools Comparison

The Following table compares different tools with respect to their licensing price and their support for different technologies. (You should take this chart as a learning practice in how to create comparisons between different tools, but the accuracy of the data given is not 100%)

![Tool Compariosn](https://github.com/dasun-h/backend_testing_v1/blob/master/target/Tool%20Comparison.jpg)
 
                       Y = Supported, N =Not Supported, U = Unknown


### 4.5. How many languages the tool supports? Do you have skilled resources for these languages?

Learning the tool is one aspect. Learning the language is another aspect. If you have resources that have expertise in Java, and your tool does not support Java, the time to learn the new language will be added to your automation effort.
Another aspect is that if your product is built on Java, you must have a team of developers that are 	experts in Java. These developers can also help the automation team in terms of Language related 	issues. Selecting the tool which offers a language which is familiar to your resources is important and 	it will help you to minimize the learning curve for your resources.
The selenium WebDriver offers writing scripts in multiple languages such as C#, Java, Python, Ruby and in JavaScript. TestComplete also offers writing script in multiple scripting languages such as VBScript, JScript, DelphiScript, C++Script and C# Script.


### 4.6. Does the tool support connecting with different Data Sources?

If we are using an automation framework like keyword driven or data driven, we need to have the ability to connect our tool to any data source. If the tool provides connectivity with different data sources easily, it will be very beneficial.
See the support for common data sources such as a .CSV file, Excel File, XML file and Database. If these are present in a tool, you are good to go.


### 4.7. How is the reporting mechanism of the automation tool?

When we execute the script, it will either pass or fail. In case of pass, there is not much information 	needed except for the duration and environment info. But in case of failure, we need a 	comprehensive report about the failure. The report should tell us that exactly on which step the script fails. A snapshot of the moment of failure will be an added advantage.
Also, this report should be exported to different formats so that we can share this with stakeholders. In many tools, these options are built-in and in some tools there are ways to make your report comprehensive. This is another thing to look out when you download the trial version of the tool. If it is giving comprehensive reports on failures, it’s best for the organization.


### 4.8. Can the tool be integrated with test case and bug management repositories?

There is a good chance that your organization is already using any test case or bug management tool. Companies obviously want their automated tool to be integrated with their existing test case management tool so that their whole application life cycle is managed properly. This aspect should also be seen while selecting the test automation tool.
QTP supports QLM, Coded UI supports TFS and TestComplete supports QAComplete. Some Open source tools also have support to integrate with existing open source test management tools. It all depends what your organization is actually using.


### 4.9. How is official technical support of the tool?

Here we are talking about commercial tools only. When you select a commercial tool, their support aspect is very important. See the training material provided on the website. Does the website contain videos and tutorials? Does the website has an official forum to ask questions? Download the trial and shoot a question on their forum and see in how many days it gets answered. Do they provide support through call?
The above questions should really be asked every time because you are spending a good amount of money on the tool. If the tool does not have good support, don’t bother to buy it.


### 4.10. Some Technical Aspects to see:

There are some other technical aspects to see as well such as:

#### 4.10.1. Record and playback support

It is not a recommended approach in test automation, but it is good to have in a tool. It simplifies the 	learning process of the tool and helps easy scenarios to be easily automated.

#### 4.10.2. Different Object Recognition methods and Object Mapping Support

There should be a variety of selecting the same object with different methods. Some objects are difficult to recognize. So the variety of selection methods are always helpful. For example, selenium supports selecting objects by id, name, class, link test, XPATH, CSS selector and JavaScript. If one selection method is not working, we have a variety of other methods to choose from which is always helpful.
Similarly, there should be an option to properly Map these objects in the object repository. This repository should be easily update-able and managed. Just to remind you that Selenium does not have built-in support for object mapping.

#### 4.10.3. Different Checkpoints or Assertion Support.

The test case is passed or failed based on checkpoints or assertions. If the tool has a variety of methods to check your expected results, it is beneficial. QTP has a variety of checkpoints such as Standard, Bitmap, Table, XML, Database and File Content Check Points.

#### 4.10.4. Recovery Scenarios Handling.

If the test case fails and you want to continue execution, does the tool support that easily? If recovery scenarios are easy to manage in a tool, it will allow you to execute test cases without any glitch. You can run the test cases at night and in the morning you get the results stating which test cases are failed and which test cases are passed. This will happen only if recovery from failed test cases can be easily managed by the tool. Otherwise, a good amount of automation effort will be wasted in handling recovery scenarios. 


## 5. Get Your Design of Test Automation Framework Right

Test Automation framework allows us to define the scripting methodology to automate tests, creates mechanism to hook into the application under test, execute the tests and report the results. Framework establishes a common standard for the team to achieve the goals.
While designing a test automation framework, the key goal is maintainability. The tests will change and good automation framework will support and facilitate change. If there is any change in any test, it should be very easy to change the automation suite, and in some cases not required to change at all (POM Concept  - Page Object Model). In addition, performance is also important. In a typical automated test suite, several tests will be executed. If each test can be executed faster by a second or so, it will matter! Ultimately we are talking about cutting down the time to test!
The following list will serve as a checklist (not exhaustive) to design your test automation framework:

5.1. Define your scripting standards for business components, system communications, data check points, loggers, reporters etc.
5.2. Hide the complexities and critical aspects of the code from Test engineers and expose them to the implemented Libraries and tests.
5.3. Separate Scripts and Data – automated tests scripts must be separated from the input data store (could be in text, XML, JSON or Excel files). Ideally only input data gets manipulated for testing with multiple values and the script does not change.
5.4. Think through the applications future enhancements and modifications before building your test framework library, and build in the extensibility in it.
5.5. Use the standard process for script versioning.
5.6. Your framework will have components/libraries to handle
* Application Functionality
* Types and sources of Input data
* Communication between utilities, components and systems such as communication between distributed components, check points, communication with logger etc
* Tool Extending capabilities – features which are not supported by the tool that you have selected.


## 6. Select the automation tool which is familiar to your resources

If your resources are familiar with C# and your application to be tested is also developed in C#, then there is no point selecting the tool which does not offer C# to write scripts. Language learning is time taking process. Avoid this learning curve by buying a tool which offers minimal learning curve.

## 7. Ensure high quality of Test Data

A good investment of time and effort should go into creating well-structured test data during the early stages of the automation testing project. This makes the process of writing automated tests easier, in the later stages of the project life-cycle. The quality of test data also determines its reusability and maintainability. You can manage your test data by following below strategies:

### 7.1. Test Data Strategy

* Get data from production
* Generate and mange test data while executing test scripts (random)(test driven)
* Data Separation (manual and automated)
* Pre-define test data - You can create test data module for each test environment. In here you can define your own common test data set and insert or update them in to your database through DML statements. Then Devops can execute those DML scripts, while they are deploying artifacts to test environments. Purpose of having this kind of strategy is to minimize failures due to test data issues.
 
### 7.2. Rollback strategy
* Idea is to get Database to initial state


## 8. Build the right team and invest in training them

Apart from the right tools and a proven testing process, a testing automation project requires a dedicated, and skilled team who are trained to understand the complexity of the project and work accordingly . The challenge in such scenarios is to find skilled, dynamic personnel who should be trained to:
8.1. Handle ambiguous scenarios and test cases
8.2. Conduct manual testing along with developers
8.3. Write automated regression tests
8.4. Execute automated regression packages.
8.5. Handle integration and performance testing
8.6. Plan and gather requirements


## 9. Conduct early and frequent tests

The more frequent and earlier the testing automation process is applied in the project life-cycle, the earlier are the bugs detected in the process. The earlier the bugs are identified, the more economical it is to remove them from the system at a preliminary stage. This process also helps refine the automated test suite for further enhancements.


## 10. Decide what Test Cases to Automate

It is impossible to automate all testing, so it is important to determine what test cases should be automated first. The benefit of automated testing is linked to how many times a given test can be repeated. Tests that are only performed a few times are better left for manual testing. Good test cases for automation are ones that are run frequently and require large amounts of data to perform the same action.

You can get the most benefit out of your automated testing efforts by automating:
* Repetitive tests that run for multiple builds.
* Tests that tend to cause human error.
* Tests that require multiple data sets.
* Frequently used functionality that introduces high risk conditions.
* Tests that are impossible to perform manually.
* Tests that run on several different hardware or software platforms and configurations.
* Tests that take a lot of effort and time when manual testing.

Success in test automation requires careful planning and design work. Start out by creating an automation plan. This allows you to identify the initial set of tests to automate, and serve as a guide for future tests. First, you should define your goal for automated testing and determine which types of tests to automate. There are a few different types of testing, and each has its place in the testing process. For instance, unit testing is used to test a small part of the intended application. To test a certain piece of the application’s UI, you would use functional or GUI testing.
After determining your goal and which types of tests to automate, you should decide what actions your automated tests will perform. Don’t just create test steps that test various aspects of the application’s behavior at one time. Large, complex automated tests are difficult to edit and debug. It is best to divide your tests into several logical, smaller tests. It makes your test environment more coherent and manageable and allows you to share test code, test data and processes. You will get more opportunities to update your automated tests just by adding small tests that address new functionality. Test the functionality of your application as you add it, rather than waiting until the whole feature is implemented.
When creating tests, try to keep them small and focused on one objective. For example, separate tests for read-only versus read/write tests. This allows you to use these individual tests repeatedly without including them in every automated test.
Once you create several simple automated tests, you can group your tests into one, larger automated test. You can organize automated tests by the application’s functional area, major/minor division in the application, common functions or a base set of test data. If an automated test refers to other tests, you may need to create a test tree, where you can run tests in a specific order.


## 11. Test Early and Test Often

To get the most out of your automated testing, testing should be started as early as possible and ran as often as needed. The earlier testers get involved in the life cycle of the project the better, and the more you test, the more bugs you find. Automated unit testing can be implemented on day one and then you can gradually build your automated test suite. Bugs detected early are a lot cheaper to fix than those discovered later in production or deployment.


## 12. Divide your Automated Testing Efforts

Usually, the creation of different tests is based on the QA engineers’ skill levels. It is important to identify the level of experience and skills for each of your team members and divide your automated testing efforts accordingly. For instance, writing automated test scripts requires expert knowledge of scripting languages. Thus, in order to perform these tasks, you should have QA engineers that know the script language provided by the automated testing tool.
Some team members may not be versed in writing automated test scripts. These QA engineers may be better at writing test cases. It is better when an automated testing tool has a way to create automated tests that do not require an in-depth knowledge of scripting languages, like TestComplete’s keyword tests feature. A keyword test (also known as keyword-driven testing) is a simple series of keywords with a specified action. With keyword tests, you can simulate keystrokes, click buttons, select menu items, call object methods and properties, and do a lot more. Keyword tests are often seen as an alternative to automated test scripts. Unlike scripts, they can be easily used by technical and non-technical users and allow users of all levels to create robust and powerful automated tests.
You should also collaborate on your automated testing project with other QA engineers in your department. Testing performed by a team is more effective for finding defects and the right automated testing tool allows you to share your projects with several testers.


## 13. Create Automated Tests that are Resistant to Changes in the UI

Automated tests created with scripts or keyword tests are dependent on the application under test. The user interface of the application may change between builds, especially in the early stages. These changes may affect the test results, or your automated tests may no longer work with future versions of the application. The problem is automated testing tools use a series of properties to identify and locate an object. Sometimes a testing tool relies on location coordinates to find the object. For instance, if the control caption or its location has changed, the automated test will no longer be able to find the object when it runs and will fail. To run the automated test successfully, you may need to replace old names with new ones in the entire project, before running the test against the new version of the application. However, if you provide unique names for your controls, it makes your automated tests resistant to these UI changes and ensures that your automated tests work without having to make changes to the test itself. This also eliminates the automated testing tool from relying on location coordinates to find the control, which is less stable and breaks easily.


## 14. Know the application being tested

The tool selection depends heavily on the technologies used in your product. Know your product inside out before starting the automation. If it is a web application, know the browsers it will support. Know the technologies being used in it. If it is a desktop application, know which language is built upon. What third-party controls are being used in the application. This will help you make the tool selection and future automation easier.


## 15. Good Automation means good manual test case

Nicely written strong manual test cases saves us from automating those test cases which are easy to automate but weak in finding defects. Here is the quote from the book Lessons Learned in Software Testing:

“Automating without good test design may result in a lot of activity, but little value.”

It is always advisable to first write the test case in manual form. Identify all prerequisites and test data. Write steps in a clear manner and write expected results in front of each step. The objective of one test case should be clear and it should be less dependent on the other test cases. Automation engineers should run this test case manually at least once to clearly decide what objects need to be identified and what will be the flow of navigation. All ways try to ask questions with manual testers and clarify unclear areas..
This activity sometimes helps to identify bugs even before the automation script is written. Experts say that majority of bugs is identified in the test automation development phase rather than in actual execution phase.


## 16. Identify opportunities with automation

If you are handed over with a manual test case to automate, don’t just automate that test case as it is. Instead, find further opportunities in your automation, to expand the scope of this test case.
For example, if the manual test case requirement is you have to login to a web page. You can expand this test case by making it data-driven. List all the possible scenarios of login like invalid password, empty password, invalid username, invalid email, blank user name, remember me checked, not checked, etc. List the possible scenarios along with their expected result in an excel file and put this excel file as a data source to your test case. Now this one manual test case, after being automated, can test all the possible scenarios in one go.

Always look for opportunities that can be done with automation, but difficult to do manually. Such as Load Testing scenarios, Performance Benchmarks, Same Tests under different environments with different configurations, Memory Leaks, High Precision Tests etc. These all are difficult scenarios for manual testers.


## 17. You cannot automate everything

Automation means running fewer tests more often. You have to start small by attacking your smoke tests first. Then cover your build acceptance tests. Then move onto your frequently performed tests, then move onto your time taking tests. But make sure every test you automate, it saves time for a manual tester to focus on more important things.

Automation is not here to replace manual testers. Nor it can. It is here to take the repeated work away from manual testers so that they can use their full focus and strength in finding new testing scenarios and bugs.
Automate few tests that are valuable and time savers or difficult to do for manual testers. If you did that, the task of automation is done.


## 18. Avoid GUI Automation when there is an alternate present

GUI automation is always tougher than other types of automated tests. So if there is a situation when you can achieve your target by not automating the GUI, but by some other methods like command line inputs, then the best strategy is to avoid GUI automation.

For example, you want to test the installation of the application. The objective is to check whether application installed or not in a particular environment. One approach is to start the installation and click on “Next” button multiple times through your automation tool. It can be tricky, time consuming and it is subject to maintenance if UI changes. The other approach is to initiate the application installation with a batch file giving silent arguments. The application will silently install showing no GUI. The objective will be achieved in less time and in a more reliable manner.


## 19. Use Automation for other useful purposes as well

Automation is such a fantastic thing. You can achieve such things from it that you don’t normally think about. Automation is not just about programming a manual test case. Instead, you can use automation to facilitate different operations in your organization.

For example, you can use automation to create master data and setup configurations automatically for manual testers. So that they can start their testing as early as possible.

Example: Let's say, we wants to switch from our test case management tool. To do that we are using “Test Director” (now HP ALM) and wanted to switch to TFS (Team Foundation Server). We had around 4000 manual Test Cases and Bugs in Test Director. Transferring them manually to TFS could take about a month. So our solution here is to use some automation.


## 20. Manual vs. Automated – Testing vs. Checking

Avoid comparison between manual and automated testing. They are both needed as each serves a different purpose. Automated tests are a set of instructions written by a person to do a specific task. Every time an automated test is run, it will follow exactly the same steps as instructed and only check for things that is being asked to check.
On the other hand, during manual testing, tester’s brain is engaged and can spot other failures in the system. The test steps may not necessarily be the same every time, as the tester can alter the flows during the testing; this is especially true in case of exploratory testing.


## 21. Automate Regression Tests

The main reason you want to automate a test, is because you want to execute the test repeatedly on every new release. If the test requires to be executed only once, then the effort to automate the test can outweigh the benefits.
Regression tests are required to be executed repeatedly as the software under test evolves. This can be very time consuming and a boring task for QA to have to run regression tests every day. Regression tests are good candidates for test automation.


## 22. Design Tests Before Automating Them

It is always a good practice to create the test cases and scenarios before starting to automate the tests. It is the good test design than can help in identifying defects, automated tests only execute the test design.
The danger in jumping straight to automation is that you’re only interested in making the script to work and usually only automate positive and happy flow scenarios rather than thinking about the other possible scenarios that can be tested.


## 23. Remove Uncertainty from Automated Tests

One of the key points of automated testing is the ability to give consistent results, so that we can be certain that something has actually gone wrong when a test fails.
If an automated test passes in one run and fails in the next run, without any changes on the software under test, we cannot be certain if the failure is due to the application or due to other factors, such as test environment issues or problems in the test code itself.
When there are failures, we have to analyze the results to see what had gone wrong, and when we have lots of inconsistent or false positive results, it increases analysis time.
Don’t be afraid to remove unstable tests from regression packs; instead aim for consistent clean results that you can rely on.


## 24. Review Automated Tests for Validity

You will be alarmed by the sheer number of automated tests that are outdated, just don’t check for anything or are not checking the most important verifications!
This could be a symptom of jumping straight to automation without spending enough time before hand planning on what needs to be done and designing good test scenarios.
Always have a colleague to review the automated tests for validity and sanity. Make sure tests are up to date.


## 25. Don’t Automate Unstable Functionality

As a new feature or functionality is being developed, many things can go wrong and even the feature may no longer be applicable because the business have changed their mind.
If you started automating tests as the feature was being developed, the tests need to be updated many times as the feature evolves and can be quite daunting trying to keep up with all the changes. And if the feature is no longer applicable, all that effort on test automation is wasted.
Therefore, it is always best to automate a functionality once it has been stabilized and less subject to change.


## 26. Don’t Expect Magic From Test Automation

The primary reason for test automation is to free up QA time for interesting exploratory testing and to give confidence to the team that the application is still in good order as new changes are delivered.
Don’t expect automation to find lots of bugs. In fact, the number of bugs found by automation is always much less than manual and exploratory testing.


## 27. Don’t Rely Solely on Automation – Beware of Passing Tests

Automated regression tests can give a sense of confidence for the team because regression tests should still pass as new functionality is delivered. The team start relying on the tests and having a good set of regression tests can act as a safety net.
However, note that not all tests are automated or can be automated, therefore always accompany automated tests with exploratory testing.
Sometimes a change in the software should fail a test; however, if all tests are passing that means the defect is missed and because there was no call to action, the defect went unnoticed.


## 28. Aim for Fast Feedback

Quick feedback is one of the objectives of automated tests, because developers are keen to know if what they have developed works and hasn’t broken current functionality.
In order to get this quick feedback loop, the tests need to be automated at component or API layer without relying on the UI.
Tests run on UI are much slower and prone to error due to GUI changes. In other words, the functionality still works as expected but the tests fail due to changes in the UI. Therefore the tests can become unreliable.


## 29. Understand the Context

Tests can be automated at any layer, Unit, API, Service, GUI. Each layer serves a different purpose for testing.
Unit Tests ensure that the code works at class level, that it compiles and the logic is as expected. Tests at this layer are more verification than validation.
API Tests or Integration Tests ensure a set of functions and classes can work together and data can be passed from one class to another.
GUI Tests on the other hand test user flows and journeys. Generally we would not test for functionality from the UI. This should be done at lower layers.
The main purpose of UI tests is to ensure the whole system works as per some common user scenarios and use cases. Testing at this layer is more Validation rather than Verification
At UI level, we automate scenarios rather than stories.


## 30. Use Test Techniques in Test Automation

The test techniques that we learned in ISTQB, are not just for manual testing. They are also applicable to automated testing. Techniques such as Boundary Value Analysis, Equivalence Partitioning, State Transition Testing, Pair wise Testing can provide a lot of benefits in automated testing.


## 31. Don’t Automate Chaos

In order to get the most out of your automated testing, a good QA process should be in place. If the QA process is chaotic and we add automated testing to that chaos, all we get is faster chaos.
Try to answer questions like, What to automate, When to automate, When to execute the automated tests, Who shall automate the tests, What tools should be used for test automation, etc…


Other References:
- http://www.testingexcellence.com/test-automation-strategy-for-agile-projects/
- http://www.testingexcellence.com/common-myths-test-automation/
- http://www.testingexcellence.com/bdd-guidelines-best-practices/
- http://www.nalashaa.com/introduction-continuous-delivery/
- http://www.nalashaa.com/setting-ci-deployment-automation-ansible/


## 32. How To Design An Effective Test Automation Framework

### 32.1. Test Automation Definition

Being in the software industry, we very well know that test automation is defined as a process of performing software testing activity by utilizing various test automation tools, the type of test automation tools can either be open source or licensed versions. Here’s a list of the popular test automation tools (HP’s Unified Functional Testing [UFT], Selenium, IBM’s Rational Functional Tester [RFT], FitNesseetc.). Before initiating test automation, it is profoundly recommended by software quality assurance experts to create a test automation framework, which would not only support the entire software testing process, but also help in improving the quality of software testing process. In a way test automation framework allows a software tester or software testing company to effectively perform automated software testing.

### 32.2. Test Automation Framework Design

Generally speaking, a framework is defined as a real or conceptual structure created to provide support or guidance to an entity that could expand in future. A few others define it as an organization’s way of doing things. In the software industry, it is a widely accepted practice to follow a set of standards or frameworks that could help in successful execution of software projects. In simple terms, a test automation framework can be defined as a set of processes, standards and interactions between the components in which scripts are designed and executed.
Below are some of the key parameters that a software tester needs to keep in mind, while developing a test automation framework.
* Handle scripts and data separately
* Create libraries
* Follow coding standards
* Offer high extensibility
* Less maintenance
* Script/Framework version control


Let’s explore each of this point in detail.

#### 32.2.1. Handle scripts and data separately

Automated test scripts should be clearly separated from the input data store (e.g. XML, Ms-Excel files, Flat files or Databases), so that no modifications are required to the test scripts whenever data has to be changed for multiple input values.

#### 32.2.2. Library

A library should contain all reusable components and external connections such as databases, generic functions, application functions etc. Software testers should be exposed only to the implemented libraries and tests should be performed by invoking these libraries.

#### 32.2.3. Coding Standards

Scripting standards should always be maintained across the test automation framework, which will discourage individual coding practices and help in maintaining code uniformity, which makes it easier for software testers and developers to interpret.

#### 32.2.4. Extensibility and Maintenance

An ideal test automation framework should steadily support all new enhancements to the software application and allow modification of existing features e.g. A reusable library can be created, which would help in enhancing application features with minimal effort.

#### 32.2.5. Script/Framework Versioning

Versions of framework / scripts should be maintained either in a local repository or versioning tool, which would help in easy monitoring of changes to the software code.
