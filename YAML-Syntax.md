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

Examples:  TODO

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
