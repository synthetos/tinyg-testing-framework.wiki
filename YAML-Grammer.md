This page describes the various YAML grammers used by the tester. We try to document these in a few key files such as:

- 001-Startup.yml

If the documentation on this page disagrees with that in the file(s) then the file is probably correct and this page should be updated. 

<pre>
###############################################################################
#### Parameter tests
###############################################################################
#
# See here for parameters: http://github.com/synthetos/tinyg/wiki/...
#
# Syntax:
#
# Required: 
#   "parameters:" as an array OR "parameter:" as a string,
#   "value" as the value to send
#
# Optional:
#   "description:" will output a line of descriptive text. Ex:
#     description: "firmware build - supposed to be read-only"
#
#   "returns:" OR "exists:" OR "hasKeys:" OR "exactKeys:" (only one, or none). Cases:
#     returns: xyz    exact match for the floating point, integer or string returned
#     returns: null   exact match for null, but key must be present
#     exists: 1       any non-null matches (passes test)
#     exists: 0       null or missing value matches
#
#     hasKeys: [x, y] array of key names that must exist but other keys may also exist
#
#     exactKeys: [x, y] array of key names that must match exactly; there must be
#                       exactly those keys in the response, no more, no less
#
#   "status:" - matches return code 
#     status: 0       status = 0 means comamnd returned OK (0=OK)
#     <omitted>       same as status: 0
#     status: nnn     integer match so non-zero status can be interpreted as success
#
#     status codes ref: http://github.com/synthetos/tinyg/TinyG-Status-Codes
</pre>