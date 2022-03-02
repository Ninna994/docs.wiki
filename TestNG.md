# TestNG

Control over all test cases - testing framework. One of the main building components. 

# Configuring TestNG

* [Link](https://testng.org/doc/index.html)
* [Installation process](https://www.toolsqa.com/testng/install-testng/)
* @Test annotation followed by methods is required in order to run TestNG tests without main class

# Configuring testng.xml

* Make testng.xml file in root folder
* Sample code to put inside
   ```xml
      <?xml version="1.0" encoding="UTF-8" ?>
         <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
         <suite name="Suite">
           <test name="Personal loan">
               <classes>
                 <class name="tests.Basics"/>
               </classes>
           </test>
        </suite>
   ```
* Run this file to run all tests needed
* General order of execution in TestNG is alphabetical - based on method names

* Exclude methods / Test cases from test
   ```xml
            <class name="tests.day3">
                <methods>
                    <exclude name="mobileLogin"/>
                </methods>
            </class>
   ```
* Include methods / Test cases from test
   ```xml
            <class name="tests.day3">
                <methods>
                    <include name="mobileLogin"/>
                </methods>
            </class>
   ```
* Regex for name validation
   ```xml
      <!-- Include all that start with mobile -->
       <include name="mobile.*"/> 
   ```
* Include all from package
   ```xml
       <test name="Personal loan">
        <package name="test"/>
    </test>
   ``` 
* Groups of test cases - tags are used to group cases and run them if needed together
   ```xml
      @Test(groups = {"Smoke"})
        <groups>
            <run>
                <include name="smoke"/>
            </run>
        </groups>
   ```
* Prioritize test case before other that is alphabetically after it. First method is dependant on second one - So second one has to be executed first
   ```xml
       @Test(dependsOnMethods = {"mobileThreeLogin", "secondMethod"})
   ```
* Disable and enable tests  - Skip tests because of bug for example
   ```xml
       @Test(enabled = false)
   ```
* If test case takes a long time to execute and fails other tests
   ```xml
      @Test(timeout= 4000)
   ```   

# Annotations

* **@BeforeTest** - test folder dependent - according to folders in xml file
* **@AfterTest**
* **@BeforeSuite** - suite dependent - according to xml
* **@AfterSuite**
* **@BeforeMethod** - method dependent - according to class file and methods
* **@AfterMethod**
* **@BeforeClass** - class dependent - according to class file
* **@AfterClass**

# Parameters

* URLs, tokens, access keys should not be hardcoded, they should be part of Test Suite
* If values are common through all test folders - parameters are placed after <suite> tag
* If values are specific to test folder - they are placed after <test> tag
   ```xml
       <parameter name="URL" value="https://google.com"/>
   ```
   ```java
          @Parameters({"URL", "APIKey/username"})
          @Test(groups = {"Smoke"})
          public void SecondTest(String urlname, String key) {
          // URL will be passed to String urlname
   ```
* Global variables - Data Providers
   * Data provider in test will run tests for desired amount of time
   ```java
      // code
    @Test(groups = {"Smoke"}, dataProvider = "getData")
    public void paramsTest(String username, String password) {
        System.out.println("username " + username);
        System.out.println("password " + password);
    }
      //@DataProvider

    @DataProvider
    public Object[][] getData(){
        // username and password
       // username and password - second
       // username and password - third
       // Object[how many combination][how many data]
       Object[][] data = new Object[3][2];

       data[0][0] = "firstUsername";
       data[0][1]= "firstPassword";

       data[1][0] = "secondUsername";
       data[1][1] = "secondPassword";

       data[2][0] = "thirdUsername";
       data[2][1] = "thirdPassword";

       return data;
    }
   ```

# Listeners
When case fails invokes particular command and logs results or prints Screenshot.
* Implementing ITestListener - interface is required
* ```java public class Listeners implements ITestListener { ```
* Right click on ITestListener -> Generate -> Override Methods -> Select Methods needed
   ```java
      @Override
    public void onTestFailure(ITestResult result) {
        ITestListener.super.onTestFailure(result);
        // screenshot code
        // response if API failed
        System.out.println("I failed executing" + result.getName());
    }

   ```
* All information about failed test is inside result object

# Parallel execution of tests
```xml <suite name="Suite Nina" parallel="tests" thread-count="2"> ```

# Adding reporting in IntelliJ
> You can add Listener like "EmailableReporter" or "FailedReporter" in the "Run Configurations", it will generate test-output directory in your workspace.



