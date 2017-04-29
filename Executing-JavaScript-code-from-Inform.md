# Return values

Return value | I7 type | Example 
-------------|---------|--------
string       | text    | "Vorple" 
number       | number  | 42 
boolean      | truth state | true
array        | list    | [1,2,3] 
object       | object  | {"a": "b", "c": 2}
(empty)      | nothing | 
undefined    | nothing | undefined
null         | nothing | null
NaN          | NaN     | NaN
Infinity     | infinity | Infinity
-Infinity    | infinity | -Infinity
function     | function | function() { return true; }

If the return value is something else or malformed (e.g. a string without the leading quote) the type is "unknown".


# Numbers

The Inform 7 function that parses the value throws an error if the number is beyond Glulx range, greater than 2147483647 or less than -2147483647 (the real lower bound is –2147483648 but the parsing method needs the one extra number during the process.) If the number is expected to be outside these bounds and it's used only for printing, it's better to return the value as a string instead. 

The accurate integer range in JavaScript is between [-9007199254740991](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MIN_SAFE_INTEGER) and [9007199254740991](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER). Outside that range the result may lose accuracy.

Real numbers are not yet supported. If the return value is not a whole number, the Inform 7 function rounds it to the nearest integer (3.2 --> 3). Exact halves are rounded towards zero, i.e. 3.5 --> 4 but -3.5 --> -3.

The JavaScript values NaN, Infinity and -Infinity are returned as such. The Inform 7 function shows a runtime error if it finds them.

# Strings

Strings are returned inside double quotes.

Quotes (or any other characters) inside strings are not escaped. The string `'a "nice" day'` becomes `"a "nice" day"`. (The outer quotes only signify the data type, and because only one value can be returned at a time, escaping the inner quotes is not necessary for the parsing to be unambiguous.)


# Booleans

Boolean values `true` and `false` are passed as such. The Inform 7 function shows a runtime error if the values are anything else.


# Other values

Other return values aren't officially supported, but an author can write custom methods to parse them if they're needed. Otherwise they're useful mainly for debugging purposes.

**Objects** and **arrays** are passed through [`JSON.stringify()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify). The values the object or array holds are converted to standard JSON and don't follow the other formatting rules described here (e.g. `['a "nice" day']` becomes `["a \"nice\" day"]` whereas the same string by itself would become `"a "nice" day"`.)

While it would be possible to write a JSON parser in Inform 7, it's probably always easier to use other data types to pass the same data. `JSON.stringify()` may lose information, e.g. `JSON.stringify({ a: function() {}, b: undefined, c: NaN })` will return just `"{"c":null}"`.

Objects that have a [`.toJSON()` property](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify#toJSON()_behavior) may return any kind of format. Most notably [Date objects are converted to strings in ISO 8601 format](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toJSON), e.g. "2017-01-01T10:21:13.262Z".

**undefined**, **null**, **NaN**, **Infinity** and **-Infinity** are returned as such.

**Functions** return their [`.toString()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/toString) value.

**Sets** are first converted to arrays and then handled as such.

