## It is tests for project http://petstore.swagger.io/#/

_What i used :_ 
* **RestAssured** - is a Java DSL for simplifying testing of REST based services built on top of HTTP Builder. It supports POST, GET, PUT, DELETE, OPTIONS, PATCH and HEAD requests and can be used to validate and verify the response of these requests.
* **RoboPojo Extension** - extension for generating objects from Json
* **AssertJ** - provides a rich set of assertions, truly helpful error messages, improves test code readability and is designed to be super easy to use within your favorite IDE.
* **Allure** - is a flexible lightweight multi-language test report tool that not only shows a very concise representation of what have been tested in a neat web report form, but allows everyone participating in the development process to extract maximum of useful information from everyday execution of tests.

_To run the tests and see the report you need to install :_
* **Java** 
* **Maven**
* **Allure** - https://docs.qameta.io/allure/latest/#_get_started

_After that you need to run tests_ : 
1. Open terminal
2. Open project directory
3. Input one of the following commands : 
* `mvn clean test` - this command will run all tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.NegativeCategory` - this command will run only Negative tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.FullScopeCategory` - this command will run all tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.OrderTestsCategory` - this command will run only tests for Order
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.PetTestsCategory` - this command will run only tests for Pet
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.PositiveCategory`- this command will run only Positive tests 
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.UserTestsCategory` - this command will run only tests for User

_After that you need to run allure_ :

**1. When the tests are over, you have to see new folder "allure-results"**

![Allure-results folder](https://user-images.githubusercontent.com/35941277/44354665-d4566100-a480-11e8-81ed-b763e931efbe.png)

**2. You need to copy path "allure-results" folder**

![](https://user-images.githubusercontent.com/35941277/44354802-2d25f980-a481-11e8-8270-c9a55a4fc05c.png)

3. **Input command `allure serve` if this command will not work please to try, Input command `allure serve /{your path}/allure-results/`**

![](https://user-images.githubusercontent.com/35941277/44354845-4a5ac800-a481-11e8-8090-f615920d17b2.png)

4. **Allure report have to opened**

![Allure report 1](https://user-images.githubusercontent.com/35941277/44354863-5777b700-a481-11e8-9822-ee5a452990ae.png)

![Allure report 2](https://user-images.githubusercontent.com/35941277/44354864-58a8e400-a481-11e8-8b5c-79d0621e5a57.png)