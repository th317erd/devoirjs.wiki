## <a name="utils"></a>Namespace devoir.utils

### <a name="snapToGrid"></a>function devoir.utils.snapToGrid(num, segmentSize[, <i>func</i>])

> #### Parameters
> * **num** *(Number)*<br>
>   Number to snap
> * **segmentSize** *(Number)*<br>
>   Grid size to snap to
> * **func** <i>(String)</i><br>
>   Optional. Math rounding function. Can be one of "floor", "round", or "ceil", or any function that takes a single Number as an argument and returns a Number<br><br>
>   *Default value = "round"*
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Returns 'num' snapped to closest 'segmentSize' based on math function 'func'
>
> #### Description
> Snap any number to specified grid
>


---

### <a name="spliceStr"></a>function devoir.utils.spliceStr(str1, str2, index)

> #### Parameters
> * **str1** *(String)*<br>
>   String to insert into
> * **str2** *(String)*<br>
>   String to insert
> * **index** *(String)*<br>
>   Index to insert at (0 will insert at beginning)
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Return str1 with str2 inserted at specified index
>
> #### Description
> Insert a string at a position into another string
>


---

### <a name="instanceOf"></a>function devoir.utils.instanceOf(obj, types...)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to check
> * **types...** *(String, Constructor)*<br>
>   Data type(s) to check against
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if object matches any one of *types*, false if not.
>
> #### Description
> Check to see if object is any of the specified data types.
>


---

### <a name="noe"></a>function devoir.utils.noe([<i>args</i>])

> #### Parameters
> * **args** <i>(Object, String, Array)</i><br>
>   Optional. Arguments to check
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if all arguments are 'null or empty', false otherwise.
>
> #### Description
> Check to see if an Object, Array, or String is empty, null or undefined.
> A string that is nothing but whitespace is considered empty. If the Object
> is a Number, return true if it isNaN or !isFinite 
> *
>


---

### <a name="sizeOf"></a>function devoir.utils.sizeOf(obj)

> #### Parameters
> * **obj** *(Object, String, Array)*<br>
>   Object, Array, or String to report size on
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Size / length of object
>
> #### Description
> Return the size of an Object, Array or String. Size is ascertained in the following manner:<br>
> 1. If the object passed in has a "size" function, this will be called and the value returned will be the "size".
> 2. If the object is an Array or a String, return the "length"
> 3. If the object contains a "length" property, return that as the "size"
> 4. If the object is an instance of Object, return the number of "keys" the plain object contains
> 5. Otherwise return 0
>


---

### <a name="generateUID"></a>function devoir.utils.generateUID()

> #### Return value
> * **return** <i>(String)</i><br>
>   Returns 32 character UID
>
> #### Description
> Generate a random UID (Unique ID).
>


---

### <a name="walk"></a>function devoir.utils.walk(data, callback)

> #### Parameters
> * **data** *(Object)*<br>
>   Object to walk
> * **callback** *(Function)*<br>
>   Callback to be called for every property on the object tree
>
> #### Return value
> * **return** <i>(Boolean, undefined)</i><br>
>   False if walk was canceled (from callback). Undefined otherwise.
>
> #### Description
> Walk an object, calling a callback for each property. If callback returns 'false' the walk will be aborted.
>


---

### <a name="walk.callback"></a>function devoir.utils.walk.callback(thisPath, value, key, data)

> #### Parameters
> * **thisPath** *(String)*<br>
>   full key path in dot notation (i.e. 'property.child.name')
> * **value** *(Object)*<br>
>   Current property value
> * **key** *(String)*<br>
>   Key name of current property
> * **data** *(Object)*<br>
>   Current property parent object
>
> #### Return value
> * **return** <i>(Boolean, undefined)</i><br>
>   False if walk was canceled (from callback). Undefined otherwise.
>
> #### Description
> Callback for 'walk' function <a href="Devoir+Utils#walk">devoir.utils.walk</a>
>


---

### <a name="extract"></a>function devoir.utils.extract(str, regExp, index[, <i>defaultValue</i>[, <i>opts</i>]])

> #### Parameters
> * **str** *(String)*<br>
>   String to match against
> * **regExp** *(String, RegExp)*<br>
>   Regular expression to match/capture
> * **index** *(Number)*<br>
>   Index into captures to return (starts at 1)
> * **defaultValue** <i>(*)</i><br>
>   Optional. If match fails, return this value instead<br><br>
>   *Default value = undefined*
> * **opts** <i>(String)</i><br>
>   Optional. Flags for RegExp, this only applies if *regExp* argument is a String. See RegExp on MDN for flags.<br><br>
>   *Default value = "im"*
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Captured value at *index*, or *defaultValue* on failure to match
>
> #### Description
> Extract part from regular expression match on string, or return a default value if no match is found.
>


---

### <a name="prettify"></a>function devoir.utils.prettify(tempStr[, <i>allWords</i>])

> #### Parameters
> * **tempStr** *(String)*<br>
>   String to modify
> * **allWords** <i>(Boolean)</i><br>
>   Optional. If true, capitalize the first letter of EVERY word
>   		(instead of just the first)<br><br>
>   *Default value = false*
>
> #### Return value
> * **return** <i>(String)</i><br>
>   'tempStr', made 'pretty'
>
> #### Description
> Capitalize the first letter of the first word, or optionally capitalize
> the first letter of every word if 'allWords' argument is true.
>


---

### <a name="flatten"></a>function devoir.utils.flatten(obj[, <i>maxDepth</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to flatten
> * **maxDepth** <i>(Number)</i><br>
>   Optional. If specified, don't traverse any deeper than this number of levels
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Flattened object
>
> #### Description
> Flatten an object where the returned object's keys are full path notation, i.e:
> {
> my: {},
> my.path: {},
> my.path.to: {},
> my.path.to.key: [],
> my.path.to.key[0]: 'Derp',
> my.path.to.key[1]: 'Hello'
> }
>


---

### <a name="enumerate"></a>function devoir.utils.enumerate(func, args...)

> #### Parameters
> * **func** *(Function)*<br>
>   Callback function. Takes the (currentValue, sumValue, isLast) as arguments.
> * **args...** *(Array)*<br>
>   Values / Arrays to enumerate
>    "this" context is an empty object that can be used for what-ever in the enumerator. The
>    return value of this callback IS the final enumerated value.
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Enumerated value. This can be anything the enumerate function returns.
>
> #### Description
> Enumerate over an array and derive a result
>
> #### Examples
> ```javascript
> //Make a sum enumerator
> var finalSum = D.utils.enumerate([5,3.4,4,87,23.3], function(current, total) {
>  this.lastNumber = current; //Context can be used to "save" states between interations
>  return ((!total) ? 0 : total) + current;
> });
> ```
>


---

### <a name="average"></a>function devoir.utils.average(args...)

> #### Parameters
> * **args...** *(Number)*<br>
>   Argument list as numbers
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Average of all numbers
>
> #### Description
> Return the average of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>
> `D.utils.enumerate(function(a, b, c) { if (!b) b = 0; b += a; return (c) ? b / this.length ; a; }, arguments);`
>
> #### See Also

> * <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a>
>


---

### <a name="smallest"></a>function devoir.utils.smallest(args...)

> #### Parameters
> * **args...** *(Number)*<br>
>   Argument list as numbers / comparative values
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Smallest compared value
>
> #### Description
> Return the smallest of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>
> `D.utils.enumerate(arguments, function(a, b) { return (a > b) ? b : a; });`
>
> #### See Also

> * <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a>
>


---

### <a name="largest"></a>function devoir.utils.largest([<i>args...</i>])

> #### Parameters
> * **args...** <i>(Number)</i><br>
>   Optional. Argument list as numbers / comparitive values
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Largest compared value
>
> #### Description
> Return the largest of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>
> `D.utils.enumerate(args, function(a, b) { return (a < b) ? b : a; });`
>
> #### See Also

> * <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a>
>


---

### <a name="trim"></a>function devoir.utils.trim(tempStr[, <i>startRE</i>[, <i>endRE</i>]])

> #### Parameters
> * **tempStr** *(String)*<br>
>   String to trim
> * **startRE** <i>(String, RegExp)</i><br>
>   Optional. RegExp match to trim from the beginning of the string<br><br>
>   *Default value = /^\s+/gm*
> * **endRE** <i>(String, RegExp)</i><br>
>   Optional. RegExp match to trim from the end of the string<br><br>
>   *Default value = startRE || /\s+$/gm*
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Trimmed string
>
> #### Description
> Trim a string by a RegExp matching start and/or end. If a *startRE* argument is specified, but no *endRE* argument, than
> *endRE* will be the same as *startRE*. If neither *startRE* or *endRE* arguments are specified than
> whitespace is assumed.
>
> #### Examples
> ```javascript
> var trimmedStr = D.utils.trim("%%#$%^&Just me!%^(^&*", "\W"); //Anything that isn't a "word"
> trimmedStr === "Just me";
> ```
>


---

### <a name="ifAny"></a>function devoir.utils.ifAny(testArray[, <i>args...</i>])

> #### Parameters
> * **testArray** *(Array, Object)*<br>
>   Array/Object to compare each element
> * **args...** <i>(*)</i><br>
>   Optional. Any object/value to test against elements of "testArray" (testArray[0]===arg[1]||testArray[0]===arg[2]...)
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if ANY elements match ANY provided arguments, false otherwise
>
> #### Description
> See if any of the elements in the provided array match the comparison arguments provided.
>


---

### <a name="compare"></a>function devoir.utils.compare(strA, strB[, <i>dontMatchLength</i>])

> #### Parameters
> * **strA** *(String)*<br>
>   First string to compare
> * **strB** *(String)*<br>
>   Second string to compare
> * **dontMatchLength** <i>(Boolean)</i><br>
>   Optional. If true, strings will not be padded to have equal lengths
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   0 if strA == strB, 1 if strA is smaller than strB, and -1 if strA is larger than strB
>
> #### Description
> Compare two strings/numbers. This differs from JS internal < or > because
> it will "pad" the strings first so they match length. For example,
> comparing "a" with "aaaa" will pad the first argument to be "000a"
> so the internal compairison would be:<br>
> `("000a" == "aaaa") ? 0 : (("000a" < "aaaa") ? 1 : -1);`
>


---

