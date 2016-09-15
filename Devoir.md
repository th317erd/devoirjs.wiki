## <a name="devoir"></a>devoir

### <a name="prop"></a>function devoir.prop(node, cmd[, <i>args...</i>])

> #### Parameters
> * **node** *(Object)*<br>
>   Object to get/set from
> * **cmd** *(String)*<br>
>   Command to use for this operation: 'get', 'set', 'getMeta', 'setMeta', 'getID', 'setID', 'getAliases', 'setAliases', 'audit', 'auditMeta'
> * **args...** <i>(...)</i><br>
>   Optional. Arguments per command (cmd)
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Return depends on command (cmd) being preformed.
>
> #### Description
> Evaluate a dot-notation path into a object. Get/set property, get/set meta information, get/set object id, get audit information.
>
> #### Notes

> * cmd === 'get' gets a key from the node. Arguments are: [node, 'get', path, defaultValue]
> * cmd === 'set' sets a key on the node. Arguments are: [node, 'get', path, value]
> * cmd === 'getMeta' gets a key from the node's meta info. Arguments are: [node, 'getMeta', path, defaultValue]
> * cmd === 'setMeta' sets a key on the node's meta info. Arguments are: [node, 'setMeta', path, value]
> * cmd === 'getID' gets the node's id. Arguments are: [node, 'getID']
> * cmd === 'setID' sets the node's id. Arguments are: [node, 'setID', newID]
> * cmd === 'getAliases' gets all node aliases. Arguments are: [node, 'getAliases']
> * cmd === 'setAliases' sets ADDS node aliases. Arguments are: [node, 'setAliases', [...]]
> * cmd === 'audit' gets audit information from node. Arguments are: [node, 'audit', valueKey]
> * cmd === 'auditMeta' gets meta audit information. Arguments are: [node, 'auditMeta', valueKey]
>


---

### <a name="clearObject"></a>function devoir.clearObject(obj)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to "clear"
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Same object but with all properties removed
>
> #### Description
> Delete ALL deletable properties from an object. This is useful when  you want to "empty" an object while retaining all references to this object.
>
> #### Notes

> * This could possibly have huge performance implications
>


---

### <a name="extend"></a>function devoir.data.extend([<i>flags</i>[, <i>args</i>]])

> #### Parameters
> * **flags** <i>(Object, Boolean, Number)</i><br>
>   Optional. If a Boolean, specify if this is a deep copy. If an Object, will be considered the first of <b>args</b>. If a Number, this is a bitwise combination of flags. Flags include: D.data.extend.DEEP, D.data.extend.NO_OVERWRITE.
> * **args** <i>(Object)</i><br>
>   Optional. Objects to copy into base object. First object in the argument list is the base object.
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Base object with all other objects merged into it
>
> #### Description
> Extend (copy) objects into base object. This should ALWAYS be used instead of jQuery.extend 		because it is faster, and more importantly because it WILL NOT mangle instantiated 		sub-objects.
>


---

### <a name="extract"></a>function devoir.data.extract(key[, <i>args</i>])

> #### Parameters
> * **key** *(String)*<br>
>   Key to extract from all objects
> * **args** <i>(Object)</i><br>
>   Optional. Array(s) to extract from
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Array of extracted properties. If the property wasn't found the array element will be 'undefined'.
>
> #### Description
> This is not the same as <a href="Devoir+Utils#extract">devoir.utils.extract.</a> 		It extracts elements from an Array of Objects (not parts from a String).
>
> #### Examples
> ```javascript
> var myParts = D.data.extract('id', [
>  {
>    id:'derp',
>    field: 'derp'
>  },
>  {
>    id:'dog',
>    field: 'dog'
>  },
>  {
>    id:'cat',
>    field: 'cat'
>  }
> ], [
>  {
>    id:'another',
>    field: 'another'
>  },
>  {
>    id:'field',
>    field: 'field'
>  }
> ]);
> myParts === ['derp','dog','cat','another','field'];
> ```
>


---

### <a name="toLookup"></a>function devoir.data.toLookup(key, data)

> #### Parameters
> * **key** *(String)*<br>
>   Key to match on all objects. If key is undefined or null, the index will be used instead.
> * **data** *(Array)*<br>
>   Array to create map from
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Each key in the object will be the value in the Array specified by 'key'
>
> #### Description
> This takes an Array and returns a reference map for quick lookup.
>
> #### Examples
> ```javascript
> var myMap = D.data.toLookup('id', [
>  {
>    id:'derp',
>    field: 'derp'
>  },
>  {
>    id:'dog',
>    field: 'dog'
>  },
>  {
>    id:'cat',
>    field: 'cat'
>  }
> ]);
> myMap === {
>  'derp': {
>    id:'derp',
>    field: 'derp'
>  },
>  'dog': {
>    id:'dog',
>    field: 'dog'
>  },
>  'cat': {
>    id:'cat',
>    field: 'cat'
>  }
> };
> ```
>


---

### <a name="mergeKeys"></a>function devoir.data.mergeKeys([<i>objects...</i>])

> #### Parameters
> * **objects...** <i>(Object)</i><br>
>   Optional. Object(s) to gather unique keys from
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   An object where each key is a key in at least one of the objects passed in. 		The value for each key is the number of times that key was encountered.
>
> #### Description
> Merge/Facet keys of all objects passed in
>
> #### Examples
> ```javascript
> var obj1 = {hello:'world',derp:'cool'}, obj2 = {hello:'dude',cool:'beans'};
> $mn.data.mergeKeys(obj1, obj2); //= {hello:2,derp:1,cool:1}
> ```
>


---

### <a name="toArray"></a>function devoir.data.toArray([<i>keys</i>[, <i>args</i>]])

> #### Parameters
> * **keys** <i>(Boolean, Object)</i><br>
>   Optional. If key is Boolean than it specifies if the result will be an array of keys (true), or an array of objects (false). Otherwise this is the first object to convert.
> * **args** <i>(Object)</i><br>
>   Optional. Objects to add to Array
>
> #### Return value
> * **return** <i>(Array)</i><br>
>   If 'keys' is false or an Object, than all array elements will be the properties of the supplied object(s). 		If 'keys' is true, than all array elements will be the keys of all the properties of the supplied object(s).
>
> #### Description
> Convert Object(s) to an Array/Array of keys
>
> #### Examples
> ```javascript
> var myArray = D.data.toArray(
> {
>   id:'derp',
>   field: 'test',
>   caption: 'Hello world!'
> });
> myArray === ['derp','test','Hello World!'];
> myArray = myArray = D.data.toArray(true,
> {
>   id:'derp',
>   field: 'test',
>   caption: 'Hello world!'
> });
> myArray === ['id','field','caption'];
> ```
>


---

### <a name="snapToGrid"></a>function devoir.utils.snapToGrid(num, segmentSize[, <i>func</i>])

> #### Parameters
> * **num** *(Number)*<br>
>   Number to snap
> * **segmentSize** *(Number)*<br>
>   Grid size to snap to
> * **func** <i>(String)</i><br>
>   Optional. Math rounding function ("floor", "round", or "ceil")<br><br>
>   *Default value = "floor"*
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

### <a name="instanceOf"></a>function devoir.utils.instanceOf(obj[, <i>types</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to check
> * **types** <i>(String, Type)</i><br>
>   Optional. Data type(s) to check against
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if object matches one of [types], false if not.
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
> Check to see if an Object, Array, or String is empty, null or undefined. 		A string that is nothing but whitespace is considered empty.
>


---

### <a name="sizeOf"></a>function devoir.utils.sizeOf(obj)

> #### Parameters
> * **obj** *(Object, String, Array)*<br>
>   Object, Array or String to report size on
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Size of object
>
> #### Description
> Return the size of an Object, Array or String. If an Object is passed in the size returned is the number of keys.
>


---

### <a name="generateUUID"></a>function devoir.utils.generateUUID()

> #### Return value
> * **return** <i>(String)</i><br>
>   Returns 32 character UUID
>
> #### Description
> Generate a random UUID.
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

### <a name="extract"></a>function devoir.utils.extract(str, regExp, index[, <i>defaultValue</i>[, <i>opts</i>]])

> #### Parameters
> * **str** *(String)*<br>
>   String to match against
> * **regExp** *(String, RegExp)*<br>
>   Regular expression to match/capture
> * **index** *(Number)*<br>
>   Index into captures to return (starts at 1)
> * **defaultValue** <i>(*)</i><br>
>   Optional. If match fails, return this value<br><br>
>   *Default value = undefined*
> * **opts** <i>(String)</i><br>
>   Optional. Flags for RegExp, this only applies if 'regExp' argument is a String. See RegExp on MDN for flags.<br><br>
>   *Default value = "im"*
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Captured value at 'index', or 'defaultValue' on failure to capture
>
> #### Description
> Extract part from regular expression match on string, or return default if not found.
>


---

### <a name="prettify"></a>function devoir.utils.prettify(tempStr, allWords)

> #### Parameters
> * **tempStr** *(String)*<br>
>   String to modify
> * **allWords** *(Boolean)*<br>
>   If true, capitalize the first letter of EVERY word 		(instead of just the first)
>
> #### Return value
> * **return** <i>(String)</i><br>
>   'tempStr', made 'pretty'
>
> #### Description
> Capitalize the first letter of the first word, or optionally capitalize  the first letter of every word if 'allWords' is true.
>


---

### <a name="flatten"></a>function devoir.utils.flatten(obj, maxDepth)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to flatten
> * **maxDepth** *(Number)*<br>
>   If specified, don't traverse any deepr than this number of levels
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Flattened object
>
> #### Description
> Flatten an object where the returned object's keys are full path notation, i.e: 		{ 			my: {}, 			my.path: {}, 			my.path.to: {}, 			my.path.to.key: [], 			my.path.to.key[0]: 'Derp', 			my.path.to.key[1]: 'Hello' 		}
>


---

### <a name="enumerate"></a>function devoir.utils.enumerate(args, func)

> #### Parameters
> * **args** *(Array)*<br>
>   Array object to enumerate
> * **func** *(Function)*<br>
>   Callback function. Takes the (currentValue, sumValue, isLast) as arguments.  "this" context is an empty object that can be used for what-ever in the enumerator. The  return value of this callback IS the final enumerated value.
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
>  if (!total) //total starts as "undefined"
>    total = 0;
>  this.lastNumber = current; //Context can be used to "save" states between interations
>  return total + current;
> });
> ```
>


---

### <a name="average"></a>function devoir.utils.average([<i>args...</i>])

> #### Parameters
> * **args...** <i>(Number)</i><br>
>   Optional. Argument list as numbers
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Average of all numbers
>
> #### Description
> Return the average of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>  D.utils.enumerate(arguments, function(a, b, c) { if (!b) b = 0; b += a; return (c) ? b / this.length ; a; });
>


---

### <a name="smallest"></a>function devoir.utils.smallest([<i>args...</i>])

> #### Parameters
> * **args...** <i>(Number)</i><br>
>   Optional. Argument list as numbers / comparitive values
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Smallest compared value
>
> #### Description
> Return the smallest of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>  D.utils.enumerate(arguments, function(a, b) { return (a < b) ? a : b; });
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
> Return the largest of all provided values. This uses <a href="Devoir+Utils#enumerate">devoir.utils.enumerate</a> as follows:<br><br>  D.utils.enumerate(args, function(a, b) { return (a > b) ? a : b; });
>


---

### <a name="trim"></a>function devoir.utils.trim(tempStr[, <i>startRE</i>[, <i>endRE</i>]])

> #### Parameters
> * **tempStr** *(String)*<br>
>   String to trim'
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
> Trim a string by a RegExp matching start and/or end. If a startRE is specified, but no endRE, than  endRE will be the same as startRE. If neither startRE or endRE are specified than  whitespace is assumed.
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
> See if any of the elements in "testArray" match the comparison arguments provided.
>


---

### <a name="compare"></a>function devoir.utils.compare(strA, strB, dontMatchLength)

> #### Parameters
> * **strA** *(String)*<br>
>   First string to compare
> * **strB** *(String)*<br>
>   Second string to compare
> * **dontMatchLength** *(Boolean)*<br>
>   If true, strings will not be padded to have equal lengths
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   0 if strA == strB, 1 if strA is smaller than strB, and -1 if strA is larger than strB
>
> #### Description
> Compare two strings/numbers. This differs from JS internal < or > because  it will "pad" the strings first so they match length. For example,  comparing "a" with "aaaa" will pad the first argument to be "000a"  so the internal compairison would be:<br>  ("000a" == "aaaa") ? 0 : (("000a" < "aaaa") ? 1 : -1);
>


---

