### <a name="function-snapToGrid"></a>function snapToGrid(num, segmentSize[, <i>func</i>])
> #### Parameters
>  * **num** 
>    * (<i>Number</i>) Number to snap
>  * **segmentSize** 
>    * (<i>Number</i>) Grid size to snap to
>  * **func** <i>[optional]</i>
>    * (<i>String</i>) Can be one of "floor", "round", or "ceil"
>    * (<i>Function</i>) <a href="Function-devoir.utils.snapToGrid.func#type-Function">&gt;&gt;&gt;</a> A function that takes a single Number as an argument and returns a Number
> 
> #### Return value
> * (<i>Number</i>) Returns *num* snapped to closest *segmentSize* based on math function *func*
> 
> #### Description
> Snap any number to specified grid
> 
> 

---

### <a name="function-spliceStr"></a>function spliceStr(str1, str2, index)
> #### Parameters
>  * **str1** 
>    * (<i>String</i>) String to insert into
>  * **str2** 
>    * (<i>String</i>) String to insert
>  * **index** 
>    * (<i>String</i>) Index to insert at (0 will insert at beginning)
> 
> #### Return value
> * (<i>String</i>) Return str1 with str2 inserted at specified index
> 
> #### Description
> Insert a string at a position into another string
> 
> 

---

### <a name="function-instanceOf"></a>function instanceOf(obj, types...)
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) Object to check
>  * **types...** 
>    * (<i>String|Constructor</i>) Data type(s) to check against
> 
> #### Return value
> * (<i>Boolean</i>) **true** if object matches any one of *types*, **false** if not.
> 
> #### Description
> Check to see if object is any of the specified data types.
> 
> 

---

### <a name="function-noe"></a>function noe([<i>args</i>])
> #### Parameters
>  * **args** <i>[optional]</i>
>    * (<i>Object|String|Array</i>) Arguments to check
> 
> #### Return value
> * (<i>Boolean</i>) True if all arguments are 'null or empty', false otherwise.
> 
> #### Description
> Check to see if an Object, Array, or String is empty, null or undefined.
> 	A string that is nothing but whitespace is considered empty. If the Object
> 	is a Number, return true if it *isNaN* or *!isFinite*
> 
> 

---

### <a name="function-sizeOf"></a>function sizeOf(obj)
> #### Parameters
>  * **obj** 
>    * (<i>Object|String|Array</i>) Object, Array, or String to report size on
> 
> #### Return value
> * (<i>Number</i>) Size / length of object
> 
> #### Description
> Return the size of an Object, Array or String. Size is ascertained in the following manner:<br>
>  1. If the object passed in has a "size" function, this will be called and the value returned will be the "size".
>  2. If the object is an Array or a String, return the "length"
>  3. If the object contains a "length" property, return that as the "size"
>  4. If the object is an instance of Object, return the number of "keys" the plain object contains
>  5. Otherwise return 0
> 
> 

---

### <a name="function-generateUID"></a>function generateUID()
> #### Parameters
>  * None
> 
> #### Return value
> * (<i>String</i>) Returns 32 character UID
> 
> #### Description
> Generate a random UID (Unique ID)
> 
> 

---

### <a name="function-walk"></a>function walk(data, callback, thisPath, value, key)
> #### Parameters
>  * **data** 
>    * (<i>Object</i>) Object to walk
>  * **callback** 
>    * (<i>Function</i>) Callback to be called for every property on the object tree
>  * **thisPath** 
>    * (<i>String</i>) full key path in dot notation (i.e. 'property.child.name')
>  * **value** 
>    * (<i>Object</i>) Current property value
>  * **key** 
>    * (<i>String</i>) Key name of current property
> 
> #### Return value
> * (<i>Boolean|undefined</i>) **false** if walk was canceled (from callback). Undefined otherwise.
> 
> #### Description
> Walk an object, calling a callback for each property. If callback returns **false** the walk will be aborted.
> 
> 

---

### <a name="function-extract"></a>function extract(str, regExp, index[, <i>defaultValue</i>[, <i>opts</i>]])
> #### Parameters
>  * **str** 
>    * (<i>String</i>) String to match against
>  * **regExp** 
>    * (<i>String</i>) String to convert to a RegExp to match/capture
>    * (<i>RegExp</i>) Regular expression to match/capture
>  * **index** 
>    * (<i>Number</i>) Index into captures to return (starts at 1)
>  * **defaultValue** <i>[optional]</i>
>    * (<i>*</i>) If match fails, return this value instead
>  * **opts** <i>[optional]</i>
>    * (<i>String</i>) Flags for RegExp, this only applies if *regExp* argument is a String. See RegExp on MDN for flags.
> 
> #### Return value
> * (<i>String</i>) Captured value at *index*, or *defaultValue* on failure to match
> 
> #### Description
> Extract part from regular expression match on string, or return a default value if no match is found.
> 
> 

---

### <a name="function-prettify"></a>function prettify(str[, <i>allWords</i>])
> #### Parameters
>  * **str** 
>    * (<i>String</i>) String to modify
>  * **allWords** <i>[optional]</i>
>    * (<i>Boolean</i>) If **true**, capitalize the first letter of EVERY word (instead of just the first)
> 
> #### Return value
> * (<i>String</i>) A prettified string
> 
> #### Description
> Capitalize the first letter of the first word, or optionally capitalize
>  the first letter of every word if *allWords* argument is **true**
> 
> 

---

### <a name="function-flatten"></a>function flatten(obj[, <i>maxDepth</i>])
> #### Parameters
>  * **obj** 
>    * (<i>Object</i>) Object to flatten
>  * **maxDepth** <i>[optional]</i>
>    * (<i>Number</i>) If specified, don't traverse any deeper than this number of levels
> 
> #### Return value
> * (<i>Object</i>) Flattened object
> 
> #### Description
> Flatten an object where the returned object's keys are full path notation, i.e:
> 		{
> 			my: {},
> 			my.path: {},
> 			my.path.to: {},
> 			my.path.to.key: [],
> 			my.path.to.key[0]: 'Derp',
> 			my.path.to.key[1]: 'Hello'
> 		}
> 
> 

---

### <a name="function-enumerate"></a>function enumerate(func, currentValue, running, isLast, args...)
> #### Parameters
>  * **func** 
>    * (<i>Function</i>) Enumeration function. "this" context is an empty object that can be used for storage across iterations in the enumerator
>  * **currentValue** 
>    * (<i>*</i>) Current value in list
>  * **running** 
>    * (<i>*</i>) Current running value
>  * **isLast** 
>    * (<i>Boolean</i>) **true** if this is the last value in the list
>  * **args...** 
>    * (<i>*|Array</i>) Values / Arrays to enumerate
> 
> #### Return value
> * (<i>*</i>) Enumerated value. This will be whatever the enumerate function returns on its final iteratio
> 
> #### Description
> Enumerate over an array and derive a result
> 
> #### Examples
>  ```javascript
> //Make a sum enumerator
> var finalSum = D.utils.enumerate([5,3.4,4,87,23.3], function(current, total) {
>  this.lastNumber = current; //Context can be used to "save" states between iterations
>  return ((!total) ? 0 : total) + current;
> });
>  ```
> 
> 

---

### <a name="function-average"></a>function average(args...)
> #### Parameters
>  * **args...** 
>    * (<i>Number</i>) Argument list as numbers
> 
> #### Return value
> * (<i>Number</i>) Average of all numbers
> 
> #### Description
> Return the average of all provided values. This uses <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a> as follows:<br><br>
>  `D.utils.enumerate(function(a, b, c) { if (!b) b = 0; b += a; return (c) ? b / this.length ; a; }, arguments);`
> 
> #### See Also
>  * <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a>
> 
> 

---

### <a name="function-smallest"></a>function smallest(args...)
> #### Parameters
>  * **args...** 
>    * (<i>Number</i>) Argument list as numbers / comparative values
> 
> #### Return value
> * (<i>*</i>) Smallest compared value
> 
> #### Description
> Return the smallest of all provided values. This uses <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a> as follows:<br><br>
>  `D.utils.enumerate(arguments, function(a, b) { return (a > b) ? b : a; });`
> 
> #### See Also
>  * <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a>
> 
> 

---

### <a name="function-largest"></a>function largest([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>Number</i>) Argument list as numbers / comparative values
> 
> #### Return value
> * (<i>*</i>) Largest compared value
> 
> #### Description
> Return the largest of all provided values. This uses <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a> as follows:<br><br>
>  `D.utils.enumerate(args, function(a, b) { return (a < b) ? b : a; });`
> 
> #### See Also
>  * <a href="Namespace-devoir.utils#function-enumerate">devoir.utils.enumerate</a>
> 
> 

---

### <a name="function-trim"></a>function trim(tempStr[, <i>startRE</i>[, <i>endRE</i>]])
> #### Parameters
>  * **tempStr** 
>    * (<i>String</i>) String to trim
>  * **startRE** <i>[optional]</i>
>    * (<i>String|RegExp</i>) RegExp match to trim from the beginning of the string
>  * **endRE** <i>[optional]</i>
>    * (<i>String|RegExp</i>) RegExp match to trim from the end of the string
> 
> #### Return value
> * (<i>String</i>) Trimmed string
> 
> #### Description
> Trim a string by a RegExp matching start and/or end. If a *startRE* argument is specified, but no *endRE* argument, than
>  *endRE* will be the same as *startRE*. If neither *startRE* or *endRE* arguments are specified than
>  whitespace is assumed.
> 
> #### Examples
>  ```javascript
> var trimmedStr = D.utils.trim("%%#$%^&Just me!%^(^&*", "\W"); //Anything that isn't a "word"
> trimmedStr === "Just me";
>  ```
> 
> 

---

### <a name="function-ifAny"></a>function ifAny(testArray[, <i>args...</i>])
> #### Parameters
>  * **testArray** 
>    * (<i>Array|Object</i>) Array/Object to iterate
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Any object/value to test with strict comparison against elements of "testArray" (testArray[0]===arg[1]||testArray[0]===arg[2]...)
> 
> #### Return value
> * (<i>Boolean</i>) **true** if ANY elements match ANY provided arguments, **false** otherwise
> 
> #### Description
> See if any of the elements in the provided array match the comparison arguments provided
> 
> 

---

### <a name="function-compare"></a>function compare(strA, strB[, <i>dontMatchLength</i>])
> #### Parameters
>  * **strA** 
>    * (<i>String</i>) First string to compare
>  * **strB** 
>    * (<i>String</i>) Second string to compare
>  * **dontMatchLength** <i>[optional]</i>
>    * (<i>Boolean</i>) If true, strings will not be padded to have equal lengths
> 
> #### Return value
> * (<i>Number</i>) **0** if *strA* == *strB*, **1** if *strA* is smaller than *strB*, and **-1** if *strA* is larger than *strB*
> 
> #### Description
> Compare two strings/numbers. This differs from JS internal < or > because
>  it will "pad" the strings first so they match length. For example,
>  comparing "a" with "aaaa" will pad the first argument to be "000a"
>  so the internal compairison would be:<br>
>  `("000a" == "aaaa") ? 0 : (("000a" < "aaaa") ? 1 : -1);`
> 
> 

---

