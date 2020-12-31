How to understand the following code:

`driver.manage().timeouts().implicitlyWait(2, TimeUnit.SECONDS);`

**RemoteWebdriver.Java**
=> this class belongs to the selenium-remote-driver:3.141.59

Here we have this block of codes:

public Options manage() {
    <br />return new RemoteWebDriverOptions();
   <br />}

What is the `Options`?
See the [Interface WebDriver.Options](https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/WebDriver.Options.html)