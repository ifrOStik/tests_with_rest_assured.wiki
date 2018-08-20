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
* `mvn clean test` - this command will start all tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.NegativeCategory` - this command will start only Negative tests and skip failure tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.FullScopeCategory` - this command will start all tests and skip failure tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.OrderTestsCategory` - this command will start only tests for Order and skip failure tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.PetTestsCategory` - this command will start only tests for Pet and skip failure tests
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.PositiveCategory`- this command will start only Positive tests and skip failure tests 
* `mvn -T 4 clean test -Dgroups=io.swagger.petstore.category.UserTestsCategory` - this command will start only tests for User and skip failure tests

_After that you need to run allure_ :
1. When the tests are over, you have to see new folder
2. You need to copy path this folder
3. Input command and your folder's path
4. Allure report have to opened 