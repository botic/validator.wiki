## Classes

<dl>
<dt><a href="#Validator">Validator</a></dt>
<dd></dd>
<dt><a href="#Validation">Validation</a></dt>
<dd><p>Instances of this class represent a single validation
and provide various methods for validating its value.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#middleware">middleware(next, app)</a> ⇒ <code>function</code></dt>
<dd><p>Middleware to validate requests.
Depending on the request method it automatically decides if it
uses <code>req.queryParams</code> (default) or <code>req.postParams</code> (only for POST and PUT).
The validator requires the <code>params</code> middleware to be configured.</p>
</dd>
</dl>

<a name="Validator"></a>

## Validator
**Kind**: global class  

* [Validator](#Validator)
    * [new Validator(objectToValidate)](#new_Validator_new)
    * [.validate(key, trim)](#Validator+validate) ⇒ [<code>Validation</code>](#Validation)
    * [.hasUnvalidatedProperties()](#Validator+hasUnvalidatedProperties) ⇒ <code>boolean</code>
    * [.validateAll(key, trim)](#Validator+validateAll) ⇒ [<code>Validation</code>](#Validation)
    * [.hasFailures(name)](#Validator+hasFailures) ⇒ <code>boolean</code>
    * [.getMessages(key)](#Validator+getMessages) ⇒ <code>Array</code> \| <code>Object</code>
    * [.getValue(key)](#Validator+getValue) ⇒
    * [.getValues()](#Validator+getValues) ⇒ <code>Object</code>

<a name="new_Validator_new"></a>

### new Validator(objectToValidate)
Creates a new Validator instance. Validator instances provide the functionality to
validate values and collect messages explaining eventually occurred failures.

**Returns**: [<code>Validator</code>](#Validator) - A newly created validator instance  

| Param | Type | Description |
| --- | --- | --- |
| objectToValidate | <code>Object</code> | the object to validate |

**Example**  
```js
let validator = new Validator({
  "email": "foo.bar@example.com"
});

// validate a value
validator.validate("email").
         isDefined("Email address is missing!").
         isEmail("Invalid email address provided");

// returns true if a validation failed
validator.hasFailures();

// returns an object with all failure messages
validator.getMessages();
```
<a name="Validator+validate"></a>

### validator.validate(key, trim) ⇒ [<code>Validation</code>](#Validation)
Main validation entry point. The result of this method contains
various validation functions that can be chained. Note that this
validation object stops validating at the first fail.

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: [<code>Validation</code>](#Validation) - A Validation instance  
**See**: #Validator.prototype.validateAll  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The property's key of the value |
| trim | <code>boolean</code> | Optional, trim the value if it's a string |

<a name="Validator+hasUnvalidatedProperties"></a>

### validator.hasUnvalidatedProperties() ⇒ <code>boolean</code>
Checks if all properties of the given object have been validated.

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: <code>boolean</code> - true, if all properties had a validation; false otherwise  
**Example**  
```js
let validator = new Validator({
  "email": "foo.bar@example.com",
  "additional_key": "value"
});

// validate a value
validator.validate("email").
         isDefined("Email address is missing!").
         isEmail("Invalid email address provided");

// returns false, since the email is valid
validator.hasFailures();

// but: returns true since additional_key has no validation
validator.hasUnvalidatedProperties();
```
<a name="Validator+validateAll"></a>

### validator.validateAll(key, trim) ⇒ [<code>Validation</code>](#Validation)
Main validation entry point. The result of this method contains
various validation functions that can be chained. Note that this
validation object does not stop at the first fail but continues
to validate all validation functions.

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: [<code>Validation</code>](#Validation) - A Validation instance  
**See**: #Validator.prototype.validate  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The property's key of the value |
| trim | <code>boolean</code> | Optional, trim the value if it's a string |

<a name="Validator+hasFailures"></a>

### validator.hasFailures(name) ⇒ <code>boolean</code>
Returns true if any of the validations of this validator failed

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: <code>boolean</code> - True if any (or the specified value) validation failed  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | optional name of a single value to check |

<a name="Validator+getMessages"></a>

### validator.getMessages(key) ⇒ <code>Array</code> \| <code>Object</code>
Returns either an array with the messages for a given key,
or an object with the validation names as keys and the
according message array as value.

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: <code>Array</code> \| <code>Object</code> - The messages  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | Optional key to limit the failure messages to a single validation |

<a name="Validator+getValue"></a>

### validator.getValue(key) ⇒
Returns the value for a validation.

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: The correspondending value for a validation  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | The key of the validation |

<a name="Validator+getValues"></a>

### validator.getValues() ⇒ <code>Object</code>
Returns the values of all validations

**Kind**: instance method of [<code>Validator</code>](#Validator)  
**Returns**: <code>Object</code> - An object containing all validation values  
<a name="Validation"></a>

## Validation
Instances of this class represent a single validation
and provide various methods for validating its value.

**Kind**: global class  

* [Validation](#Validation)
    * [new Validation(validation, stopOnFail)](#new_Validation_new)
    * [.hasLength(length, message)](#Validation+hasLength) ⇒ [<code>Validation</code>](#Validation)
    * [.hasLengthBetween(minLength, maxLength, message)](#Validation+hasLengthBetween) ⇒ [<code>Validation</code>](#Validation)
    * [.hasMaxLength(maxLength, message)](#Validation+hasMaxLength) ⇒ [<code>Validation</code>](#Validation)
    * [.hasMinLength(minLength, message)](#Validation+hasMinLength) ⇒ [<code>Validation</code>](#Validation)
    * [.hasValue(message)](#Validation+hasValue) ⇒ [<code>Validation</code>](#Validation)
    * [.isAlpha(message)](#Validation+isAlpha) ⇒ [<code>Validation</code>](#Validation)
    * [.isAlphanumeric(message)](#Validation+isAlphanumeric) ⇒ [<code>Validation</code>](#Validation)
    * [.isDateFormat(message)](#Validation+isDateFormat) ⇒ [<code>Validation</code>](#Validation)
    * [.isDefined(message)](#Validation+isDefined) ⇒ [<code>Validation</code>](#Validation)
    * [.isEmail(message)](#Validation+isEmail) ⇒ [<code>Validation</code>](#Validation)
    * [.isEqual(obj, message)](#Validation+isEqual) ⇒ [<code>Validation</code>](#Validation)
    * [.isFalse(message)](#Validation+isFalse) ⇒ [<code>Validation</code>](#Validation)
    * [.isFileName(message)](#Validation+isFileName) ⇒ [<code>Validation</code>](#Validation)
    * [.isFloat(message)](#Validation+isFloat) ⇒ [<code>Validation</code>](#Validation)
    * [.isGreaterThan(right, message)](#Validation+isGreaterThan) ⇒ [<code>Validation</code>](#Validation)
    * [.isHexColor(message)](#Validation+isHexColor) ⇒ [<code>Validation</code>](#Validation)
    * [.isInt(message)](#Validation+isInt) ⇒ [<code>Validation</code>](#Validation)
    * [.isLessThan(right, message)](#Validation+isLessThan) ⇒ [<code>Validation</code>](#Validation)
    * [.isNaN(message)](#Validation+isNaN) ⇒ [<code>Validation</code>](#Validation)
    * [.isNotNaN(message)](#Validation+isNotNaN) ⇒ [<code>Validation</code>](#Validation)
    * [.isNull(message)](#Validation+isNull) ⇒ [<code>Validation</code>](#Validation)
    * [.isNotNull(message)](#Validation+isNotNull) ⇒ [<code>Validation</code>](#Validation)
    * [.isNumeric(message)](#Validation+isNumeric) ⇒ [<code>Validation</code>](#Validation)
    * [.isNumber(message)](#Validation+isNumber) ⇒ [<code>Validation</code>](#Validation)
    * [.isStrictEqual(obj, message)](#Validation+isStrictEqual) ⇒ [<code>Validation</code>](#Validation)
    * [.isStrictNotNull(message)](#Validation+isStrictNotNull) ⇒ [<code>Validation</code>](#Validation)
    * [.isStrictNull(message)](#Validation+isStrictNull) ⇒ [<code>Validation</code>](#Validation)
    * [.isString(message)](#Validation+isString) ⇒ [<code>Validation</code>](#Validation)
    * [.isTrue(message)](#Validation+isTrue) ⇒ [<code>Validation</code>](#Validation)
    * [.isUrl(message)](#Validation+isUrl) ⇒ [<code>Validation</code>](#Validation)
    * [.matches(regex, message)](#Validation+matches) ⇒ [<code>Validation</code>](#Validation)
    * [.optional(defaultValue, strict)](#Validation+optional) ⇒ [<code>Validation</code>](#Validation)
    * [.passes(func, message)](#Validation+passes) ⇒ [<code>Validation</code>](#Validation)
    * [.toBoolean(strictTrue)](#Validation+toBoolean) ⇒ [<code>Validation</code>](#Validation)
    * [.toDate(format, locale, timezone, lenient)](#Validation+toDate) ⇒ [<code>Validation</code>](#Validation)
    * [.toFloat()](#Validation+toFloat) ⇒ [<code>Validation</code>](#Validation)
    * [.toInt()](#Validation+toInt) ⇒ [<code>Validation</code>](#Validation)
    * [.toValue(converter)](#Validation+toValue) ⇒ [<code>Validation</code>](#Validation)
    * [.getValue()](#Validation+getValue) ⇒

<a name="new_Validation_new"></a>

### new Validation(validation, stopOnFail)
**Returns**: [<code>Validation</code>](#Validation) - A newly created validation instance  

| Param | Type | Description |
| --- | --- | --- |
| validation | <code>Object</code> | An object containing the name of the property,        the value, a validity state and an array of messages. |
| stopOnFail | <code>boolean</code> | If false the all validation method calls in a chain will be executed (optional, defaults to true) |

<a name="Validation+hasLength"></a>

### validation.hasLength(length, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value has the given length.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| length | <code>Number</code> | The required length of value |
| message | <code>String</code> | The failure message |

<a name="Validation+hasLengthBetween"></a>

### validation.hasLengthBetween(minLength, maxLength, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value's length is between the minLength and maxLength.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| minLength | <code>Number</code> | The minimal length of value |
| maxLength | <code>Number</code> | The maximum length of value |
| message | <code>String</code> | The failure message |

<a name="Validation+hasMaxLength"></a>

### validation.hasMaxLength(maxLength, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value's length is not longer than maxLength.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| maxLength | <code>Number</code> | The maximum length of value |
| message | <code>String</code> | The failure message |

<a name="Validation+hasMinLength"></a>

### validation.hasMinLength(minLength, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value's length is not shorter than minLength.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| minLength | <code>Number</code> | The minimal length of value |
| message | <code>String</code> | The failure message |

<a name="Validation+hasValue"></a>

### validation.hasValue(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is not undefined, not null or the not empty string.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isAlpha"></a>

### validation.isAlpha(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is alphabetic.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isAlphanumeric"></a>

### validation.isAlphanumeric(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value contains only letters of the alphabet and numbers.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isDateFormat"></a>

### validation.isDateFormat(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid date format pattern.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isDefined"></a>

### validation.isDefined(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is not undefined.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isEmail"></a>

### validation.isEmail(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid email address.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isEqual"></a>

### validation.isEqual(obj, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is equal to the given object.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | The object to compare |
| message | <code>String</code> | The failure message |

<a name="Validation+isFalse"></a>

### validation.isFalse(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is false.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isFileName"></a>

### validation.isFileName(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value contains no characters
that are forbidden in file names.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isFloat"></a>

### validation.isFloat(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid floating point string literal or of type `Number` with a remainder.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isGreaterThan"></a>

### validation.isGreaterThan(right, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is greater than the given number: <code>value > right</code>

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| right | <code>Number</code> | The right number of the numeric comparison. |
| message | <code>String</code> | The failure message |

<a name="Validation+isHexColor"></a>

### validation.isHexColor(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid color value in hexadecimal format.
It may also contain # as first character.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isInt"></a>

### validation.isInt(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid integer string literal or `Number.isSafeInteger(value)` returns true.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isLessThan"></a>

### validation.isLessThan(right, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is less than the given number: <code>value < right</code>

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| right | <code>Number</code> | The right number of the numeric comparison. |
| message | <code>String</code> | The failure message |

<a name="Validation+isNaN"></a>

### validation.isNaN(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is NaN.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isNotNaN"></a>

### validation.isNotNaN(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is not NaN.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isNull"></a>

### validation.isNull(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is null.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isNotNull"></a>

### validation.isNotNull(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is not null.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isNumeric"></a>

### validation.isNumeric(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value contains only the characters [0-9] or is of type number.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isNumber"></a>

### validation.isNumber(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid floating point or integer string literal.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isStrictEqual"></a>

### validation.isStrictEqual(obj, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is strict equal to the given object.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | The object to compare |
| message | <code>String</code> | The failure message |

<a name="Validation+isStrictNotNull"></a>

### validation.isStrictNotNull(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is strict not null.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isStrictNull"></a>

### validation.isStrictNull(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is strict null.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isString"></a>

### validation.isString(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a string.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isTrue"></a>

### validation.isTrue(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is true.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+isUrl"></a>

### validation.isUrl(message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value is a valid URL.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>String</code> | The failure message |

<a name="Validation+matches"></a>

### validation.matches(regex, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the value matched the given regular expression.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| regex | <code>RegExp</code> | The regular expression to match |
| message | <code>String</code> | The failure message |

<a name="Validation+optional"></a>

### validation.optional(defaultValue, strict) ⇒ [<code>Validation</code>](#Validation)
Marks the validation of a key as optional. If provided and if a key is not defined or its value is falsy,
the validation's value will be replaced with the `defaultValue`.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| defaultValue | <code>\*</code> | an optional default value for the given validation |
| strict | <code>boolean</code> | if true, the key's value must be `undefined` to apply the default value,                         otherwise a falsy value will be sufficient to fall back. |

<a name="Validation+passes"></a>

### validation.passes(func, message) ⇒ [<code>Validation</code>](#Validation)
Passes if the given function returns true.
The function receives the value as first argument.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| func | <code>function</code> | The validation function |
| message | <code>String</code> | The failure message |

<a name="Validation+toBoolean"></a>

### validation.toBoolean(strictTrue) ⇒ [<code>Validation</code>](#Validation)
Converts the value to a boolean.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| strictTrue | <code>boolean</code> | only return true if value is strict "true" or "1" |

<a name="Validation+toDate"></a>

### validation.toDate(format, locale, timezone, lenient) ⇒ [<code>Validation</code>](#Validation)
Converts the value to a Date object or NaN if parsing failed.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| format | <code>String</code> | (optional) a specific format pattern for the parser |
| locale | <code>String</code> \| <code>java.util.Locale</code> | (optional) the locale as <code>java.util.Locale</code> object or        an ISO-639 alpha-2 code (e.g. "en", "de") as string |
| timezone | <code>String</code> \| <code>java.util.TimeZone</code> | (optional) the timezone as java TimeZone        object or  an abbreviation such as "PST", a full name such as "America/Los_Angeles",        or a custom ID such as "GMT-8:00". If the id is not provided, the default timezone is used.        If the timezone id is provided but cannot be understood, the "GMT" timezone is used. |
| lenient | <code>boolean</code> | (optional) disables lenient parsing if set to false. |

<a name="Validation+toFloat"></a>

### validation.toFloat() ⇒ [<code>Validation</code>](#Validation)
Converts the value to a floating point number or NaN if if parsing failed.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  
<a name="Validation+toInt"></a>

### validation.toInt() ⇒ [<code>Validation</code>](#Validation)
Converts the value to an integer number or NaN if if parsing failed.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  
<a name="Validation+toValue"></a>

### validation.toValue(converter) ⇒ [<code>Validation</code>](#Validation)
Converts the value with the given function.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: [<code>Validation</code>](#Validation) - This validation instance  

| Param | Type | Description |
| --- | --- | --- |
| converter | <code>function</code> | The function to apply on the current value |

<a name="Validation+getValue"></a>

### validation.getValue() ⇒
Returns the value of the validation.

**Kind**: instance method of [<code>Validation</code>](#Validation)  
**Returns**: Current value of the validation  
<a name="middleware"></a>

## middleware(next, app) ⇒ <code>function</code>
Middleware to validate requests.
Depending on the request method it automatically decides if it
uses `req.queryParams` (default) or `req.postParams` (only for POST and PUT).
The validator requires the `params` middleware to be configured.

**Kind**: global function  
**Returns**: <code>function</code> - a JSGI middleware function  

| Param | Type | Description |
| --- | --- | --- |
| next | <code>function</code> | the wrapped middleware chain |
| app | <code>Object</code> | the Stick Application object |

**Example**  
```js
app.configure("params", require("validator"), "route");

app.get("/", function(req) {

  req.validate("countryCode", true)
     .hasLength(3, "Invalid country code!");

  req.validate("email")
     .isDefined("Email missing!")
     .isEmail("Invalid email!");

  if (req.hasFailures()) {
    return response.html(req.failureMessages().join("&lt;br&gt;"));
  }

  return response.html("Ok");
});
```