##General
* A **test** exercises a single function and returns pass or fail for that function. For example, read and validate the firmware build number, or run a straight feed and validate end position and velocity.

* The unit-under-test (**UUT**) is typically a TinyG board, a board driving a machine, or a simulation.

* Tests are located in a hierarchy under the tests/ directory. Each leaf directory should have a javascript file (.js) and one or more YAML test specification files (.yml). See the readme.md in each directory for details of running the tests and the YAML construction. There are really only a handful of test types that tend to be repeated across the directories. 

##Test Organization and Naming Conventions
* A test directory should deal with a related class of tests, e.g. arcs.
  - Within a directory there may be one or more test files (.yml files). Each file is typically a **test suite**
  - Within the test file (suite) there may be one or more **test sets** consisting of related thests that generally get run together. 
  - Each test set has one or more individual ** tests**. 

* Tests are organized in **test suites**. Suites may run multiple tests to validate a single feature or multiple features with similar functionality. For example, a homing suite may run multiple happy-path and exception tests on that one feature. A configuration test may validate reading and writing a range of configuration values. Test suites are usually a single javascript file and its accompanying YAML (.yml) file, but either may have children.


##Best Practices
We try to observe these:
* tests should not rely on the exit state of the previous test(s). This rule may be bent within a suite, but should never be broken across suites. One bend is that any given test should attempt to restore the UUT to its 'before' state so we can avoid time consuming total resets for each test.

* Test setup (preconditions, aka 'before') can be defined at the suite level and at the individual test level. Test setup usually includes bringing up a serial link to the UUT or validating that it already has a functioning link, and loading configuration values and Gcode initial conditions to ensure that the test always starts from the same state.

* Test cleanup (post processing, aka 'after') may be necessary in some cases to restore the UUT to a known state (see above).

* In general there is only one javascript file for each suite (although there may be children). Each javascript file has a companion JSON file that contains most of its parameters (although there may be children). This is an effort to make the test structure more declarative and less script-oriented. This provides more flexibility for users without javascript knowledge, and makes for easier test maintenance.

* Test organization is enforced in part by naming, as the test runner (Grunt/Mocha) reads and sorts test directories and the file within them. So the naming can affect the order in which the test suites execute. While this should not affect state, it does have an impact on where tests can bail, and thus affects overall test times.

* Tests are organized in levels:

  * L01 - Detached tests - tests designed to run on a board and require no physical devices such as motors, switches, LEDs, or other sensors or actuators. Many of these tests may also run in simulation.

  * L02 - Board tests - tests designed to run on a board with physical devices such as motors, switches, LEDs, or other sensors or actuators. Tests in this level may be further specified by what hardware is present.

  * L03 - Machine tests - tests designed to run on specific machine hardware. Tests in this level may be further specified by the machine type, specific machine or model, and the physical configuration of the machine.

* Directory organization is set up so that sorted wildcard searches will run the tests in the correct order. FOr example:
  * /tests
    * /L1-001-startup
      * /001-startup.js
      * /001-startup.yml
