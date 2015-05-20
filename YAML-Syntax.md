This page describes the YAML syntax used by the tester. This page documents conventions that are used across the various JavaScript files that make up the test framework.

Recognize that different tests may use, extend, or ignore the syntax described here - in any way that's useful for that test. Please refer to the individual readme.md files in the /tests directory for the definitive syntax for a given test suite. Most should refer back to here, though.

## Globals and Substitution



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
