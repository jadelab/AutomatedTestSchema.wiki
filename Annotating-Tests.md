## Overview
By inserting labels into classes and methods we can then search for them so we only run specific tests at any given time.

Common reasons for annotations can include:
- the type of automated test: #UnitTest, #IntegrationTest, #SmokeTest, #RegressionTest, #PerformanceTest ...
- how quick our tests will execute: #SlowTest, #FastTest
- when the tests should run: #NightlyBuildTest
- the state of the test: #UnstableTest
- the project or area : #WebServiceTest, #ExternalInterfaceTest, #DataDependentTest

## Implementation
While any text can be a data annotation, it is advised that a special marker is used (such as '#') to differentiate the labels from other text and code. 

* Classes - Apply the annotation anywhere in the documentation text area. Note that applying the annotation to a parent class provides the same effect.

```
Class: AutomatedTestSchema_DemoTestDoubles::MissileTests (2355)
Superclass: JadeTestCase

Tests for the Missile class
#IntegrationTest
```

* Methods - Apply the annotation after the method signature but before any var or constant declarations on the unit test. This setting will override any provided at the class level.

```
shouldDeIceMissile() unitTest;

// #SlowTest
 
vars
```
### Unit Test Locator
To find Unit Tests that match the above annotations (or do not match) we can make use of the [Locator class](https://github.com/jadelab/AutomatedTestSchema/wiki/Test-Locator).



