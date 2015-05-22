This page describes the YAML syntax used by the tester. This page documents conventions that are used across the various JavaScript files that make up the test framework.

Recognize that different tests may use, extend, or ignore the syntax described here - in any way that's useful for that test. Please refer to the individual readme.md files in the /tests directory for the definitive syntax for a given test suite. Most should refer back to here, though.

## Globals and Substitution

In the top-level of each test suite will be a `variables` key that should be a hash of strings or hashes, and hashes can be nested to arbitrary depth. (Arrays are not currently supported.)

You can then refer to the contents of one of those globals using the `$token` or `${token}` syntax. The `token` string will be split on `.` and used as the path into the `variables` hash. The result must be a number or a string.

For example, if the yaml contains:

```yaml
variables:
  timeout: 10
  status:
    OK: 1

test:
  # Other stuff...
  endCondition: { stat: $stat.OK }
  timeout: ${timeout}
```

The resulting javascript value for `test.timeout` will be `10`, since it looked in the `variables` hash for `timeout`, and got a return value of `10`.

Similarly, the resulting javascript value for `test.endCondition.stat` will be `1`, since it looked in the `variables` hash for `stat`, then inside that for `OK`, and got a return value of `1`.

## Including other files

If any object contains the key `include` followed by a file name, it will load the contents of the file referred to, and overwrite the contents of the object with the contents of the file. Other keys that are not in the file, but are in the object, will remain in the resulting object. (IOW, the file and the object with the `include` are merged.

As a special exception, if the top level of the referred-to file is an array, then the object will be *replaced* with the array from the file. There will *not* be a merge of the file contents and the included file. Further, if the container of the object with the `include` is an array, and the contents of the referred-to file is an array, then the the array *contents* will be spliced into the parent array in place of the object.

## Nested tests

If a test contains the key `test` that is an array of objects, then it will be treated as a "suite".

The top-level sute has two special keys:

* `precondition` - this is where the top-level `beforeEach`, `beforeAll`, `timeout`, etc keys that apply to all suites are found. This is different from other suites where these keys are found in the suite data itself. Otherwise all values are interpreted in the same manner.
* `variables` - this is the dictionary that will be used for all variable substitutions throughout the file and all included files. This happens when the data is loaded.

Suites can have the following tags:

* `beforeAll`, `beforeEach` - These are strings (possibly multi-line) that contains gcode that will be executed before all tests or before each test (respectively).
  * `beforeAll` will be considered "done" when there have been as many `{r: ...}` responses as lines in the `beforeAll` string. This will *ignore* the response code (in the footer) and status reports!
  * `beforeEach` will be considered "done" when an `{sr: {stat: 3}}` is recieved.
  * [ ] TODO - Provide an `endCondition` mechanism the `beforeAll` and `beforeEach`.
* `setValues`, `setValuesEach` - These arrays represent data to be converted to JSON and sent to the TinyG before all tests or before each test, respectively.
  * After each value is sent it will wait for *one* `{r: ... }` response. There will be no attempt to ensure that the response and the sent data match. The response code in the footer will be ignored.
  * For example, to configure the status reports, you can use:

    ```yaml
    #...
    setValues:
      - sr:
        posx: true
        posy: true
        stat: true
    ```
  * Care must be taken to *always* have at least `stat` in the status reports, and to not turn status reports off completely. If status reports are turned off, the `rc` key may be used in `endCondition` to terminate tests. Use with caution.

* `timeout` - This is the same as the `timeout` value of the contained tests, and will be used as the default for all nested tests. This is in (possibly fractional) seconds.
* `endCondition` - This hash provides key->value pairs to match the rolling status reports. **Any** key provided that matches that same key of any status report will consider *each contained test* as "done".
  * As a special exception, the key `rc` refers to the response code in the second position of the footer of a `{r: ...}` response. This will end the test on the *first* response that matches.
  * If no `endCondition` is specified, the `endCondition` of the parent suite (or parent of the parent, etc) will be used. If the parent suite didn't specify an `endCondition` then the default value will be used:

    ```yaml
    endCondition: { stat: 3 }
    ```
  * Each test can *override* (but not add to) the specified `endCondition`.

## Tests

Each test can contain the following keys:

* `name` - This is the name of the test to be reported if the test fails.
* `gcode` - This is the code the send to the TinyG for this test. It may be made into multiple lines using the `|` operator:

  ```yaml
  # Inside the test:
  - name: Example Test
    gcode: |
      ; This is interpreted as gcode, and must use gcode comment characters
      g0 x0 y0 ; go to x0 y0
      ; Care must be taked to indent all the gcode lines at the same or deeper level
      ; in order for the yaml parser to keep them in one block.
  ```
* `endCondition` - This will *override* (but not add to) the specified `endCondition` for this suite.
* `endState` - This hash is compared agains the rolling status reports once the `endCondition` has matched.
  * As a special exception, the key `rc` refers to the response code in the second position of the footer of the last `{r: ...}` response.
  * All other keys are compared against the same keys of a rolling recording of all `{sr: {...}}` status reports.
  * *All* provided keys must match values with the status report (or response code), or the test will fail.
  * Values of the `endCondition` are not used for `endState`, so if you need a vlaue to be both an `endCondition` and matched in the `endState`, you must specify it in both.
* `manualPrompt` - This will add a manual prompt after this test.
  * The test provided as the value will be displayed, followed by `(y/n/q)`. The user can then type `y` to pass the test, `n` to fail it,  or `q` to fail it and quit all further testing.
  * If the value `true` is passed, then the name of this test will be used as the prompt.
  * The manual test will be run regardless of whether the automatic test passed or not.
* `focus` - If `true`, then only this test (and all other tests that have `focus: true`) will be executed.
  * If not tests in the system have `focus` set to `true`, then all tests are run.
  * The value `false` can be used, or the `focus` key can be absent. Both yield the same results.



## OLDER STUFF

### YAML Syntax for JSON Get/Set Tests 
This is the yml for parameter getting and setting
See [TinyG parameters](https://github.com/synthetos/TinyG/wiki/TinyG-Configuration)

Required: 
- "parameters:" as an array OR "parameter:" as a string,
- "value" as the value to send

Optional:
- "description:" will output a line of descriptive text. Ex:
  - description: "firmware build - supposed to be read-only"

- "returns:" OR "exists:" OR "hasKeys:" OR "exactKeys:" (only one, or none). Cases:
 - returns: xyz    exact match for the floating point, integer or string returned
 - returns: null   exact match for null, but key must be present

 - exists: true    any non-null matches (passes test)
   exists: false   null or missing value matches

 - hasKeys: [x, y] array of key names that must exist but other keys may also exist

 - exactKeys: [x, y] array of key names that must match exactly; there must be exactly those keys in the response, no more, no less

- "status:" - matches return code 
  - status: 0       status = 0 means command returned OK (0=OK)
  - <omitted>       same as status: 0
  - status: nnn     integer match so non-zero status can be interpreted as success

    _status codes ref: http://github.com/synthetos/tinyg/TinyG-Status-Codes_