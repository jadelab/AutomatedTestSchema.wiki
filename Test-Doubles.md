## Overview
Test Doubles are objects that stand in for a real object in a test, similar to how a stunt double stands in for an actor in a movie. 

Test doubles include mocks, stubs and fakes, but essentially all have the goal of isolating the functionality for a given test. Where the object being tested has dependencies on other objects, we can substitute in Test doubles to minimise side effects and predefine their behaviour.  

Writing test doubles by hand can be a cumbersome task, and can also lead to a proliferation of classes which can clutter our schemas and later be a hindrance for refactoring. 

The mocking functionality in AutomatedTestSchema allows for test doubles to be created inline, which improves the readability and accuracy of the unit tests. Methods can be overridden to return predefined values, and also be checked they’ve actually been called.

## Implementation
The following example shows how to create a test double to alter a sendEmail function. In this case we really don't want anyone being sent an email when performing a unit test - particularly a customer - so we override the default behavior to instead do nothing. 
```
vars
	customer	: Customer;
	mocker		: ATMock;
	
begin
	create mocker transient;
	mocker.createClass(Customer);
	mocker.methodOverride(Customer::sendEmail).doNothing();
	
	customer := mocker.createTransient().Customer;
	customer.sendEmail();

```
