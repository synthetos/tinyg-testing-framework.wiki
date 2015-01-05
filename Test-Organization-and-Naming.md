##General
* A *test* exercises a single function and returns pass or fail for that function. For example, read and validate the firmware build number. 

* The unit-under-test (UUT) is typically a TinyG board or simulation.

* Tests are organized in *suites*. Suites may run multiple tests to validate a single feature or multiple features with similar functionality. For example, a homing suite may run multiple happy-path and exception tests on that one feature. A configuration test may validate reading and writing a range of configuration values.

* Test setup (preconditions) and teardown (restore) can be defined at the suite level and at the individual test level. Test setup usually includes bringing up a serial link to the UUT or validating that it already has a functioning link, and loading configuration values and Gcode initial conditions to ensure that the test always starts from the same state.

* One cardinal rule in testing is that tests should not rely on the exit state of the previous test(s). This rule may be bent a bit within a suite, but should never be broken across suites.

* In general there is only one javascript file for each suite (although there may be children). Each javascript file has a companion JSON file that contains most of its parameters (although there may be children). This is an effort to make the test structure more declarative and less script-oriented. This provides more flexibility for users without javascript knowledge, and makes for easier test maintenance.

##Test Organization and Naming Conventions  
Test organization is enforced in part by naming, as the test runner (Grunt/Mocha) parses directory structures with wildcards. So the naming can affect the order in which the test suites execute. While this should not affect state, it does have an impact on where tests can bail, and thus affects overall test times.