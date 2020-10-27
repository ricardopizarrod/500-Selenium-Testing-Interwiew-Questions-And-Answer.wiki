**_1. What is Selenium and what is composed of?_**
> Selenium is a suite of tools for automated web testing. It is composed of:
> * Selenium IDE(Integrated Development Environment): it is a tool for recording and playing back. It is a firefox plugin.
> * WebDriver and RC: It provide the APIs for a variety of languages like Java, .NET, PHP, etc. Whit most of the browsers Webdriver and RC works.
> * Grid: Whit the help of Grid you can distribute test on multiple machines so that can be run parallel which helps in cutting down the time required for running in browser test suite.

***

_**2. What is Selenium 2.0?**_
> Web Testing Tools Selenium RC and WebDriver are consolidated in single tool in Selenium 2.0

***

_**3. Mention what is Selenium 3.0?**_
> Selenium 3.0 is the latest version of Selenium. It has released 2 beta versions of selenium 3.0 with few of the below changes.

***

_**4. How will you find an element using Selenium?**_
>  In Selenium every object or control in a web page is referred as an elements, there are different ways to find an element in a web page are
> * ID
> * Name
> * Tag
> * Attribute
> * CSS
> * Linktext 
> * PartialLink Text
> * Xpath etc

***

_**5. List out the test types that are supported by Selenium?**_
* For web based application testing selenium can be used.The test types can be supported are
>* a) Functional
>* b) Regression 
* For post release validation with continuos integration automation tool could be used 
 >* a) Jenkins
 >* b) Hudson
 >* c) Quick Build
 >* d) CruiseCont

***

_**6. Explain what is assertion in Selenium and what are the types of assertion?**_
> Assertion is  used as a verification point. It verifies that the state of the application conforms to what is expected. The types of assertion are "assert","verify" and "waitFor".

***

_**7.Mention what is the use of X-path?**_
>  X-path is used to find the WebElement in web pages. It is also useful in identifying the dynamic elements.

***

_**8. Explain the difference between single and double in X-path?**_
* Single Slash ('/') 
> * Single slash (/) start selection from the document node
> * It allows you to create 'absolute' path expressions 
* Double Slash('//')
> * Double slash (//) start selection matching anywhere in the document
> * It enables to create 'relative' path expressions

***

_**9. List out the technical challenges with Selenium?**_ 
* Technical challenges with Selenium are
> * Selenium supports only web based applications
> * It does not support the Bitmap comparison 
> * For are reporting related capabilities have to depend on third party tools
> * No vendor support for tool compared to commercial tools like HP UFT
> * As there is no object repository concept in Selenium, maintainability of object becomes difficult.

***

_**10. What is the difference between type keys and type commands?**_
> `TypeKeys()` will trigger Javascript event in most of cases whereas `type()` wont't. `TypeKeys()` populates the value attribute using Javascript whereas `typekeys()` emulates like actual user typing.

***

_**11. What is the difference between `verify` and `assert` commands?**_
* > Verify: Verify command will check whether the element is on the page, of it is not then the test will carry on executing. In verification, all the commands are going to run guaranteed even if any of test fails.
* > Assert: Assert allows to check whether and element is on the page or not. The test will stop on the step failed, if the asserted element is not available. In other words, the test will terminated at the point where check fails.

***

_**12. What is JUnit Annotations and what are different types of annotations which are useful?**_
* In Java a special form of syntactic meta-data can be added to Java source code, this is know as annotations, variables, parameters, packages, method and classes are annotated some of the JUnit annotations which can be useful are:
> * `Test`
> * `Before`
> * `After`
> * `Ignore`
> * `BeforeClass`
> * `AfterClass`
> * `RunWith`