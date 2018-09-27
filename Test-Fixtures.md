## Overview
Test Fixtures are objects that have been created and put into a known state ahead of a test being run which is dependent on them.

Ideally fixture objects are simple enough that they can be created inline in the test, however not all tests are this simple, and there are cases where many tests need the same or similar sets of data. You can find that you need to spend more time setting up the fixtures that you do actually writing the test, and in these situations it is recommended that you create a bank of reusable components for building this data. 

When you build up your patterns for writing tests and fixtures, an approach where data is built and destroyed for each test is advisable, helping to minimise the side effects of one test affecting another. It may be possible to source your fixture data from a copy of your live database, however this can leave your tests brittle if that data is subject to change.

## Implementation & Example
(TODO..)