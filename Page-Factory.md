https://stackoverflow.com/questions/39178115/what-is-the-use-of-elementlocatorfactory-and-fielddecorator-in-page-factory

https://www.alechenninger.com/2014/07/a-case-study-of-javas-dynamic-proxies_14.html

http://naveenautomationlabs.com/13-implementing-page-factory-in-appium-based-framework/


<p>This is a normal paragraph:</p>






public class LoginPage_PF extends Testengine {
	
	private AppiumDriver<?> driver;
	
	public LoginPage_PF(AppiumDriver<?> driver) {
		this.driver = driver;
		PageFactory.initElements(new AppiumFieldDecorator(driver), this);
	}	
}

it is very clear that we have a Constructor and using this keyword we are declaring the driver.

What is this line means?

<code>PageFactory.initElements(new AppiumFieldDecorator(driver), this);<code>


This is the point we initiated the **Page Factory**. Here **PageFactory** is a class which is having a static method:

> “public static <T> T initElements(WebDriver driver, Class<T> pageClassToProxy)” 

**this method is used to initiate the driver instance of a given class and will return an instantiated instance of the class with WebElement.**

**AppiumFieldDecorator() which is one of an overridden constructor of the class “AppiumFieldDecorator”. This constructor is used to decorate/initiate each mobile element directly as a “MobileElement” variable.**

In a combination of **PageFactory.initElements** and **AppiumFieldDecorator** we can initiate a variable/element with the help of @FindBy annotations.

Remember, one of the main advantages of using Page Factory is declaring locators/elements directly as a “MobileElement”. 

**To do so it is important to initiate the driver as soon as the class is invoked**. This is one of the main reasons why we are initiating a page factory in Constructor.

Quick Hint: “this” keyword is a reference variable that refers to the current object, so instead of using this keyword in the below line, we can directly mention the class name as well.

PageFactory.initElements(new AppiumFieldDecorator(driver), this);
 Or
 PageFactory.initElements(new AppiumFieldDecorator(driver), LoginPage_PF.class);