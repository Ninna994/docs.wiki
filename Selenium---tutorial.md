# Installing Selenium

1. Install Java and validate that Java is installed by going to "C://ProgramFiles/Java"
   * Java 8+
   * setup Environment variables - JAVA_HOME (path to JRE)
   * 
1. Install IDE of choice (IJ or Eclipse)
1. Setup Maven project
1. Install dependencies [Maven repository](https://mvnrepository.com)
   * [Selenium](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java/4.1.2)
   * [TestNG](https://mvnrepository.com/artifact/org.testng/testng)
1. 

# General Terms

### Selenium
### Maven
### WebDriver
### 


# Drivers

1. Chrome driver
   * Download chromedriver for current version of Chrome
   * [Link for download](https://chromedriver.chromium.org/downloads)

   ```java
    System.setProperty("webdriver.chrome.driver", "C:\\Program Files\\Drivers\\chromedriver.exe");
    WebDriver driver = new ChromeDriver();
   ```
1. Firefox driver
   * Download geckodriver for current version of Firefox
   * [Link for download](https://github.com/mozilla/geckodriver/releases)

   ```java
        System.setProperty("webdriver.gecko.driver", "C:\\Program Files\\Drivers\\geckodriver.exe");
        Webdriver driver = new FirefoxDriver();
   ```
1. Edge driver 
   * Download msedgedriver for current version of Edge
   * [Link for download](https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/)
   ```java
        System.setProperty("webdriver.edge.driver", "C:\\Program Files\\Drivers\\msedgedriver.exe");
        WebDriver driver = new EdgeDriver();
   ```


# Webdriver methods

1. get()
1. getCurrentUrl()
1. close() and quit()
   * Close and quit are doing seeminglz the same thing but there are certain differences. 
   * close() method closes only the originally opened window by selenium
   * quit() method closes ALL opened windows that are created by Selenium

