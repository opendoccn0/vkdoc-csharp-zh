![](images/979-8-8688-0023-8_CoverFigure.jpg)

Editor Zhimin Zhan Brisbane, QLD, Australia Author ISBN 979-8-8688-0022-1e-ISBN 979-8-8688-0023-8 [https://doi.org/10.1007/979-8-8688-0023-8](https://doi.org/10.1007/979-8-8688-0023-8) © Courtney Zhan, Edited by Zhimin Zhan 2015, This book's first edition was published by the author on CreateSpace., 2024 This work is subject to copyright. All rights are solely and exclusively licensed by the Publisher, whether the whole or part of the material is concerned, specifically the rights of translation, reprinting, reuse of illustrations, recitation, broadcasting, reproduction on microfilms or in any other physical way, and transmission or information storage and retrieval, electronic adaptation, computer software, or by similar or dissimilar methodology now known or hereafter developed. The use of general descriptive names, registered names, trademarks, service marks, etc. in this publication does not imply, even in the absence of a specific statement, that such names are exempt from the relevant protective laws and regulations and therefore free for general use. The publisher, the authors, and the editors are safe to assume that the advice and information in this book are believed to be true and accurate at the date of publication. Neither the publisher nor the authors or the editors give a warranty, expressed or implied, with respect to the material contained herein or for any errors or omissions that may have been made. The publisher remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

This Apress imprint is published by the registered company APress Media, LLC, part of Springer Nature.

The registered company address is: 1 New York Plaza, New York, NY 10004, U.S.A.

*This book is dedicated to my mum, Xindi.*

Preface

It has been nearly eight years since *Selenium WebDriver Recipes for C# Third Edition* was published. Since then,

*   Selenium WebDriver v2 → v4

*   Visual Studio 2013 → 2022

*   The uprising of VS Code

*   Browser market changes mean IE and Edge (classic) are gone.

It is about time to update this book.

There is one observation we want to point out. Before starting this edition, we opened the recipes and ran all tests in Visual Studio 2022, and 138 out of 171 tests passed. Please note this was Selenium WebDriver v2 (from 8 years ago) running against the latest Chrome browser (v114). The majority of the test failures were related to the changes in external websites and Firefox tests (which were not configured). This shows the high stability of WebDriver.

## What’s New

Selenium’s new features and improvements include the following:

*   DOM shadow roots

*   Relative locators

*   Chrome DevTools

*   New APIs

*   …and more!

What’s new in this book:

*   New (about 15% more) and updated recipes

*   Using Visual Studio Code as the tool for developing/executing test scripts

*   Executing Selenium C# tests in a BuildWise continuous testing server

## Who Should Read This Book

This book is for software testers or programmers who are writing (or want to learn how to write) automated tests with Selenium WebDriver. To get the most out of this book, basic C# coding skill is required.

## How to Read This Book

Typically, a recipe book serves as a reference, allowing readers to navigate directly to the specific topic of interest. For instance, if you encounter a challenge while testing a multiple select list and require guidance, you can refer to the Table of Contents and locate the relevant chapter. This book supports this style of reading. Since the recipes are arranged according to their levels of complexity, you will also be able to work through the book from the front to back if you are looking to learn test automation with Selenium WebDriver.

## Recipe Test Scripts

To help you learn more effectively, this book has a dedicated site^([¹](#fn1)) that contains the recipe test scripts and related resources.

As the old saying goes, “*There’s more than one way to skin a cat*.” When it comes to achieving the desired testing outcomes, there are often multiple approaches. The recipe test scripts in this book are written for simplicity, so there is always room for improvement. But for many, understanding the solution quickly and getting the job done are probably more important.

If you have a better and simpler way, please let us know. All recipe test scripts are Selenium WebDriver 4 compliant and can be executed on Chrome, Firefox, and Edge on multiple platforms.

## Send Us Feedback

We appreciate your comments, suggestions, and reports on errors in the book and the recipe test scripts. You may submit your feedback on the book site.

*Courtney Zhan and Zhimin Zhan*

September 2023

About the Authors Footnotes [1](#395095_3_En_BookFrontmatter_OnlinePDF.xhtml#Fn1_source)  

# 1. Introduction

Selenium WebDriver is a free and open-source library for automating web applications. Basically, you can use it to drive web apps in a browser and for testing purposes.

## Selenium WebDriver

Selenium WebDriver is a merger of Selenium v1 and another automation framework called WebDriver led by Simon Stewart at Google. (Simon later joined Facebook and Apple.) Selenium 2.0 was released in July 2011\. We use “Selenium,” “WebDriver,” and “Selenium WebDriver” interchangeably in this book. Selenium v3 and v4 were released in October of 2016 and October of 2021, respectively.

## Selenium Language Bindings

Selenium scripts can be written in multiple programming languages such as Java, C#, JavaScript, Python, and Ruby (the core ones). All examples in this book are written in Selenium with C# binding. As you will see in the examples below, the use of Selenium in different bindings is very similar. Once you master one, you can apply it to others quite easily. Take a look at a simple Selenium test script in four different language bindings: C#, Java, Python, and Ruby.

**C#:**

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
class GoogleSearch
{
static void Main()
{
// Create a new instance of the driver
IWebDriver driver = new ChromeDriver();
// And now use this to visit Google
driver.Navigate().GoToUrl("http://www.google.com");
// Find the text input element by its name
IWebElement query = driver.FindElement(By.Name("q"));
// Enter something to search for
query.SendKeys("Hello Selenium WebDriver!");
// Submit the form based on an element in the form
query.Submit();
// Check the title of the page
Console.WriteLine(driver.Title);
}
}
```

**Java:**

```
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
public class GoogleSearch  {
public static void main(String[] args) {
WebDriver driver = new FirefoxDriver();
driver.get("http://www.google.com");
WebElement element = driver.findElement(By.name("q"));
element.sendKeys("Hello Selenium WebDriver!");
element.submit();
System.out.println("Page title is: " + driver.getTitle());
}
}
```

**Python:**

```
from selenium import webdriver
driver = webdriver.Firefox()
driver.get("http://www.google.com")
elem = driver.find_element_by_name("q")
elem.send_keys("Hello WebDriver!")
elem.submit()
print(driver.title)
```

**Ruby:**

```
require "selenium-webdriver"
driver = Selenium::WebDriver.for :chrome
driver.navigate.to "http://www.google.com"
element = driver.find_element(:name, 'q')
element.send_keys "Hello Selenium WebDriver!"
element.submit
puts driver.title
```

## Set Up the Development Environment - Visual Studio Code

Both the free Visual Studio Code (VS Code, for short) and the traditional Visual Studio IDE (Community or Enterprise edition) can be used to develop and execute C# Selenium tests.

VS Code is a popular, if not *the* most popular, code editor and is more lightweight than the Visual Studio IDE. The Visual Studio IDE is better suited for development work. If you are only doing testing, VS Code is more than enough. We will use VS Code in this book. If you would like to use Visual Studio IDE, see the Appendix for setup instructions.

### Prerequisites

*   Download and install VS Code.

*   A browser, such as Chrome or Firefox

*   Have the browser’s driver (such as the ChromeDriver executable) included in the PATH.

### Set Up Visual Studio Code

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig1_HTML.jpg)

A screenshot of the Microsoft dot net S D K installation. Introduction, destination select, installation type, installation, and summary are listed on the left. The writing file is loading.

Figure 1-1

.NET SDK Installer screenshot

1.  **Install the .NET SDK****.**

    Download it from [`https://dotnet.microsoft.com/en-us/download/dotnet/7.0`](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)^([²](#fn2)). Note that .NET SDK now works on all major platforms. We chose macOS X64 since we were using a Mac. Obviously, it works on Windows too.

    Run the installer (Figure [1-1](#395095_3_En_1_Chapter.xhtml#Fig1)).

Verify it was installed correctly by running this code in a new terminal window:

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig2_HTML.jpg)

A screenshot of the Visual Studio depicts C-sharp typed in the search bar, with the C-sharp extension link displayed below.

Figure 1-2

Visual Studio Code’s C# extension

1.  **Install the C# and NuGet package manager extensions into VS Code.**

    Click the Extensions tab on the left pane in VS Code (or use `Command + Shift + X` on a Mac or `Control + Shift + X` on Windows). Search for C# in the Extension Marketplace. This will add support for C# in VS Code. Install it (Figure [1-2](#395095_3_En_1_Chapter.xhtml#Fig2)).

```
$ dotnet --version
7.0.202
```

Repeat the same process for the NuGet Package Manager, which helps to add libraries, such as Selenium WebDriver, to test projects (Figure [1-3](#395095_3_En_1_Chapter.xhtml#Fig3)).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig3_HTML.jpg)

A screenshot of the Visual Studio depicts NuGet typed in the search bar, with the NuGet package manager extension link displayed below.

Figure 1-3

Visual Studio Code’s NuGet Package Manager extension

1.  **Create a MSTest project folder.**

    The MSTest framework is a test framework which is included by default with Microsoft Visual Studio.

    From the terminal, run the following command to create a project named HelloSeleniumTest:

```
$ dotnet new mstest -o HelloSeleniumTest
```

Sample output:

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig4_HTML.jpg)

A screenshot of running a test in Visual Studio Code. The unit test is selected under the explorer, which displays program codes on the right. The output is displayed at the bottom and marked with arrows.

Figure 1-4

How to run an empty test in Visual Studio Code

1.  **Open the newly created test project folder in VS Code.**

    Run the (empty) test case by clicking the `Run Test` link, as indicated in Figure [1-4](#395095_3_En_1_Chapter.xhtml#Fig4).

```
The template "MSTest Test Project" was created successfully.
Processing post-creation actions...
Restoring /Users/courtney/tmp/HelloSeleniumTest/HelloSeleniumTest.csproj:
Determining projects to restore...
Restored /Users/courtney/tmp/HelloSeleniumTest/HelloSeleniumTest.csproj
(in 1.16 sec).
Restore succeeded.
```

There is an extra compilation step, which was taken care of by VS Code, for readers who have only used scripting languages, such as Ruby and Python, as C# is a compiled language. As you can see, `HelloSeleniumTest.dll` is the output of the compilation (a.k.a. build).

This empty test case is meaningless, but if it passes, it means your MSTest setup (with SDK) is correct.

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig5_HTML.jpg)

A screenshot of Visual Studio Code. NuGet is typed on the search bar. NuGet package manager with add package is selected from the suggestion list.

Figure 1-5

Executing NuGet Package Manager’s Add Package command in Visual Studio Code

1.  **Add the Selenium WebDriver package to the test project.**

    You want to run a Selenium C# test that drives a Chrome browser (on macOS). There are three prerequisites:
    *   The Chrome browser

    *   The ChromeDriver for the matching browser version is in the PATH

    *   The Selenium WebDriver library must be installed and configured in the test project.

    The first two are generic and needed for any WebDriver-powered automation. The third one you can achieve with the NuGet package manager.

    Press `Command + Shift + P` on Mac (or `Control + Shift + P` on Windows) to start the Command Palette, type **NuGet**, and select the **NuGet Package Manager: Add Package** option, as shown in Figure [1-5](#395095_3_En_1_Chapter.xhtml#Fig5).

Then type in **Selenium** and press the Enter key (Figure [1-6](#395095_3_En_1_Chapter.xhtml#Fig6)).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig6_HTML.jpg)

A screenshot of Visual Studio Code. A list of selenium packages is listed under the search bar. Selenium web driver is selected from the list.

Figure 1-6

Adding the package Selenium.WebDriver in Visual Studio Code

Press the Enter key to select Selenium.WebDriver. Then select the latest version (in our case, 4.8.2). See Figure [1-7](#395095_3_En_1_Chapter.xhtml#Fig7).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig7_HTML.jpg)

A screenshot of Visual Studio Code with a list of Selenium web driver package versions. Version 4 point 8 point 2 is selected.

Figure 1-7

Selecting Selenium.WebDriver’s package version in Visual Studio Code

After that, you will see popups at the right bottom of VS Code (Figure [1-8](#395095_3_En_1_Chapter.xhtml#Fig8)).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig8_HTML.jpg)

A screenshot of 2 pop-up messages to execute the restore command for the unresolved dependencies and a success message for Selenium web driver writing.

Figure 1-8

Prompt to restore unresolved dependencies in Visual Studio Code

Click the Restore button.

1.  **First Selenium C# test**

    Add a new file, `LoginTest.cs`, to the project (in VS Code). Paste in this content:

    ```
    namespace HelloSeleniumTest;
    using OpenQA.Selenium;
    using OpenQA.Selenium.Chrome;
    [TestClass]
    public class SeleniumLoginOkTest
    {
    IWebDriver driver = null;
    [TestMethod]
    public void TestLoginOK()
    {
    driver = new ChromeDriver();
    driver.Navigate().GoToUrl("http://travel.agileway.net");
    driver.FindElement(By.Name("username")).SendKeys("agileway");
    driver.FindElement(By.Name("password")).SendKeys("testwise");
    driver.FindElement(By.Name("password")).Submit();
    Assert.IsTrue(driver.PageSource.Contains("Signed in!"));
    driver.Quit();
    }
    }
    ```

Run it (as shown earlier in Step 4). You will see a Chrome browser launch and log into the AgileTravel site.

## Cross-Browser Testing

One big advantage of Selenium WebDriver over other web automation frameworks, in our opinions, is that it supports all major web browsers: Chrome, Safari, Microsoft Edge, and Firefox. To be more precise, all major browser vendors support WebDriver, a W3C standard.

The browser market nowadays is more diversified (based on the StatsCounter^([³](#fn3)), the usage shares in May 2023 for Chrome, Safari, Edge, and Firefox are 66.0%, 12.8%, 9.9%, and 5.3%, respectively). It is logical that all external facing web sites require serious cross-browser testing. Selenium is a natural choice for this purpose because it far exceeds other web automation tools and frameworks.

### Chrome

To run Selenium tests in Google Chrome, besides the Chrome browser itself, ChromeDriver^([⁴](#fn4)) needs to be installed. Visit [`https://chromedriver.chromium.org/downloads`](https://chromedriver.chromium.org/downloads)^([⁵](#fn5)) and choose a version that matches your browser (Figure [1-9](#395095_3_En_1_Chapter.xhtml#Fig9)).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig9_HTML.jpg)

A screenshot of the download page in Chrome driver. It displays the parent directory consisting of the chrome driver links for Linux 64, Mac 64, Mac arm 64, and Win 32.

Figure 1-9

ChromeDriver downloads page

Download the one for your target platform, unzip it, and put the chromedriver executable in your PATH. To verify the installation, open a command window, execute the command `chromedriver –version`. You should see something like Figure [1-10](#395095_3_En_1_Chapter.xhtml#Fig10).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig10_HTML.jpg)

A screenshot of the Chrome driver version verification in a command window. It displays 3 lines of command lines.

Figure 1-10

Verifying the ChromeDriver version via the command line

The following code launches a new Chrome browser window and closes it one second later:

```
namespace HelloSeleniumTest;
using System;
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
public class HelloSelenium {
public static void main(String[] args) {
IWebDriver driver = new ChromeDriver();
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
}
```

*C# beginners might be confused/frustrated when running this simple code snippet, with issues related to “project,” “namespace,” and “compiling.” Don't worry. We will cover the test execution shortly. For readers who have used a good scripting language such as Ruby: Yes, test automation with Ruby is a lot easier.*

### Firefox

Selenium for Firefox requires geckodriver^([⁶](#fn6)). The following test script will open a web site in a new Firefox window:

```
using OpenQA.Selenium.Firefox;
// ...
IWebDriver driver = new FirefoxDriver();
```

### Safari

Safari is the default macOS web browser. While Safari supports WebDriver out of the box, you will need to do minor setup to enable automation.

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig11_HTML.jpg)

A screenshot of the advanced settings in the safari. It displays a set of radio button options for smart search fields, accessibility, and reading lists, dropdown lists for the style sheets, and default encoding. Show color in the compact tab bar and show develop menu in the menu bar are checked.

Figure 1-11

Enabling the Develop menu in Safari’s settings

1.  **Enable Developer Tools in Safari.**

    Open Safari’s Preferences (`Safari ➤ Settings` on the top bar or `Command + ,`).

    In the Advanced tab, check the “Show Develop menu in menu bar” box. See Figure [1-11](#395095_3_En_1_Chapter.xhtml#Fig11).

You should see the Develop menu in the top bar of Safari now.

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig12_HTML.jpg)

A screenshot of a list of 4 options in the develop menu tab. The option Allow remote automation is checked.

Figure 1-12

Enabling Remote Automation in Safari’s menu bar

1.  **Enable Remote Automation in Safari.**

    Under the Develop menu tab, check the “Allow Remote Automation” option (Figure [1-12](#395095_3_En_1_Chapter.xhtml#Fig12)).

```
using OpenQA.Selenium.Safari;
// ...
IWebDriver driver = new SafariDriver();
```

### Edge

Edge is Microsoft’s new default web browser on Windows 10+. The current Edge is based on Chromium (the legacy version was deprecated in March 2021). To drive Edge with WebDriver, you need Microsoft Edge WebDriver^([⁷](#fn7)). The installation process is the same as ChromeDriver, and the file is `msedgedriver.exe`.

```
using System.IO;
using OpenQA.Selenium.Edge;
// ...
IWebDriver driver = new EdgeDriver();
```

### Internet Explorer

Internet Explorer has retired. In a rare case that you need to test a certain website against IE, it is still possible. Selenium requires IEDriverServer to drive IE browser. Its installation process is very similar to ChromeDriver. IEDriverServer is available at `https://www.selenium.dev/downloads`^([⁸](#fn8)). Choose the right one based on your Windows version (32- or 64-bit).

```
using OpenQA.Selenium.IE;
//...
IWebDriver driver = new InternetExplorerDriver();
```

## Visual Studio Unit Testing Framework

The script examples above drive browsers. Strictly speaking, they are not tests (*Selenium is an automation framework*). To make the effective use of Selenium scripts for testing, you need to put them in a test framework that defines test structures and provides assertions (performing checks in test scripts). Here is an example using Visual Studio Unit Testing Framework:

```
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using OpenQA.Selenium;
using OpenQA.Selenium.Firefox;
using OpenQA.Selenium.IE;
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.Edge;
using OpenQA.Selenium.Safari;
using System.Collections.ObjectModel;
[TestClass]
public class GoogleSearchDifferentBrowsersTest {
[TestMethod]
public void TestInIE() {
IWebDriver driver = new InternetExplorerDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInFirefox() {
IWebDriver driver = new FirefoxDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInChrome() {
IWebDriver driver = new ChromeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInSafari() {
IWebDriver driver = new SafariDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
[TestMethod]
public void TestInEdge() {
// Default option, MicrosoftWebDriver.exe must be in PATH
IWebDriver driver = new EdgeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
System.Threading.Thread.Sleep(1000);
driver.Quit();
}
}
```

`[TestMethod]` annotates a test case below, in a format of `TestCapitalCase`. You will find more about VS Unit Test Framework from its home page^([⁹](#fn9)). However, we honestly don’t think it is necessary. The part used for test scripts is not much and is quite intuitive. After studying and trying out some examples, you will be quite comfortable with it.

### Visual Studio Unit Testing Framework Fixtures

If you worked with xUnit before, you must know the `setUp()` and `tearDown()` fixtures, which are called before or after every test. In VS Unit Test Framework, by using annotations (`[ClassInitialize]`, `[TestInitialize]`, `[TestCleanup]`, and `[ClassCleanup]`), you can choose the name for the fixtures. Here is an example:

```
[ClassInitialize]
public static void BeforeAll() {
// run before all test cases
}
[TestInitialize]
public void Before() {
// run before each test case
}
[TestMethod]
public void TestCase1() {
// one test case
}
[TestMethod]
public void TestCase2() {
// another test case
}
[TestCleanup]
public void After() {
// run after each test case
}
[ClassCleanup]
public static void AfterAll() {
// run after all test cases, typically, close browser
}
```

Please note that [`ClassCleanup]` does not guarantee all tests from one test class have been executed before a new test class is initialized. What does this mean for your execution? If you run one test case or all test cases in a single test class, `[ClassCleanup]` is invoked, it will run as you expected. However, when you run several test classes in one go, when `[ClassCleanup]` is invoked, it is nondeterministic (which could lead to many opened browser windows). This is not good. Read this MSDN blog post for explanation: “ClassCleanup May Run Later Than You Think.”^([^(10)](#fn10))

## Alternative Framework: NUnit

NUnit^([^(11)](#fn11)), inspired by JUnit, is an open-source unit testing framework for Microsoft .NET. If you have used JUnit before, you will find similarities in NUnit. Compared to VSTest, NUnit is more flexible for executing tests from the command line with JUnit style test reports (which can be easily integrated with CI Servers).

However, you will need to spend some effort getting NUnit to work with Visual Studio.

## Run Recipe Scripts

Test scripts for all recipes can be downloaded from this book’s site. They are all in the ready-to-run state. We include the target web pages as well as the Selenium test scripts. There are two kinds of target web pages: local HTML files and web pages on a live site. Running the tests written for live sites requires an Internet connection.

## Run Test(s) in VS Code

The most convenient way to run one test case or a test suite is to do it in an IDE. When you have a large number of test cases, the most effective way to run all tests is done by a continuous testing process, which we cover in a later chapter.

### Find the Test Case

You can locate the recipe either by following the chapter or searching by name. There can be hundreds of test cases in one test project. Being able to quickly navigate to the test case is important when your test suite is large.

Visual Studio Code has a Navigate To Symbol command; its default keyboard shortcut is **Command** + **T** on Mac (or **Control** + **T** on Windows). See Figure [1-13](#395095_3_En_1_Chapter.xhtml#Fig13).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig13_HTML.jpg)

A screenshot of the Google search different browser test. The symbol hash is typed on the search bar. It displays a list of test files.

Figure 1-13

Visual Studio Code’s Navigate To Symbol search box

A pop-up window lists all artifacts (test methods and classes) in the project for your selection. The search starts as soon as you type, as you can see in Figure [1-14](#395095_3_En_1_Chapter.xhtml#Fig14).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig14_HTML.jpg)

A screenshot of the Google search different browser test. The symbol hash fire is typed on the search bar. The test in Firefox is listed below.

Figure 1-14

Visual Studio Code’s Navigate To Symbol search box jumping to a specific test

### Run an Individual Test Case

Under the `[TestMethod]` annotation, there is an option called `Run Test`. Click this button to run the single test case (see Figure [1-15](#395095_3_En_1_Chapter.xhtml#Fig15)).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig15_HTML.jpg)

A screenshot of a set of program code in Visual Studio Code. The run test option is highlighted at the top. A public void test in Firefox function is called in the program.

Figure 1-15

The Run Test button in Visual Studio Code

Figure [1-16](#395095_3_En_1_Chapter.xhtml#Fig16) shows a screenshot of the execution panel where one test case has passed.

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig16_HTML.jpg)

A screenshot of the output in the Visual Studio Code. It displays the results of total tests 1, passed 1, failed 0, and skipped 0.

Figure 1-16

Visual Studio Code execution panel after executing a test

### Run All Test Cases in a Test Script File

You can also run all test cases in the currently opened test script file by clicking the `Run All Tests` button under the `[TestClass]` annotation, as shown in Figure [1-17](#395095_3_En_1_Chapter.xhtml#Fig17).

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig17_HTML.jpg)

A screenshot of a set of program code in Visual Studio Code. The run-all test option is highlighted at the top. A public class Google search different browsers test is called in the program.

Figure 1-17

The Run All Tests (in the current file) button in Visual Studio Code

Figure [1-18](#395095_3_En_1_Chapter.xhtml#Fig18) is a screenshot of the execution panel where all test cases in a test script file have passed.

![](images/395095_3_En_1_Chapter/395095_3_En_1_Fig18_HTML.jpg)

A screenshot of the output in the Visual Studio Code. It displays the results of total tests 4, passed 4, failed 0, and skipped 0.

Figure 1-18

Visual Studio Code execution panel after executing tests

### Run Tests from the Command Line

One key advantage of open-source test automation frameworks, such as Selenium, is FREEDOM. You can edit the test scripts in any text editor and run them from a command line. Here are two reasons why a test automation engineer must know how to execute tests from command line:

*   You can eliminate issues from tools.

*   It’s required for continuous testing because the CT server invokes test executions this way.

To run a C# class, you need to compile it first (if you’re using an IDE, this is usually done automatically before execution).

1.  **Open a command prompt.**

    You can use the standard command window (`cmd.exe`) or PowerShell. Also, most IDEs (including VS Code) provide an interface for the terminal. In VS code, you jump to the terminal with **Control** + **`**.

2.  **Change directory to your solution/working folder.**

1.  **Run all test cases using the** **dotnet test** **in one test script (class).**

    Run all tests in a file with dotnet test --filter NameSpace.TestClass.

    ```
    dotnet test --filter SeleniumRecipes.GoogleSearchDifferentBrowsersTest
    ```

2.  **Run an individual test case.**

    To only run a single test case, use `NameSpace.TestClass.TestMethod` instead. For example:

    ```
    dotnet test --filter SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInFirefox
    ```

```
cd C:\books\SeleniumRecipes-C#\recipes\SeleniumRecipes
```

To run multiple test cases, use double quotations around the filter and the OR operator (`|`) to separate test classes:

```
dotnet test --filter "SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInFirefox | SeleniumRecipes.GoogleSearchDifferentBrowsersTest.TestInChrome"
```

Sample output:

```
Starting test execution, please wait...
A total of 1 test files matched the specified pattern.
Passed!  - Failed:  0, Passed:  2, Skipped:  0, Total:  2, Duration: 12 s
- SeleniumRecipesCSharp.dll (net7.0)
```

Footnotes [1](#395095_3_En_1_Chapter.xhtml#Fn1_source)   [2](#395095_3_En_1_Chapter.xhtml#Fn2_source)   [3](#395095_3_En_1_Chapter.xhtml#Fn3_source)   [4](#395095_3_En_1_Chapter.xhtml#Fn4_source)   [5](#395095_3_En_1_Chapter.xhtml#Fn5_source)   [6](#395095_3_En_1_Chapter.xhtml#Fn6_source)   [7](#395095_3_En_1_Chapter.xhtml#Fn7_source)   [8](#395095_3_En_1_Chapter.xhtml#Fn8_source)   [9](#395095_3_En_1_Chapter.xhtml#Fn9_source)   [10](#395095_3_En_1_Chapter.xhtml#Fn10_source)  

# 2. Locating Web Elements

As you may have already figured out, to drive an element in a page, you need to find it first. Selenium uses locators to find and match elements on web page. There are eight locators in Selenium, shown in Table [2-1](#395095_3_En_2_Chapter.xhtml#Tab1).

Table 2-1

Selenium Locators

| Table | Example |
| --- | --- |
| ID | `FindElement(By.Id("user"))` |
| Name | `FindElement(By.Name("username"))` |
| Link Text | `FindElement(By.LinkText("Login"))` |
| Partial Link Text | `FindElement(By.PartialLinkText("Next"))` |
| Xpath | `FindElement(By.Xpath("//div[@id='login']/input"))` |
| Tag Name | `FindElement(By.TagName("body"))` |
| Class Name | `FindElement(By.ClassName("table"))` |
| CSS | `FindElement(By.CssSelector, "#login > input[type="text"]"))` |

Selenium WebDriver 4 (released in October 2021) added a new locator type called **Relative**, which we don’t find that useful, yet. We include one simple example use of one relative locator in this chapter and more in Chapter [25](#395095_3_En_25_Chapter.xhtml).

You may use any one of the locators to narrow down the element you are looking for.

## Start a Browser

Testing websites starts with a browser.

```
static WebDriver driver = new ChromeDriver();
driver.Navigate().GoToUrl("https://agileway.com.au/demo")
// or
driver.Url = "https://agileway.com.au/demo";
```

Use `ChromeDriver`, `SafariDriver`, `EdgeDriver`, and `FirefoxDriver` for testing in Chrome, Safari, Edge, and Firefox, respectively.

Note: Test Site

We prepared the test pages for the recipes. You can download them (in a zip file) from the book’s site. Unzip to a local directory and refer to test pages like this:

`siteUrl = "file:///Users/courtney/work/books/SeleniumRecipes-C%23/site";driver.Navigate().GoToUrl(siteUrl + "/button.html");`

For beginners, we recommend closing the browser window at the end of a test class.

```
driver.Quit();
```

There is also `driver.Close()`, which closes the browser window with the focus. `driver.Quit()` closes all browser windows and ends the WebDriver session.

### Inspect a Web Element in a Browser

Note

Every web page is set by its page source in HTML.

A simple way to find the HTML fragment for a web element is to right-click the web element in a Chrome browser and select **Inspect**, as shown in Figure [2-1](#395095_3_En_2_Chapter.xhtml#Fig1).

![](images/395095_3_En_2_Chapter/395095_3_En_2_Fig1_HTML.jpg)

Two screenshots. The left one denotes a context menu highlighting the inspect option at the bottom. The screenshot on the right exhibits a snippet of code indicating the comment under the div style element.

Figure 2-1

Inspect mode on the Chrome browser

Then choose an appropriate Selenium locator based on the HTML fragment. It is not hard, and you don’t even have to know HTML well. After some trial and error (like the recipes in this book), you will get it quite quickly. For example, for the text box in Figure [2-1](#395095_3_En_2_Chapter.xhtml#Fig1), `name="comment"` can be used to locate it.

### Find an Element by ID

Using an ID is the easiest and safest way to locate an element in HTML, if it exists. For a web page that is W3C HTML compliant^([^(12)](#fn12)), the IDs should be unique and identified in web controls. In comparison to texts, test scripts that use IDs are less prone to application changes (e.g., developers may decide to change the label, but are less likely to change the ID).

```
driver.FindElement(By.Id("submit_btn")).Click();   // Button
driver.FindElement(By.Id("cancel_link")).Click();   // Link
driver.FindElement(By.Id("username")).SendKeys("agileway");  // Textfield
driver.FindElement(By.Id("alert_div")).getText();  // HTML Div element
```

### Find an Element by Name

The name attributes are used in form controls such as text fields and radio buttons. The values of the name attributes are passed to the server when a form is submitted. In terms of the least likelihood of a change, the name attribute is probably as good as an ID.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/locators.html");
driver.FindElement(By.Name("comment")).SendKeys("Selenium Cool");
```

### Find an Element by Link Text

For hyperlinks only, using a link’s text is probably the most direct way to click a link because it is what you see on the page.

```
driver.FindElement(By.LinkText("Cancel")).Click();
```

### Find an Element by Partial Link Text

Selenium allows you to identify a hyperlink control with partial text. This can be quite useful when the text is dynamically generated. In other words, the text on one web page might be different on your next visit. You might be able to use the common text shared by these dynamically generated link texts to identify them.

```
// will click the "Cancel" link
driver.FindElement(By.PartialLinkText("ance")).Click();
```

### Find an Element by XPath

XPath, the XML Path Language, is a query language for selecting nodes from an XML document. When a browser renders a web page, it parses it into a DOM tree or similar. XPath can be used to refer to a certain node in the DOM tree. If this sounds a little too technical for you, don’t worry; just remember that XPath is the most powerful way to find a specific web control in HTML.

```
// clicking the checkbox under 'div2' container
driver.FindElement(By.XPath("//*[@id='div2']/input[@type='checkbox']")).Click();
```

Some testers feel intimidated by the complexity of XPath. However, in practice, there is only a limited scope of XPath to master for testers.

AVOID USING COPIED XPATH FROM A BROWSER’S DEVELOPER TOOL

The browser’s developer tool (right-click to select the Inspect element to show it) is very useful for identifying a web element in a web page. You may get the XPath of a web element there, as shown in Figure [2-2](#395095_3_En_2_Chapter.xhtml#Fig2) (in Chrome).

![](images/395095_3_En_2_Chapter/395095_3_En_2_Fig2_HTML.jpg)

A screenshot denotes a line of code indicating a U R L between opening and closing a tag. It indicates a context menu highlighting the copy option from it, which pops up another context menu and highlights the copy x path option at the bottom.

Figure 2-2

Copying the XPath of an element

The copied XPath for the second **Click here** link in the example is as follows:

```
//*[@id="container"]/div[3]/div[2]/a
```

It works. However, we do not recommend this approach because the test script is fragile. If a developer later adds another `div` under `<div id="container">`, the copied XPath will no longer be correct for the element, while `//div[contains(text(), "Second")]/a[text()="Click here"]` still works.

In summary, XPath is a very powerful way to locate web elements when `Id`, `Name`, or `LinkText` are not applicable. Try to use an XPath expression that is less vulnerable to structure changes around the web element.

### Find an Element by a Tag Name

There are a limited set of tag names in HTML. In other words, many elements share the same tag names on a web page. You normally don’t use the `tag_name` locator by itself to locate an element. You often use it with others in chained locators (see the section below). However, there is an exception:

```
driver.FindElement(By.TagName("body")).Text;
```

The above test statement returns the text view of a web page. This is a very useful one because Selenium WebDriver does not have a built-in method to return the text of a web page.

### Find an Element by Class

The `class` attribute of an HTML element is used for styling. It can also be used for identifying elements. Commonly, an HTML element’s class attribute has multiple values, like so:

```
Cancel
Submit
```

You may use any one of them.

```
driver.FindElement(By.ClassName("btn-primary")).Click(); // Submit button
driver.FindElement(By.ClassName("btn")).Click();                  // Cancel link
// the below will return error "Compound class names not permitted"
// driver.FindElement((By.ClassName("btn btn-deault btn-primary")).Click();
```

The `ClassName` locator is convenient for testing JavaScript/CSS libraries (such as TinyMCE), which typically use a set of defined class names.

```
// inline editing
driver.FindElement(By.Id("client_notes")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.ClassName("editable-textarea")).SendKeys("inline notes");
System.Threading.Thread.Sleep(500);
driver.FindElement(By.ClassName("editable-submit")).Click();
```

### Find an Element by CSS Selector

You may also use the CSS path to locate a web element.

```
driver.FindElement(By.CssSelector("#div2 > input[type='checkbox']")).Click();
```

However, the use of a CSS selector is generally more prone to structure changes of a web page.

### Find an Element by Relative Locators

The purpose of relative locators is to find a specific element(s) regarding the position of another element. There was hype about relative locators (first introduced in Sahi Pro). However, we have reservations for two reasons:

*   We rarely have need for relative locators, so XPath is fine.

*   The proximity check (used in relative locators) does not always work as expected.

    *Here are quotes from Simon Stewart’s Selenium 4 master course on TestGuild*^([^(13)](#fn13))*:*
    *   “The way that proximity works, things are looking like they should be found, but sometimes aren’t.”

    *   “Be aware that relative locators are very sensitive to page layout.”

Here is a simple example:

```
using static OpenQA.Selenium.RelativeBy;
IWebElement submitBtn = driver.FindElement(By.ClassName("btn"));
IWebElement textField = driver.FindElement(RelativeBy.WithLocator(By.Name("comment")).Above(submitBtn));
```

You will find more examples of using this new relative locators in Chapter [25](#395095_3_En_25_Chapter.xhtml).

### Chain FindElement to Find Child Elements

For a page containing more than one element with the same attributes, like the following one, you can use the `XPath` locator.

```
 Same checkbox in Div 1

 Same checkbox in Div 2

```

There is another way: you can chain several `FindElement` instances to find a child element.

```
driver.FindElement(By.Id("div2")).FindElement(By.Name("same")).Click();
```

### Find Multiple Elements

As its name suggests, `FindElements` returns a list of matched elements back. Its syntax is the same as `FindElement`, so you can use any of the eight locators.

The following test statement will find two checkboxes under `div#container` and click the second one:

```
ReadOnlyCollection checkbox_elems = driver.FindElements(By.XPath("//div[@id='container']//input[@type='checkbox']"));
System.Console.WriteLine(checkbox_elems);    // => 2
checkbox_elems[1].Click();
```

Sometimes `FindElement` fails due to multiple matching elements on a page, which you were not aware of. `FindElements` will come in handy to find them out.

### Locate a Web Element That Disappears After Inspect

Dynamic elements are generated on the fly and often do not exist in the static page source. The only practical way (we are aware of) is to get them by inspecting the dynamic element directly. However, some web elements disappear after you select the Inspect menu item (via right-click) because their focus has been lost.

There are two workarounds:

![](images/395095_3_En_2_Chapter/395095_3_En_2_Fig3_HTML.jpg)

A screenshot denotes 2 subsequent context menus. The first context menu highlights the Break on option, which pops up another menu highlighting the substrate modifications option at the top.

Figure 2-3

Chrome’s “Break on subtree modifications” setting

1.  Open the developer tools in Chrome and select the **Elements** tab, right-click the parent node of the element you want to inspect, and in the contextual menu, click **Break on** ➤ **Subtree modifications** (Figure [2-3](#395095_3_En_2_Chapter.xhtml#Fig3)).

![](images/395095_3_En_2_Chapter/395095_3_En_2_Fig4_HTML.jpg)

A screenshot of a web browser opened in debugger mode. It highlights an option at the top labeled Paused in debugger. On the right, a dialog box exhibits the settings under the console tab and the timeout value of the debugger.

Figure 2-4

Chrome’s browser debugger mode

1.  One simple workaround (more like a hack, but it works) is to type the following in the browser console:

    `setTimeout(() => { debugger; }, 5000)`

    This gives you 5 seconds to check the element source before the debugger shows up. See Figure [2-4](#395095_3_En_2_Chapter.xhtml#Fig4).

Footnotes [1](#395095_3_En_2_Chapter.xhtml#Fn1_source)   [2](#395095_3_En_2_Chapter.xhtml#Fn2_source)  

# 3. Hyperlink

Hyperlinks (or links) are fundamental elements of web pages. As a matter of fact, hyperlinks make the World Wide Web possible. A sample link is shown in Figure [3-1](#395095_3_En_3_Chapter.xhtml#Fig1) and then we show the HTML source.

![](images/395095_3_En_3_Chapter/395095_3_En_3_Fig1_HTML.jpg)

An underlined text reads recommend selenium.

Figure 3-1

An example of a hyperlink

***HTML source:***

```
Recommend Selenium
```

## Click a Link by Text

Using text is probably the most direct way to click a link in Selenium, as it is what we see on the page.

```
driver.FindElement(By.LinkText("Recommend Selenium")).Click();
```

Please note that using CSS (e.g. `text-transform: uppercase;`) might change the text view from its HTML source. In this case, use the text as you see.

## Click a Link by ID

```
driver.FindElement(By.Id("recommend_selenium_link")).Click();
```

Furthermore, if you are testing a web site with multiple languages, using IDs is probably the most favorable option. You do not want to write test scripts like the following:

```
if (isItalian()) {
driver.FindElement(By.LinkText("Accedi")).Click();
} else if (isChinese()) { // a helper function determines the locale
driver.FindElement(By.LinkText, "登录").Click();
} else {
driver.FindElement(By.LinkText("Sign in")).Click();
}
```

## Click a Link by Partial Text

```
driver.FindElement(By.PartialLinkText("Recommend Seleni")).Click();
```

## Click a Link by XPath

This example finds a link with the text “Recommend Selenium” under a `<p>` tag:

```
driver.FindElement(By.XPath("//p/a[text()='Recommend Selenium']")).Click();
```

You might say the example before (find by `LinkText`) is simpler and more intuitive. That’s correct, but let’s examine another example, shown in Figure [3-2](#395095_3_En_3_Chapter.xhtml#Fig2).

![](images/395095_3_En_3_Chapter/395095_3_En_3_Fig2_HTML.jpg)

A screenshot illustrates two div elements with the labels first div click here and second div click here, indicating interactive elements that can be clicked.

Figure 3-2

An example of hyperlinks

On this page, there are two **Click here** links.

***HTML source:***

```
First div
Click here

Second div
Click here

```

If the test requires you to click the second **Click here** link, the simple

```
FindElement(By.LinkText("Click here"))
```

won’t work (because it clicks the first one). Here is a way to accomplish this using XPath:

```
driver.FindElement(By.XPath(
"//div[contains(text(), \"Second\")]/a[text()=\"Click here\"]")).Click();
```

## Click the Nth Link with Exact Same Label

It is not uncommon that there are multiple links with exactly the same text. By default, Selenium will choose the first one. What if you want to click the second or Nth one?

The web page shown in Figure [3-3](#395095_3_En_3_Chapter.xhtml#Fig3) contains three Show Answer links.

![](images/395095_3_En_3_Chapter/395095_3_En_3_Fig3_HTML.jpg)

A screenshot presents three questions about automated testing, each with a corresponding show answer option. The questions inquire about the perceived importance, past practices, and changes leading to a comprehensive automated test suite.

Figure 3-3

Three ‘Show Answer’ links with the same label

To click the second one,

```
Assert.IsTrue(driver.FindElements(By.LinkText("Show Answer")).Count == 2);
ReadOnlyCollection links = driver.FindElements(By.LinkText("Show Answer"));
links[1].Click(); // click the second one
Assert.IsTrue(driver.PageSource.Contains("second link page")); // second link
```

`FindElements` return a collection (also called an array by some) of web controls matching the criteria in the appearing order. Selenium (in fact, C#) uses 0-based indexing (i.e., the first one is 0).

## Click the Nth Link by CSS Selector

You may also use CSS selector to locate a web element.

```
// Click the 3rd link directly in  tag
driver.FindElement(By.CssSelector("p  > a:nth-child(3)")).Click();
```

However, generally speaking, the use of a stylesheet is more prone to changes.

## Verify If a Link Is Present or Not

```
Assert.IsTrue(driver.FindElement(By.LinkText("Recommend Selenium")).Displayed);
Assert.IsTrue(driver.FindElement(By.Id("recommend_selenium_link")).Displayed);
```

## Get Link Data Attributes

Once a web control is identified, you can get other attributes of the element. This is generally applicable to most of the controls. It’s typically used for assertion purposes.

```
Assert.AreEqual(TestHelper.SiteUrl() + "/index.html",
driver.FindElement(By.LinkText("Recommend Selenium")).GetAttribute("href") );
Assert.AreEqual("recommend_selenium_link",
driver.FindElement(By.LinkText("Recommend Selenium")).GetAttribute("id"));
Assert.AreEqual("Recommend Selenium",
driver.FindElement(By.Id("recommend_selenium_link")).Text);
Assert.AreEqual("a",
driver.FindElement(By.Id("recommend_selenium_link")).TagName);
```

Also, you can get the value of custom attributes of this element and its inline CSS style.

```
Assert.AreEqual("font-size: 14px;",
driver.FindElement(By.Id("recommend_selenium_link")).GetAttribute("style"));
//  Please note using attribute_value("style") won't work
Assert.AreEqual("123",
driver.FindElement(By.Id("recommend_selenium_link")).GetAttribute("data-id"));
```

## Test If a Link Opens a New Browser Window

Clicking the following link will open the linked URL in a new browser window or tab:

```
Open new window
```

While you could use the `SwitchTo()` method (see Chapter [10](#395095_3_En_10_Chapter.xhtml)) to find the new browser window, it’s easier to perform all testing within one browser window. Here’s how:

```
String currentUrl = driver.Url;
String newWindowUrl =
driver.FindElement(By.LinkText("Open new window")).GetAttribute("href");
driver.Navigate().GoToUrl(newWindowUrl);
driver.FindElement(By.Name("name")).SendKeys("sometext");
driver.Navigate().GoToUrl(currentUrl); // back
```

In this test script, you use a local variable named `currentUrl` to store the current URL.

# 4. Button

Buttons can come in two forms: standard and submit buttons. Standard buttons are usually created by the `button` tag, whereas submit buttons are created by the `input` tag (normally within forms). See Figure [4-1](#395095_3_En_4_Chapter.xhtml#Fig1).

![](images/395095_3_En_4_Chapter/395095_3_En_4_Fig1_HTML.jpg)

A screenshot portrays a standard button labeled choose Selenium and a submit button within a form with the input field for a username.

Figure 4-1

Button examples

**HTML source:**

```
Choose Selenium

Username: 

```

Please note that some controls look like buttons but are actually hyperlinks by CSS styling.

## Click a Button by Text

```
driver.FindElement(By.XPath("//button[contains(text(),'Choose Selenium')]"))
.Click();
```

## Click a Form Button by Text

For an input button (in an HTML input tag) in a form, the text shown on the button is the `value` attribute and it might contain extra spaces or invisible characters.

```

The following test script will fail because there is a space character
in the end:

```
driver.FindElement(By.XPath("//input[@value='Space After']")).Click();
```

Changing to match the value exactly will fix it:

```
driver.FindElement(By.XPath("//input[@value='Space After ']")).Click();
```

Submit a Form

In the official Selenium tutorial, the operation
of clicking a form submit button is done by calling the `submit` function on an
input element within a form. For example, the following test script is
to test user sign-in:

```
IWebElement username_element = driver.FindElement(By.Name("user"));
username_element.SendKeys("agileway");
IWebElement password_element = driver.FindElement(By.Name("password"));
password_element.SendKeys("secret");
username_element.Submit();
```

However, this is not our preferred approach. Whenever possible, we write
test scripts this way: one test step corresponds to one user operation,
such as a text entry or a mouse click. This helps us to identify issues
quicker during test debugging. Using `submit` means testers
need a step to define a variable to store an identified element (line 1 in the
above test script). We think this breaks the flow. Here is our version:

```
driver.FindElement(By.Name("user")).SendKeys("agileway");
driver.FindElement(By.Name("password")).SendKeys("secret");
driver.FindElement(By.XPath("//input[@value='Sign in']")).Click();
```

Furthermore, when there is more than one submit button (unlikely but
possible) in a form, calling `submit` is equivalent
to clicking the first submit button only, which might cause
confusion.

Click a Button by ID

As always, a better way to identify a button is to use an ID. This
applies to all controls if IDs are present.

```
driver.FindElement(By.Id("choose_selenium_btn")).Click();
```

For testers who work with a development team, rather than spending
hours finding a way to identify a web control, just go to the
programmers and ask them to add IDs. It usually takes very little effort
for programmers to do so.

Click a Button by Name

For input buttons, like other controls, you can use the `name` attribute to locate a
control.

```
driver.FindElement(By.Name("submit_action")).Click();
```

Click an Image Button

There is another type of button: an image that works like a
submit button in a form. See Figure [4-2](#395095_3_En_4_Chapter.xhtml#Fig2).

![](images/395095_3_En_4_Chapter/395095_3_En_4_Fig2_HTML.jpg)

A screenshot of a go button.

Figure 4-2
An image button

```

Besides using an ID, the button can be identified by using the `src` attribute in an
XPath expression, like so:

```
driver.FindElement(By.XPath("//input[contains(@src, 'button_go.jpg')]")).Click();
```

Click a Button via JavaScript

You may also invoke clicking a button via JavaScript. We had a case
where normal approaches did not click a button reliably on Firefox, but
the following JavaScript worked well:

```
IWebElement aBtn = driver.FindElement(By.Id("choose_selenium_btn"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].click();", aBtn);
```

Assert If a Button Is Present

Just like hyperlinks, you can use `Displayed` to check
whether a control is present on a web page. This check applies to most
of the web
controls in Selenium.

```
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Displayed);
driver.FindElement(By.LinkText("Hide")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsFalse(driver.FindElement(By.Id("choose_selenium_btn")).Displayed);
```

Assert If a Button Is Enabled or Disabled

A web control can
be in a disabled state. A disabled button is unclickable and is
displayed differently, as you can see in Figure [4-3](#395095_3_En_4_Chapter.xhtml#Fig3).

![](images/395095_3_En_4_Chapter/395095_3_En_4_Fig3_HTML.jpg)

A screenshot of a choose selenium button.

Figure 4-3
An example of a grayed-out disabled button

Generally, enabling or disabling buttons (or other web controls) is
triggered by JavaScript.

```
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
driver.FindElement(By.LinkText("Disable")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsFalse(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
driver.FindElement(By.LinkText("Enable")).Click();
System.Threading.Thread.Sleep(500);
Assert.IsTrue(driver.FindElement(By.Id("choose_selenium_btn")).Enabled);
```

5. TextField and TextArea

Text fields are commonly used in a form to pass user-entered text data
to the server. There are two variants (prior to HTML5): password fields
and text areas. The characters in password fields are masked (shown as
asterisks or circles). Text areas allow multiple lines of text. See
Figure [5-1](#395095_3_En_5_Chapter.xhtml#Fig1) for examples.

![](images/395095_3_En_5_Chapter/395095_3_En_5_Fig1_HTML.jpg)

A screenshot depicts a user interface with input fields for a
username with agile way entered, password, and comments, allowing for
multiple lines of text.

Figure 5-1
Typical textfields, including regular type, password type, and multi-line text areas

**HTML source:**

```
Username: 
Password:  
Comments: 

```

Enter Text into a Text Field by Name

```
driver.FindElement(By.Name("username")).SendKeys("agileway");
```

The `name`
attribute is the
identification used by programmers to process data. It applies to all
the web controls in a standard web form.

Enter Text into a Text Field by ID

```
driver.FindElement(By.Id("user")).SendKeys("agileway");
```

Enter Text into a Password Field

In Selenium, password text
fields are treated as normal text fields, except that the entered
text is masked.

```
driver.FindElement(By.Id("pass")).SendKeys("testisfun");
```

Clear a Text Field

Calling `SendKeys()` to the
same text field will concatenate the new text with the old text. So it
is a good idea to clear a text field first and then send keys to it.

```
driver.FindElement(By.Name("username")).SendKeys("test");
driver.FindElement(By.Name("username")).SendKeys(" wisely"); // => 'test wisely'
driver.FindElement(By.Name("username")).Clear();
driver.FindElement(By.Name("username")).SendKeys("agileway");
```

Enter Text into a Multiline Text Area

Selenium treats text areas the same as text
fields.

```
driver.FindElement(By.Id("comments")).SendKeys("Test Automation is\r\nFun!");
```

The \r\n represents a new line on the Windows platform; it’s \n for
Linux and macOS.

Assert a Value

```
driver.FindElement(By.Id("user")).SendKeys("testwisely");
Assert.AreEqual("testwisely",
driver.FindElement(By.Id("user")).GetAttribute("value"));
```

Focus on a Control

After identifying one control, you can set the focus on it. There is no
`Focus()` function for *elements* in
Selenium. You can achieve focusing a control by sending empty keystrokes
to it, like

```
driver.FindElement(By.Id("pass")).SendKeys("");
```

or by using JavaScript, like

```
IWebElement elem = driver.FindElement(By.Id("pass"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].focus();", elem);
```

This workaround can be quite useful. When testing a long web page and
some controls are not visible, trying to click them might throw an
“Element is not visible” error. In that case, setting the focus on the
element might make it visible.

Set a Value to a Read-Only or Disabled Text
Field
Read-only and disabled text fields are not editable
and are shown differently in the browser (typically grayed out).

Read-only text field:

Disabled text field:

```

If a text box is set to be read-only, the following test step will not
work:

```
driver.FindElement(By.Name("readonly_text")).SendKeys("new value");
```

Here is a workaround:

```
((IJavaScriptExecutor)driver)
.ExecuteScript("$('#readonly_text').val('bypass');");
Assert.AreEqual("bypass",
driver.FindElement(By.Id("readonly_text")).GetAttribute("value"));
((IJavaScriptExecutor)driver)
.ExecuteScript("$('#disabled_text').val('anyuse');");
```

Figure [5-2](#395095_3_En_5_Chapter.xhtml#Fig2) shows disabled
and read-only text fields that were injected with two values by the
above test script.

![](images/395095_3_En_5_Chapter/395095_3_En_5_Fig2_HTML.jpg)

A screenshot illustrates a user interface with a disabled text field
containing the placeholder for any use and a read-only text field
displaying the text bypass.

Figure 5-2
Disabled and read-only text fields

Set and Assert the Value of a Hidden Field

A hidden field is
often used to store a default value.

```

The following test script asserts the value of the above hidden field
and changes its value using JavaScript:

```
IWebElement theHiddenElem = driver.FindElement(By.Name("currency"));
Assert.AreEqual("USD", theHiddenElem.GetAttribute("value"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].value='AUD';",
theHiddenElem);
Assert.AreEqual("AUD", theHiddenElem.GetAttribute("value"));
```

6. Radio Button

Figure [6-1](#395095_3_En_6_Chapter.xhtml#Fig1) shows the
typical radio button we’re all familiar with.

![](images/395095_3_En_6_Chapter/395095_3_En_6_Fig1_HTML.jpg)

A radio button selects options from male and female. Male is
selected.

Figure 6-1
Typical radio button

**HTML source:**

```
Male
Female
```

Select a Radio Button

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Click();
```

Radio buttons in
the same radio group have the same `name` attribute. To
click one radio option, the value needs to be specified. Please note
that the value is not the text shown next to the radio button; that is
the label. To find out the value of a radio button, inspect the HTML
source.

As always, if there are IDs, using `By.Id` is easier.

```
driver.FindElement(By.Id("radio_female")).Click();
```

Clear the Radio Option Selection

It is OK to click a radio button that is currently selected. However, it
won’t have any effect.

```
driver.FindElement(By.Id("radio_female")).Click();
driver.FindElement(By.Id("radio_female")).Click(); //already selected, no effect
```

Once a radio button is selected, you cannot just clear the selection in
Selenium. (Watir, another test framework, can clear radio selection).
You need to select another radio button. The following test script will
throw an error: “Invalid element state: Element must be user-editable in
order to clear it.”

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
try
{
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Clear();
}
catch (Exception ex)
{
// Selenium does not allow
Console.WriteLine("Selenium does not allow clear currently selected radio button, just select another one");
driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Click();
}
```

Assert a Radio Option Is Selected

The following script
asserts the radio button is selected:

```
driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Selected);
Assert.IsFalse(driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Selected);
```

Iterate Radio Buttons in a Radio Group

So far, we have been focusing on identifying web controls by using one
type of locator `FindElement`. Here is
another type of locator (we call them plural locators): `FindElements`.

```
Assert.AreEqual(2, driver.FindElements(By.Name("gender")).Count);
foreach (IWebElement rb in driver.FindElements(By.Name("gender")))
{
if (rb.GetAttribute("value").Equals("female"))
{
rb.Click();
}
}
```

They are different from `FindElement`, which
returns one matched control. `FindElements` returns
a list of them (also known as an array). This can be quite handy
especially when controls are hard to locate.

Click the Nth Radio Button in a Group

```
driver.FindElements(By.Name("gender"))[1].Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='female']")).Selected);
driver.FindElements(By.Name("gender"))[0].Click();
Assert.IsTrue(driver.FindElement(By.XPath("//input[@name='gender' and @value='male']")).Selected);
```

Tip

We were testing an online calendar with many time slots, and the HTML
for each of these time slots was exactly the same. We simply identified
the time slot by using the index (as above) on one of the “plural”
locators.

Click a Radio Button by the Following Label

Some .NET controls
generate poor quality HTML fragments like this one:

```

Yes

No

```

The `id`
attribute of the above two radio buttons is the same, and the `values` are
meaningless to humans. The only meaningful thing that can be used to
identify a radio button is the text in the `label` elements. The
solution is to use the XPath locator. You might have noticed that `input` (radio button)
and `label` are
siblings in the HTML DOM tree. You can use this relation to come up with
an XPath that identifies the label text and then the radio button.

```
IWebElement elem  = driver.FindElement(By.XPath("//div[@id='q1']//label[contains(.,'Yes')]/../input[@type='radio']"));
elem.Click();
```

Please note the use of `/../` in the above
XPath. When the target element is difficult to identify, but easy for
one of its sibling elements, use this trick.

Customized Radio Buttons with iCheck

There are a number of plugins that customize radio buttons into a more
stylish form, like the one in Figure [6-2](#395095_3_En_6_Chapter.xhtml#Fig2) (using iCheck).

![](images/395095_3_En_6_Chapter/395095_3_En_6_Fig2_HTML.jpg)

A radio button of gender selection male or female. Male is
selected.

Figure 6-2
Customized radio button using iCheck

The iCheck JavaScript transforms the radio button HTML fragment of

```
 Male
```

to

Here are test scripts to drive iCheck radio buttons:

```
// Error: Element is not clickable
// driver.FindElement(By.Id("q2_1")).click();
driver.FindElements(By.ClassName("iradio_square-red"))[0].Click();
driver.FindElements(By.ClassName("iradio_square-red"))[1].Click();
// More precise with XPath
driver.FindElement(By.XPath("//div[contains(@class, 'iradio_square-red')]/input[@type='radio' and @value='male']/..")).Click();
```

7. CheckBox

Figure [7-1](#395095_3_En_7_Chapter.xhtml#Fig1) shows a typical
checkbox.

![](images/395095_3_En_7_Chapter/395095_3_En_7_Fig1_HTML.jpg)

A checkbox offers options to select I have a bike and I have a car. A
checkbox is ticked for I have a car.

Figure 7-1
Typical checkbox

**HTML source:**

```
I have a bike
I have a car
```

Check by Name

```
driver.FindElement(By.Name("vehicle_bike")).Click();
```

Check by Id

A checkbox, in fact, is a toggle. The first click checks and the next
one unchecks. The
following test statement makes sure a check is checked for sure:

```
IWebElement the_checkbox = driver.FindElement(By.Id("checkbox_car"));
if (!the_checkbox.Selected)
{
the_checkbox.Click();
}
```

Uncheck a Checkbox

```
IWebElement the_checkbox = driver.FindElement(By.Name("vehicle_bike"));
the_checkbox.Click();
// can't use Clear() that works for textfields
if (the_checkbox.Selected)
{
the_checkbox.Click();
}
```

Assert a Checkbox Is Checked (or Not)

```
IWebElement the_checkbox = driver.FindElement(By.Name("vehicle_bike"));
Assert.IsFalse(the_checkbox.Selected);
the_checkbox.Click();
Assert.IsTrue(the_checkbox.Selected);
```

Chain FindElement to Find Child Elements

You can use `XPath` locator (see
Chapter [2](#395095_3_En_2_Chapter.xhtml)) to identify elements with same
attributes, like so:

```
 Same checkbox in Div 1

 Same checkbox in Div 2

```

Another way is to
chain `FindElement` to find a
child element:

```
driver.FindElement(By.Id("div2")).FindElement(By.Name("same")).Click();
```

Customized Checkboxes using iCheck

There are a number of plugins that customize radio buttons into a more
stylish form, like the one in Figure [7-2](#395095_3_En_7_Chapter.xhtml#Fig2) (using iCheck).

![](images/395095_3_En_7_Chapter/395095_3_En_7_Fig2_HTML.jpg)

A checkbox offers options to select soccer, basketball and baseball.
A checkbox is ticked for basketball.

Figure 7-2
Customized checkbox using iCheck

The iCheck JavaScript transforms the checkbox HTML fragment of

```
  Soccer 
```

to

Here are test statements to drive iCheck checkboxes:

```
driver.FindElements(By.ClassName("icheckbox_square-red"))[0].Click();
driver.FindElements(By.ClassName("icheckbox_square-red"))[1].Click();  // 2nd
// More precise with XPath
driver.FindElement(By.XPath("//div[contains(@class, 'icheckbox_square-red')]/input[@type='checkbox' and @value='Soccer']/..")).Click();
```

8. Select List

A select list is also known as a drop-down list or combobox (Figure [8-1](#395095_3_En_8_Chapter.xhtml#Fig1)).

![](images/395095_3_En_8_Chapter/395095_3_En_8_Fig1_HTML.jpg)

A screenshot depicts a list of options to choose Honda Japan, Volvo
Sweden, and Audi Germany.

Figure 8-1
A typical select list

**HTML source:**

```
-- Select --
Honda (Japan)
Volvo (Sweden)
Audi (Germany)

```

Import Selenium.Support
To drive select lists, first you must import the `Selenium.Support` NuGet package. Without
this, you will see a compiler error like “`SelectElement` could
not be found.”

In VSCode, press `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS)
to start Command Palette and select **NuGet Package Manager: Add
Package**. Then type in **Selenium** and press the Enter key.
See Figure [8-2](#395095_3_En_8_Chapter.xhtml#Fig2).

![](images/395095_3_En_8_Chapter/395095_3_En_8_Fig2_HTML.jpg)

A screenshot depicts an option to select Selenium dot support is
selected from other options.

Figure 8-2
Adding Selenium.Support in Visual Studio Code

Select Selenium.Support and the latest version (in our case, 4.10.0), as
shown in Figure [8-3](#395095_3_En_8_Chapter.xhtml#Fig3).

![](images/395095_3_En_8_Chapter/395095_3_En_8_Fig3_HTML.jpg)

A screenshot depicts an option to select 4\. 10\. 0 is selected from
other options.

Figure 8-3
Selecting the version of Selenium.Support

Click the **Restore** button in the popup at the
right-bottom of VS Code.

Select an Option by Text

The label of a select
list is what you see in the browser.

```
IWebElement elem = driver.FindElement(By.Name("car_make"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Volvo (Sweden)");
```

The standard Selenium class name for select lists is `Select` (this is what
it is called in Java). Since `Select` is a reserved
keyword in C#, the class is named `SelectElement` for
Selenium C# binding.

You may also replace the above three test statements with one:

```
new SelectElement(driver.FindElement(By.Name("car_make"))).SelectByText("Honda (Japan)");
```

Select an Option by a Value

The value of a select list is what is passed to the server.

```
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByValue("audi");
```

Select an Option by an Index

Sometimes you don’t care about an exact option; you just need to select
one to pass the validation. If so, *by index* is a better way,
especially for dynamic options.

```
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByIndex(1); // 0 based index
```

Send Keys to the Select Element

This is not a recommended approach. You can send keys (a part of the
option text) to select an option in a select list. Please note that
you’re invoking `SendKeys()` on the
element for the `<select>`
control, not `SelectElement.`

```
driver.FindElement(By.Id("car_make_select")).SendKeys("honda"); // select "Honda (Japan)"
System.Threading.Thread.Sleep(500); // important, needs to add some waiting here
driver.FindElement(By.Id("car_make_select")).SendKeys("Audi"); // select "Audi (Germany)"
```

Select an Option by Iterating All Options

Here is a far more complex way to select an option in a select list
(not for the sake of complexity, of course). A select list can contain
options, where each option itself is a valid control in Selenium.

```
IWebElement selectElem = driver.FindElement(By.Id("car_make_select"));
foreach (IWebElement option in selectElem.FindElements(By.TagName("option")))
{
if (option.Text.Equals("Volvo (Sweden)"))
{
option.Click();
}
}
```

Select Multiple Options

A select list can
also support multiple selections, as shown in Figure [8-4](#395095_3_En_8_Chapter.xhtml#Fig4).

![](images/395095_3_En_8_Chapter/395095_3_En_8_Fig4_HTML.jpg)

A screenshot depicts a framework option to select R web spec and
selenium.

Figure 8-4
A multi-select
list

**HTML source:**

```

RWebSpec
Watir
Selenium

```

**Test script:**

```
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByValue("rwebspec");
select.SelectByIndex(2);
Assert.AreEqual(3, select.AllSelectedOptions.Count);
```

Clear One Selection

```
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("RWebSpec");
select.SelectByText("Selenium");
select.DeselectByText("RWebSpec");
select.DeselectByValue("selenium");
// one more
// select.DeselectByIndex(0);
Assert.AreEqual(0, select.AllSelectedOptions.Count);
```

Clear All Selections

Clearing selections works the
same way for both single and multiple select lists.

```
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByText("RWebSpec");
select.DeselectAll();
Assert.IsTrue(select.AllSelectedOptions.Count == 0 );
```

Assert a Selected Option

Use this code to verify that a particular option is currently selected
in a select list:

```
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByValue("audi");
Assert.AreEqual("Audi (Germany)", select.SelectedOption.Text);
```

Assert a Label or Value of a Select List

Another quick (and simple) way to check the current selected value of a
select list is the following:

```
IWebElement elem = driver.FindElement(By.Id("car_make_select"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Volvo (Sweden)");
Assert.AreEqual("volvo", select.SelectedOption.GetAttribute("value"));
```

Assert Multiple Selections

A multiple select list can have multiple options
selected.

```
IWebElement elem = driver.FindElement(By.Name("test_framework"));
SelectElement select = new SelectElement(elem);
select.SelectByText("Selenium");
select.SelectByText("RWebSpec");
IList selected = select.AllSelectedOptions;
Assert.AreEqual(2, selected.Count);
Assert.AreEqual("RWebSpec", selected[0].Text); // display order
Assert.AreEqual("Selenium", selected[1].Text);
```

Please note, even though the test script selected Selenium first,
when it comes to assertion, the first selected option is RWebSpec, not
Selenium.

9. Navigation and Browser

In Chapters [2](#395095_3_En_2_Chapter.xhtml) to [8](#395095_3_En_8_Chapter.xhtml), we covered driving common web
controls. In this chapter, we will show you how to manage browser
windows and page navigation in them.

Go to a URL

```
driver.Navigate().GoToUrl("https://google.com");
```

Alternatively, you can set the `driver.Url` property.

```
driver.Url = "https://testwisely.com";
```

Visit Pages Within a Site

`driver.Navigate().GoToUrl()`
takes a full URL. Most of the time, testers work against a single site
and specifying a full URL (such as https://...) is not necessary. You
can create a reusable function to simplify its
usage.

```
String siteRootUrl = "https://agileway.com.au";
// ...
public void Visit(String path) {
driver.Navigate().GoToUrl(siteRootUrl + path);
}
[TestMethod]
public void TestGoToPageWithinSiteUsingFunction() {
Visit("/demo");
Visit("/demo/survey");
Visit("/");    // home page
}
```

Apart from being more readable, there is another benefit with this
approach. If you want to run the same test against at a different server
(the same application deployed on another machine, such as Dev and
Staging), you only need to make one change: the value of `siteRootUrl`.

```
String siteRootUrl = "https://dev.agileway.com.au";
```

You can perform actions from the right-click context menu such as
Back, Forward, or Refresh.

Operations with the right-click context menu are commonly page
navigations, such as “Back to previous page.” You can achieve the same
by calling the test framework’s navigation operations directly.

```
driver.Navigate().Back();
driver.Navigate().Refresh();
driver.Navigate().Forward();
```

Open Browser in a Certain Size

Many modern web sites use responsive web design, which means the page
content layout changes depending on the browser window size. Yes, this
increases testing effort, which means
testers need to test web sites in different browser window sizes.
Fortunately, Selenium has a convenient way to resize the browser window.

```
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768);
```

Maximize the Browser Window

```
driver.Manage().Window.Maximize();
System.Threading.Thread.Sleep(1000);  // wait 1 second to see the effect
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768);
```

Move the Browser Window

You can move the browser window (started by the
test script) to a certain position on the screen. Note that (0, 0) is
the top left of the screen. The position of the browser’s window won’t
affect the test results. This may be useful for utility applications,
for example, a background video program can capture a certain area on
screen.

```
driver.Manage().Window.Position = new System.Drawing.Point(100, 100);
System.Threading.Thread.Sleep(1000);
driver.Manage().Window.Position = new System.Drawing.Point(0, 0);
```

Minimize a Browser Window

Surprisingly, there is no `minimize` window function in Selenium.
This hack achieves the same:

```
driver.Manage().Window.Position = new System.Drawing.Point(-2000, 0);
driver.FindElement(By.LinkText("Hyperlink")).Click();
System.Threading.Thread.Sleep(2000);
driver.Manage().Window.Position = new System.Drawing.Point(0, 0);
```

While the browser’s window is minimized, the test execution still can
run in it.

Scroll Focus to Control via JavaScript

For certain controls that are not
viewable in a web page (due to JavaScript), WebDriver is unable to click
on them and so returns an error like “Element is not clickable at point
(1180, 43).” The solution is to scroll the browser view to the control.

```
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].scrollIntoView(true);", elem);
System.Threading.Thread.Sleep(500);
elem.Click();
```

Please note that the minor wait of `Sleep(500)` is
necessary to allow JS execution to complete. This is common practice
after invoking JS in test scripts.

Alternatively, you can scroll to a particular vertical position based on
the web control.

```
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
int elemPos = elem.Location.Y;
((IJavaScriptExecutor)driver).ExecuteScript("window.scroll(0, " + elemPos + ");");
System.Threading.Thread.Sleep(500);
elem.Click();
```

Two other common scrolls you can use in test automation are these ones:

```
// to bottom
((IJavaScriptExecutor)driver).ExecuteScript("window.scrollTo(0, document.body.scrollHeight);");
// to top
((IJavaScriptExecutor)driver).ExecuteScript("window.scrollTo(0, 0);");
```

Scroll with Scroll Wheel Actions

Selenium v4.2 introduced scroll wheel
actions^([^(14)](#fn14)), which make scrolling easier,
as a part of Advanced User Interactions (see Chapter [17](#395095_3_En_17_Chapter.xhtml) for more).

```
using OpenQA.Selenium.Interactions;
// ..
IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
new Actions(driver).ScrollToElement(elem).Perform();
```

or

```
// scroll down by 100 pixels
new Actions(driver).ScrollByAmount(0, 100).Perform();
```

Personally, we prefer `ScrollByAmount`, with
specific scrolling control. We have encountered errors with `ScrollToElement sometimes`.

```
Selenium::WebDriver::Error::MoveTargetOutOfBoundsError:
move target out of bounds
```

Switch Between Browser Windows or Tabs

A `target='_blank'`
hyperlink opens a page in another browser window or tab (depending on
the browser setting). Selenium drives the browser within the scope of
one browser window. However, you can
use Selenium’s `SwitchTo` function to
change the target browser.

```
driver.FindElement(By.LinkText("Hyperlink")).Click();
driver.FindElement(By.LinkText("Open new window")).Click();
ReadOnlyCollection windowHandles = driver.WindowHandles;
String firstTab = (String) windowHandles[0];
String lastTab = windowHandles[windowHandles.Count - 1] ;
driver.SwitchTo().Window(lastTab);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("This is url link page"));
driver.SwitchTo().Window(firstTab); // back to first tab/window
Assert.IsTrue(driver.FindElement(By.LinkText("Open new window")).Displayed);
```

New Browser Window or Tab

Selenium 4 provides a new way to handle a browser window or tab. It will create and
then automatically switch to the newly created window/tab.

```
driver.SwitchTo().NewWindow(WindowType.Window);
driver.Navigate().GoToUrl("https://whenwise.com");
driver.Close();
driver.SwitchTo().Window(driver.WindowHandles[0]);
```

Tab works the same way.

```
driver.SwitchTo().NewWindow(WindowType.Tab);
driver.Navigate().GoToUrl("https://testwisely.com");
driver.Close();
driver.SwitchTo().Window(driver.WindowHandles[0]);
```

Open and Close Browser Tabs Using JavaScript

To open a browser tab, use the following
JavaScript:

```
((IJavaScriptExecutor)driver).ExecuteScript("window.open('https://facebook.com', '_blank')");
```

To close a browser tab, make sure it is focused (using `SwitchTo()`) and call
`driver.Close()`.
Here is an example:

```
String newWebPageUrl = "https://whenwise.com";
((IJavaScriptExecutor)driver).ExecuteScript("window.open('" + newWebPageUrl + "', '_blank')");
ReadOnlyCollection windowHandles = driver.WindowHandles;
String firstTab = (String)windowHandles[0];
String lastTab = windowHandles[windowHandles.Count - 1];
driver.SwitchTo().Window(lastTab); // switch to the last tab
System.Threading.Thread.Sleep(2000);
driver.FindElement(By.LinkText("SIGN IN")).Click(); // works in new tab
// now try to close the first tab
driver.SwitchTo().Window(firstTab);
driver.FindElement(By.LinkText("Hyperlink")).Click();
driver.Close();
Assert.IsTrue(driver.WindowHandles.Count() == windowHandles.Count - 1);
// refocus
driver.SwitchTo().Window(driver.WindowHandles[driver.WindowHandles.Count - 1]);
driver.FindElement(By.LinkText("Register")).Click();
```

Note

Sending keystrokes such as `Control + T` to open a
new browser tab does not work well. It might not work with the latest
version of Selenium WebDriver and your browser. Furthermore, the
keystrokes on Mac are different: `Command + T`. Using
the Selenium 4 way or JavaScript is easier.

Remember Current Web Page URL and Come Back to It
Later

You can store the page’s URL in an instance
variable (`url`,
for example).

```
String url; // instance variable
[TestInitialize]
public void Before() {
url = driver.Url;
}
//...
[TestMethod]
public void TestSelectOptionByLabel() {
driver.FindElement(By.LinkText("Button")).Click();
//...
driver.Navigate().GoToUrl(url);
}
```

In the preceding recipes, you employed local variables to store
certain values and retrieve them later on. A local variable only works
in its local scope, typically within one test case (in your context, or
more specifically between `public void TestXXX() {` to its matching `}`.
In this example, the `url` variable is used
in the `[TestInitialize]`
scope. To make it
accessible to the test cases in the test script file, you define it as
an instance variable `url`.

Footnotes

1

10. Assertion

Without assertions (often known as checks), a test script is incomplete.
Test syntax frameworks, such as MS VSTest, provide an
assertion syntax. Common assertions for testing web applications
are

*   Page title (equals)

*   Page text (contains or does not contain)

*   Page source (contains or does not contain)

*   Input element value (equals)

*   Display element text (equals)

*   Element state (selected, disabled, displayed)

Assert a Page Title

```
Assert.AreEqual("TestWise IDE", driver.Title);
```

Assert Page Text

**Example web page: See** **Figure** [**10-1**](#395095_3_En_10_Chapter.xhtml#Fig1)**.**

![](images/395095_3_En_10_Chapter/395095_3_En_10_Fig1_HTML.jpg)

A screenshot of a text assertion. The text is text assertion with a
tab before and a new line before.

Figure 10-1
Example web page for text assertion

**HTML source:**

```
Text assertion with a  (tab before), and
(new line before)!
```

**Test script:**

```
String matching_str = "Text assertion with a  (tab before), and \n(new line before)!";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(matching_str));
```

Please note that `driver.FindElement(By.TagName("body")).Text`
returns the text view of a web page after stripping off the HTML tags but may not be
exactly the same as what you saw on the browser.

Assert the Page Source

The page source is
raw HTML returned from the server.

```
String html_fragment = "Text assertion with a  (tab before), and \n(new line before)!";
Assert.IsTrue(driver.PageSource.Contains(html_fragment));
```

Assert Label Text

**HTML source****:**

```
NB123454
```

Label tags are commonly used in web pages to wrap some text. It can be
quite useful to assert a specific text.

```
Assert.AreEqual("First Label", driver.FindElement(By.Id("label_1")).Text);
```

Assert Span Text

**HTML source****:**

```
Second Span
```

For testing purposes, spans are the same as labels, just with a
different tag name.

```
Assert.AreEqual("Second Span", driver.FindElement(By.Id("span_2")).Text);
```

Assert Div Text or HTML

**Example page: See** **Figure** [**10-2**](#395095_3_En_10_Chapter.xhtml#Fig2)**.**

![](images/395095_3_En_10_Chapter/395095_3_En_10_Fig2_HTML.jpg)

A screenshot of the H T M L divs. The texts are Wise Products,
TestWise, and BuildWise.

Figure 10-2
Example web page with HTML divs

**HTML source:**

```
Wise Products

TestWise

BuildWise

```

**Test script:**

```
Assert.AreEqual("TestWise", driver.FindElement(By.Id("div_child_1")).Text);
Assert.AreEqual("Wise Products\r\nTestWise\r\nBuildWise", driver.FindElement(By.Id("div_parent")).Text);
```

The following code checks for the HTML fragment of an element:

```
String line_ending_character = "\r\n"; // Windows. "\n" for Mac
IWebElement the_element = driver.FindElement(By.Id("div_parent"));
Object html = ((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);
Console.WriteLine("html = " + html);
String expected = "" + line_ending_character
+ "     Wise Products" + line_ending_character
+ "     " + line_ending_character
+ "         TestWise" + line_ending_character
+ "     " + line_ending_character
+ "     " + line_ending_character
+ "         BuildWise" + line_ending_character
+ "     " + line_ending_character
+ "   ";
Assert.AreEqual(expected, html);
```

Assert Table Text
HTML tables
are commonly used for displaying grid data on web pages.

**Example page: See** **Figure** [**10-3**](#395095_3_En_10_Chapter.xhtml#Fig3)**.**

![](images/395095_3_En_10_Chapter/395095_3_En_10_Fig3_HTML.jpg)

A screenshot of a 2 cross 2 table. Data in row 1 are uppercase
letters A and B. Data in row 2 are lowercase letters, a and b.

Figure 10-3
Example table in a web page

**HTML source:**

```

A
B

a
b

```

**Test script:**

```
IWebElement the_element = driver.FindElement(By.Id("alpha_table"));
Assert.AreEqual("A B\r\na b", the_element.Text);
Object html = ((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);
String htmlStr = (String)html;
Assert.IsTrue(htmlStr.Contains("A"));
```

Assert Text in a Table Cell

If a table cell
(`td` tag) has a
unique ID, it is easy.

```
Assert.AreEqual("A", driver.FindElement(By.Id("cell_1_1")).Text);
```

An alternative approach is to identify a table cell using row and column
indexes (both starting with 1).

```
Assert.AreEqual("b", driver.FindElement(By.XPath("//table/tbody/tr[2]/td[2]")).Text);
```

Assert Text in a Table Row

```
Assert.AreEqual("A B", driver.FindElement(By.Id("row_1")).Text);
```

Assert If an Image Is Present

```
Assert.IsTrue(driver.FindElement(By.Id("next_go")).Displayed);
```

Assert Element Location and Width

```
IWebElement image_elem = driver.FindElement(By.Id("next_go"));
Assert.AreEqual(image_elem.Size.Width, 46);
Assert.IsTrue(image_elem.Location.X > 100);
```

Assert Element CSS Style

```
IWebElement elem = driver.FindElement(By.Id("highlighted"));
Assert.AreEqual(elem.GetCssValue("font-size"), "15px");
Assert.AreEqual(elem.GetCssValue("background-color"), "rgba(206, 218, 227, 1)");
```

Assert JS Errors on a Web Page

JavaScript errors
can be inspected in a browser’s console, as shown in Figure [10-4](#395095_3_En_10_Chapter.xhtml#Fig4).

![](images/395095_3_En_10_Chapter/395095_3_En_10_Fig4_HTML.jpg)

A screenshot of a browser console in Chrome. A list of options is
checked. They are grouping similar messages in the console, eager
evaluation, autocomplete from history, and evaluate triggers user
activation. An error message at the bottom states failed to load the
resource.

Figure 10-4
JavaScript errors in Chrome’s browser console

Here is how to detect JavaScript errors with Selenium WebDriver:

```
driver.Navigate().GoToUrl("https://agileway.com.au/demo/customer-interview");
ReadOnlyCollection logEntries = driver.Manage().Logs.GetLog(LogType.Browser);
Assert.AreEqual(logEntries.Count, 1);
Console.WriteLine(logEntries.First().ToString());
Assert.IsTrue(logEntries.First().ToString().Contains("Failed to load resource"));
```

Here’s how to verify if there are no JS errors:

```
driver.Navigate().GoToUrl("https://agileway.com.au/demo");
ReadOnlyCollection logEntries = driver.Manage().Logs.GetLog(LogType.Browser);
Assert.AreEqual(logEntries.Count, 0);
```

Please note this feature is browser-dependent. Currently, it only
works on Chrome.

11. Frames

HTML frames are treated as independent pages, which is not a good web
design practice. In fact, in HTML5, the `<frame>` tag was
deprecated. As a result, few modern websites use frames nowadays.
However, there are quite a number of sites that use iFrames. iFrames
(inline frames) are a HTML document embedded in another HTML document
(hence, inline). You can think of them as pages within a page.
In the context of automated testing,
frames and iFrames are the same. In this book, we’ll use the terms
*frames* and *iFrames* interchangeably.

Testing Frames

Figure [11-1](#395095_3_En_11_Chapter.xhtml#Fig1) shows a layout
of a fairly common frame setup: navigations on the top, menus on the
left, and the main content on the right.

![](images/395095_3_En_11_Chapter/395095_3_En_11_Fig1_HTML.jpg)

An illustration represents the layout of a webpage comprising the
spaces for the title at the top, the sidebar on the left, and the
content in the middle.

Figure 11-1
A sample webpage with three frames. Each colored section is a
frame

**HTML source:**

To test a frame with Selenium, you need to identify the frame first,
commonly either by ID or NAME, and then switch the focus on it. The test
steps after will be executed in the context of the selected frame. Use
`SwitchTo().DefaultContent()`
to get back to the page that contains frames.

```
driver.SwitchTo().Frame("topNav"); // name of the frame
driver.FindElement(By.LinkText("Menu 2 in top frame")).Click();
// need to switch to default before another switch
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame("menu_frame");
driver.FindElement(By.LinkText("Green Page")).Click();
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame("content");
driver.FindElement(By.LinkText("Back to original page")).Click();
```

This script clicks a link in each of three frames: top, left menu,
and content.

Find a Frame with FindElement
In the above example, you used `SwitchTo().Frame("FRAME ID OR NAME")` to switch to a frame.

There is a more generic way: find the frame element using `driver.FindElement(...)`
and switch to it.

```
IWebElement frameElem = driver.FindElement(By.Name("topNav"));
driver.SwitchTo().Frame(frameElem);
```

Test an IFrame

**Example page (Figure** [**11-2**](#395095_3_En_11_Chapter.xhtml#Fig2)**):**

![](images/395095_3_En_11_Chapter/395095_3_En_11_Fig2_HTML.jpg)

A screenshot denotes the text boxes to enter the name, username, and
password, followed by a login button. A checkbox is there at the bottom
to accept the terms and conditions.

Figure 11-2
Example login page where the username and password fields are inside
a frame

**HTML source:**

This test script enters text in the main page, fills the sign-in form in
an iFrame, and ticks the checkbox on the main page:

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/iframe.html");
driver.FindElement(By.Name("user")).SendKeys("agileway");
driver.SwitchTo().Frame("Frame1"); // name of the frame
driver.FindElement(By.Name("username")).SendKeys("tester");
driver.FindElement(By.Name("password")).SendKeys("TestWise");
driver.FindElement(By.Id("loginBtn")).Click();
Assert.IsTrue(driver.PageSource.Contains("Signed in"));
driver.SwitchTo().DefaultContent();
driver.FindElement(By.Id("accept_terms")).Click();
```

The web page after the test execution looks like Figure [11-3](#395095_3_En_11_Chapter.xhtml#Fig3).

![](images/395095_3_En_11_Chapter/395095_3_En_11_Fig3_HTML.jpg)

A screenshot denotes a text box at the top to enter the name,
followed by a text that reads Signed in. The checkbox to accept the
terms and conditions is ticked.

Figure 11-3
Framed login page after the above test is executed

Please note that the content of the iFrame changed, but not the main
page.

Test Multiple IFrames

A web page may contain multiple iFrames. If so, you can switch using a
frame index.

```
driver.SwitchTo().Frame(0);
driver.FindElement(By.Name("username")).SendKeys("agileway");
driver.SwitchTo().DefaultContent();
driver.SwitchTo().Frame(1);
driver.FindElement(By.Id("radio_male")).Click();
```

12. Testing AJAX

AJAX (Asynchronous JavaScript and XML) is widely used in
websites nowadays (Gmail uses AJAX a lot). Let’s look at an example
first; see Figure [12-1](#395095_3_En_12_Chapter.xhtml#Fig1).

![](images/395095_3_En_12_Chapter/395095_3_En_12_Fig1_HTML.jpg)

A screenshot denotes the title Pay by credit card, along with a set
of details which include the fare, card type, card holder's name, card
number, and expiry date, and a pay now button.

Figure 12-1
Example payment page with a payment in progress

On clicking the Pay now button, an animated loading spinner shows up
indicating that the payment in progress.

![](images/395095_3_En_12_Chapter/395095_3_En_12_Fig2_HTML.jpg)

A screenshot denotes the title Pay by credit card, along with a set
of details which include the fare, card type, card holder's name, card
number, and expiry date, and a pay now button. The confirmation details
are denoted at the bottom.

Figure 12-2
Example payment
page when the payment completes

After the server processes the request, the loading spinner
disappears and payment confirmation is displayed (Figure [12-2](#395095_3_En_12_Chapter.xhtml#Fig2)).
From a testing perspective, a test step (like clicking the Pay now
button) is completed immediately. However, the web page updates may
happen after an unknown delay, which differs from traditional web
requests.
There are two common ways to test these kinds of AJAX operations:
wait enough time for AJAX to complete or check the web page periodically
(with a maximum timeout).

Pause for a Specific Duration of Time

After triggering an AJAX operation (clicking a link or button, for
example), you can set a timer in your test script to wait for all
the asynchronous updates to occur before executing the next step.

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
System.Threading.Thread.Sleep(10000);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Receipt No:"));
```

`Thread.sleep(10000)`
means to pause for 10 seconds (10000 milliseconds) after clicking the
Transfer button. 10 seconds later, the test script will check for the
**Receipt No:** text on the page. If the
text is present, the test passes; otherwise, the test fails. In other
words, if the server finishes the processing and return the results
correctly in 11 seconds, this test execution will be marked as
failed.

Explicit Waits Until Time Out
Apparently, waiting for a specified time is not ideal. Even if the
operation finishes earlier, the test execution will still be
waiting.

Instead of passively waiting, you can write test scripts to wait for a
certain condition
to be satisfied or until the wait reaches its timeout period. If
Selenium can find the element before the defined timeout value, the code
execution will continue to the next line of code.

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(10));
wait.Until(d => d.FindElement(By.Id("receiptNo")) );
```

Implicit Waits Until Time Out

An implicit wait tells Selenium to poll for finding a web element (or
elements) for a certain amount of time if they are not immediately
available. The default setting is 0\. Once set,
the implicit wait is set for the life of the WebDriver object instance
until it is set next.

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
Assert.IsTrue(driver.FindElement(By.Id("receiptNo")).Text.Length > 0);
// reset for later steps
driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(1);
```

Tip

In a nutshell, explicit waits are a *step* in your script that
defines how long to wait on a condition before continuing in the script.
Implicit waits are a *setting* in your script that decides how
long to wait for finding any element/elements.
We suggest that you never use implicit waits because they can cause
confusion.

Fluent Waits Until Time Out

A fluent wait is
similar to an explicit wait, but you can set a polling interval as well.

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
WebDriverWait wait = new WebDriverWait(driver, timeout: TimeSpan.FromSeconds(10)) {
PollingInterval = TimeSpan.FromSeconds(1),
};
wait.Until(d => d.FindElement(By.Id("receiptNo")) );
```

Create Your Own Polling Check Function

The explicit and implicit waits in Selenium can be used to handle AJAX
operations well. Here is another rudimentary solution from a different
perspective:

```
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
int timeout = 10000;
bool completed = false;
DateTime start = DateTime.UtcNow;
System.Exception lastError = null;
while ((DateTime.UtcNow - start).TotalMilliseconds  0);
completed = true;
break;
}
catch (System.Exception ex)
{
lastError = ex;
}
System.Threading.Thread.Sleep(1000); // polling interval
}
if (!completed) { // if action was not completed successfully, then throw error
throw lastError;
}
```

Refactor with a Reusable Function

The above test script works but is hard to read. You can refactor it by
extracting this common functionality into a reusable function: `TryFor`.

```
public void TryFor(int timeout, int pollingInterval, Action action)
{
bool completed = false;
DateTime start = DateTime.UtcNow;
System.Exception lastError = null;
while ((DateTime.UtcNow - start).TotalMilliseconds < timeout) {
try
{
// execute actions
action.Invoke();
completed = true;
break;
}
catch (System.Exception ex)
{
lastError = ex;
}
System.Threading.Thread.Sleep(pollingInterval); // polling interval
}
if (!completed) { // if action was not completed successfully, then throw error
throw lastError;
}
}
```

*If you feel confused, don’t worry. This function is already
included in the sample test scripts. If you follow the convention used
in the book, you only need to know how to use it.*

Your test script now looks like this:

```
[TestMethod]
public void TestPollingFunctionWaitRefactored()
{
// includes a helper method to call TryFor
// ...
driver.FindElement(By.XPath("//input[@value='Transfer']")).Click();
int timeout = 10000; // 10 seconds
int pollingInterval = 1000; // poll every 1 second
Action action = delegate {
Assert.IsTrue(driver.FindElement(By.Id("receiptNo")).Text.Length > 0);
};
TryFor(timeout, pollingInterval, action);
}
```

Much better, isn’t it? The syntax for using `TryFor` is as follows:

```
AJAX_OPERATION
Action action = delegate { NEXT_TEST_STATEMENT }
TryFor(TIMEOUT_MS, POLLING_INTERVAL_MS, action);
```

You can use `TryFor` for all kinds
of AJAX operations.

Wait for the AJAX Call to Complete Using JQuery

If the target application uses JQuery for Ajax
requests (most do), you may use a JavaScript call to check active Ajax
requests. `jQuery.active` is a
variable JQuery uses internally to track the number of simultaneous AJAX
requests.

1.  Drive the control to initiate the AJAX call.

2.  Wait until the value of `jQuery.active` is
    zero.

3.  Continue to the next operation.

The *waiting* is typically implemented in a reusable function.

```
public void TestWaitUsingJQueryActiveFlag()
{
driver.Navigate().GoToUrl("http://travel.agileway.net");
// ...
driver.FindElement(By.XPath("//input[@value='Pay now']")).Click();
WaitForAjaxComplete(11);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Booking number"));
}
public void WaitForAjaxComplete(int maxSeconds)
{
bool is_ajax_compete = false;
for (int i = 1; i <= maxSeconds; i++)
{
is_ajax_compete = (bool) ((IJavaScriptExecutor)driver).ExecuteScript("return jQuery.active == 0");
if (is_ajax_compete)
{
return;
}
System.Threading.Thread.Sleep(1000);
}
throw new Exception("Timed out after " + maxSeconds + " seconds");
}
```

13. File Upload and Popup
Dialogs

In this chapter, we will show you how to handle file upload and popup
dialogs. Most popup dialogs, such as “Choose file to upload,” are native
windows rather than separate browser windows. This can be a challenge
for testing because Selenium only drives browsers. If one popup window
is not handled properly, test execution will halt.

File Upload

**Example**
**File Upload Dialog: See** **Figure** [**13-1**](#395095_3_En_13_Chapter.xhtml#Fig1)**.**

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig1_HTML.jpg)

A screenshot of the choose file to upload window. It contains the
folders.

Figure 13-1
Example file upload dialog

**HTML source:**

```
**Test script:**

Do NOT try to automate the actual file upload dialog, which is a native
window (beyond the browser). Instead, just set the file path to the
`file` element
via `SendKeys`
and then the “Choose file to upload” dialog will be skipped (not shown).

```
String filePath =  @"c:\work\testdata\logo.png";
driver.FindElement(By.Name("document[file]")).SendKeys(filePath);
```

Remember to use the canonical path, not like `c:\work\testdata\..\testdata\logo.png`.

File Upload with a Relative Path

Experienced testers will notice a
problem with the above test script, saying “hard coding a file path is
not a good practice.” This is correct. It is generally better to include
the test data files with your test scripts then use relative paths to
refer to them. This is very easy in a scripting language such as Ruby:

```
file_path = File.join(File.dirname(__FILE__), "testdata", "users.csv")
driver.find_element(:name, "document[file]").send_keys(file_path)
```

In C#, a compiled language, a “test script file” is substituted with a
“TestClass” once the code is compiled. In essence, a relative file path
refers to its relatedness to the location of the compiled class. To
ensure the dependable execution of test scripts, it is essential to
include the associated files in the build output. This can be
accomplished by configuring the “copy to output directory” setting in
your build project. Alternatively, you can achieve the same outcome by
manually copying (via build scripts) the files to a designated location,
such as `{PROJECT}/bin/Debug/net7.0/`.

```
String filePath = Path.Combine(Environment.CurrentDirectory, "users.csv");
Console.WriteLine(filePath);
driver.FindElement(By.Name("document[file]")).SendKeys(filePath);
```

JavaScript Popups

JavaScript popups
are created using JavaScript and are commonly used for confirmation or
alerting users. See Figure [13-2](#395095_3_En_13_Chapter.xhtml#Fig2).

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig2_HTML.jpg)

A pop-up window of the JavaScript confirmation. The following text at
the center is as follows. Are you sure?

Figure 13-2
A typical JavaScript confirmation popup

There are many discussions on handling JavaScript popups in forums
and Wikis. We tried several approaches. Here are two stable ones.

Handle JavaScript Popups Using Alert API

This is the standard way in Selenium WebDriver:

```
driver.FindElement(By.XPath("//input[contains(@value, 'Buy Now')]")).Click();
IAlert a = driver.SwitchTo().Alert();
if (a.Text.Equals("Are you sure"))
{
a.Accept();
}
else
{
a.Dismiss();
}
```

Handle JavaScript Popups with JavaScript

```
((IJavaScriptExecutor)driver).ExecuteScript("window.confirm = function() {
return true; }");
((IJavaScriptExecutor)driver).ExecuteScript("window.alert = function() {
return true; }");
((IJavaScriptExecutor)driver).ExecuteScript("window.prompt = function() {
return true; }");
driver.FindElement(By.XPath("//input[contains(@value, 'Buy Now')]")).Click();
```

Different from the previous approach, the pop-up
dialog is not even shown.

Modal Style Dialogs

Flexible JavaScript libraries, such as
Bootstrap Modals^([^(15)](#fn15)), replace the default
JavaScript alert dialogs used in modern web sites. A modal dialog like
the one in Figure [13-3](#395095_3_En_13_Chapter.xhtml#Fig3), strictly
speaking, is not a popup.

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig3_HTML.jpg)

A screenshot of the modal confirmation dialog box. The text at the
center is as follows. Are you sure?

Figure 13-3
Example bootstrap modal confirmation dialog

Compared to the raw JavaScript *alert*, writing automated tests
against modal popups is easier. It’s just like driving the normal
elements.

```
driver.FindElement(By.Id("bootbox_popup")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.XPath("//div[@class='modal-footer']/button[text()='OK']")).Click();
```

Timeout on an Operation

When a popup window is not handled, it blocks the test execution. This
is worse than a test failure when running a number of test cases. For
operations that
are prone to hold-ups, you can add a timeout attribute with a specified
maximum time.

```
[TestMethod]
[Timeout(30 * 1000)] // 30 seconds
public void TestTimeout()
{
// operations here
}
```

The following is a sample test output when a test case execution times
out:

```
Test 'TestTimeout' exceeded execution timeout period.
```

Popup Handler Approach
There are other types of popups too, such as basic authentication and
security warning dialogs. How do you
handle them? The fundamental difficulty behind popup dialog handling is
that some of these dialogs are native windows, not part of the browser,
which means they are beyond the testing library’s (i.e. Selenium)
control.
Here is a generic approach to handle all sorts of popup dialogs. Set
up a monitoring process (let’s call it popup handler) that waits for
notifications of possible new popups. Once the popup handler receives
one, it will try to handle the popup dialog with data received using
windows automation technologies, such as Appium and WinAppDriver.

Your test script is as follows:

```
// ...
NOTIFY_HANDLER_ABOUT_TO_TRIGGER_A_POPUP_OPERATION
PERFORM_OPERATION_THAT_WILL_SHOW_A_POPUP
ADD_SOME_DELAY
CONTINUE_TO_NEXT_TEST_STEP
// ...
```

This approach is quite complex to set up, but certainly it works. The
good news is that with modern websites, blocking popups are rare. You
are very unlikely to need this.

Basic or Proxy Authentication Dialog

Figure [13-4](#395095_3_En_13_Chapter.xhtml#Fig4) shows an
example of a proxy authentication dialog window.

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig4_HTML.jpg)

A screenshot of the windows security window. It has the following
fields at the center. User name. Password.

Figure 13-4
Example of a typical Windows authentication dialog

```
String winTitle = "Windows Security";
String username = "tony";
String password = "password";
NotifyPopupHandlerBasicAuth(winTitle, username, password);
driver.Navigate().GoToUrl("http://testwisely.com:8080/svn");
System.Threading.Thread.Sleep(20000);
driver.FindElement(By.LinkText("tony/")).Click();
public static void NotifyPopupHandlerBasicAuth(String winTitle, String username, String password)
{
String handlerPath = "/basic_authentication/win_title=" + HttpUtility.UrlEncode(winTitle) + "&user=" + username + "&password=" + password;
GetUrlText(handlerPath);
}
```

The same test steps can also be applied to proxy authentication
dialogs.

Bypass Basic Authentication by Embedding the
Username and Password in the URL

Authentication
dialogs, like the one shown in Figure [13-5](#395095_3_En_13_Chapter.xhtml#Fig5), can be
troublesome for automated testing.

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig5_HTML.jpg)

A screenshot of the Firefox authentication dialog box. The following
fields are present. User name. Password. The text at the top is as
follows. Authentication Required.

Figure 13-5
Example of a Firefox authentication dialog

A very simple way to get past basic or NTLM (Windows’ New Technology LAN
Manager) dialogs is to prefix the username and password in the URL.

```
driver.Navigate().GoToUrl("http://agileway:SUPPORTWISE15@zhimin.com/books/bought-learn-ruby-programming-by-examples");
// get in successfully, see a privileged link
Assert.IsTrue(driver.FindElement(By.LinkText("Download")).Displayed);
```

Internet Explorer Modal Dialog
Modal dialogs,
only supported in Internet Explorer, are a dialog (with the “Webpage
dialog” suffix in the title) that the user has to deal with before
interacting with the main web page. It is considered a bad practice, and
it is rarely found in modern web sites. However, some unfortunate
testers may have to deal with modal dialogs.

**Example page: See** **Figure** [**13-6**](#395095_3_En_13_Chapter.xhtml#Fig6)**.**

![](images/395095_3_En_13_Chapter/395095_3_En_13_Fig6_HTML.jpg)

A screenshot contains the following dialog box. Webpage Dialog.

Figure 13-6
Example Internet Explorer modal dialog

**HTML source:**

```
Show Modal Dialog
```

**Test script:**

```
driver.FindElement(By.LinkText("Show Modal Dialog")).Click();
ReadOnlyCollection windowHandles = driver.WindowHandles;
String mainWin = windowHandles[0]; // first one is the main window
String modalWin = windowHandles[windowHandles.Count - 1];
driver.SwitchTo().Window(modalWin);
driver.FindElement(By.Name("user")).SendKeys("in-modal");
driver.SwitchTo().Window(mainWin);
driver.FindElement(By.Name("status")).SendKeys("Done")
```

Footnotes

1

14. Debugging Test Scripts

Debugging usually means analyzing and removing bugs in the code. In
the context of automated functional testing, debugging means finding out
why a test step did not execute as expected and then fixing it.

Print Text for Debugging

```
Console.WriteLine("Now on page: " + driver.Title);
String app_no = driver.FindElement(By.Id("app_id")).Text;
Console.WriteLine("Application number is " + app_no);
```

Here is the output from executing the above test
from command line:

```
Now on page: Assertion Test Page
Application number is 1234
```

When the test is executed in a Continuous Integration (CI) server,
output is normally captured and shown. This can be quite helpful when
debugging test executions.

Write the Page Source or Element HTML into a
File

When the text you want to inspect is large (such as the page source),
printing out the
text to a console will not be helpful (too much text). A better approach
is to write the output to a file and inspect it later. It is often
better to write to a temporary text file.

```
using (StreamWriter outfile = new StreamWriter(TestHelper.TempDir() + @"\login_page.html"))
{
outfile.Write(driver.PageSource);
}
```

You can also just dump a specific part of web page:

```
IWebElement the_element = driver.FindElement(By.Id("div_parent"));
String the_element_html = (String)((IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].outerHTML;", the_element);
using (StreamWriter outfile = new StreamWriter(TestHelper.TempDir() + @"\login_parent.xhtml"))
{
outfile.Write(the_element_html);
}
```

Take a Screenshot

Taking a screenshot of the
current browser window when an error/failure happened is a good
debugging technique. Selenium supports it in a very easy way.

```
Screenshot ss = ((ITakesScreenshot)driver).GetScreenshot();
ss.SaveAsFile(TestHelper.TempDir() + @"\screenshot.png", ScreenshotImageFormat.Png);
```

The above code works. However, when it is run the second time, it will
return the error “The file already exists.” A simple workaround is to
write the file with timestamped file name, as follows:

```
// save to timestamped file, e.g. Exception-2014-07-14-0422.png
ITakesScreenshot ssdriver = driver as ITakesScreenshot;
Screenshot screenshot = ssdriver.GetScreenshot();
string timestamp = DateTime.Now.ToString("yyyy-MM-dd-hhmm");
screenshot.SaveAsFile(TestHelper.TempDir() + @"\Exception-" + timestamp + ".png", ScreenshotImageFormat.Png);
```

Leave the Browser Open After a Test Finishes
Once an error or failure occurs during test execution, a tester’s
immediate instinct is to check two things: which test statement (using
the line number for indication) failed and what the current web page is
like. The first one can be easily found in the testing tools (or command
line output). You need the browser to stay open to see the web page
after execution of one test case completes. However, you don’t want that
when running a group of tests because it will affect the execution of
the following test cases.

Usually, you put browser closing
statements in `TestCleanup` or `ClassCleanup`
fixtures, like so:

```
[ClassCleanup]
public static void AfterAll() {
driver.Quit();
}
```

Ideally, you would like to keep the browser open after running an
individual test case and close the browser when running multiple test
script files within the IDE. TestWise^([^(16)](#fn16)), an IDE for Selenium Ruby,
has this feature. It may be a possible extension you can add to your C#
IDE or use a flag to implement it yourself.
What we can tell you is that this feature is quite useful.

Debug Test Execution using Debuggers
Pausing (i.e.
stopping execution and running up to a certain statement) is a typical
debugging feature in programming IDEs.

Note

See Appendix B for the Visual Studio guide to debuggers. The
following is for Visual Studio Code.

Enable Breakpoints

A breakpoint is a
stopping or pausing place for debugging purposes. To set a breakpoint,
mouse over and click the left margin next to the line you want to set
the breakpoint in, as shown in Figure [14-1](#395095_3_En_14_Chapter.xhtml#Fig1).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig1_HTML.jpg)

A screenshot of the Visual Studio Code window. The breakpoint is set
on the left side adjacent to the line.

Figure 14-1
Setting a breakpoint in Visual Studio Code

After it’s set, the statement line where the breakpoint is highlighted,
as shown in Figure [14-2](#395095_3_En_14_Chapter.xhtml#Fig2).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig2_HTML.jpg)

A screenshot of the Visual Studio Code window. The breakpoint is set
on the left side adjacent to the line.

Figure 14-2
A breakpoint set in Visual Studio Code

You may set
more than one breakpoint. To remove the breakpoint, simply click the
breakpoint again.

Execute One Test Case in Debugging Mode

To start debugging one test
case, right-click within the lines of the selected test case and select
Debug Tests, as shown in Figure [14-3](#395095_3_En_14_Chapter.xhtml#Fig3).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig3_HTML.jpg)

A code snippet. The following text is highlighted within the selected
test case. Debug tests.

Figure 14-3
Where to run a test in Debug Mode in Visual Studio Code

Test execution starts (it will be little slower to start in debugging
mode). See Figure [14-4](#395095_3_En_14_Chapter.xhtml#Fig4).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig4_HTML.jpg)

Two lines of code. The arrow symbol on the left side indicates that
the debugger is on.

Figure 14-4
Running a test in Debug mode. The arrow in the left-gutter and yellow
highlight indicates which line the debugger is currently on

Once the test execution is on halt, you can inspect against the web
page.

Step Over Test Execution

To continue test execution, click the Step Over button on the
toolbar, shown in Figure [14-5](#395095_3_En_14_Chapter.xhtml#Fig5).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig5_HTML.jpg)

A screenshot of the toolbar in the Visual Studio Code window. The
Step Over button is highlighted.

Figure 14-5
The Step Over button at the top of Visual Studio Code

This will execute just one test statement line. After that, the
execution remains in pause mode again. See Figure [14-6](#395095_3_En_14_Chapter.xhtml#Fig6).

![](images/395095_3_En_14_Chapter/395095_3_En_14_Fig6_HTML.jpg)

Three lines of code. The execution has been halted.

Figure 14-6
Visual Studio Code after stepping over into the next line

Footnotes

1

15. Test Data

Preparing test data in test automation is an important but often
neglected activity. With the power of C# programming, testers
have a new ability to generate or gather test data.

Get Data Dynamically

```
// assume today is 2014-12-29
String todaysDate = DateTime.Now.ToString("MM/dd/yyyy");
Console.WriteLine("todaysDate = " + todaysDate);
driver.FindElement(By.Name("username")).SendKeys(todaysDate); //=>12/29/2014
```

A more flexible way is to write some helper functions to return common
date formats.

```
Today("dd/MM/yyyy"); // => 29/12/2014
Tomorrow("AUS");     // => 30/12/2014
Yesterday("ISO");    // => 2014-12-28
public static String GetDate(String format, int dateDiff)
{
if (format == null)
{
format = "MM/dd/yyyy";
}
else if (format.Equals("AUS") || format.Equals("UK"))
{
format = "dd/MM/yyyy";
}
else if (format.Equals("ISO"))
{
format = "yyyy-MM-dd";
}
DateTime today = DateTime.Today;
return today.AddDays(dateDiff).ToString(format);
}
public static String Today(String format)
{
return GetDate(format, 0);
}
public static String Tomorrow(String format)
{
return GetDate(format, 1);
}
public static String Yesterday(String format)
{
return GetDate(format, -1);
}
```

**Example use:**

```
driver.FindElement(By.Id("date")).Text.Equals(Today("MM/dd/yyyy"));
```

Get a Random Boolean Value

A Boolean value means either *true* or *false*. Getting a
random true or false might not sound that interesting. That was
what we thought when we first learned it. Later, we realized that it is
actually very powerful, because we can fill the computer program (test
script as well) with nondeterministic data.

```
public static Boolean GetRandomBoolean()
{
int random_0_or_1 = new Random().Next(0, 2);
return random_0_or_1 > 0 ? true : false;
}
```

Please note that in C#, if you are creating a new random instance called
`new Random()`
for every random number in quick succession, you are likely to seed them
with identical values and have them generate identical random numbers.
The following statements could generate three identical values (either
`true` or `false`):

```
GetRandomBoolean();   // true
GetRandomBoolean();   // true
GetRandomBoolean();   // true
```

To solve this, a common practice is to initialize a `Random` instance at
class level and always use it to generate random values.

```
static Random _random;
[ClassInitialize]
public static void BeforeAll(TestContext context)
{
_random = new Random();
}
// ...
public static Boolean GetRandomBoolean()
{
int random_0_or_1 = _random.Next(0, 2);
return random_0_or_1 > 0 ? true : false;
}
```

For example, in a user sign-up form, you can write two cases: one for
male and one for female. With random Booleans, you can achieve the same
with just one test case. If the test case gets run many times, it will
cover both scenarios.

```
String randomGender = GetRandomBoolean() ? "male" : "female";
driver.FindElement(By.XPath("//input[@type='radio' and @name='gender' and @value='" + randomGender + "']")).Click();
```

Get a Random Boolean Value with Timestamps

An alternative for a nondeterministic Boolean is to utilize
the current timestamp. If the number of seconds is even, then treat it
as “true,” otherwise “false.” This effectively makes the test random as
well. It is hacky, but it’s simple and it works well.

```
int timestamp = DateTime.Now.Second; // number of seconds 0 - 59, for current time
String randomGender = timestamp % 2 == 0 ? "male" : "female";
driver.FindElement(By.XPath("//input[@type='radio' and @name='gender' and @value='" + randomGender + "']")).Click();
```

Generate a Number Within a Range

```
// a number within a range
public static int GetRandomNumber(int min, int max)
{
return _random.Next(min, max);
}
```

The following test statement will enter a random number between 16 and
99\. If the test gets run hundreds of times, it’s not a problem at all
for an automated test. It will cover a driver’s input for all permitted
ages.

```
// return a number between 16 and 99
driver.FindElement(By.Name("drivers_age")).SendKeys("" + GetRandomNumber(16, 99));
```

Get a Random Character

```
public static char GetRandomChar()
{
int num = _random.Next(0, 26); // Zero to 25
char let = (char)('A' + num);
return let;
}
```

Get a Random String at a Fixed Length

```
public static String GetRandomString(int length)
{
StringBuilder sb = new StringBuilder();
for (int i = 0; i < length; i++)
{
sb.Append(GetRandomChar());
}
return sb.ToString();
}
[TestMethod]
public void GestRandomStringForTextField() throws Exception {
// ...
driver.FindElement(By.Name("password")).SendKeys(GetRandomString(8));
}
```

By creating some utility functions (you can find in the source project),
you can get quite readable test scripts, like the following:

```
GetRandomString(7); // example: "dolorem"
GetRandomWords(5);  // example: "sit doloremque consequatur accusantium aut"
GetRandomSentences(3);
GetParagraphs(2);
```

Get a Random String in a Collection

```
public static String GetRandomStringIn(String[] array)
{
return array[GetRandomNumber(0, array.Length - 1)];
}
//...
[TestMethod]
public void TestRandomStringInCollection()
{
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/text_field.html");
// one of these strings
String[] allowableStrings = new String[] { "Yes", "No", "Maybe" };
driver.FindElement(By.Name("username")).SendKeys(GetRandomStringIn(allowableStrings));
}
```

We frequently use this in our test scripts.

Generate a Test File at a Fixed Size

When testing file uploads, testers often try test files in different
sizes. Checking in several huge precreated files in the repository
is not optimal. The following statements generate a test file in a
precise size on the fly:

```
String outputFilePath = TestHelper.TempDir() + @"\2MB.txt";
File.WriteAllBytes( outputFilePath,  new byte[1024 * 1024 * 2]);
```

Retrieve Data from a Database
The ultimate way to obtain accurate test data is to retrieve it from
the database. For many software projects, this might
not be possible. For ones that do, this provides the ultimate
flexibility in terms of getting high-quality test data.
The following test script is to enter the oldest (by age) user’s
login into the text field on a web page. To get this oldest user in the
system, we use SQL to query a SQlite3 database directly (it will be
different for yours, but the concept is the same) using
System.Data.SQLite^([^(17)](#fn17)).

Tip

In VS Code, use NuGet Package Manager to add package
System.Data.SQLite version 1.0.118.

```
//...
using System.Data.SQLite;
String oldestUserLogin = null;
SQLiteConnection connection = null;
try {
// copy the test data from testdata/folder to output folder
// String sourceFile =  Path.Combine(TestHelper.ScriptDir() + @"..\testdata\sample.db");
String dbFile = Path.Combine(Environment.CurrentDirectory, "sample.db");
connection = new SQLiteConnection("Data Source=" + dbFile + ";Version=3");
connection.Open();
String sql = "select login from users order by age desc";
SQLiteCommand command = new SQLiteCommand(sql, connection);
SQLiteDataReader reader = command.ExecuteReader();
while (reader.Read())  {    // read the result set
oldestUserLogin = (String) reader["login"];
break;
}
}
catch (Exception e) {
// probably means no database file is found
Console.WriteLine(e.Message);
}
finally {
try  {
if (connection != null) {
connection.Close();
}
}
catch (Exception e)  {  // connection close failed.
Console.WriteLine(e);
}
}
Console.WriteLine(" => "+ oldestUserLogin );
driver.FindElement(By.Id("user")).SendKeys(oldestUserLogin);
```

Footnotes

1

16. Browser Profile and
Capabilities

Selenium can start browser instances with various profile
preferences, which can be quite useful. Obviously, some preference
settings are browser-specific, so you might take some time to explore.
This chapter will cover some common usages.

Get Browser Type and Version

Detecting your browser type and version is useful for writing custom
test scripts for different browsers.

```
driver = new FirefoxDriver();
ICapabilities caps = ((OpenQA.Selenium.WebDriver)driver).Capabilities;
String browserName = caps.GetCapability("browserName").ToString();
String browserVersion = caps.GetCapability("browserVersion").ToString();
Assert.AreEqual("firefox", browserName);
Console.WriteLine("browserVersion = " + browserVersion); // 111.0.1
driver.Quit();
driver = new ChromeDriver();
caps = ((OpenQA.Selenium.WebDriver)driver).Capabilities;
browserName = caps.GetCapability("browserName").ToString();
browserVersion = caps.GetCapability("browserVersion").ToString();
Assert.AreEqual("chrome", browserName);
Console.WriteLine("browserVersion = " + browserVersion); // 115.0.5790.114
driver.Quit();
```

Set the Page Load Strategy
Selenium allows
you to configure how much of the page needs to be loaded before
executing the next command.

The three strategies available are

1.  `Normal`
    (*default*) waits for all resources to load.

2.  `Eager` waits
    for DOM access (some elements such as images might not be ready).

3.  `None` means
    there is no waiting; the next command starts immediately.

For almost all cases, the default strategy is enough. However, if
your application takes a long time to load JavaScript/CSS/images, you
may consider changing the page loading strategy, such as `None`, to speed things
up. But be mindful because it can cause your tests to fail if the
required elements were not loaded.

Note

If your application uses JavaScript to load content, the above
loading strategies might not be sufficient. “Page load complete” is
based on `document.readyState`.
If your application uses JavaScript to load content dynamically, the
`readyState`
could say “complete" too early.

```
var chromeOptions = new ChromeOptions();
chromeOptions.PageLoadStrategy = PageLoadStrategy.Normal;
// or PageLoadStrategy.Eager or PageLoadStrategy.None
IWebDriver driver = new ChromeDriver(chromeOptions);
```

Set an HTTP Proxy for a Browser

Here is an example of setting an HTTP proxy server for
the Firefox browser:

```
FirefoxOptions capabilities = new FirefoxOptions();
FirefoxProfile firefoxProfile = new FirefoxProfile();
firefoxProfile.SetPreference("network.proxy.type", 1);
// See http://kb.mozillazine.org/Network.proxy.type
firefoxProfile.SetPreference("network.proxy.http", "myproxy.com");
firefoxProfile.SetPreference("network.proxy.http_port", 3128);
capabilities.Profile = firefoxProfile;
driver = new FirefoxDriver(capabilities);
driver.Navigate().GoToUrl("http://itest2.com/svn-demo/");
```

Verify File Download in Chrome

To efficiently verify that a file is downloaded, you want to

*   Save the file to a specific folder.

*   Avoid the “Open with or Save File” dialog.

```
String myDownloadFolder = @"c:\temp\";
var options = new ChromeOptions();
options.AddUserProfilePreference("download.default_directory", myDownloadFolder);
driver = new ChromeDriver(options);
driver.Navigate().GoToUrl("http://zhimin.com/books/pwta");
driver.FindElement(By.LinkText("Download")).Click();
System.Threading.Thread.Sleep(10000); // wait 10 seconds for downloading
Assert.IsTrue(File.Exists(@"c:\temp\selenium-recipes-in-ruby-sample.pdf"));
```

Verify File Download in Firefox

```
String myDownloadFolder = @"c:\temp\";
FirefoxOptions options = new FirefoxOptions();
options.SetPreference("browser.download.folderList", 2);
options.SetPreference("browser.download.dir", myDownloadFolder);
options.SetPreference("browser.helperApps.neverAsk.saveToDisk", "application/pdf");
// disable Firefox's built-in PDF viewer
options.SetPreference("pdfjs.disabled", true);
driver = new FirefoxDriver(options);
driver.Navigate().GoToUrl("http://zhimin.com/books/selenium-recipes");
driver.FindElement(By.LinkText("Download")).Click();
System.Threading.Thread.Sleep(10000); // wait 10s for downloading to complete
Assert.IsTrue(File.Exists(@"c:\temp\selenium-recipes-in-ruby-sample.pdf"));
```

Bypass Basic Authentication with the Firefox
AutoAuth Plugin
Another complex but quite useful approach to bypass basic
authentication is by using a browser extension. Take Firefox, for example.
Auto Login^([^(18)](#fn18)) submits remembered passwords
to HTTP authentication dialogs.

By default, Selenium starts Firefox with an empty profile, meaning there
are no remembered passwords or extensions. You can instruct Selenium to
start Firefox with an existing profile.

1.  Start Firefox with a dedicated profile.

    Visit `about:profiles` in
    Firefox or run the following command (from the
    command line on Windows):

![](images/395095_3_En_16_Chapter/395095_3_En_16_Fig1_HTML.jpg)

A screenshot of the Firefox user profile dialog box denotes the
options to create, rename, and delete a profile. It highlights the
testing profile on the right. The buttons to exit and start Firefox are
at the bottom.

Figure 16-1
Creating a user profile in Firefox

1.  Create a profile (we named it “testing”) and start Firefox with this
    profile. See Figure [16-1](#395095_3_En_16_Chapter.xhtml#Fig1).

```
"C:\Program Files (x86)\Mozilla Firefox\firefox.exe" -p
```

![](images/395095_3_En_16_Chapter/395095_3_En_16_Fig2_HTML.jpg)

A screenshot of a dialog box denotes a text at the top, which reads
Install add-ons only from authors whom you trust. The item to be
installed is denoted at the bottom, followed by the Cancel and Install
Now buttons.

Figure 16-2
Installation window for AutoAuth

1.  Install the AutoAuth plugin.

    A simple way is to drag the file `autoauth-3.1.1.xpi`
    (included with the test project) to the Firefox window. See Figure [16-2](#395095_3_En_16_Chapter.xhtml#Fig2).

![](images/395095_3_En_16_Chapter/395095_3_En_16_Fig3_HTML.jpg)

A screenshot of a dialog box represents a text asking if the user
wants to remember the password on the i test 2 website. The Rember
password button is denoted at the bottom.

Figure 16-3
Enter credentials and click Remember Password

1.  Visit the website that requires authentication. Manually type the
    username and password. Click the Remember Password option. See Figure
    [16-3](#395095_3_En_16_Chapter.xhtml#Fig3).

Now the preparation work is done (and only needs to be done once).

```
// Prerequisite: the password is already remembered in 'testing' profile.
FirefoxProfile firefoxProfile = new FirefoxProfile(Environment.ExpandEnvironmentVariables("%APPDATA%") + @"\Mozilla\Firefox\Profiles\4pzuakwc.testing");
driver = new FirefoxDriver(firefoxProfile);
((FirefoxDriver) driver).InstallAddOnFromFile(TestHelper.ScriptDir() + @"\autoauth-3.1.1.xpi"); // Added in Selenium 4.0+
driver.Navigate().GoToUrl("http://zhimin.com/books/bought-learn-ruby-programming-by-examples");
// got in, see privileged link
Assert.IsTrue(driver.FindElement(By.LinkText("Download")).Displayed);
driver.Quit();
```

The hardcoded profile path `8yggbtss.testing` is
not ideal, as the test script will fail when running on another machine.
The following code gets around that issue:

```
// Firefox Profile folder has a random prefix, eg. "8yggbtss.testing"
// This method returns the file path for a given profile name, eg. "testing"
public static String GetFirefoxProfileFolderByName(String name)
{
string pathToCurrentUserProfiles = Environment.ExpandEnvironmentVariables("%APPDATA%") + @"\Mozilla\Firefox\Profiles"; // Path to profile
string[] pathsToProfiles = Directory.GetDirectories(pathToCurrentUserProfiles, "*.*", SearchOption.TopDirectoryOnly);
foreach (var folder in pathsToProfiles)   {
if (folder.EndsWith(name))    {
return folder;
}
}
return null;
}
// in your test
FirefoxProfile firefoxProfile = new FirefoxProfile(GetFirefoxProfileFolderByName("testing"));
```

Manage Cookies

```
driver.Navigate().GoToUrl("http://travel.agileway.net");
driver.Manage().Cookies.AddCookie(new Cookie("foo", "bar"));
var allCookies = driver.Manage().Cookies.AllCookies;
Cookie retrieved = driver.Manage().Cookies.GetCookieNamed("foo");
Assert.AreEqual("bar", retrieved.Value);
```

Headless Browser Testing with Chrome
A headless browser is a web browser without a
graphical user interface. The main benefit of headless browser testing
is performance. In the context of executing automated E2E tests for web
apps, you treat a headless browser just like a normal browser.

Major browsers (such as Firefox and Chrome) now support headless mode.
Here is how to run a Selenium test in Chrome's headless mode:

```
var chromeOptions = new ChromeOptions();
chromeOptions.AddArguments("headless");
driver = new ChromeDriver(chromeOptions);
driver.Navigate().GoToUrl("http://travel.agileway.net");
driver.FindElement(By.Id("username")).SendKeys("agileway");
// script steps here...
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Signed in!"));
```

If your target application is relatively stable and does not use
JavaScript heavily, opting for headless mode is a suitable choice to
achieve quicker test execution.

Frankly, we are not fans of headless browser testing for the following
reasons:

*   It was NOT a 100% real browser, before Chrome v112.

*   You need to inspect the web page when a test fails, but you can’t
    so do with headless browser testing. We have had cases (more than once)
    where the test passed in normal mode but failed in headless
    mode!

*   To achieve faster execution time, we prefer distributing tests to
    multiple build agents to run them in parallel as a part of the CT process. That way, we
    get not only much faster execution time (throwing in more machines) but
    also useful features such as quick feedback, rerunning failed tests on
    another build agent, dynamic execution ordering by priority, and more,
    all in real browsers.

*   By casually watching test execution in a browser window, we pick
    up some errors along the way.

Test Responsive Websites
Modern
websites embrace responsive design to fit in different screen
resolutions on various devices, such as iPads and smartphones. Bootstrap
is a very popular responsive framework. How can you verify your web
site's responsiveness? It’s a big question. It depends on what you want
to test. A quick answer is to use WebDriver's `driver.Manage().Window.Size`
to set your browser to a target resolution and then execute tests.

The following example verifies a text box's width changes when switching
from a desktop computer to an iPad (basically, whether the
responsiveness is working or not):

```
driver.Manage().Window.Size = new System.Drawing.Size(1024, 768); // Desktop
driver.Url = "https://support.agileway.net"; // default
int widthDesktop = driver.FindElement(By.Name("email")).Size.Width;
driver.Manage().Window.Size = new System.Drawing.Size(768, 1024); // iPad
int widthIPad = driver.FindElement(By.Name("email")).Size.Width;
Console.WriteLine(widthIPad);
Assert.IsTrue(widthDesktop < widthIPad); // 358 vs 960
```

Footnotes

1

17. Advanced User Interactions

The Advanced User Interactions API in Selenium WebDriver provides a
way to set up and perform complex user interactions, specifically those
that group a series of keyboard and mouse operations and send them to
the browser.

**Mouse interactions****:**

*   `Click()`

*   `ClickAndHold()`

*   `ContextClick()`

*   `DoubleClick()`

*   `DragAndDrop()`

*   `DragAndDropToOffset()`

*   `MoveByOffset()`

*   `MoveToElement()`

*   `Release()`

**Keyboard interactions****:**

*   `KeyDown()`

*   `KeyUp()`

*   `SendKeys()`

**Usage:**

```
new Actions(driver). + one or more above operations + .Perform();
```

**Actions** namespace:

```
using OpenQA.Selenium.Interactions;
```

Check out the Actions API^([^(19)](#fn19)) for more.

Double-Click a Control

```
IWebElement elem = driver.FindElement(By.Id("quickfill"));
Actions builder = new Actions(driver);
builder.DoubleClick(elem).Perform();
```

Move the Mouse to a Control (Mouse Over)

```
IWebElement elem = driver.FindElement(By.Id("email"));
Actions builder = new Actions(driver);
builder.MoveToElement(elem).Perform();
```

Click and Hold (Select Multiple Items)

The following test statements click and hold to select
three controls in a grid (see Figure [17-1](#395095_3_En_17_Chapter.xhtml#Fig1)):

![](images/395095_3_En_17_Chapter/395095_3_En_17_Fig1_HTML.jpg)

A screenshot denotes a list of 5 items highlighting the items 1, 2,
and 3.

Figure 17-1
Click and hold to select multiple elements

```
driver.Navigate().GoToUrl("http://jqueryui.com/selectable");
driver.FindElement(By.LinkText("Display as grid")).Click();
System.Threading.Thread.Sleep(500);
driver.SwitchTo().Frame(0);
ReadOnlyCollection listItems = driver.FindElements(By.XPath("//ol[@id='selectable']/li"));
Actions builder = new Actions(driver);
builder.ClickAndHold(listItems[1])
.ClickAndHold(listItems[3])
.Click()
.Perform();
driver.SwitchTo().DefaultContent();
```

Context Click (Right-Click a Control)
In early versions of Firefox browsers, after a mouse right-click, you
could use Selenium Scripts to navigate (using `SendKeys(Keys.DOWN)`)
to the links (e.g. Back and Forward) in the context menu. However, this
approach has become obsolete due to the context menu transitioning into
a native window in more recent versions.

Certain web applications, often those designed for enterprise use,
incorporate customized context menus. You can interact with these menu
items as follows:

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() +  "/context-menu/index.html");
System.Threading.Thread.Sleep(500);
IWebElement elem = driver.FindElement(By.TagName("body"));
// below shall fail, the context menu is not present yet
// driver.FindElement(By.LinkText("WhenWise")).Click();
Actions builder = new Actions(driver);
builder.ContextClick(elem).Perform();
System.Threading.Thread.Sleep(500);
driver.FindElement(By.LinkText("WhenWise")).Click();
```

Drag-and-Drop

Drag-and-drop is
increasingly more common in new websites. Testing this feature can be
largely achieved in Selenium. We say “largely” to mean achieving the
same outcome, but not the “mouse dragging” part. For the example page in
Figure [17-2](#395095_3_En_17_Chapter.xhtml#Fig2)

![](images/395095_3_En_17_Chapter/395095_3_En_17_Fig2_HTML.jpg)

An illustration denotes 3 blocks labeled item 1, item 2, item 3, and
trash. An arrow points from item 1 to the trash.

Figure 17-2
Drag-and-drop before dragging

the following test script will *drop* Item 1 into Trash:

```
//this works OK on Chrome, error on Firefox, IE no effect
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/drag_n_drop.html"));
IWebElement dragFrom = driver.FindElement(By.Id("item_1"));
IWebElement target = driver.FindElement(By.Id("trash"));
Actions builder = new Actions(driver);
IAction dragAndDrop = builder.ClickAndHold(dragFrom)
.MoveToElement(target)
.Release(target).Build();
dragAndDrop.Perform();
```

Figure [17-3](#395095_3_En_17_Chapter.xhtml#Fig3) shows the page
after the test execution.

![](images/395095_3_En_17_Chapter/395095_3_En_17_Fig3_HTML.jpg)

An illustration denotes 3 blocks labeled item 1, item 2, and item 3.
Item 1 is at the top, while 2 and 3 are at the bottom.

Figure 17-3
After the test

Drag a Slider

A slider (a part
of the JQuery UI library) provides users with an intuitive way to adjust
values (typically in settings pages). See Figure [17-4](#395095_3_En_17_Chapter.xhtml#Fig4).

![](images/395095_3_En_17_Chapter/395095_3_En_17_Fig4_HTML.jpg)

An illustration denotes 3 blocks labeled item 1, item 2, and item 3.
An arrow points from item 1 to the trash.

Figure 17-4
Sliders before dragging

The following test simulates dragging the slider to the right:

```
// this does not work on Firefox, yet
Assert.AreEqual("15%", driver.FindElement(By.Id("pass_rate")).Text);
IWebElement elem = driver.FindElement(By.Id("pass-rate-slider"));
Actions move = new Actions(driver);
move.DragAndDropToOffset(elem, 30, 0).Perform();
Assert.AreNotEqual("15%", driver.FindElement(By.Id("pass_rate")).Text);
```

More information about `DragAndDropToOffset()`
can be found at Selenium Actions .NET API^([^(20)](#fn20)). Figure [17-5](#395095_3_En_17_Chapter.xhtml#Fig5) is a
screenshot after the test execution.

![](images/395095_3_En_17_Chapter/395095_3_En_17_Fig5_HTML.jpg)

A screenshot of a slider bar denotes the status of 50%.

Figure 17-5
Sliders after dragging

Please note that the figure (percentage) after executing the test
above is not always 50% (we saw 49% now and then).

Send Key Sequences (Select All and Delete)

This code simulates the keyboard shortcut `Control + A` followed
by a `backspace`:

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/text_field.html");
driver.FindElement(By.Id("comments")).SendKeys("Multiple Line\r\n Text");
IWebElement elem = driver.FindElement(By.Id("comments"));
Actions builder = new Actions(driver);
builder.Click(elem)
.KeyDown(Keys.Control)
.SendKeys("a")
.KeyUp(Keys.Control)
.Perform();
// this different from click element, the key is send to browser directly
builder = new Actions(driver);
builder.SendKeys(Keys.Backspace).Perform();
```

Please note that the last test statement is different from `Element.SendKeys()`.
The keystrokes triggered by `Actions.SendKeys()`
are sent to the active browser window, not a specific element.

Footnotes

1

2

18. HTML5 and JavaScript

Web technologies are evolving. HTML5 includes many new features for
more dynamic web applications and interfaces. Furthermore, with the wide
use of JavaScript (thanks to popular JavaScript libraries such as
JQuery), websites nowadays are much more dynamic. This chapter will show
some Selenium examples to test HTML5 elements and interactive
operations.
Please note that some tests only work on certain browsers (Chrome is
your best bet), as some HTML5 features are not fully supported in all
browsers yet.

HTML5 Email Type Field

Let's start with a simple one. An email type field is used
for input fields that should contain an e-mail address. From the testing
point of view, you treat it exactly the same as a normal text field. See
Figure [18-1](#395095_3_En_18_Chapter.xhtml#Fig1).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig1_HTML.jpg)

A screenshot denotes the title Email field and a text box under it.
The text box contains the label Jam.

Figure 18-1
HTML5 email field

**HTML source:**

```

**Test script****:**

```
driver.FindElement(By.Id("email")).SendKeys("test@wisely.com");
```

HTML5 Time Field

The HTML5 time
field is much more complex, as you can see from Figure [18-2](#395095_3_En_18_Chapter.xhtml#Fig2).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig2_HTML.jpg)

A screenshot denotes the title Time followed by a box indicating the
time of 8 17 A M.

Figure 18-2
HTML5 time field

**HTML source:**

```

The following test script does these tasks:

1.  Makes sure the focus is not on this time field control

2.  Clicks and focuses the time field

3.  Clears the existing time

4.  Enters a new time

```
driver.FindElement(By.Id("start_time_1")).SendKeys("12:05AM");
// focus on another ...
driver.FindElement(By.Id("home_link")).SendKeys("");
System.Threading.Thread.Sleep(500);
// now back to change it
driver.FindElement(By.Id("start_time_1")).Click();
// [:delete, :left, :delete, :left, :delete]
driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);
driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Left);
driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);
driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Left);
driver.FindElement(By.Id("start_time_1")).SendKeys(Keys.Delete);
driver.FindElement(By.Id("start_time_1")).SendKeys("08");
System.Threading.Thread.Sleep(300);
driver.FindElement(By.Id("start_time_1")).SendKeys("27");
System.Threading.Thread.Sleep(300);
driver.FindElement(By.Id("start_time_1")).SendKeys("AM");
```

Invoke the onclick JavaScript Event

The tip text (`Max 20 characters`) is shown in the following example when a user
clicks on the text field control. See Figure [18-3](#395095_3_En_18_Chapter.xhtml#Fig3).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig3_HTML.jpg)

A screenshot denotes a text box with a blinking cursor in it. The
text on the right reads Max 20 characters.

Figure 18-3
JavaScript onclick tooltip text

**Example page**

**HTML source:**

```
Max 20 characters
```

When you use the normal `SendKeys()` in Selenium, it enters the
text OK, but the tip text is not displayed.

```
driver.FindElement(By.Name("person_name")).SendKeys("Wise Tester");
```

You can simply invoke Click on the element to achieve it.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/select_list.html");
driver.FindElement(By.Name("person_name")).Clear();
driver.FindElement(By.Name("person_name")).SendKeys("Wise Tester");
driver.FindElement(By.Name("person_name")).Click();
driver.FindElement(By.Id("tip")).Text.Equals("Max 20 characters");
```

Invoke JavaScript Events Such As OnChange

A generic way to invoke OnXXXX events is to execute JavaScript. The
following is an example of invoking an OnChange event on a text
box.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/select_list.html");
driver.FindElement(By.Id("person_name_textbox")).Clear();
driver.FindElement(By.Id("person_name_textbox")).SendKeys("Wise Tester too");
((IJavaScriptExecutor) driver).ExecuteScript("$('#person_name_textbox').trigger('change')");
Assert.IsTrue(driver.FindElement(By.Id("person_name_label")).Text.Equals("Wise Tester too"));
```

Scroll to the Bottom of a Page

Call the JavaScript API.

```
String js = "window.scrollTo(0, document.body.scrollHeight);";
((IJavaScriptExecutor)driver).ExecuteScript(js);
```

Or send the keyboard command Ctrl+End.

```
driver.FindElement(By.TagName("body")).SendKeys(Keys.Control + Keys.End);
```

Chosen - Standard Select

Chosen is a
popular JQuery plugin that makes long select lists more user-friendly.
It turns the standard HTML select list box into what you see in Figure
[18-4](#395095_3_En_18_Chapter.xhtml#Fig4).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig4_HTML.jpg)

A screenshot of a dropdown menu denotes a search bar to input the
name of the countries, followed by a list of countries at the
bottom.

Figure 18-4
Chosen select list

**HTML source:**

```

United States
United Kingdom
Australia

```

The HTML source seems not much different from the standard select
list except for the class `chosen-select`. By
using the class as the identification, the JavaScript included on the
page generates the following HTML fragment (beneath the select
element):

**Generated HTML source:**

```
Choose a Country...

United States
United Kingdom
Australia

```

Please note that this dynamically generated HTML fragment is not
viewable by View Page Source. You need to enable the inspection tool
(usually you right-click the page and then choose Inspect Element) to
see it.

Before you test it, you need to understand how to use it.

*   Click the Choose a Country option.

*   Select an option.

There is no difference from the standard select list. That's correct.
You need to understand how Chosen emulates the standard select list
first. In Chosen, clicking Choose a Country is clicking a hyperlink with
class `chosen-single` under
the div with the ID `chosen_single_chosen`
(the ID is whatever set in the select element, followed by `_chosen`); selecting
an option is clicking a list item (tag: ‘`li`’) with class `active-result`. With
that knowledge, plus XPath in Selenium, you can drive a Chosen standard
select box with the following test script:

```
System.Threading.Thread.Sleep(2000);  // wait enough time to load JS
driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();
ReadOnlyCollection available_items = driver.FindElements(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items)
{
if (item.Text.Equals("Australia")) {
item.Click();
break;
}
}
System.Threading.Thread.Sleep(1000);
driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();
available_items = driver.FindElements(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items)
{
if (item.Text.Equals("United States")) {
item.Click();
break;
}
}
```

A neat feature of Chosen is allowing the user to search the option list.
Here’s how to do this in Selenium:

```
System.Threading.Thread.Sleep(1000);
driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//a[contains(@class,'chosen-single')]")).Click();
IWebElement searchTextField = driver.FindElement(By.XPath("//div[@id='chosen_single_chosen']//div[@class='chosen-drop']//div[contains(@class,'chosen-search')]/input"));
searchTextField.SendKeys("United King");
System.Threading.Thread.Sleep(500); // let filtering finishing
// select first selected option
searchTextField.SendKeys(Keys.Enter);
```

Chosen - Multiple Select

Chosen^([^(21)](#fn21)) also allows multiple selection. See Figure
[18-5](#395095_3_En_18_Chapter.xhtml#Fig5).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig5_HTML.jpg)

A screenshot denotes a search bar with the names of Australia and the
United States. The name of the United Kingdom is highlighted at the
bottom.

Figure 18-5
Chosen multi-select list

**HTML source:**

```

United States
United Kingdom
Australia

```

Again, the only difference in the HTML from the standard multiple
select list is the class `chosen-select`.

**Generated HTML source:**

```

Australia
United States

United States
United Kingdom
Australia

```

Astute readers will find that the generated HTML fragment is quite
different from the standard (single) select. That's because of the
usage. The concept of working out driving the control is the same. We
leave the homework to you and just show you the test scripts.

```
System.Threading.Thread.Sleep(2000);  // wait enough time to load JS
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
ReadOnlyCollection available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items) {
if (item.Text.Equals("Australia")) {
item.Click();
break;
}
}
System.Threading.Thread.Sleep(1000);
// select another
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items) {
if (item.Text.Equals("United Kingdom")) {
item.Click();
break;
}
}
```

To deselect an option, click the little x on the right. In fact, it is a
good idea to clear all selections first and then select the wanted
options.

```
System.Threading.Thread.Sleep(500);
// clear all selections
ReadOnlyCollection closeButtons = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//ul[@class='chosen-choices']/li[contains(@class,'search-choice')]/a[contains(@class,'search-choice-close')]"));
foreach (IWebElement item in closeButtons) {
item.Click();
}
// then select specific one after clear
driver.FindElement(By.XPath("//div[@id='chosen_multiple_chosen']//li[@class='search-field']/input")).Click();
available_items = driver.FindElements(By.XPath("//div[@id='chosen_multiple_chosen']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in available_items)
{
if (item.Text.Equals("United States"))
{
item.Click();
break;
}
}
```

Some might say the test scripts are quite complex. That's good thinking.
If many of your test steps are written like this, it will be quite hard
to maintain them. One common way is to extract them into reusable
functions, like so:

```
public void ClearChosen(String elemId) {
System.Threading.Thread.Sleep(500);
ReadOnlyCollection closeButtons = driver.FindElements(By.XPath("//div[@id='" + elemId + "']//ul[@class='chosen-choices']/li[contains(@class,'search-choice')]/a[contains(@class,'search-choice-close')]"));
foreach (IWebElement closeButton in closeButtons)
{
closeButton.Click();
}
}
public void SelectChosenByLabel(String elemId, String label) {
driver.FindElement(By.XPath("//div[@id='" + elemId + "']//li[@class='search-field']/input")).Click();
ReadOnlyCollection availableItems = driver.FindElements(By.XPath("//div[@id='" + elemId + "']//div[@class='chosen-drop']//li[contains(@class,'active-result')]"));
foreach (IWebElement item in availableItems)
{
if (item.Text.Equals(label)) {
item.Click();
break;
}
}
}
[TestMethod]
public void TestChosenMultipleCallingMethods()
{
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/chosen/index.html"));
// ... land to the page with a chosen select list
ClearChosen("chosen_multiple_chosen");
selectChosenByLabel("chosen_multiple_chosen", "United States");
selectChosenByLabel("chosen_multiple_chosen", "Australia");
}
```

You can find more techniques for writing maintainable tests from
Zhimin’s book *Practical Web Test Automation*^([^(22)](#fn22)).

AngularJS Web Pages

AngularJS is a popular
client-side JavaScript framework that can be used to extend HTML. Figure
[18-6](#395095_3_En_18_Chapter.xhtml#Fig6) shows a web
page (a simple ToDo list) developed in AngularJS.

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig6_HTML.jpg)

A screenshot denotes the 3 checkboxes labeled learn angular, build an
angular app, and learn test automation. The first and last boxes are
ticked. A text box is there at the end to add a to-do task.

Figure 18-6
Simple ToDo list in AngularJS

**HTML source:**

The page source (via View Page Source in the browser) is different from
what you saw on the page. It contains some dynamic coding.

```
{{remaining()}} of {{todos.length}} remaining
[ archive ]

{{todo.text}}

```

As an E2E tester, you don't need to worry about AngularJS programming
logic in the page source. To view the rendered page source, which
matters for testing, inspect the page by right-clicking the page and
selecting Inspect Element.

**Browser inspect view:** **Figure** [**18-7**](#395095_3_En_18_Chapter.xhtml#Fig7)**.**

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig7_HTML.jpg)

A screenshot denotes a snippet of code under the Elements tab. It
highlights a line in the middle denoting the details of the input type,
n g model, and class of the checkbox. A highlighted line at the bottom
reads input dot n g, dash pristine dot n g, dash valid.

Figure 18-7
Inspect view of AngularJS page

Astute readers will notice that the `name` attribute is
missing in the input elements, replaced with `ng-model` instead. You
can use `XPath`
to identify the web element.

The following test script will

*   Add a new ToDo item in a text field.

*   Click the add button.

*   Uncheck the third ToDo item.

```
Assert.IsTrue(driver.PageSource.Contains("1 of 2 remaining"));
driver.FindElement(By.XPath("//input[@ng-model='todoText']")).SendKeys("Learn test automation");
driver.FindElement(By.XPath("//input[@type = 'submit' and @value='add']")).Click();
System.Threading.Thread.Sleep(500);
driver.FindElements(By.XPath("//input[@type = 'checkbox' and @ng-model='todo.done']"))[2].Click();
System.Threading.Thread.Sleep(1000);
Assert.IsTrue(driver.PageSource.Contains("1 of 3 remaining"));
```

Ember JS Web Pages
Ember JS is another JavaScript
web framework, like AngularJS. The Page Source view (from the browser)
of a web page is raw source code, which is not useful for testing.

**HTML source:**

```
Longitude

{{view Ember.TextField valueBinding="longitude"}}

```

**Browser inspect view:** **Figure** [**18-8**](#395095_3_En_18_Chapter.xhtml#Fig8)**.**

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig8_HTML.jpg)

A snippet of code highlights a line in the middle denoting the
details of input I d, class, and type of Ember J s text under the
division class of the control group.

Figure 18-8
Inspect view of the Ember JS page

The `ID`
attribute of an Ember JS-generated element (by default) changes. For
example, this text field ID is ember412; see Figure [18-9](#395095_3_En_18_Chapter.xhtml#Fig9).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig9_HTML.jpg)

A screenshot highlights a textbox alongside the label longitude. The
details of the input I d and the dimension of the text box are denoted
at the bottom.

Figure 18-9
Ember JS element with ID ember412

Refresh the page and the ID will change to a different
value (ember469), as shown in Figure [18-10](#395095_3_En_18_Chapter.xhtml#Fig10).

![](images/395095_3_En_18_Chapter/395095_3_En_18_Fig10_HTML.jpg)

A screenshot highlights a textbox alongside the label longitude. The
details of the input I d and the dimension of the ember j s element are
denoted under the text box.

Figure 18-10
The same Ember JS element as in Figure [18-9](#395095_3_En_18_Chapter.xhtml#Fig9) with ID
ember469

So, you shall use another way to identify the element: indexes.

```
ReadOnlyCollection emberTextFields = driver.FindElements(By.XPath("//div[@class='controls']/input[@class='ember-view ember-text-field']"));
emberTextFields[0].SendKeys("-24.0034583945");
emberTextFields[1].SendKeys("146.903459345");
emberTextFields[2].SendKeys("90%");
driver.FindElement(By.XPath("//button[text() ='Update record']")).Click();
```

Faking Geolocation with JavaScript
In location-based tests (i.e. Find near me), it is helpful to use a
fixed location. It's easy to do this with JavaScript.

Using the latitude and longitude of the target coordinates, JavaScript
can set the browser's location with the
following script. This code uses the coordinates for the Sydney Opera
House (-33.8571197, 151.2138464).

```
window.navigator.geolocation.getCurrentPosition=function(success){; var position = {'coords' : {'latitude': '-33.8571197','longitude': '151.2138464'}}; success(position);}
```

Execute the above JavaScript in the test script to set the location for
the browser.

```
Double latitude = -33.8571197;
Double longitude = 151.2138464;
((IJavaScriptExecutor) driver).ExecuteScript("window.navigator.geolocation.getCurrentPosition=function(success){; var position = {'coords' : {'latitude': '" + latitude + "','longitude': '" + longitude + "'}}; success(position);}");
driver.FindElement(By.Id("get-current-location-link")).Click();
System.Threading.Thread.Sleep(2500); // wait for location to populate
Assert.IsTrue(driver.FindElement(By.Id("location")).GetAttribute("value").Equals("2 Circular Quay E, Sydney NSW 2000, Australia"));
```

Alternatively, Chrome Dev Tools can also fake the geolocation. This
method will be covered in a later chapter.

Save an SVG Chart to a PNG Image

Scalable Vector Graphics
(SVG) is
an XML-based vector image format for defining two-dimensional graphics
and supporting interactivity and animation. It is often used for
charting on web pages. SVG images can
be written directly into the HTML document using the `<svg> </svg>` tag.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/charts.html");
System.Threading.Thread.Sleep(500); // load JS
WebElement svg_parent_elem = (WebElement) driver.FindElement(By.TagName("svg"));
Screenshot screenshot =  svg_parent_elem.GetScreenshot();
screenshot.SaveAsFile("/tmp/svg.png", ScreenshotImageFormat.Png);
Assert.IsTrue(File.Exists("/tmp/svg.png"));
```

Save a Canvas to a PNG Image

The HTML `<canvas>`
element is used to draw graphics on the fly, via JavaScript.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/canvas.html");
System.Threading.Thread.Sleep(500); // load JS
var canvas_elem = driver.FindElement(By.TagName("canvas"));
//  extract canvas element's contents
string js = "return arguments[0].toDataURL('image/png').substring(22);";
string canvas_base64 = (string) ((IJavaScriptExecutor) driver).ExecuteScript(js, canvas_elem);
//  decode from the base64 format, get the image binary data
using (StreamWriter writer = new StreamWriter("/tmp/c_sharp_base64.txt"))
{
writer.WriteLine(canvas_base64);
}
byte[] canvas_png = Convert.FromBase64String(canvas_base64);
using (BinaryWriter binWriter =
new BinaryWriter(File.Open("/tmp/c_sharp_chart.png", FileMode.Create)))
{
binWriter.Write(canvas_png);
}
```

Footnotes

1

2

19. WYSIWYG HTML Editors

WYSIWYG (an acronym for “what you see is what you get”) HTML editors are
widely used in web applications as embedded text editors nowadays. This
chapter will use Selenium WebDriver to test several popular WYSIWYG HTML
editors.

TinyMCE

TinyMCE is a web-based WYSIWYG
editor. It claims to be “the most used WYSIWYG editor in the world. It
is used by millions.”^([^(23)](#fn23))

![](images/395095_3_En_19_Chapter/395095_3_En_19_Fig1_HTML.jpg)

A screenshot of an H T M L editor denotes a set of texts. They read
Selenium web driver recipes in Ruby, Java, C hash, and Python. The Text
Ruby is in a different color.

Figure 19-1
TinyMCE screenshot

The rich text is rendered inside an inline frame within TinyMCE, as
shown in Figure [19-1](#395095_3_En_19_Chapter.xhtml#Fig1). To test it,
you need to “switch to” that frame.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/tinymce-4.1.9/tinyice_demo.html"));
IWebElement tinymceFrame = driver.FindElement(By.Id("mce_0_ifr"));
driver.SwitchTo().Frame(tinymceFrame);
IWebElement editorBody = driver.FindElement(By.CssSelector("body"));
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].innerHTML = 'HeadingAgileWay'", editorBody);
System.Threading.Thread.Sleep(500);
editorBody.SendKeys("New content");
System.Threading.Thread.Sleep(500);
editorBody.Clear();
// click TinyMCE editor's 'Numbered List' button
((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].innerHTML = 'onetwo'", editorBody);
// switch out then can drive controls on the main page
driver.SwitchTo().DefaultContent();
IWebElement tinymceNumberListBtn = driver.FindElement(By.CssSelector(".mce-btn[aria-label='Numbered list'] button"));
tinymceNumberListBtn.Click();
// Insert using JavaScripts
((IJavaScriptExecutor)driver).ExecuteScript("tinyMCE.activeEditor.insertContent('Brisbane')");
```

CKEditor

CKEditor is another popular
WYSIWYG editor. Like TinyMCE, CKEditor uses an inline frame. See Figure
[19-2](#395095_3_En_19_Chapter.xhtml#Fig2).

![](images/395095_3_En_19_Chapter/395095_3_En_19_Fig2_HTML.jpg)

A screenshot of an H T M L editor denotes some sample text. They read
Selenium web driver recipes in Ruby, Java, C hash, and Python. The names
of programming languages are presented in bullet points.

Figure 19-2
CKEditor screenshot

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/ckeditor-4.4.7/samples/uicolor.html"));
System.Threading.Thread.Sleep(500); // wait to load
IWebElement ckeditorFrame = driver.FindElement(By.ClassName("cke_wysiwyg_frame"));
driver.SwitchTo().Frame(ckeditorFrame);
IWebElement editorBody = driver.FindElement(By.TagName("body"));
editorBody.SendKeys("Selenium Recipes\n by Zhimin Zhan");
System.Threading.Thread.Sleep(500);
editorBody.SendKeys("New content");
System.Threading.Thread.Sleep(500);
editorBody.Clear();
// Clear content Another Method Using ActionBuilder to clear()
Actions builder = new Actions(driver);
builder.Click(editorBody)
.KeyDown(Keys.Control)
.SendKeys("a")
.KeyUp(Keys.Control)
.Perform();
builder.SendKeys(Keys.Backspace)
.Perform();
// switch out then can drive controls on the main page
driver.SwitchTo().DefaultContent();
driver.FindElement(By.ClassName("cke_button__numberedlist")).Click(); // numbered list
```

SummerNote

SummerNote is a
Bootstrap-based lightweight WYSIWYG editor. Unlike TinyMCE or CKEditor,
it does not use frames. See Figure [19-3](#395095_3_En_19_Chapter.xhtml#Fig3).

![](images/395095_3_En_19_Chapter/395095_3_En_19_Fig3_HTML.jpg)

A screenshot of an H T M L editor denotes a set of texts. They read
Selenium web driver recipes in Ruby, Java, C hash, and Python. The names
of programming languages are in bullet points, while the text ruby is in
a different color.

Figure 19-3
SummerNote screenshot

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/summernote-0.6.3/demo.html"));
System.Threading.Thread.Sleep(500);
driver.FindElement(By.XPath("//div[@class='note-editor']/div[@class='note-editable']")).SendKeys("Text");
// click a format button: unordered list
driver.FindElement(By.XPath("//button[@data-event='insertUnorderedList']")).Click();
// switch to code view
driver.FindElement(By.XPath("//button[@data-event='codeview']")).Click();
// insert code (unformatted)
driver.FindElement(By.XPath("//textarea[@class='note-codable']")).SendKeys("\nHTML");
```

CodeMirror

CodeMirror is a versatile text
editor implemented in JavaScript. CodeMirror is not a WYSIWYG editor,
but it is often used with one for editing raw HTML source for the rich
text content. See Figure [19-4](#395095_3_En_19_Chapter.xhtml#Fig4).

![](images/395095_3_En_19_Chapter/395095_3_En_19_Fig4_HTML.jpg)

A screenshot represents a snippet of code. The title reads write some
x m l below. The names of the programming languages are presented
between the opening and closing tags of Selenium web driver recipes.

Figure 19-4
CodeMirror screenshot

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/codemirror-5.1/demo/xmlcomplete.html"));
System.Threading.Thread.Sleep(500);
IWebElement elem = driver.FindElement(By.ClassName("CodeMirror-scroll"));
elem.Click();
System.Threading.Thread.Sleep(500);
// elem.sendKeys does not work
Actions builder = new Actions(driver);
builder.SendKeys("Heading 3TestWise is Selenium IDE")
.Perform();
```

Footnotes

1

20. Leveraging Programming

The reason that Selenium WebDriver has quickly overtaken other
commercial testing tools (typically promoting record-and-playback) is
because it embraces programming, which offers the flexibility needed for
maintainable automated test scripts.
This chapter will show examples that use programming practices to
help your testing needs.

Throw Exceptions to Fail Tests

While Visual Studio Unit Testing Framework and NUnit framework provide
assertions,
throwing exceptions can be useful, too, as shown here:

```
string osPlatform = System.Environment.OSVersion.Platform.ToString();
System.Console.WriteLine(osPlatform);
if (osPlatform != "Win32NT")
{
throw new Exception("Unsupported platform: " + osPlatform);
}
```

In-test output (when running on Unix):

```
Unsupported platform: Unix
```

An exception means an anomalous or exceptional condition occurred.
The code that handles exceptions is called exception handling, and it is
important concept in programming. If an exception is not handled, the
program execution will terminate with the exception displayed.

Here is another more complete example:

```
try {
driver = new ChromeDriver();
// ...
} catch (Exception ex) {
Console.WriteLine("Exception occurred: " + ex + ", " + ex.StackTrace);
} finally {
driver.Quit();
}
```

The `catch`
block handles the exception. If an exception is handled, the program (in
this case, test execution) continues. `ex.StackTrace` returns
the stack trace of the exception that occurred. The `finally` block is
always run (after) no matter whether exceptions are thrown (from `try`) or not.

We often use exceptions in our test scripts for non-assertion purposes
such as the following:

1.  Flag incomplete tests.

    The problem with TODO comments is that you may forget them.

    ```
    [TestMethod]
    public void TestFooBar() {
    // TODO
    }
    ```

    We like this way better:

    ```
    [TestMethod]
    public void TestFooBar() {
    throw new Exception("TO BE DONE");
    }
    ```

2.  Stop test execution during debugging a test.

    Sometimes, you want to utilize automated tests to get you to a certain
    page in the application quickly.

    ```
    // test steps ...
    throw new Exception("Stop here, I take over from now. I will delete this later.")
    // ...
    ```

Ignorable Test Statement Error
When a test step cannot be performed correctly, execution terminates
and the test is marked as failed. However, failing
to run certain test steps sometimes is OK. For example, say you want to
make sure a test starts with no active user session. If a user is
currently signed in, try signing out. If a user has already signed out,
performing the signing out will fail but this is acceptable.

Here is an example of capturing the error/failure in a test statement
(in C#) and then ignoring it:

```
try
{
driver.FindElement(By.Name("notExists")).Click();
}
catch (Exception ex)
{
Console.WriteLine("Error occurred:  " + ex + ", but it is OK to ignore");
}
// ...
```

Read an External File

You can use C#'s built-in file I/O functions to read data, typically
test data, from external files. Try to avoid
referencing an external file using absolute path like this:

```
String filePath = @"C:\testdata\in.xml";  // bad
String content = File.ReadAllText(filePath);
// ...
```

If the test script is copied to another machine, it might fail. When you
have a lot of references to absolute file paths, it will be difficult to
maintain. A common practice is to retrieve the test data folder from a
reusable function (so that it only needs to be updated once).

```
/* in a helper file */
public static String ScriptDir() {
// better: use environment variables to make path dynamically settable
if (isWindows()) {
return @"C:\work\books\SeleniumRecipes-C#\recipes";
} else if (isMac()) {
return "/Users/zhimin/work/books/SeleniumRecipes-C#/recipes";
} else if (isUnix()) {
return "/home/zhimin/work/books/SeleniumRecipes-C#/recipes";
} else {
throw new RuntimeException("Your OS is not supported!");
}
}
/* in test file */
[TestMethod]
public void TestReadExternalFile() throws Exception {
String filePath = TestHelper.ScriptDir() + @"\testdata\in.xml";
Assert.IsTrue(File.Exists(filePath));
String content = File.ReadAllText(filePath);
Console.WriteLine("content = " + content);
}
```

Data-Driven Tests with Excel
Data-driven
testing
means a test's input is driven from external sources, quite commonly
Excel or CSV files. For instance, if there is a list of user credentials
with different roles and the login process is the same (but with
different assertions), you can extract the test data from an Excel
spreadsheet and execute it one by one.

The spreadsheet `users.xls` in Table
[20-1](#395095_3_En_20_Chapter.xhtml#Tab1) contains three
username-password combinations.

Table 20-1
Test data spreadsheet, users.xls

 DESCRIPTION |
 LOGIN |
 PASSWORD |
 EXPECTED_TEXT |

| --- | --- | --- | --- | --- | --- | --- | --- | --- |

 Valid login |
 Agileway |
 testwise |
 Welcome agileway |

 Username not exists |
 Notexists |
 smartass |
 Login is not valid |

 Password not match |
 Agileway |
 badpass |
 Password is not valid |

To read an Excel spreadsheet (in C#), you need to add the
Microsoft.Office.Interop.Excel library to the project references via
NuGet. See Figure [20-1](#395095_3_En_20_Chapter.xhtml#Fig1).

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig1_HTML.png)

A screenshot of a dialog box denotes a text box at the top followed
by a set of options at the bottom. It highlights the first option which
reads Microsoft dot office dot inter o p dot excel.

Figure 20-1
Adding Microsoft.Office.Interop.Excel via NuGet in Visual Studio
Code

Also you need to add the Microsoft.CSharp assembly to the project
references via NuGet. See Figure [20-2](#395095_3_En_20_Chapter.xhtml#Fig2).

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig2_HTML.png)

A screenshot of a dialog box denotes a text box at the top followed
by a set of options at the bottom. It highlights the first option which
reads Microsoft dot c sharp.

Figure 20-2
Adding Microsoft.CSharp via NuGet in Visual Studio Code

The following test script reads the above and uses the login data to
drive the browser to perform tests:

```
using Excel = Microsoft.Office.Interop.Excel;
// ...
String filePath = TestHelper.ScriptDir() + @"\testdata\users.xls";
Console.WriteLine("Excel file: " + filePath);
Excel.Application excelApp;
Excel.Workbook excelWorkbook;
Excel.Worksheet sheet;
Excel.Range range;
int rCnt = 0;
int cCnt = 0;
String description = null;
String login = null;
String password = null;
String expectedText = null;
excelApp = new Excel.Application();
// Opening Excel file
excelWorkbook = excelApp.Workbooks.Open(filePath);
sheet = excelWorkbook.Worksheets.get_Item(1);
range = sheet.UsedRange;
// starting from 2, skip the header row
for (rCnt = 2; rCnt <= range.Rows.Count; rCnt++)
{
Console.WriteLine("1.");
Excel.Range myIDBinder = (Excel.Range)sheet.get_Range("A"  + rCnt.ToString(), "A" + rCnt.ToString());
description = myIDBinder.Value.ToString();
myIDBinder = (Excel.Range)sheet.get_Range("B" + rCnt.ToString(), "B" + rCnt.ToString());
login = myIDBinder.Value.ToString();
myIDBinder = (Excel.Range)sheet.get_Range("C" + rCnt.ToString(), "C" + rCnt.ToString());
password = myIDBinder.Value.ToString();
myIDBinder = (Excel.Range)sheet.get_Range("D" + rCnt.ToString(), "D" + rCnt.ToString());
expectedText = myIDBinder.Value.ToString();
driver.Navigate().GoToUrl("http://travel.agileway.net");
driver.FindElement(By.Name("username")).SendKeys(login);
driver.FindElement(By.Name("password")).SendKeys(password);
driver.FindElement(By.Name("username")).Submit();
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(expectedText));
try
{
// if logged in OK, try log out, so next one can continue
driver.FindElement(By.LinkText("Sign off")).Click();
}
catch (Exception ex)
{
// ignore
}
}
excelWorkbook.Close(true, null, null);
excelApp.Quit();
```

Data-Driven Tests with CSV
A CSV (comma-separated values) file stores tabular
data in plain-text form. CSV files are commonly used for importing into
or exporting from applications. Compared to Excel spreadsheets, a CSV
file is a text file that contains only the pure data, no formatting.
You could use a CSV library (via a NuGet package) such as CsvHelper
to parse a CSV file. This time, we want to show another way: using a
self-implemented class called `CSVReader` within the
same project.

The following is the CSV version of the data-driven test for the above
user sign-in example:

```
// Iterate each row in the CSV file, use data for test scripts
String csvFilePath = TestHelper.ScriptDir() + @"\testdata\users.csv";
IEnumerable> data = CSVReader.FromFile(csvFilePath);
foreach (IList nextLine in data)
{
// nextLine[] is an array of values from the line
String login = nextLine[1];
String password = nextLine[2];
String expected_text = nextLine[3];
if (login.Equals("LOGIN"))
{ // head row
continue;
}
driver.Navigate().GoToUrl("http://travel.agileway.net");
driver.FindElement(By.Name("username")).SendKeys(login);
driver.FindElement(By.Name("password")).SendKeys(password);
driver.FindElement(By.Name("username")).Submit();
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(expected_text));
try
{
// if logged in OK, try log out, so next one can continue
driver.FindElement(By.LinkText("Sign off")).Click();
}
catch (Exception ex)
{
// ignore
}
}
```

Identify Element IDs with Dynamically Generated Long
Prefixes

The following is an HTML fragment for a text box. You can tell that some
parts of ID or NAME are machine
generated (which might be different for the next build) and that the
part `AppName` is
meaningful.

```

If you can be sure that `AppName` is static for
each text box, both of the following test scripts will work:

```
IWebElement elemByName = driver.FindElement(By.Name("ctl00$m$g_dcb0d043_e7f0_4128_99c6_71c113f45dd8$ctl00$tAppName"));
elemByName.SendKeys("full name");
elemByName.Clear();
System.Threading.Thread.Sleep(1000);
driver.FindElement(By.XPath("//input[contains(@name, 'AppName')]")).SendKeys("I still can");
```

Basically, the code instructs Selenium to find an element whose name
attribute contains `AppName` (Watir can
use regular expressions directly in Finder, which we think is
better).

Sending Special Keys Such as Enter to an Element or
Browser

You can use the `.SendKeys()` method to send special keys
(and combinations) to a web control.

```
IWebElement elem = driver.FindElement(By.Id("user"));
elem.Clear();
elem.SendKeys("agileway");
System.Threading.Thread.Sleep(1000); // sleep for seeing the effect
// select all (Ctrl+A) then press backspace
elem.SendKeys(Keys.Control + "A");
elem.SendKeys(Keys.Backspace);
System.Threading.Thread.Sleep(1000);
elem.SendKeys("testwisely");
System.Threading.Thread.Sleep(1000);
elem.SendKeys(Keys.Enter);  //submit the form
```

Here are some common special keys:

```
Keys.Backspace
Keys.Delete
Keys.Tab
Keys.Shift
Keys.Control
Keys.PageUp
Keys.ArrowDown
Keys.Home
Keys.End
Keys.Escape
Keys.Enter
```

The full list can be found at Selenium 4's Keys
documentation^([^(24)](#fn24)).

Use of Unicode in Test Scripts

Selenium does support Unicode.

```
Assert.AreEqual("空気", driver.FindElement(By.Id("unicode_test")).Text);
driver.FindElement(By.Id("user")).SendKeys("проворный");
```

Extract a Group of Dynamic Data: Verify Search
Results in Order

Figure [20-3](#395095_3_En_20_Chapter.xhtml#Fig3) shows a
sortable table. Users can sort the table columns in ascending or descending order by
clicking the header.

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig3_HTML.jpg)

A table represents the product name, release year, U R L, and the
like buttons. The products include build-wise, clinic-wise, site-wise C
M S, and test-wise with the release year of 2010, 2013, 2014, and 2007,
respectively.

Figure 20-3
In this sortable table, the information is alphabetically sorted by
product name

To verify sorting, you need to extract all the data in the sorted column
and then verify that the data in the desired order. Knowledge of coding
with a list or
array is required.

```
driver.FindElement(By.Id("heading_product")).Click(); // sort asc
ReadOnlyCollection firstCells = driver.FindElements(By.XPath("//tbody/tr/td[1]"));
List productNames = new List();
foreach (IWebElement elem in firstCells) {;  productNames.Add(elem.Text); }
List sortedProductNames =  new List(productNames);
sortedProductNames.Sort();
Console.WriteLine(productNames);
Console.WriteLine(sortedProductNames);
Assert.AreEqual(productNames.ToString(), sortedProductNames.ToString());
driver.FindElement(By.Id("heading_product")).Click(); // sort desc
System.Threading.Thread.Sleep(500);
firstCells = driver.FindElements(By.XPath("//tbody/tr/td[1]"));
productNames = new List();
foreach (IWebElement elem in firstCells) { ;  productNames.Add(elem.Text); }
sortedProductNames = new List(productNames);
sortedProductNames.Sort();
sortedProductNames.Reverse();
Assert.AreEqual(productNames.ToString(), sortedProductNames.ToString());
```

This approach is not limited to data in tables. The following
script extracts the scores from the elements like `<span class="score">98</span>`:

```
ReadOnlyCollection scoreElems =
driver.FindElements(By.XPath("//div[@id='results']//span[@class='score']"));
List scores = new List();
foreach (IWebElement elem in scoreElems) { ;  scores.Add(elem.Text); }
// ...
```

Verify Uniqueness of a Set of Data

Like the recipe above, let’s extract data and store it in an array first
and then compare the number of elements in the array with another one
without duplicates.

```
ReadOnlyCollection secondCells;
secondCells = driver.FindElements(By.XPath("//tbody/tr/td[2]"));
List yearsReleased = new List();
foreach (IWebElement elem in secondCells) {; yearsReleased.Add(elem.Text); }
Assert.AreEqual(yearsReleased.Count,new HashSet(yearsReleased).Count);
```

Extract Dynamic Visible Data Rows from a Results
Table

Many web search forms have filtering options that hide
unwanted result entries. See Figure [20-4](#395095_3_En_20_Chapter.xhtml#Fig4).

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig4_HTML.jpg)

A table represents the product name, release year, U R L, and the
like buttons. The products include clinic-wise, build-wise, site-wise C
M S, and test-wise, arranged in respective order.

Figure 20-4
A filterable table, before filtering

The following test script verifies the first product name and clicks the
corresponding Like button:

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/data_grid.html");
ReadOnlyCollection rows = driver.FindElements(By.XPath("//table[@id='grid']/tbody/tr"));
Assert.AreEqual(4, rows.Count);
String firstProductName = driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td[1]")).Text;
Assert.AreEqual("ClinicWise", firstProductName);
driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td/button")).Click();
```

Now check the “Test automation products only” checkbox. Only two
products are shown, as you can see in Figure [20-5](#395095_3_En_20_Chapter.xhtml#Fig5).

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig5_HTML.jpg)

A table represents the product name, release year, U R L, and the
like buttons. The products include BuildWise and TestWise. A checkbox at
the top is selected for testing automation products only.

Figure 20-5
A filterable table, after filtering

```
driver.FindElement(By.Id("test_products_only_flag")).Click();
System.Threading.Thread.Sleep(100);
// Element is not currently visible
driver.FindElement(By.XPath("//table[@id='grid']//tbody/tr[1]/td/button")).Click();
```

The last test statement fails with
the error “Element is not currently visible.” After checking the “Test
automation products only” checkbox, you will see only two rows on the
screen. However, there are four rows in the page; the other two are
hidden. See Figure [20-6](#395095_3_En_20_Chapter.xhtml#Fig6).

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig6_HTML.jpg)

A screenshot denotes a snippet of code under the body tag. It
indicates the t r class and style.

Figure 20-6
Screenshot of the hidden rows still present

The button identified by this XPath `//table[@id='grid']//tbody/tr[1]/td/button`
is now a hidden one and therefore you are unable to click it.

A solution is to extract the visible rows to an array and then you can
check them by index.

```
ReadOnlyCollection  displayedRows = driver.FindElements(By.XPath("//table[@id='grid']//tbody/tr[not(contains(@style,'display: none'))]"));
Assert.AreEqual(2, displayedRows.Count);
IWebElement firstRowElem = displayedRows[0];
String newFirstProductName = firstRowElem.FindElement(By.XPath("td[1]")).Text;
Assert.AreEqual("BuildWise", newFirstProductName);
firstRowElem.FindElement(By.XPath("td/button")).Click();
```

Extract Dynamic Text Following a Pattern Using
Regex
To use dynamic data created from the application, such as a receipt
number, you need to extract them out. Ideally, the data are marked by
dedicated IDs such as `<span id="receipt_number"></span>`. However, it is not always
the case. Sometimes the data are mixed with other text.

The most commonly used approach (in programming) is to extract data with
a regular expression. A regular
expression (abbreviated *regex* or *regexp*) is a pattern
of characters that finds the matching text. Almost every programming
language supports regular expression, with minor differences.

![](images/395095_3_En_20_Chapter/395095_3_En_20_Fig7_HTML.jpg)

A screenshot indicates a button to get the coupon code, followed by
the coupon code value and a text box to enter the coupon code.

Figure 20-7
Coupon code that is dynamically generated

The following test script will extract NWRI9H and 2023-9-5 from the text
*Your coupon code:* NWRI9H *used by 2023-9-5* and enter the extracted
coupon code in the text box (also shown in Figure [20-7](#395095_3_En_20_Chapter.xhtml#Fig7)):

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/coupon.html");
driver.FindElement(By.Id("get_coupon_btn")).Click();
var couponText = driver.FindElement(By.Id("details")).Text;
System.Console.WriteLine(couponText);
Match match = Regex.Match(couponText, @"coupon code:\s+(\w+) used by\s([\d|-]+)");
if (match.Success)
{
string coupon = match.Groups[1].Value;
string expiryDate = match.Groups[2].Value;
// System.Console.WriteLine(coupon);
driver.FindElement(By.Name("coupon")).SendKeys(coupon);
}
else {
throw new Exception("Error: no valid coupon returned");
}
```

Regular expressions are very powerful and do take some time to
master. However, it is not hard to get one going for simple text
matching. Googling “C# regular expression” will return some good
tutorials. Rubular^([^(25)](#fn25)) is a helpful tool that lets
you try out regular expressions online.

Footnotes

1

2

21. Optimization

Working test
scripts is just the first test step to successful test
automation. Automated
tests are meant to be executed often, and we all know that
applications change frequently, too. Therefore, it is important that
your test scripts are the following:

*   Fast

*   Easy to read

*   Concise

In this chapter, we will show some examples of optimizing test
scripts.

Assert Text in a Page Source Is Faster Than the
Text

To verify a piece of text on a web page, frequently for assertion, you
can use `driver.PageSource` or
`driver.FindElement(By.TagName("body")).Text`.
Besides the obvious different output, there are big performance differences, too. To get
a text view (for a whole page or a web control), WebDriver needs to
analyze the raw HTML to generate the text view, which takes time. You
usually don’t notice that time when the size of the raw HTML is small.
However, for a large web page like the WebDriver standard^([^(26)](#fn26)) (over 430KB in file size),
incorrect use of a text view will slow your test execution significantly.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/WebDriverStandard.html");
var watch = Stopwatch.StartNew();
String checkText = "language-neutral wire protocol";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(checkText));
watch.Stop();
var elapsedSec = watch.ElapsedMilliseconds / 1000.0;
Console.WriteLine("Method 1: Search page text took " + elapsedSec + " seconds");
watch = Stopwatch.StartNew();
Assert.IsTrue(driver.PageSource.Contains(checkText));
elapsedSec = watch.ElapsedMilliseconds / 1000.0;
Console.WriteLine("Method 2: Search page HTML took " + elapsedSec + " seconds");
```

Output:

```
Method 1: Search page text took 8.44 seconds
Method 2: Search page HTML took 0.17 seconds
```

Getting Text From a More Specific Element Is
Faster

A rule of thumb is that you save execution time by narrowing down to a
more specific control. These two
assertion statements largely achieve the same purpose but with a big
difference in execution time:

```
String checkText = "language-neutral wire protocol";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains(checkText));
```

Execution time: **8.44** seconds

```
Assert.IsTrue(driver.FindElement(By.Id("abstract")).Text.Contains(checkText));
```

Execution time: **0.05** seconds

Avoid Programming If-Else Blocks If Possible

It is common for programmers to write test scripts in a similar way to
coding applications, which we cannot say is wrong. We prefer simple,
concise, and easy-to-read test scripts. Whenever possible, we use a
one-line test statement to match one user operation. This can be quite
helpful when debugging test scripts. For example, by
using the ternary operator `? :`, these six lines
of test statements

```
if (refNo.Contains("VIP")) { // Special
Assert.AreEqual("Please go upstair", driver.FindElement(By.Id("notes")).Text);
} else {
Assert.AreEqual("", driver.FindElement(By.Id("notes")).Text);
}
```

can be reduced to one:

```
Assert.AreEqual(refNo.Contains("VIP") ? "Please go upstair" : "", driver.FindElement(By.Id("notes")).Text);
```

Use a Variable to Cache Unchanged Data

We often see people writing tests like the following check for multiple
texts on a page:

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/WebDriverStandard.html");
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Firefox"));
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("chrome"));
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("W3C"));
```

Execution time: **25.9** seconds
The above three test statements are very inefficient because every
test statement calls `driver.FindElement(By.TagName("body")).Text`.
This can be an expensive operation when a web page is large.

**Solution:** Use a variable to store the text (view) of
the web page, a very common practice in programming.

```
var thePageText = driver.FindElement(By.TagName("body")).Text;
Assert.IsTrue(thePageText.Contains("Firefox"));
Assert.IsTrue(thePageText.Contains("chrome"));
Assert.IsTrue(thePageText.Contains("W3C"));
```

Execution time: **8.3** seconds
As you can see, for later checks you get quite constant execution
time no matter how many assertions you perform on that page (this works
as long as the page text you are checking is not changing).

Enter Large Text into a Text Box

We commonly use `SendKeys` to enter
text into a text box. When the text string you want to enter is quite
large, such as thousands of characters, try to avoid using `SendKeys` because it is not
efficient. Here is an example:

```
string longText= new string('*', 5000);
IWebElement textArea = driver.FindElement(By.Id("comments"));
textArea.SendKeys(longText);
```

Execution time: **3.8** seconds.
When this test is executed in Chrome, you can see a batch of text
“typed” into the text box. Furthermore, there may be a limited number of
characters that WebDriver can “send” into a text box at once. We have
seen test scripts that broke the long text into chunks and then sent
them chunk by chunk, which is not elegant.

The solution is actually quite simple: use JavaScript.

```
((IJavaScriptExecutor)driver).ExecuteScript("document.getElementById('comments').value = arguments[0];", longText);
```

Execution time: **0.02** seconds

Use Environment Variables to Change Test Behaviors
Dynamically

Typically, there is more than one test environment you need to
run automated tests against, and you may want to run the same test in
different browsers now and then. We see test scripts like the following
often in projects:

```
static IWebDriver driver;
//..
static String siteRootUrl = "https://wisephysio.agileway.net"; // en
// static String siteRootUrl = "https://books.agileway.net"; // cn
driver = new ChromeDriver();
// driver = new FirefoxDriver();
driver.Navigate().GoToUrl(siteRootUrl);
```

It works like this: testers comment and uncomment a set of test
statements to let the test script run against different servers in
different browsers. This is not an ideal approach, because it is
inefficient, error-prone, and introduces unnecessary check-ins (changing
test script files with no changes to testing logic).

A simple solution is to use agreed-upon environment variables so that
the target server URL and browser type can be set externally, outside of
the test scripts.

```
String browserTypeSetInEnv = Environment.GetEnvironmentVariable("BROWSER");
Console.WriteLine(browserTypeSetInEnv);
if (!String.IsNullOrEmpty(browserTypeSetInEnv) && browserTypeSetInEnv.Equals("Chrome"))
{
driver = new ChromeDriver();
} else
{
driver = new FirefoxDriver();
}
if (!String.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("SITE_URL")))
{
siteRootUrl = Environment.GetEnvironmentVariable("SITE_URL");
}
driver.Navigate().GoToUrl(siteRootUrl);
```

For example, to run this test against another server in Chrome, run
these commands:

```
> set BROWSER=chrome
> set SITE_URL=http://wisephysio.agileway.net
```

Then, the later test executions will run against the new site URL on
Chrome. This
approach is commonly used in the CT process. Please note that the
environment variable values are cached in a process. For example, if you
modified the environment variables in System Properties, you need to
restart Visual Studio to take effect.

Testing a Web Site in Multiple Languages

The following test statements verify user
authentication for two test sites, the same application in two
languages: [`https://wisephysio.agileway.net`](https://wisephysio.agileway.net)
in English and [`https://books.agileway.net`](https://books.agileway.net)
in Chinese. While the business features are the same, the text shown on
the two sites is different and so are the test user accounts.

```
driver.Navigate().GoToUrl(siteRootUrl + “/admin”); // may be dynamically set
if (siteRootUrl.Contains("wisephysio"))
{
driver.FindElement(By.Id("sign_in_email")).SendKeys("natalie");
driver.FindElement(By.Id("sign_in_password")).SendKeys("test");
driver.FindElement(By.Id("sign_in_btn")).Click();
Assert.IsTrue(driver.PageSource.Contains("Invalid login or password"));
}
else if (siteRootUrl.Contains("yake.clinicwise.net"))
{
driver.FindElement(By.Id("username")).SendKeys("tuo");
driver.FindElement(By.Id("password")).SendKeys("test");
driver.FindElement(By.Id("signin_button")).Click();
Assert.IsTrue(driver.PageSource.Contains("不正确的用户名或密码"));
}
```

Though the above test script works, it seems
lengthy and repetitive.

```
public bool IsChinese()
{
return siteRootUrl.Contains("book.agileway.net");
}
[TestMethod]
public void TestTwoLanguagesUsingTernaryOperator()
{
driver = new ChromeDriver();
driver.Navigate().GoToUrl(siteRootUrl); // may be dynamically set
driver.FindElement(By.Id("username")).SendKeys(IsChinese() ? "tuo" : "natalie");
driver.FindElement(By.Id("password")).SendKeys("test");
driver.FindElement(By.Id("signin_button")).Click();
Assert.IsTrue(driver.PageSource.Contains( IsChinese() ? "不正确的用户名或密码" : "Invalid login or password"));
}
```

USING IDS CAN GREATLY HELP IN MULTI-LANGUAGE TESTING

When doing multi-language testing, try not to use the actual text on the
page for non-user-entering operations. For example, these test
statements are not optimal:

```
driver.FindElement(By.LinkText("Register")).Click();
```

// or below with some programming logic ...

```
driver.FindElement(By.LinkText("Registre")).Click();  // french
driver.FindElement(By.LinkText("注册")).Click();  // chinese
```

Using IDs is much simpler.

```
driver.FindElement(By.Id("register_link")).Click();
```

This works for all languages.

Multi-Language Testing with Lookups

```
// return the current language used on the site
public string SiteLang()
{
if (siteRootUrl.Contains("yake.clinicwise.net"))
{
return "chinese";
} else if (siteRootUrl.Contains("sandbox.clinicwise.net"))
{
return "french";
} else
{
return "english";
}
}
// in test case
if (SiteLang() == "chinese")
{
driver.FindElement(By.Id("username")).SendKeys("tuo");
}
else if (SiteLang() == "french")
{
driver.FindElement(By.Id("username")).SendKeys("dupont");
}
else { // default
driver.FindElement(By.Id("username")).SendKeys("natalie");
}
driver.FindElement(By.Id("password")).SendKeys("test");
driver.FindElement(By.Id("signin_button")).Click();
```

If this is going to be used only once, the above code is fine. However,
if the login test steps will be used heavily, which will lead to lengthy
and hard-to-maintain test scripts, the solution is to centralize the
logic with lookups.

```
public String UserLookup(string username)
{
switch (SiteLang())
{
case "chinese":
return "tuo";
case "french":
return "dupont";
default:
return username;
}
}
# in test case
driver.FindElement(By.Id("username")).SendKeys(UserLookup("natalie"));
```

Astute readers may point out that we are over-simplifying the cases and
there surely will be more than one test user. Yes, that’s true. We were
trying the simplest way to convey the *lookup*.

```
private static readonly Dictionary natalieUserDict = new Dictionary {
{ "english", "natalie" },
{ "chinese", "tuo" },
{ "french", "dupont" }
};
private static readonly Dictionary markUserDict = new Dictionary {
{ "english", "mark" },
{ "chinese", "li" },
{ "french", "marc" }
};
public String UserLookupDict(string username)
{
switch (username)
{
case "natalie":
return natalieUserDict[SiteLang()];
case "mark":
return markUserDict[SiteLang()];
default:
return username;
}
}
// In test case
driver.FindElement(By.Id("username")).SendKeys(UserLookupDict("natalie"));
```

In summary, the test user in a chosen language (English in the above
example) is used as the key to look up other languages. The equivalent
test user of “natalie” in French is “dupont.”

Some programmers write test scripts like this:

```
public String GetAdminUser() {
// logic goes here
}
driver.FindElement(By.Id("username")).SendKeys(GetAdminUser());
```

If there are only a handful of test users, it may be OK. But we often
see hard-to-read test statements such as `GetRegisteredUser1()`
and `GetManager2()`. Who is
Manager2? Some
test scripts go further and read test users from external configuration
files, which are also hard to maintain.

Footnotes

1

22. Gotchas

In general, the Selenium WebDriver API is quite intuitive. Our one
sentence summary: find an element and perform an operation on it.
Writing test scripts in Selenium WebDriver requires much more than just
knowing the API; it involves programming, HTML, JavaScript, and web
browsers. There are cases that can be confusing to newcomers. This
chapter compiles some common gotchas and troubleshooting to help you
along your way.

Test Starts Browser But No Execution but a Blank
Screen

A possible cause is that the version of the installed Selenium WebDriver
or browser driver
is not compatible with the version of your browser. Figure [22-1](#395095_3_En_22_Chapter.xhtml#Fig1) is a
screenshot of Firefox 41.0.2 started by a Selenium WebDriver 2.44.0
test.

![](images/395095_3_En_22_Chapter/395095_3_En_22_Fig1_HTML.jpg)

A screenshot of a web browser highlights the address bar at the top
to enter the U R L. There are multiple icons on the right of the address
bar.

Figure 22-1
Screenshot of a hanging test when the Firefox and Selenium versions
do not match

The test hung there. After we upgraded Selenium WebDriver to 2.45,
the test ran fine.
This can happen to Chrome, too. With both browsers and Selenium
WebDriver getting updated quite frequently, it is not that surprising to
get incompatibility issues. For test engineers who are not aware of
this, it can be quite confusing as the tests might have been running
fine the day before and no changes have been made since.

Once you know the cause, the solutions are easy:

*   **Upgrade both Selenium WebDriver and browsers to the
    latest version.**

    Browsers such as Chrome usually turn on auto-upgrade by default. We
    suggest upgrading to the latest Selenium WebDriver several days after it
    is released.

*   **Lock Selenium WebDriver and browsers.**

    Turn off auto-upgrade in the browser and be thoughtful on upgrading
    Selenium WebDriver.

*   **Use Chrome for Testing, a new feature for Selenium
    WebDriver v4.11+ and Chrome v115+, to pin a specific Chrome browser with
    test scripts.**

    See Chapter [23](#395095_3_En_23_Chapter.xhtml).

BE AWARE OF BROWSER AND DRIVER CHANGES

One day we found over 40 test failures (out of about 400) by surprise on
the latest continuous testing build. There had been very few changes
since the last build, in which all tests passed. We quickly figured out
the cause: Chrome auto-upgraded to v44\. Chrome 44 with ChromeDriver 2.17
changed the behavior of clicking hyperlinks. After clicking a link,
sometimes test executions immediately continued to the next operation
without waiting for the "clicking link" operation to finish.

```
driver.FindElement(By.Id("new_client")).Click();
// workaround for chrome v44, make sure the link is clicked
System.Threading.Thread.Sleep(1000);
```

A week later, we noticed the only line in the change log of ChromeDriver
v2.18:

```
"Changes include many bug fixes that allow ChromeDriver to work more reliably with Chrome 44+."
```

Failed to Assert Copied Text in Browser

To answer this, let’s start with an example.
Figure [22-2](#395095_3_En_22_Chapter.xhtml#Fig2) shows what you
see in a browser (Chrome).

![](images/395095_3_En_22_Chapter/395095_3_En_22_Fig2_HTML.jpg)

A screenshot denotes the text formats of bold and italic, followed by
two lines, which read Text assertion and new line before.

Figure 22-2
Formatted text displayed in Google Chrome

This is the result of rendering the page source (HTML) in Internet
Explorer (see Figure [22-3](#395095_3_En_22_Chapter.xhtml#Fig3)).

![](images/395095_3_En_22_Chapter/395095_3_En_22_Fig3_HTML.jpg)

A screenshot denotes a snippet of source code indicating the tags for
bold, italic, and pre I d.

Figure 22-3
Source code for text shown in Figure [22-2](#395095_3_En_22_Chapter.xhtml#Fig2)

As you can see, there are differences. Test scripts can be written to
check the text
view (what you saw) on browsers or its raw page source (HTML). To add a
bit more complexity, outdated browser versions may produce slightly
varied outcomes.

Do not worry. As long as you understand that the text shown in browsers
is coming from a raw HTML source, and after a few attempts, this is
usually not a problem. Here is the test script for verifying the text
and source in the example above:

```
// tags in source not in text
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("BOLD Italic"));
Assert.IsTrue(driver.PageSource.Contains("BOLD  Italic"));
// HTML entities in source but shown as space in text
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("assertion  \r\n(new line before)"));
// note the second character after assertion is non-breakable space (&nbsp;)
Assert.IsTrue(driver.PageSource.Contains("assertion &nbsp;\r\n(new line before)"));
```

The Same Test Works for Chrome, But Not for IE

Chrome, Firefox, Safari, and Edge are distinct products, and web
browsers are very complex software. In comparison to other testing
frameworks, Selenium WebDriver offers
superior compatibility with all major browsers. Nevertheless, certain
operations may have variations between them.

```
ICapabilities caps = ((RemoteWebDriver)driver).Capabilities;
String browserName = caps.BrowserName;
if (browserName == "chrome")
{
// chrome specific test statement
}
else if (browserName == "firefox")
{
// firefox specific test statement
}
else
{
throw new Exception("Unsupported browser: " + browserName);
}
```

Some might say that it will require a lot of work. Yes, cross-browser
testing is associated with more testing effort, obviously. However, from
our observations, few IT managers acknowledge this. This is why
cross-testing is often discussed but seldom implemented.

“unexpected tag name ‘input’”

This is because there is another control matching your `FindElement()` and it
is a different control type (`input` tag). For example,

```
 VIP?

Yes
No/option>

```

The intention of the following test script is to select Yes
in the dropdown list, but it is not aware that there is another checkbox
control sharing the same name attribute:

```
Selenium::WebDriver::Support::Select.new(driver.FindElement(By.Name("vip"))).SelectByText("Yes")
```

Here is the error returned:

```
'ArgumentError: unexpected tag name "input"'
```

The solution is quite obvious after knowing the cause: change the
locators, such as `FindElement`.

A quite common scenario is as follows, where a hidden element and a
checkbox element share the same ID and NAME attributes:

```

 VIP?
```

In this scenario, maybe no error was raised. Nevertheless, the
situation can become more nuanced, as the operation could be applied to
a different control.

Element Is Not Clickable or Visible
For some controls, such as text fields, even when they are not
visible in the current browser window, Selenium
WebDriver will move the focus to them. Other controls, such as buttons,
may not experience this behavior. In that case, although the element is
found by `FindElement`, it is
not clickable.

The solution is to make the target control visible in the browser.

1.  **Scroll the window to make the control visible**.

    Find out the control’s position and scroll to it.

    ```
    IWebElement elem = driver.FindElement(By.Name("submit_action_2"));
    int elemPos = elem.Location.Y;
    ((IJavaScriptExecutor) driver).ExecuteScript("window.scroll(0, \" + elemPos + \");");
    ```

    Or scroll to the top or bottom of the page.

    ```
    String js = "window.scrollTo(0, document.body.scrollHeight);";
    ((IJavaScriptExecutor) driver).ExecuteScript(js);
    ```

2.  **As a hack, call** **SendKeys** **to a
    textfield nearby, if there is one**.

    ```
    IWebElement nextBtn = driver.FindElement(By.Name("next_btn"));
    // found but not visible, unable to click
    // find a nearby text field
    driver.FindElement(By.Name(“age”)).SendKeys("");
    nextBtn.Click();
    ```

23. Selenium 4

Selenium WebDriver 4 was released in October, 2021\. In this chapter,
we will cover some new features in Selenium 4.

Chrome For Testing
Since Selenium v4.11 and Chrome version 115, Chrome for Testing is
now supported. This makes testing different
browser versions much easier. It allows you to specify the browser
version inside the test script, including unreleased Chrome versions
(e.g. Beta or Dev).

To set this up, first download ChromeDriver from the Chrome for Testing
page.^([^(27)](#fn27)) Follow the same steps in the
introduction to select the Chrome version you want, download the `chromedriver`
executable, and put it in the `%PATH%`. See Figure
[23-1](#395095_3_En_23_Chapter.xhtml#Fig1).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig1_HTML.jpg)

A table denotes the details of the channel, version revision, and
status. The channels include Stable, Beta, Dev, and Canary.

Figure 23-1
Available Chrome for Testing versions as of August 3, 2023

Then, in your test, set the browser version in `ChromeOptions`.
Selenium WebDriver will fetch that version (if not installed) in the
background.

```
ChromeOptions options = new ChromeOptions();
options.BrowserVersion = "116"; // set your chromedriver version here
IWebDriver driver = new ChromeDriver(options);
```

Note

The above code will use your regular Chrome's version if your
Selenium version is below 4.11.

You should see Chrome start up using the specified version. If you are
using a non-stable version (i.e. Beta, Dev, or Canary), you will see a
message at the top of the browser window. See Figure [23-2](#395095_3_En_23_Chapter.xhtml#Fig2).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig2_HTML.jpg)

A screenshot denotes the homepage of Google opened in a web browser.
A snippet of code in the background indicates the Chrome version.

Figure 23-2
Screenshot of the Beta version of Chrome for Testing browser’s banner
and icon

Also note that on non-stable versions, the browser will be called Google
Chrome for Testing instead of Google Chrome. The browser’s icon should
also show TEST on the top-left. See Figure [23-3](#395095_3_En_23_Chapter.xhtml#Fig3).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig3_HTML.jpg)

A screenshot of a web browser denotes the web address of Google in
the search bar. A text at the bottom reads Chrome for testing v 116 dot
0 dot 5845 dot 49 is only for automated testing.

Figure 23-3
Chrome for Testing browser’s name in the menu bar

New Browser Window or Tab

Selenium 4
provides a quick way to start a new browser window or tab.

```
// Opens a new window and switches to new window
driver.SwitchTo().NewWindow(WindowType.Window);
driver.Navigate().GoToUrl("https://whenwise.com");
driver.Close();
driver.SwitchTo().Window(driver.WindowHandles[0]);
```

Tab works the same way: `driver.SwitchTo().NewWindow(WindowType.Tab)`.

Basic Authentication via Register

Selenium 4 introduces the Register Basic Auth^([^(28)](#fn28)) feature for handling basic
authentication via CDP implementation. This is
still in the experimental phase, and the syntax differs significantly
among various language bindings. Apart from Ruby, this feature in other
languages is quite complex.

```
[TestMethod]
public async Task TestRegisterBasicAuth() {
NetworkAuthenticationHandler handler = new NetworkAuthenticationHandler()
{
UriMatcher = (d) => d.Host.Contains("zhimin.com"),
Credentials = new PasswordCredentials("agileway", "SUPPORTWISE15")
};
INetwork networkInterceptor = driver.Manage().Network;
networkInterceptor.AddAuthenticationHandler(handler);
await networkInterceptor.StartMonitoring();
driver.Navigate().GoToUrl("http://zhimin.com/books/bought-learn-ruby-programming-by-examples");
driver.FindElement(By.LinkText("Download"));
}
```

Please note the `async Task` in the method
signature, if an `await` keyword was
used in the method. We still recommend the approach in Chapters [13](#395095_3_En_13_Chapter.xhtml) and [16](#395095_3_En_16_Chapter.xhtml) for passing basic
authentication.

Print to PDF

Export a web page directly to a PDF file.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/image-map.html");
PrintOptions printOptions = new PrintOptions
{
Orientation = PrintOrientation.Portrait
};
// printing
PrintDocument printDocument = driver.Print(printOptions);
// saving to a file
printDocument.SaveAsFile("/tmp/sample.pdf");
```

Please note that this new feature only works in headless mode.

```
ChromeOptions chromeOptions = new ChromeOptions();
chromeOptions.AddArguments("headless");
driver = new ChromeDriver(chromeOptions);
```

Save Element Screenshot

In Chapter [14](#395095_3_En_14_Chapter.xhtml), we showed using `((ITakesScreenshot)driver).GetScreenshot()`
to take a screenshot of a page and save it to a
file. Selenium 4 allows you to take a screenshot of a web element as
well.

```
driver.Navigate().GoToUrl(TestHelper.SiteUrl() +  "/coupon.html");
driver.FindElement(By.Id("get_coupon_btn")).Click();
System.Threading.Thread.Sleep(1000);
WebElement elem = (WebElement) driver.FindElement(By.Id("details"));
Screenshot screenshot =  elem.GetScreenshot();
screenshot.SaveAsFile("/tmp/coupon.png", ScreenshotImageFormat.Png);
```

Please note the casting to `(WebElement)` here.
You cannot call
`elem.GetScreenshot()`
if you’re using ‘`var elem = ...` ’ or ‘`IWebElement elem = ...`’.

Drive Elements Inside a Shadow DOM
A shadow DOM (Document Object Model) is a self-contained
web component in a web page. From a testing perspective, the elements in
a shadow DOM are separated from the page DOM. A shadow DOM tree starts
with a shadow root.
An automation driver, by default, works with the main page DOM. The
standard WebDriver `driver.FindElement` is
unable to drive web elements inside a shadow DOM.

The solution is to find the shadow root and then do `shadowRoot.FindElement`.

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig4_HTML.jpg)

Two screenshots denote a dialog box on the left and a snippet of code
on the right. The dialog box exhibits the editable list comprising 5
items and a box to add the new item. The code snippet denotes the
elements under the division class of w c container svelte 1262 s s
y.

Figure 23-4
`#shadow-root`

1.  **Find the shadow root element.**

    Let’s use the Luigi Fiddle Demo page^([^(29)](#fn29)) to illustrate.

    Open Inspect Element in Chrome (or equivalent for other browsers).
    Looking at the page, there is a stand-out element *(not tag)*:
    `shadow-root (open)` (highlighted in Figure [23-4](#395095_3_En_23_Chapter.xhtml#Fig4)).

The parent tag of a shadow root is called a shadow host; in the above
example, it is `<luigi-wc-2f77632f6c6973742e6a73>.`

It is a bit like a frame (it has a style tag, except standard Selenium
locators are unable to find any elements within it).

1.  **Get the shadow root (search context).**

    ```
    // Selenium 4 way
    ISearchContext shadowRoot = elem_shadow_root.GetShadowRoot();
    ```

```
IWebElement elem_shadow_root = driver.FindElements(
By.XPath("//div[contains(@class, 'wcContainer svelte-')]/*[1]"))[0];
```

The returned `shadowRoot` is a `SearchContext`, which
means you use it to search the element(s) within the shadow DOM.

AN OLD WAY USING JAVASCRIPT

Before Selenium 4, you could also retrieve the search context with
JavaScript.

1.  **Use the shadow root to find and drive the elements
    within.**

```
WebElement shadowHost = driver.findElement(By.cssSelector("#shadow_host"));
JavascriptExecutor jsDriver = (JavascriptExecutor) driver;
WebElement shadowRoot = (WebElement) jsDriver.executeScript("return arguments[0].shadowRoot", shadowHost);
```

```
var inputElem = shadowRoot.FindElement(By.CssSelector("input.add-new-list-item-input"));
inputElem.SendKeys("Peach here I come!");
shadowRoot.FindElement(By.CssSelector("button.editable-list-add-item.icon")).Click();
```

Please note that you must use `CssSelector` locator
because the Xpath locator does not work within a shadow root.

Relative Locators

Relative locators, introduced in Selenium 4, provide a new way to find
element(s) based on the position of another
element. There are five relative locators:

*   Left

*   Right

*   Above

*   Below

*   Near

Get the Element on the Right of a Checkbox

See Figure [23-5](#395095_3_En_23_Chapter.xhtml#Fig5).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig5_HTML.jpg)

A screenshot highlights a check box alongside the label of Test
automation products only.

Figure 23-5
Checkbox that is to the “right” of the text “Test automation products
only”

**HTML:**

```
Test automation products only

```

**Script with relative (right):**

```
var start_cell = driver.FindElement(By.Id("test_products_only_flag"));
var elem_label = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).RightOf(start_cell));
Assert.AreEqual("Test automation products only", elem_label.Text);
```

**XPath alternatives:**

```
elem_label = driver.FindElement(By.XPath("//input[@id='test_products_only_flag']/../span"));
// or, a better way
elem_label = driver.FindElement(By.XPath("//input[@id='test_products_only_flag']/following-sibling::*"));
```

Get the Element(s) on the Left of a Checkbox

See Figure [23-6](#395095_3_En_23_Chapter.xhtml#Fig6).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig6_HTML.jpg)

A screenshot denotes a table with the details of test-wise and
when-wise. It highlights a check box on the right side of the text to
accept the terms and conditions.

Figure 23-6
Checkbox to the right of the text “I accept Terms and Conditions”

```
HTML:
I accept Terms and Conditions

```

**Script with relative (left):**

```
var start_cell = driver.FindElement(By.Id("accept_terms"));
var elem_label = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).LeftOf(start_cell));
Assert.AreEqual("I accept Terms and Conditions", elem_label.Text);
```

**Find multiples:**

You can use `FindElements` with
relative locators as well.

```
ReadOnlyCollection leftSpans = driver.FindElements(RelativeBy.WithLocator(By.TagName("span")).LeftOf(start_cell));
Assert.AreEqual(6, leftSpans.Count);
Assert.AreEqual("I accept Terms and Conditions", leftSpans[0].Text);
Assert.AreEqual("ClinicWise", leftSpans.Last().Text);
```

Please note the order of returned elements. The first one is the
closest.

**XPath alternative:**

```
elem_label = driver.FindElement(By.XPath("//input[@id='accept_terms']/preceding-sibling::*"));
```

Above in a Table

See Figure [23-7](#395095_3_En_23_Chapter.xhtml#Fig7).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig7_HTML.jpg)

A screenshot denotes a table with the details of the product,
released year, and U R L, along with the buttons to like. It highlights
the Sitewise C M S under the product.

Figure 23-7
A table of products. Each row contains the product name, release
year, and URL

```
HTML:

ClinicWise
2013   

BuildWise
2010    

SiteWise CMS
2014    

TestWise
2007  

WhenWise
2018    

```

**Script with relative (above):**

```
var start_cell = driver.FindElement(By.Id("sitewise"));
var the_above = driver.FindElement(RelativeBy.WithLocator(By.TagName("span")).Above(start_cell));
Assert.AreEqual(the_above.Text, "BuildWise");
```

You can use `FindElements` here as
well. In this case, the returned texts are `["BuildWise", "ClinicWise", ...]`.

```
ReadOnlyCollection above_cells = driver.FindElements(RelativeBy.WithLocator(By.TagName("span")).Above(start_cell));
Assert.AreEqual(3, above_cells.Count);
var cell_texts = above_cells.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"BuildWise", "ClinicWise", "Test automation products only" },
cell_texts);
```

Please note the use of `CollectionAssert`
here. Regular `Assert` does not work
for array content checks.

Below in a Table
The below works the same way. Here is an example
of the immature status of relative locators.

Let’s say you pick the “2014” as the starting cell (*3rd row and 2nd
column*). The expected cell below is “2007,” right? However, it is
not the case.

```
var start_cell = driver.FindElement(By.XPath("//tr[3]/td[2]"));
Assert.AreEqual("2014", start_cell.Text);
var the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(start_cell));
Console.WriteLine("The below 2014 is "+the_below.Text); //=> 2018, exp: 2007
```

The returned text is “2018,” the one further below. Why? Frankly, we
don’t know. But we came up with one explanation after the following
experiment. This
time, we chose “2007” (*4th row and 2nd column*). Instead of the
tag `td`, we used
the tag `span`
inside the `td`.

```
var span_cell = driver.FindElement(By.XPath("//tr[3]/td[2]/span"));
Assert.AreEqual("2014", start_cell.Text);
the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(span_cell));
Assert.AreEqual("2007", the_below.Text);
```

It worked. Some might think this is just a workaround, but the
previous example is not correct. I agree. Remember, relative locators
are still *relatively* new.

While we are here, let’s find its other neighbors.

```
var start_cell = driver.FindElement(By.XPath( "//tr[4]/td[2]/span"));
Assert.AreEqual("2007", start_cell.Text);
var the_above = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Above(start_cell));
var the_below = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).Below(start_cell));
var the_left = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).LeftOf(start_cell));
var the_right = driver.FindElement(RelativeBy.WithLocator(By.TagName("td")).RightOf(start_cell));
Assert.AreEqual("2014", the_above.Text);
Assert.AreEqual("2018", the_below.Text);
Assert.AreEqual("TestWise", the_left.Text);
Assert.AreEqual("https://testwisely.com/testwise", the_right.Text);
```

**XPath alternative****:**

```
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[2]")).Text; //=>2017
driver.FindElement(By.XPath("//table[@id='grid']//tr[3]/td[2]")).Text; //=> 2014 (above)
driver.FindElement(By.XPath("//table[@id='grid']//tr[5]/td[2]")).Text; //=> 2018 (below)
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[1]")).Text; //=> TestWise (left)
driver.FindElement(By.XPath("//table[@id='grid']//tr[4]/td[3]")).Text;
// => https://testwisely.com/testwise (right)
```

Near

See Figure [23-8](#395095_3_En_23_Chapter.xhtml#Fig8).

![](images/395095_3_En_23_Chapter/395095_3_En_23_Fig8_HTML.jpg)

A screenshot denotes a table comprising the details of the U R L and
release year of When wise. It denotes the current page number of 2
between the previous and next page options.

Figure 23-8
The second page of search results. The current page (2) is
highlighted next to the Prev and Next links

**HTML:**

```
First
Prev 2 Next
Last

```

**Script with relative (near):**

```
var start_cell = driver.FindElement(By.Id("current-page"));
ReadOnlyCollection neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell));
Assert.AreEqual(2, neighbours.Count);
var cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next"}, cell_texts);
```

However, we got a “System.NullReferenceException: Object reference
not set to an instance of an object” exception on
`neighbours.Count`. A
similar test script in Ruby works fine.

You can define the “nearness” by providing distance constraints.

```
neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell, 145));
cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next", "First"}, cell_texts);
// increase more distance, this time the above links
neighbours = driver.FindElements(RelativeBy.WithLocator(By.TagName("a")).Near(start_cell, 208));
cell_texts = neighbours.Select(s => s.Text).ToArray();
CollectionAssert.AreEqual(new string[]{"Prev", "Next", "First",
"https://whenwise.com", "http://sitewisecms.com",
"https://testwisely.com/testwise"}, cell_texts);
Assert.IsFalse(cell_texts.Contains("Last"));
```

Summary
Personally, we will not use relative locators in our test scripts, at least
not yet. As you have seen in the above examples, the proximity
calculation is not always accurate. Simon Stewart, Selenium project
lead, shared the same view in his Selenium 4 Master Class^([^(30)](#fn30)) as well.

Footnotes

1

2

3

4

24. Selenium DevTools

Google Chrome’s DevTools make use of a protocol called the Chrome
DevTools Protocol (abbreviated as CDP) for developers to debug web apps
and analyze the performance of web pages. As the name suggests, CDP is
not designed for testing. Additionally, the stability of its API can
vary, as its capabilities are closely tied to the specific version of
the Chrome browser in use.
WebDriver BiDi
is a browser automation protocol under development, aiming to combine
both the classic WebDriver and CDP for testing purposes. What does WebDriver BiDi mean for
web automation engineers? You may use it to access the low-level control
of the browser. Selenium v4 released with DevTools support is known as
Selenium DevTools. Considering the previously mentioned issues with CDP,
it’s advisable to use it cautiously.

To use CDP in your script, you need to import its libraries first. Please
note the version number here.

```
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.DevTools;
// Replace the version to match the Chrome version
using OpenQA.Selenium.DevTools.V115.Emulation;
using OpenQA.Selenium.DevTools.V115.Network;
using OpenQA.Selenium.DevTools.V115.Browser;
```

CDP functionalities are
categorized into various groups, including Emulation, Network, Browser,
and several others. When it comes to managing and adjusting the
behaviors of the browser, CDP wields considerable power.
An important note: Many CDP features are experimental (i.e., not
fully implemented or possibly unstable). So keep that in mind. We
suggest adhering to Selenium WebDriver as the primary choice and
reserving CDP as a last resort.
In this chapter, we’ll present a small selection of CDP examples.
Once you have mastered the concepts and syntax, you can explore and
utilize an extensive range of CDP features^([^(31)](#fn31)).

Emulate Browser Crash

To begin, let’s explore a straightforward task: causing the browser to
crash. To be candid, we’re uncertain about the practical application of
this within the realm of test automation; we selected this example due
to its simplicity and ease of comprehension.

```
using OpenQA.Selenium.Chrome;
using OpenQA.Selenium.DevTools;
// ...
[TestMethod]
public void TestBrowserCrash() {
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Browser.Crash();
System.Console.WriteLine("Still can reach here, browser is gone");
}
```

As you can see, the script syntax is quite complex. Experienced
testers will be concerned about the CDP
version number being hardcoded in `OpenQA.Selenium.DevTools.V115`.
We don’t like that either.

Having said that, it seems to only affect C# as Selenium DevTools in
Ruby offers a much cleaner syntax.

```
require "selenium/devtools"
#...
driver.devtools.browser.crash
```

There is no fixed version number here, which is better.
The reason we included the Ruby version here is not for syntax
comparison. Rather, it’s to show there can be a difference in execution
too. For the Ruby version, after the browser crashes as instructed, it
hangs for 30 seconds and then gets a timeout error. There is no such
behavior for the C# version.

CDP Send Command
CDP controls
the Chrome browser via a set of commands, which are listed at
chromedevtools.github.io^([^(32)](#fn32)) (a lot of
them).

The `DevToolsSessionDomains.Browser.Crash`
you saw earlier is just a C# interface to send the `Browser.crash` CDP
command. In theory, you can just send those commands directly. In fact,
that’s our preferred approach when scripting in Ruby.

```
begin
Timeout::timeout(3) {
driver.devtools.send_cmd("Browser.crash")
}
rescue Timeout::Error
end
```

However, we could not find the equivalent C# examples. This is a
common challenge when working with CDP; its documentation is somewhat
limited. If any readers are aware of such examples, please do let us
know. Thanks in advance.

Emulate GEO Location

The following test script emulates a Chrome browser session with its
geolocation as the
Sydney Opera House:

```
[TestMethod]
public void TestGeoLocation() {
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var geoLocationOverrideCommandSettings = new SetGeolocationOverrideCommandSettings();
// set to Sydney Opera House
geoLocationOverrideCommandSettings.Latitude = -33.856159;
geoLocationOverrideCommandSettings.Longitude = 151.215256;
geoLocationOverrideCommandSettings.Accuracy = 1;
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetGeolocationOverride(geoLocationOverrideCommandSettings);
driver.Navigate().GoToUrl("https://my-location.org/");
System.Threading.Thread.Sleep(500);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Sydney Opera House"));
}
```

As you can see, the syntax is less desirable than the JavaScript
version in Chapter [18](#395095_3_En_18_Chapter.xhtml).

Emulate Locale

The following script alters the locale (language
settings) of the Chrome browser:

```
driver.Url = "https://www.localeplanet.com/support/browser.html";
Assert.IsFalse(driver.FindElement(By.TagName("body")).Text.Contains("オーストラリア東部標準時"));
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
SetLocaleOverrideCommandSettings localeSettings = new SetLocaleOverrideCommandSettings();
localeSettings.Locale = "ja_JP";
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetLocaleOverride(localeSettings);
driver.Navigate().GoToUrl("https://www.localeplanet.com/support/browser.html");
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("オーストラリア東部標準時"));
```

We included two assertions (*before and after*) to verify the
emulation actually works, which is a good
test design practice.

Emulate Timezone

The following script sets a Chrome browser’s time zone for testing
purposes:

```
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
var timezoneSettings = new SetTimezoneOverrideCommandSettings();
timezoneSettings.TimezoneId = "Asia/Tokyo";
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Emulation.SetTimezoneOverride(timezoneSettings);
driver.Navigate().GoToUrl("https://whatismytimezone.com");
System.Threading.Thread.Sleep(1500);
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Japan Standard Time"));
```

Network Interception

The following script visits a web page but does not load
images and styles:

```
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Network.Enable(new Network.EnableCommandSettings());
domains.Network.SetBlockedURLs(new Network.SetBlockedURLsCommandSettings()
{
Urls = new string[] { "*://*/*.css", "*://*/*.jpg", "*://*/*.png" }
});
driver.Url = "https://whenwise.agileway.net";
System.Console.WriteLine("Page is shown, but no image and styles");
```

Network Latency

First, a helpful tip. We don’t like to use the CDP version number, so
making it appear multiple times is even worse. A simple way to create
aliases is as follows:

```
// Replace the version to match the Chrome version
using Network = OpenQA.Selenium.DevTools.V115.Network;
```

The following test script verifies that the loading of a web page is
indeed slower after adding a network latency:

```
using System.Diagnostics; // to use StopWatch
// ...
[TestMethod]
public void TestNetworkLatency() {
// warm up the server
driver.Navigate().GoToUrl("https://travel.agileway.net");
Stopwatch sw1 = new Stopwatch();
sw1.Start();
driver.Navigate().GoToUrl("https://travel.agileway.net");
sw1.Stop();
long timing1 =  sw1.ElapsedMilliseconds;
Console.WriteLine("Normal operation: " + timing1 + " (ns)");
var domains = devToolsSession.GetVersionSpecificDomains();
var networkSettings = new OpenQA.Selenium.DevTools.V115.Network.EmulateNetworkConditionsCommandSettings();
networkSettings.Latency = 3000;
domains.Network.EmulateNetworkConditions(networkSettings);
Stopwatch sw2 = new Stopwatch();
sw2.Start();
driver.Navigate().GoToUrl("https://travel.agileway.net");
sw2.Stop();
long timing2 =  sw2.ElapsedMilliseconds;
Console.WriteLine("With Latency operation: " + timing2 + " (ns)");
Assert.IsTrue( timing2 > 3000);
Assert.IsTrue( timing2 > timing1);
Assert.IsTrue( (timing2 - timing1) > 2000 ); // not set 3000 to allow some network variations
}
```

We used `StopWatch.ElapsedMilliseconds`
for timing.

Security: Ignore CertificateErrors

When you access a webpage with certificate errors, a warning page
typically appears. You can bypass
this warning by instructing CDP (Chrome DevTools Protocol) to ignore
certificate errors.

```
public void TestIgnoreCertificateErrors() {
driver.Url = "https://expired.badssl.com";
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("Your connection is not private"));
IDevTools devTools = driver as IDevTools;
DevToolsSession devToolsSession = devTools.GetDevToolsSession();
SetIgnoreCertificateErrorsCommandSettings securitySettings = new SetIgnoreCertificateErrorsCommandSettings();
securitySettings.Ignore = true;
var domains = devToolsSession.GetVersionSpecificDomains();
domains.Security.Enable();
domains.Security.SetIgnoreCertificateErrors(securitySettings);
driver.Navigate().GoToUrl("https://expired.badssl.com");
Assert.IsFalse(driver.FindElement(By.TagName("body")).Text.Contains("Your connection is not private"));
}
```

Footnotes

1

2

25. Selenium Grid

Quality assurance engineers develop Selenium WebDriver tests using a
testing integrated
development environment (IDE) and subsequently execute individual
tests from within this IDE. Nonetheless, when it comes to running a
substantial number of time-consuming UI tests, a dedicated tool designed
for execution and feedback management is recommended. Selenium Grid
serves as such a tool. It is offered by the core Selenium Team.
Selenium Grid, formerly known as Selenium Remote Control (RC)
Server, allows testers to write Selenium tests in their favorite
language and execute them on another machine. The word “remote” means
that the test scripts and the target browser may not be on the same
machine. In this chapter, we will show you how to set up and run tests
in Selenium Grid.

Remote Selenium execution is composed of
two pieces: a server and a client.

*   **Selenium server**: A Java server that
    automatically launches, drives, and kills browsers, with the target
    browser installed on the machine

*   **Client libraries**: Test scripts in a language
    binding, such as Ruby, Java, C#, or Python

Selenium Server Standalone
Make sure you have Java Runtime (JRE) installed first. C#
Engineers, we know how some of you feel about using a rival language.
The Selenium Grid Server, to our knowledge, is only implemented in Java.
This won’t affect running tests written in different languages though,
which we will show you shortly.

Download Selenium Server (*selenium-server-{VERSION}.jar*) from
the Selenium download page^([^(33)](#fn33)) and place it on
the computer with the browser you want to run tests on. Then start the
server (in standalone mode) with the following command:

```
java -jar selenium-server-4.11.0.jar standalone --port 1234
```

Sample output when the server is ready:

```
...
INFO [Standalone.execute] - Started Selenium Standalone 4.11.0 (revision 040bc5406b): http://192.168.1.27:1234
```

Execute Tests on a Remote Machine

**Prerequisites****:**

*   Make sure the Selenium Server is up and running.

*   Note down the server machine’s IP address and its running port.
    If you have just started the server, this is printed on the last
    line.

Changing existing local Selenium tests (running on a local browser) to
remote Selenium tests (running on a remote browser) is very easy. Just
update the initialization of Selenium::WebDriver as follows:

```
using OpenQA.Selenium.Remote;
// ...
ChromeOptions opts = new ChromeOptions();
IWebDriver driver = new RemoteWebDriver(new Uri("http://localhost:1234"), opts);
driver.Navigate().GoToUrl("https://whenwise.agileway.net");
Assert.AreEqual("WhenWise - Booking Made Easy", driver.Title);
```

Just replace `driver = new ChromeDriver();` with the two lines above.

Set Up Selenium Grid

Selenium Grid allows you to run Selenium tests in parallel to cut
down the execution time. Selenium Grid uses one **hub** and
many **nodes**.

1.  **Start the hub.**

    The hub receives the test requests and distributes them to the
    nodes.

```
java -jar selenium-server-4.11.0.jar hub
```

Sample output:

![](images/395095_3_En_25_Chapter/395095_3_En_25_Fig1_HTML.jpg)

A screenshot denotes the web interface of Selenium Grid. The left
panel comprises the options of overview, sessions, and help, along with
the values of queue size and concurrency. The primary screen denotes the
U R Is and stereotypes.

Figure 25-1
Grid’s web interface

1.  **Start the nodes.**

    A node runs tests that it gets from the hub. The following is a command
    to start a node (in this case, we ran the node on the same machine as
    the hub (macOS)):

    ```
    java -jar selenium-server-4.11.0.jar node --hub http://192.168.1.27:4444
    ```

    Sample output:

    ```
    [NodeServer.createHandlers] - Reporting self as: http://192.168.1.27:5555
    [NodeOptions.getSessionFactories] - Detected 12 available processors
    [NodeOptions.discoverDrivers] - Discovered 3 driver(s)
    [NodeOptions.report] - Adding Firefox for {"browserName": "firefox"} 12 times
    [NodeOptions.report] - Adding Chrome for {"browserName": "chrome"} 12 times
    [NodeOptions.report] - Adding Safari for {"browserName": "safari"} 1 times
    [Node.] - Binding additional locator mechanisms: name, id, relative
    [NodeServer$1.start] - Starting registration process for node id 4faa612e-...
    [NodeServer.execute] - Started Selenium node 4.0.0 : http://192.168.1.27:5555
    [NodeServer$1.lambda$start$1] - Sending registration event...
    [NodeServer.lambda$createHandlers$2] - Node has been added
    ```

    You can run the same command on another machine (Windows) to add a new
    node to this grid system.

    ```
    java -jar C:\Users\CIO\Downloads\selenium-server-4.11.0.jar node --hub http://192.168.1.27:4444
    ```

    Please note the different node IP address in the output.

    ```
    [NodeServer.execute] - Started Selenium node 4.11.0 (revision 040bc5406b): http://192.168.1.224:5555
    [NodeServer$1.lambda$start$1] - Sending registration event...
    [NodeServer.lambda$createHandlers$2] - Node has been added
    ```

2.  **View Grid.**

    Visit `http://192.168.1.27:4444/ui`
    to see Grid’s web interface. See Figure [25-1](#395095_3_En_25_Chapter.xhtml#Fig1).

```
INFO [Hub.execute] - Started Selenium Hub 4.11.0 (revision 040bc5406b): http://192.168.1.27:4444
```

As you can see, two nodes (one macOS and one Windows, with their IP
addresses) are shown there.

Using Selenium Grid to Run Tests

This is quite easy to do; you just change one line of your test script
to point the RemoteWebDriver to the hub.

```
public void TestSeleniumGridHubChrome() {
// server started with
//    java -jar selenium-server-4.11.0.jar hub
// and at least one grid node up running
ChromeOptions opts = new ChromeOptions();
IWebDriver driver = new RemoteWebDriver(new Uri("http://192.168.1.27:4444/"),
opts);
driver.Navigate().GoToUrl("https://whenwise.agileway.net");
Assert.AreEqual("WhenWise - Booking Made Easy", driver.Title);
driver.Quit();
}
```

Then you run your test the way you usually do: in Visual Studio Code,
from the command line, or in a Continuous Testing server (see the next
chapter).

The test will run on one of the nodes. The assignments can be viewed on
Grid’s sessions page, as shown in Figure [25-2](#395095_3_En_25_Chapter.xhtml#Fig2).

![](images/395095_3_En_25_Chapter/395095_3_En_25_Fig2_HTML.jpg)

A screenshot denotes the U R I at the top, along with 2 stereotypes.
It indicates the session value of 1, maximum concurrency of 2, and a
progress bar with 50% completion.

Figure 25-2
Selenium Grid’s session page when there is one active session

Astute readers may wonder how to manage the test executions in Selenium
Grid. For example, the last run was on the Windows 10 node, so how can
you make it run against Firefox on a macOS node? To do that, specify the
`PlatformName` in
the browser options.

```
public void TestSeleniumGridHubFirefox() {
FirefoxOptions opts = new FirefoxOptions();
opts.PlatformName = "macOS";
IWebDriver driver = new RemoteWebDriver(new Uri("http://192.168.1.27:4444/"),
opts);
// ...
}
```

To be candid, our exposure to Selenium Grid is somewhat limited as we
found Selenium Grid, while working, to be complex and yet lacking some
key features for Continuous Testing (see below). We’ve come across a few
instances of
companies attempting to use Selenium Grid, but none of those endeavors
proved successful. We have been using BuildWise^([^(34)](#fn34)), a free and open-source
Continuous Testing server, to manage Selenium test executions.

Issues with Selenium Grid
From our experience, many projects are using Selenium Grid just for
cross-browser testing, rather than
functional regression testing, which is far more challenging. I think
the Selenium team also realized this. “*Selenium Grid 4 is a fresh
implementation and does not share the codebase the previous version
had*” (from the official documentation^([^(35)](#fn35))).

In our opinions, even with the improvements in v4, there are issues with
Selenium Grid:

*   **Complexity**

    For every Selenium Grid node, you need to configure the node either
    by specifying command line parameters or a JSON file. Check out the Grid
    Wiki page^([^(36)](#fn36)) for details.

    It is our understanding that after pushing the tests to the hub, the
    hub handles the rest based on the configuration. Our experience tells us
    that it is too good to be true.

*   **Very limited control**

    Selenium Grid comes with a web accessible console, which in our view
    is very basic (even with Selenium Grid 4) in terms of viewing test
    execution status (such as output and history) and control test
    executions (such as cancellation and reassignment).

*   **Lack of feedback**

    UI tests take time to execute. More tests mean longer execution time.
    Selenium Grid’s distribution model is to reduce that. Apart from the raw
    execution time, there is also the feedback time. The team would like to
    see the test results as soon as a test execution finishes on one node.
    Even better, when we pass the whole test suite to the hub, it will
    “intelligently” run new or last failed tests first. Selenium Grid, in
    our view, falls short on this.

*   **Lack of rerun**

    In a perfect world, all tests execute as expected every single time. But
    in reality, there are so many factors that can affect the test
    execution:

    *   Test statements didn’t wait long enough for AJAX requests to
        complete (server on load)

    *   Browser crashes (it happens)

    *   Node runs out of disk space

    *   Virus scanning process starts in the background

    *   Windows self-installs an update

    *   …

In this case, reassigning failed tests to another node could save a
potential good run.
Our point is we could quickly put together a demo with Selenium Grid
running tests on different nodes (with different browsers), and the
audience might be quite impressed. However, when you have a large number
of UI tests, the game is totally different. The whole process needs to
be simple, stable, flexible, and (very importantly) able to provide
feedback quickly.
In the true spirit of Agile, if there are tests failing, no code should
be allowed to check in. This puts a lot of pressure on QA Engineers to
maintain a highly-reliable and valid suite of automated UI tests, amid
frequent application changes.
Quite often, people associate Selenium Grid with distributed test
execution and cross-browser testing. However, we believe this perception
is inaccurate, as these two activities are separate and not inherently
interconnected. Distributed test execution accelerates the testing
process (potentially against a single browser type) whereas
cross-browser testing ensures an application’s compatibility across
various browsers.
With the dominance of Chromium-based browsers like Google Chrome and
Microsoft Edge in the desktop browser market share, the importance of
cross-browser testing has decreased. For most software projects,
performing End-to-End
(E2E) tests exclusively on Chrome is generally adequate. This
aligns with the current prevailing situation.
Hence, the significance of Selenium Grid resides in its capability
for distributed test execution. We strongly advocate that executing UI
tests with feedback should be integrated into a robust CI process.
Nevertheless, conventional CI servers like Jenkins are tailored for
running unit and integration tests, making them less suitable for E2E UI
tests.
Although Selenium Grid is designed for executing Selenium tests,
we’ve noticed that it’s seldom employed in software projects. One
contributing factor is its significant divergence from CI servers,
making it not aligned well with the CI/CD Pipeline concept. So, what is
the solution for executing UI test suites then? We believe it is a form
of Continuous Testing server, which is the topic of the next chapter.

Footnotes

1

2

3

4

26. Continuous Testing

End-to-end (E2E)
test automation is only truly useful when we routinely execute
the whole suite frequently to obtain rapid feedback. Obviously, it is
not practical to execute the whole suite frequently in IDEs such as Visual
Studio Code and TestWise. Instead, we run a suite of E2E tests regularly
in a Continuous Testing server and make the test reports accessible by
all team members.
The term “Continuous Testing” (CT for short) comes from DevOps.
According to Wikipedia, Continuous Testing is “the process of executing
automated tests as part of the software delivery pipeline to obtain
immediate feedback on the business risks associated with a software
release candidate.” Our interpretation of CT: “Run automated end-to-end
(UI) as regression testing, frequently on new builds. If all tests pass,
the software is ready for production release. If there are test
failures, the team must act quickly on the feedback.”

This book contains more than 200 test recipes, essentially forming a
comprehensive test suite. In this chapter, we will demonstrate how we
frequently execute these tests. Figure [26-1](#395095_3_En_26_Chapter.xhtml#Fig1) depicts the
execution of all 214 recipe tests within a BuildWise CT Server.

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig1_HTML.jpg)

A screenshot displays a successful build hash 7193 for selenium
recipe C Sharp third, initiated on 2023 09 04\. It includes build steps,
test results for 214 tests, and execution details for specific test
cases.

Figure 26-1
BuildWise CT
Server result for all recipes in this book

With a click of a button (on BuildWise’s Web UI), we can get a test
report in about 7 minutes.

Note

BuildWise CT server is 100% open-source, developed in Ruby by Zhimin
Zhan. It won the Second Prize at 2018 International Ruby Award.

BuildWise works on all major platforms. While we predominantly used
macOS in earlier chapters, we will be demonstrating the setup process on
Windows for this exercise, as it is generally considered to be a more
demanding platform for server configurations. We recommend that you
follow the instructions provided in this chapter to set up one BuildWise
CT server on your computer.

CI vs. CT

Undoubtedly, some
readers may be curious about the distinctions between Continuous Testing (CT)
and Continuous
Integration/Continuous Delivery (CI/CD). The in-depth exploration
of this topic goes beyond the scope of this book. Refer to *Practical
Continuous Testing* by Zhimin Zhan for a comprehensive
understanding. However, in this section, we provide a brief comparison.
See Figure [26-2](#395095_3_En_26_Chapter.xhtml#Fig2).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig2_HTML.jpg)

A table demonstrates a comparison between C I and C T. C I done by
developers who execute short-duration white-box tests on C I servers
like Jenkins. Continuous testing targets the whole team and performs
longer black-box tests on dedicated C T servers build-wise.

Figure 26-2
Comparison table between Continuous Integration and Continuous
Testing

Figure [26-3](#395095_3_En_26_Chapter.xhtml#Fig3) shows our
preferred way to engage both CI and CT, with different focuses, within
one team.

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig3_HTML.jpg)

A flow diagram illustrates the flow of C I and C T. It starts with
developers checking in code and unit tests to git. Jenkins on the C I
server triggers the process, followed by BuildWise on the C T server
initiating end-to-end and U I tests. Unit tests and integration tests
run, involving the whole team.

Figure 26-3
Diagram illustrating differences between CI and CT processes
within a team. Software Development Engineers (SDEs) interact with the
CI server, whereas Software Engineers in Test (SETs) run UI tests in the
CT server for the whole team to view and access

Preparation
Essentially, when it comes to testing, a CI or CT server initiates a
process by running automated tests from the command
line and subsequently displays the test results in its user interface.
Therefore, your initial focus will be on understanding how to execute
tests from the command line.

Source Control Test Scripts in Git
Similar to how programmers store their code, automated test scripts
also need to be managed in a version control system, such as Git. If you
are not familiar with Git (for version control), you should become so;
in fact, it is a must for CT. There are plenty of Git tutorials
available online. We suggest using Git from the command line. Refer to
the “10-Minute Guide to Git Version Control for Testers^([^(37)](#fn37)) ” for a quick
introduction.

**Get sample Selenium WebDriver test scripts and run them.
See** **Figure** [**26-4**](#395095_3_En_26_Chapter.xhtml#Fig4)**.**

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig4_HTML.png)

A command changes the directory to work using c d and clones the
contents of the GitHub repository U R L into a local folder named build
wise-samples.

Figure 26-4
Cloning a BuildWise sample test script repository from the command
line

```
> cd c:\work
> git clone https://github.com/testwisely/buildwise-samples.git
```

The checked-out directory is `C:\work\buildwise-samples`.
This folder contains a set of test projects for different frameworks;
`e2e-vstest-selenium`
is the one for Selenium C#. We will refer to `C:\work\buildwise-samples\e2e-vstest-selenium`
as `%TEST_PROJECT`.

Compile Test Scripts

Start a command window and run the following
command to get to the test project folder, which contains the `xxx.csproj` file:

```
> cd %TEST_PROJECT%
```

Compile the test scripts. We have a habit of cleaning first.

```
> dotnet clean
> dotet build
```

If successful, this will generate a `%PROJECT_NAME%.dll`
file under `bin\Debug\net7.0`.

Execute a Test Script from the Command Line

Run one test script with the test class name.

```
> cd %TEST_PROJECT%
> dotnet test bin\Debug\net7.0\e2e-vstest-selenium.dll --filter e2e_vstest_selenium.LoginTest
```

You will see test execution in a new Chrome browser window (*if not,
make sure chromedriver is installed properly*). Here is a sample
output:

```
Determining projects to restore...
All projects are up-to-date for restore.
e2e-vstest-selenium -> ...\bin\Debug\net7.0\e2e-vstest-selenium.dll
Test run for .../bin/Debug/net7.0/e2e-vstest-selenium.dll (.NETCoreApp,Version=v7.0)
Microsoft (R) Test Execution Command Line Tool Version 17.5.0 (x64)
Copyright (c) Microsoft Corporation.  All rights reserved.
Starting test execution, please wait...
A total of 1 test files matched the specified pattern.
Passed!  - Failed:     0, Passed:     2, Skipped:     0, Total:     2, Duration: 8 s
- e2e-vstest-selenium.dll (net7.0)
```

You can also run from any folder if provided with an absolute path.

```
> dotnet test %MY_TEST_PROJECT%\bin\Debug\net7.0\SeleniumRecipesCSharp.dll --filter e2e_vstest_selenium.FlightTest
```

Note

You may also execute C# tests using the `vstest.console`
command.
`vstest.console SeleniumRecipes.dll /Tests:TestSendSpecialKeys,TestModalDialog`
For more `VSTest.Console`
options, visit Microsoft’s documentation.^([^(38)](#fn38))

Execute a Test Script with JUnit XML

Most (if not all) CI/CT servers analyze test results in the
JUnit Report XML format.

```
> dotnet test bin\Debug\net7.0\e2e-vstest-selenium.dll --filter e2e_vstest_selenium.LoginTest --logger "junit;LogFilePath=./TestResults.xml"
```

You will find a `TestResults.xml` file
generated, with content like this:

Set Up BuildWise Server

The detailed instructions can be found on Courtney Zhan’s Medium blog,
in the “Set up BuildWise CT Server Step by Step” article^([^(39)](#fn39)). Here, we will be brief.

1.  **Install Ruby.**

    It is quite easy to install Ruby on macOS and Linux using a package
    manager such as `brew` on macOS and
    `apt-get` on
    Linux.

    For the Windows platform, use RubyInstaller for Windows. We suggest
    Ruby + DevKit 3.2.2–1 (x64). Follow the on-screen instructions.

2.  **Download BuildWise Server and unzip it.**

    Visit [`https://agileway.com.au/buildwise`](https://agileway.com.au/buildwise)
    and download the server package (*a zip file*).

    Copy it to a folder, such as `c:\agileway`,
    right-click, and unzip it there. In this case, a BuildWise server was
    installed under `c:\agileway\buildwise-2.3.5`.

3.  **Start up the BuildWise server.**

    Install the libraries (called gems in Ruby) required for the BuildWise
    server.

    ```
    > cd C:\agileway\buildwise-2.3.5
    > bundle
    ```

This will take a few minutes. Once it is done, run `bundle-startup-demo.bat`
(in the command window) to start the server.

```
> cd C:\agileway\buildwise-2.3.5
> bundle-startup-demo.bat
```

For the first time, you will see a fairly large chunk of text passing by
(Figure [26-5](#395095_3_En_26_Chapter.xhtml#Fig5)). That’s for
setting up the database (one time).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig5_HTML.jpg)

A command bundle-startup-demo dot bat in the directory C agile way
buildwise-2 dot 3 dot 5 initiates a process. The following lines depict
a database migration, creating a table named build queues with an i d
column.

Figure 26-5
BuildWise starting up for the first time after running
bundle-startup-demo.bat

When you see the text shown in Figure [26-6](#395095_3_En_26_Chapter.xhtml#Fig6), the server is
up and running.

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig6_HTML.jpg)

An information message INFO server a b c d e 12345 is starting,
listening on h t t p 0 0 0 0 3618 use control-C to stop signifies that
server.

Figure 26-6
The BuildWise server has started up and is ready to use

Open `http://localhost:3618`
in your browser. See Figure [26-7](#395095_3_En_26_Chapter.xhtml#Fig7).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig7_HTML.jpg)

A window screen prompts users to access BuildWise via localhost at
port 3618\. It requests sign-in credentials, suggesting default login as
admin with the password buildwise.

Figure 26-7
BuildWise’s homepage

Log in as the default user ( `admin / buildwise`
).

Set Up a Build Project

BuildWise uses the concept of a project to confine the
settings and build activities on how you execute tests. Click the
“Create a New Project” button. Fill in the settings as shown in Figure
[26-8](#395095_3_En_26_Chapter.xhtml#Fig8). Avoid using
special characters in your project name/identifier (i.e. use Sharp
instead of #).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig8_HTML.jpg)

In BuildWise, the user is creating a new project for selenium C Sharp
agile travel. Options include loading from a working folder or manual
specification. Details like project name, identifier, and testing
configuration are provided.

Figure 26-8
BuildWise’s New Project page, with the settings for a C# project

The important one is the working folder. Use the one (on your local
disk) that you just checked out from the parent Git repository.
You can ignore the “Test framework” dropdown for now. Click the
Create button.

Go to the project settings (by clicking the project name on the home
page). Add a new step and name it `Compile` with the text
`-f e2e-vstest-selenium/Rakefile build`. See Figure [26-9](#395095_3_En_26_Chapter.xhtml#Fig9).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig9_HTML.jpg)

A screenshot depicts the build steps in build wise. It allows adding
new steps, such as build prepare, compile, U I test, and specifying
commands or scripts for execution.

Figure 26-9
Adding a compilation step in BuildWise’s build steps

Then in the drop-down under Build Steps, select **VSTest
(C#)**. Then, save the project settings.

Run a Suite of C# tests in BuildWise

Click the Build Now button to start a run in BuildWise. You will see
several black windows pop up and go, which are the processes started by
BuildWise to perform the following build steps:

1.  Get the latest test scripts from the parent Git repository.

2.  Compile the test scripts.

3.  Execute each Selenium C# test script.

After seeing the test execution (in the Chrome browser) complete, you
will get a test report like the one shown in Figure [26-10](#395095_3_En_26_Chapter.xhtml#Fig10).

![](images/395095_3_En_26_Chapter/395095_3_En_26_Fig10_HTML.jpg)

A build-wise screenshot depicts a successful build hash 7 for a
selenium C Sharp agile travel project. A build includes two test
scripts, a flight test, and a login test, with details on test cases,
execution times, and outcomes.

Figure 26-10
A BuildWise successful test execution report

What’s the Magic?
BuildWise embraces an open design. The user has maximum control via
changing the Rakefile, the standard build file for Ruby. For more
information on Continuous Testing, check out Zhimin Zhan’s book
*Practical Continuous Testing*^([^(40)](#fn40)).

Footnotes

1

2

3

4

27. Case Studies

You have seen over 200 recipes for individual web testing operations
throughout this book so far. In this chapter, we will showcase a
selection of complete test scenarios from my blog that apply the
techniques you’ve acquired.

Verify Chart Generation
**Test Case: Verify a chart is generated successfully on a web
page**
Charting is a common feature in modern web applications. Charting
packages like HighCharts typically generate charts in the SVG (Scalable
Vector Graphics) format. While we can visually confirm a generated chart
manually, how can we accomplish this task in an automated test
script?

Test Design

1.  Verify the chart is present by checking the `svg` tag.

2.  Save the chart to a file.

3.  Verify the image file (in an automated test script).

4.  Visually inspect the image file on the CT server.

Test Steps

1.  **Verify the chart exists****.**

    To confirm the chart’s presence, you must ascertain whether the
    designated `div`
    tag actually contains the chart. In HighCharts, you must create a `div` and give it an
    ID, and then HighCharts will render the chart there.

    ```

    Here is a simple JavaScript example that typically generates a
    Highcharts chart in the #chart-container div:

    ```
    Highcharts.chart('chart-container', {
    chart: {
    type: 'area'
    },
    xAxis: {
    categories: ['Jan', 'Feb', 'Mar']
    },
    series: [{
    data: [29.9, 71.5, 106.4]
    }]
    });
    ```

    On loading the web page, you will notice that the chart is not there.
    This test script verifies this:

    ```
    driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/dynamic-chart.html");
    try {
    driver.FindElement(By.TagName("svg"));
    Assert.Fail("The SVG should not existed yet");
    } catch (OpenQA.Selenium.NoSuchElementException e) {
    Console.WriteLine("As expected");
    }
    ```

    After clicking the Generate button, the above JavaScript will render
    a SVG chart.

    View the page source now. You still won’t see the <svg> tag, but
    you can find it via inspection (right-click the page and select
    Inspect). The following test script verifies this:

    ```
    driver.FindElement(By.Id("gen-btn")).Click();
    System.Threading.Thread.Sleep(1000); // load JS
    WebElement svg_elem = (WebElement) driver.FindElement(By.TagName("svg"));
    ```

    ```

2.  **Save your chart as an image file.**

    This is the preparation step to verify the chart.

    ```
    Screenshot screenshot = svg_elem.GetScreenshot();
    var savedChartPath = @"C:\temp\chart.png"
    screenshot.SaveAsFile(savedChartPath, ScreenshotImageFormat.Png);
    Assert.IsTrue(File.Exists(savedChartPath));
    ```

    Please note that using the absolute path is not good, but it is OK for
    the initial attempt. A better way is to use a relative path to the test
    script.

    ```
    savedChartPath = Path.Combine(Environment.CurrentDirectory, "chart.png");
    ```

    Since C# is a compiled language, having a direct relative path with
    the test script file is not feasible. Instead, you can utilize the
    current directory from which the test execution is initiated, commonly
    in the form of `{PROJECT}/bin/Debug/net7.0`.

3.  **Verify the image file.**

    You saved the chart to a file named `svg.png`, but you
    can’t guarantee it is a valid image.

    The following test script tries to load the saved image file and
    verify it is a valid image. As you know (from the HTML), the chart
    height is 400 pixels. This is a sufficient criterion to check the saved
    image.

    **Note**`System.Drawing.Image`
    (adding `System.Drawing.Common`
    via NuGet) only works on the Windows platform, which is surprising.

    ```
    if (OperatingSystem.IsWindows()) {
    System.Drawing.Image img = System.Drawing.Image.FromFile(savedChartPath);
    Console.WriteLine("Width: " + img.Width + ", Height: " + img.Height);
    Assert.AreEqual(400, img.Height);
    }
    ```

4.  **View the image file on the CT server.**

    The automated test script is complete after Step 3\. You still can do
    better by making the saved image file available to all team members.
    This can be beneficial if you want other team members, such as Business
    Analysts, to verify the chart contents.

    How can you achieve this? Run the test script, along with others, in
    a BuildWise CT server.

In BuildWise, you may specify files or directories to archive under the
project settings. See Figure [27-1](#395095_3_En_27_Chapter.xhtml#Fig1).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig1_HTML.jpg)

An instruction specifies archiving the file or directory u i-tests t
m p chart dot p n g relative to the project's root directory. Multiple
files or directories can be listed and separated by a semicolon.

Figure 27-1
BuildWise’s setting to archive files

After the build is completed, you can click the "Build artifacts"
dropdown, and see the chart image link listed there. See Figure [27-2](#395095_3_En_27_Chapter.xhtml#Fig2).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig2_HTML.jpg)

A screenshot displays information about a process that started on
March 6, 2022, at 12:00\. It includes details such as a change log, build
artifacts with file sizes, and the duration of the process, which lasted
24 seconds.

Figure 27-2
Viewing the build artifacts in BuildWise inside the test results

Once you click it, you can view the chart, straight from the CT server,
in your browser! See Figure [27-3](#395095_3_En_27_Chapter.xhtml#Fig3).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig3_HTML.jpg)

A window screen features a chart named chart dot p n g with
dimensions 1184 by 400\. A chart displays a graphical representation with
a title, values, and series for each month from January to December. The
U R L indicates the location of the chart artifact.

Figure 27-3
Viewing specific build artifact (chart.png) directly in BuildWise

Test Script

```
// savedChartFilePath is defined in [ClassInitialize]
[TestMethod]
public void TestSaveChart() {
driver.Navigate().GoToUrl(TestHelper.SiteUrl() + "/dynamic-chart.html");
try {
driver.FindElement(By.TagName("svg"));
Assert.Fail("The SVG should not existed yet");
} catch (OpenQA.Selenium.NoSuchElementException e) {
Console.WriteLine("As expected");
}
driver.FindElement(By.Id("gen-btn")).Click();
System.Threading.Thread.Sleep(1000); // load JS
WebElement svg_elem = (WebElement) driver.FindElement(By.TagName("svg"));
Screenshot screenshot = svg_elem.GetScreenshot();
screenshot.SaveAsFile(savedChartFilePath, ScreenshotImageFormat.Png);
Assert.IsTrue(File.Exists(savedChartFilePath));
// Add nuget System.Drawing.Common,which only supported on Windows
if (OperatingSystem.IsWindows()) {
System.Drawing.Image img = System.Drawing.Image.FromFile(savedChartFilePath);
Console.WriteLine("Width: " + img.Width + ", Height: " + img.Height);
Assert.AreEqual(400, img.Height);
}
}
```

Drawing on a Canvas

You can use Selenium WebDriver’s Advanced User Interactions API to
simulate mouse events to draw on a canvas within a web page. We will
show how to draw markers on a body chart (background image) in the WhenWise app, with the
following operations:

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig4_HTML.jpg)

A screenshot depicts service charts related to work order hash 1.
There is an option to enter drawing mode, a wrong symbol on the left
cartoon. and a statement selenium web driver is the best is present on
the right cartoon character.

Figure 27-4
The expected output in this case study is a canvas with shapes and
text added

*   Draw a circle and move it to the neck position of the
    back.

*   Draw a cross.

*   Add a piece of text to the canvas. See Figure [27-4](#395095_3_En_27_Chapter.xhtml#Fig4).

The sample web site is [`https://whenwise.agileway.net`](https://whenwise.agileway.net),
a sandbox (non-production) server of a comprehensive service booking
app.

Test Steps

1.  Find the canvas.

2.  Use the canvas as the anchor point

3.  Write Selenium’s Advanced User Interactions API statements.

Log In and Get to the Canvas Page

This test script logs into the WhenWise sandbox server:

```
driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
driver.Navigate().GoToUrl("https://whenwise.agileway.net/reset");
driver.FindElement(By.Id("email")).SendKeys("physio@biz.com");
driver.FindElement(By.Id("password")).SendKeys("test01");
driver.FindElement(By.Id("login-btn")).Click();
driver.Navigate().GoToUrl("https://whenwise.agileway.net/work_orders/1");
```

These Selenium statements are straightforward. Astute readers might
notice “/reset” and “/work_orders/1”. Yes, the test data is seeded in
WhenWise. Data seeding is an important but often neglected practice in
test automation. This is outside the topic of this book. All you need to
know is that the WhenWise sandbox server provides a data reset feature
to get to specific test scenarios quicker.

Set a Fixed Canvas and Choose an Anchor Point

Just like any task involves drawing, maintaining a consistent canvas
size is essential. You accomplish this by configuring the browser window
to a specific dimension.

```
driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
```

With pixel drawing, you need a starting point, known as an anchor point.

```
var elem = driver.FindElement(By.TagName("canvas"));
// then using elem.Location.X and elem.Location.Y
```

Any X,Y coordinates you use later are based on this anchor point.

Draw a Circle and Move It

Like many canvas implementations, there are external buttons to put
predefined shapes on the canvas. The following statement clicks a button
to add a circle shape, shown in Figure [27-5](#395095_3_En_27_Chapter.xhtml#Fig5).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig5_HTML.jpg)

A screenshot displays a cartoon character in both front and back
views, with a dark-colored circle drawn over the shoulder.

Figure 27-5
Illustration of how the circle is added to the canvas. First, it is
inserted and then it is dragged to the desired position

```
driver.FindElement(By.Id("drawing-circle")).Click();
```

The main task of this step is to move the circle shape to a specific
location, in this case, the position at the back of the neck.

```
Actions builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 40, elem.Location.Y + 40);
builder.ClickAndHold();
builder.MoveByOffset(450, 60);
builder.Release();
builder.Perform();
```

Draw a Cross (Hand-Drawing Mode)

Enter the drawing mode and then draw two lines.

```
driver.FindElement(By.Id("drawing-mode")).Click();
System.Threading.Thread.Sleep(500);
builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 50, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(50, 50);
builder.Release();
builder.MoveToLocation(elem.Location.X + 100, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(-50, +50);
builder.Release();
builder.Perform();
```

Add Text

Invoke this from external action buttons and then enter
the text in a modal dialog.

```
driver.FindElement(By.Id("drawing-text")).Click();
System.Threading.Thread.Sleep(500);
var elemTextBox = driver.FindElement(By.XPath("//div[@class='modal open']//input[@type='text' and contains(@id, 'modal-input-')]"));
elemTextBox.SendKeys("Selenium WebDriver is the best!");
driver.FindElement(By.XPath("//div[@class='modal open']/div[@class='modal-footer']/a[@data-name='confirm']")).Click();
```

Test Script

```
[TestMethod]
public void TestDrawCanvas() {
driver = new ChromeDriver();
driver.Manage().Window.Size = new System.Drawing.Size(1156, 764);
driver.Navigate().GoToUrl("https://whenwise.agileway.net/reset");
driver.FindElement(By.Id("email")).SendKeys("physio@biz.com");
driver.FindElement(By.Id("password")).SendKeys("test01");
driver.FindElement(By.Id("login-btn")).Click();
System.Threading.Thread.Sleep(500);
driver.Navigate().GoToUrl("https://whenwise.agileway.net/work_orders/1");
driver.FindElement(By.Id("work-charts")).Click();
System.Threading.Thread.Sleep(1000);
var elem = driver.FindElement(By.TagName("canvas"));
// add the a circle shape
driver.FindElement(By.Id("drawing-circle")).Click();
System.Threading.Thread.Sleep(1000);
// move it to the back neck position
Actions builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 40, elem.Location.Y + 40);
builder.ClickAndHold();
builder.MoveByOffset(450, 60);
builder.Release();
builder.Perform();
// draw X
driver.FindElement(By.Id("drawing-mode")).Click();
System.Threading.Thread.Sleep(500);
builder = new Actions(driver);
builder.MoveToLocation(elem.Location.X + 50, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(50, 50);
builder.Release();
builder.MoveToLocation(elem.Location.X + 100, elem.Location.Y + 50);
builder.ClickAndHold();
builder.MoveByOffset(-50, +50);
builder.Release();
builder.Perform();
// add Text
driver.FindElement(By.Id("drawing-text")).Click();
System.Threading.Thread.Sleep(500);
var elemTextBox = driver.FindElement(By.XPath("//div[@class='modal open']//input[@type='text' and contains(@id, 'modal-input-')]"));
elemTextBox.SendKeys("Selenium WebDriver is the best!");
driver.FindElement(By.XPath("//div[@class='modal open']/div[@class='modal-footer']/a[@data-name='confirm']")).Click();
}
```

Automated Testing Elements on a Lazy Load Page
Some modern websites now use lazy loading (also known as progressive
loading).
Instead of loading everything on the page at once, the items load as you
scroll. This brings challenges to test automation because the element
you want to control may not be displayed yet. An example site is
Substack. If you scroll down on this site, you will notice the bottom of
this page reloads more articles.

Test Design

1.  Look for the element on the page.

2.  If the element is not there, scroll down the page.

3.  Repeat steps 1–2.

Test Steps

1.  **Look for the element on the page.**

    If the following test steps pass, the article with the title containing
    “Micro-ISV 01” is displayed on the page.

    ```
    driver.Navigate().GoToUrl("https://agileway.substack.com/archive");
    driver.FindElement(By.PartialLinkText("Micro-ISV 01"));
    ```

    So why is there no `Click()` after the
    `FindElement`?
    This is because we want to remain on the page. Effectively, this `FindElement` statement is a checking
    operation.

    ```
    driver.FindElement(By.LinkText("Fake End-to-End Test Automation Clarified")).Click();
    ```

    The above test step would fail with the following error message because
    this past article is not shown yet:

    ```
    OpenQA.Selenium.NoSuchElementException: no such element: Unable to locate element: {"method":"link text","selector":"Fake End-to-End Test Automation Clarified"}
    ```

2.  **Scroll down if the element is not there.**

    Because the element is not there yet, keep scrolling down the page until
    it is shown. The easiest way to do this is to send the Page Down key to
    the browser.

    ```
    driver.FindElement(By.TagName("body")).SendKeys(Keys.PageDown);
    ```

    Since you are uncertain about the number of times you need to scroll
    down, you will initially set a relatively high value, such as 100\. Do
    set a condition to exit if the desired element is found.

    ```
    for (int i = 1; i <= 100; i++) {
    Console.WriteLine("Scroll: " + i);
    driver.FindElement(By.TagName("body")).SendKeys(Keys.PageDown);
    System.Threading.Thread.Sleep(1000);
    try {
    driver.FindElement(By.PartialLinkText("Page Object Model is universally applicable"));
    // quit the loop if found
    break;
    } catch (OpenQA.Selenium.NoSuchElementException e) {
    // not found, continue
    }
    ```

```
}
```

This code block will

*   Start a loop for up to 100 times.

*   Send the Page Down key to the browser.

*   Wait one second for loading.

*   Try to click a specific article.

*   If it can find the article, quit the loop (break).

*   If it can’t find the article, continue the loop.

After the loop completes, click the article link and assert that you get
to the article’s page.

```
driver.FindElement(By.PartialLinkText("Page Object Model is universally applicable")).Click();
Assert.IsTrue(driver.FindElement(By.TagName("body")).Text.Contains("a well-known test design pattern in test automation"));
```

Generate a User Guide with an Automation Script
**Automation Case: Generate a user guide for WhenWise sign-up
page.**
While Selenium WebDriver is mainly used for web test automation,
don’t forget that Selenium is an automation framework, so it can be used
for other automation tasks, not just testing. In this case study, we
will show a cool (though not practical) way to generate a user
guide.

Test Design

1.  Take a screenshot of the sign-up page.

2.  For each step, drive the app and save a screenshot of a specific web
    control.

    *Repeat all steps*.

3.  Construct a markdown document with links to images.

    *Markdown is a concise and read-friendly web page format that can
    be used to generate HTML (GitHub uses Markdown).*

    *For each step, add step description and the image (if applicable)
    in a list*. *When done, save the list into a Markdown
    file.*

4.  Convert the markdown file to HTML, if necessary.

    *One way is to invoke a md2html utility to accomplish
    this.*

Test Steps

1.  **Save the screenshot of a whole web page.**

    ```
    driver.Navigate().GoToUrl("https://whenwise.com/become-partner");
    Screenshot ss = ((ITakesScreenshot)driver).GetScreenshot();
    var imageFilePath = TestHelper.TempDir() +  "step_1.png";
    ss.SaveAsFile(imageFilePath, ScreenshotImageFormat.Png);
    ```

2.  **Drive a web control and save the screenshot of a specific web
    control****.**

    ```
    driver.FindElement(By.Id("biz_name")).SendKeys("Wise Business");
    var dropdown_xpath = "//select[@name='biz[business_type]']/../..";
    driver.FindElement(By.XPath(dropdown_xpath)).Click();
    System.Threading.Thread.Sleep(250);
    WebElement elemBizTypeList = (WebElement) driver.FindElement(By.XPath(dropdown_xpath + "/ul"));
    ss = elemBizTypeList.GetScreenshot();
    ss.SaveAsFile(TestHelper.TempDir() + "step_2.png", ScreenshotImageFormat.Png);
    {lang:"java"}
    ```

    Repeat other steps.

3.  **Construct a markdown document with links to images.**

    ```
    List guideList = new List();
    guideList.Add("## Guide: Business Sign up");
    guideList.Add("1\. **Open the sign up page**");
    guideList.Add("    ");
    guideList.Add("2\. **Enter your business name**");
    guideList.Add("3\. **Select business type**");
    guideList.Add("   ![](step_2.png)");
    guideList.Add("4\. **Click the 'SIGN UP' button**");
    guideList.Add("   ![](step_3.png)");
    string guide_markdown = String.Join("\r\n\r\n", guideList);
    var guide_md_path = TestHelper.TempDir() + "guide.md";
    using (StreamWriter outputFile = new StreamWriter(guide_md_path))
    {
    outputFile.WriteLine(guide_markdown);
    }
    ```

4.  **Convert a Markdown document to HTML.**

    Invoke an external program using `Process`.

    ```
    // execute "md2html" script (a part of md2html gem)
    string md2html_cmd = guide_md_path;
    ProcessStartInfo startInfo = new ProcessStartInfo()
    {
    FileName = "/Users/ME/.rbenv/shims/md2html",
    Arguments = guide_md_path,
    WorkingDirectory = TestHelper.TempDir()
    };
    Process proc = new Process()
    {
    StartInfo = startInfo,
    };
    proc.Start();
    ```

Generated Files

See Figure [27-6](#395095_3_En_27_Chapter.xhtml#Fig6).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig6_HTML.jpg)

A screen depicts a file directory with images and documentation for a
user guide. File details include modification date, size, and file
type.

Figure 27-6
The generated files in this case study, including the steps, a
markdown version of the guide, and a final HTML version of the guide

What Does It Look Like?

Figure [27-7](#395095_3_En_27_Chapter.xhtml#Fig7) is raw HTML.
By applying stylesheets (extending this script), it can look very
professional like this one^([^(41)](#fn41)).

![](images/395095_3_En_27_Chapter/395095_3_En_27_Fig7_HTML.jpg)

A screenshot illustrates a business sign-up guide. Steps include
opening the sign-up page, selecting a business type in this case, physio
or yoga, entering the business name, and clicking the SIGNUP button.

Figure 27-7
Screenshot of the final rendered HTML user guide

Summary
We’ve done this exercise in the Ruby language previously. Compared to
C#, Ruby is far more powerful and easier to do text manipulation.

Broken Link Checker
**Automation Case: Check a website for broken
links**

Test Design

1.  Create a To-Check-URL List (in a C# List data structure), starting
    with a site’s home URL.

2.  Retrieve one URL from the To-Check-URL List.

3.  Check whether the URL is broken.

4.  If valid, visit the URL using Selenium WebDriver.

5.  Get a list of hyperlinks from the page and add valid ones into the
    To-Check-URL List unless they are already there.

6.  Repeat from Step 2 until all URLs in the To-Check-URL List are
    checked. Print out broken links.

Test Steps

1.  **Create a To-Check-URL List (in the C# List data structure),
    starting with the site's home URL.**

    ```
    static String site_host = "https://whenwise.agileway.net";
    List urls = new List();
    urls.Add(site_host);
    List brokenLinks = new List();
    int pointer = 0;
    ```

    `pointer` is
    used to keep track of which link in `urls` the program is
    currently looking
    at.

2.  **Retrieve one URL from the To-Check-URL List.**

    ```
    while(urls.Count > pointer) {
    var url = urls[pointer];
    pointer += 1;
    // statements in the loop (see below)
    }
    ```

3.  **Check whether the URL is broken.**

    As you know, “404 not found” is a typical broken link. 404 is a HTTP
    status code. There are others. 200 is valid.

    Selenium WebDriver is not built for checking HTTP status codes. You
    could use C#’s `HttpWebRequest` (in
    `System.Net`) to
    accomplish the task.

    Extract this logic into a separate C# function.

    ```
    public static bool IsBrokenLink(string url) {
    HttpWebRequest request = (HttpWebRequest) HttpWebRequest.Create(url);
    request.AllowAutoRedirect = true;
    try {
    HttpWebResponse response = (HttpWebResponse) request.GetResponse();
    if (response.StatusCode == HttpStatusCode.OK)  {
    response.Close();
    return false;
    } else {
    return true;
    }
    } catch { // if failed, treat it as broken
    return true;
    }
    }
    ```

4.  **If valid, visit the URL using Selenium WebDriver.**

    ```
    // in the loop
    var flagBroken = IsBrokenLink(url);
    pointer += 1;
    if (flagBroken) {
    brokenLinks.Add(url);
    continue;
    }
    driver.Navigate().GoToUrl(url);
    System.Threading.Thread.Sleep(2); // allow JS to load
    ```

5.  **Get a list of hyperlinks from the page and add valid ones to the
    To-Check-URL List unless they are already there.**

    ```
    ReadOnlyCollection linkElements = driver.FindElements(By.TagName("a"));
    Console.WriteLine("New Links count: " + linkElements.Count);
    foreach( IWebElement elem in linkElements ) {
    string new_url = elem.GetAttribute("href");
    if (new_url != null && new_url.Contains(site_host)) {
    if (!urls.Contains(new_url)) {
    Console.WriteLine("=> " + new_url);
    urls.Add(new_url);
    }
    }
    }
    ```

6.  **Repeat from Step 2 until all URLs in the To-Check-URL List are
    checked. Print out broken links.**

    ```
    Console.WriteLine("Total Page Count: " + urls.Count);
    Console.WriteLine("Total Broken Links: " + brokenLinks.Count);
    Console.WriteLine(string.Join(", ", brokenLinks));
    ```

Footnotes

1

Index

A

Advanced user interactions

click and hold

context click

double-click control

drag-and-drop

drag slider

keyboard

mouse

move mouse to control

send key sequences

AngularJS

Assertions

div text/HTML

element CSS style

element location/width

JS errors, on web page

label text

page source

page text

page title

span text

table cell

table row

tables

testing web applications

Asynchronous JavaScript and XML (AJAX)

duration of time, pause

fluent wait

JQuery

payment page

polling check function

reusable function, refactor

timeout period

websites

B

Broken link checker

Browser profile/capabilities

browser testing, Chrome

bypass authentication, Firefox AutoAuth plugin

file download, chrome

Firefox, file download

HTTP proxy server

manage cookies

modern websites

page load strategy

types/version

Buttons

click image

examples

form buttons by text, click

ID

name attribute

standard and submit

submit form

via JavaScript, clicking

web controls

C

Canvas, drawing

lazy loading, automated testing elements

test script

test steps

user guide with automation script

generated files

test design

test steps

WhenWise app

Chart generation, verify

test design

test script

test steps

CheckBox

chain FindElements, to find child elements

check by name

checked or not

iCheck

Id

uncheck

Chrome DevTools Protocol (CDP)

browser crash

functionalities

GEO location

import libraries

locale

network interception

network latency

security

send command

time zone

WebDriver BiDi

CKEditor

CodeMirror

Comma-separated values (CSV)

Continuous Integration/Continuous Delivery (CI/CD)

Continuous testing (CT)

BuildWise CT Server

*vs*. CI

git, source control test

BuildWise sample test script

command line, execute test script

compile test scripts

JUnit XML

IDEs

preparation

run suite C# tests

setup build project

setup BuildWise server

Cross-browser testing

Chrome

edge

Firefox

Internet Explorer

Safari

D

Data-driven testing

Debugging test scripts

browser open, test finishes

page source/element HTML, write

print text

taking screenshot

test execution

enable breakpoints

execute test case

pausing

step over button

Document Object Model (DOM)

driver.Url property

Drop-down list/combobox

E

Ember JS

End-to-end (E2E) tests

F

File upload

example

relative path

Focus() function

Frames

automated testing

FindElement

IFrame

testing

G

Gotchas

assert copied text browser, failed

clickable/visible, element

no execution, blank screen

test works

unexpected tag name input

H

HTML5

AngularJS web page

choosen

elements and interactive operations

email type field

ember JS

faking geolocation, JavaScript

multiple selection, choosen

OnChange event

onclick JavaScript event, invoke

save Canvas to PNG image

scroll botton of page

SVG chart to PNG image

time field

Hyperlinks

click CSS selector

click link by ID

click link by text

click link by XPath

data attributes, get link

definition

new browser window

Nth link with same label, click

verify link present or not

I

Integrated development environment (IDE)

Internet Explorer

J, K, L

Java Runtime (JRE)

M

MS VSTest

N

Navigation/Browser

browser window, move

browser windows/tabs

control via JavaScript

go to URL

maximize browser window

minimize window function

open browser, size

open/close browser tab, JavaScript

scroll wheel actions

visit page within site

web page URL

new Random()

NUnit

O

Optimization

assert text in page source

automated tests

cache unchanged data, variable

environment variables

getting text

if-else blocks, avoid program

large text into text box

multiple languages testing

multiple languages, testing web site

test scripts

P, Q

Popup dialogs

authentication dialogs

handler approach

JavaScript popups

alert API

handle Javascript

modal dialogs, Internet explorer

model style dialogs

proxy authentication dialog

timeout operation

Programming

CSV, data-driven tests

data-driven test, excel

dynamic data, extract group

extract dynamic text, Regex

extract dynamic visible data rows

identify element IDs

read external file

send keys

set of data

test statement error, ignorable

throw exceptions, to fail tests

unicode in test scripts

Progressive loading

R

Radio buttons

clear radio option selection

click Nth button, group

iCheck

iterate radio buttons

label

script asserts

selection

Remote Control (RC)

S

Safari

Scalable Vector Graphics (SVG)

Select list

assert selected selection

clear all selection

clear one selection

import Selenium.Support

label/value

multiple options

option by index

option by value

select option

select option by text

send keys

Selenium 4

basic authentication via register

Chrome testing

new browser window/tab

print to PDF

relative locators

checkbox

get elements, left checkbox

position of another element

table

test scripts

save element screenshot

shadow DOM

Selenium grid

execute tests, remote machine

execution

issues

run tests

server standard

setup

Selenium WebDriver

language bindings

NUnit

run recipe scripts

run tests

command line

find test case

individual test case

test script file

Visual Studio unit testing framework

VS code, setup development

C# and NuGet package extensions

created test project

IDE

install .NET SDK

MSTest framework

prerequisites

test project

.SendKeys() method

T, U

Test automation

Test data

C# programming

fixed size, generate test file

get data

number within range

random boolean value

random character

random string

collection

fixed length

retrieve data, database

timestamps, random boolean value

TextField/TextArea

assert value

clearing text field

focus control

hidden field

multi-line text areas

multiple text area

name attribute

password text fields

read-only/disabled text fields

TinyMCE

V

Visual Studio IDE/VS Code

breakpoint

debugging mode

step over button

Visual Studio, run test(s)

find test case

individual test case

test script file

test scripts

W

WebDriver BiDi

WebDriver led

Web elements, locators

relative

start browser

chain FindElement to find child elements

class attribute

CSS selector

disappears after inspect

ID, find element

inspect mode

link’s text

multiple elements

name attributes

partial link text

relative locators

tag names

XPath

What you see is what you get (WYSIWYG)

WhenWise

WYSIWYG HTML editors

CKEditor

CodeMirror

SummerNote

TinyMCE

X, Y, Z

XPath

Footnotes

1

2

3

4

5

6

7

8

```

```

```

```

```

```

```

```