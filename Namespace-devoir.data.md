### <a name="function-extend"></a>function extend([<i>flags</i>[, <i>args...</i>]])
> #### Parameters
>  * **flags** <i>[optional]</i>
>    * (<i>Object</i>) Will be considered the first of <b>args</b>
>    * (<i>Boolean</i>) If true this is a deep copy
>    * (<i>Number</i>) This is a bitwise combination of flags. Flags include: devoir.data.extend.DEEP, devoir.data.extend.NO_OVERWRITE, and devoir.data.extend.FILTER. If the 'FILTER' flag is specified the 2nd argument is expected to be a function to assist in which keys to copy
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) Objects to copy into base object. First object in the argument list is the base object.
>    * (<i>Function</i>) <a href="Function-devoir.data.extend.args...#type-Function">&gt;&gt;&gt;</a> If the second argument is a function and the bitwise flag "FILTER" is set then this function will be the callback used to filter the keys of objects during copy
> 
> #### Return value
> * (<i>Object</i>) Base object with all other objects merged into it
> 
> #### Description
> Extend (copy) objects into base object. This should ALWAYS be used instead of jQuery.extend
> 		because it is faster, and more importantly because it WILL NOT mangle instantiated
> 		sub-objects.
> 
> 

---

### <a name="function-extract"></a>function extract(key[, <i>args...</i>])
> #### Parameters
>  * **key** 
>    * (<i>String</i>) Key to extract from all objects
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) Array(s) to extract from
> 
> #### Return value
> * (<i>Object</i>) Array of extracted properties. If the property wasn't found the array element will be 'undefined'.
> 
> #### Description
> Extracts elements from an Array of Objects (not parts from a String). This is not the same as <a href="Namespace-devoir.utils#function-extract">function:devoir.utils.extract</a>
> 
> #### See Also
>  * <a href="Namespace-devoir.utils#function-extract">devoir.utils.extract</a>
>  * <a href="Namespace-devoir.data#function-toLookup">devoir.data.toLookup</a>
> 
> #### Examples
>  ```javascript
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
>  ```
> 
> 

---

### <a name="function-toLookup"></a>function toLookup(key, data)
> #### Parameters
>  * **key** 
>    * (<i>String</i>) Key to match on all objects. If key is undefined or null, the index will be used instead.
>  * **data** 
>    * (<i>Array</i>) Array to create map from
> 
> #### Return value
> * (<i>Object</i>) Each key in the object will be the value in the Array specified by 'key'
> 
> #### Description
> This takes an Array and returns a reference map for quick lookup.
> 
> #### See Also
>  * <a href="Namespace-devoir.data#function-extract">devoir.data.extract</a>
> 
> #### Examples
>  ```javascript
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
>  ```
> 
> 

---

### <a name="function-mergeKeys"></a>function mergeKeys([<i>objects...</i>])
> #### Parameters
>  * **objects...** <i>[optional]</i>
>    * (<i>Object</i>) Object(s) to gather unique keys from
> 
> #### Return value
> * (<i>Object</i>) An object where each key is a key in at least one of the objects passed in.
> 		The value for each key is the number of times that key was encountered.
> 
> #### Description
> Merge/Facet keys of all objects passed in
> 
> #### Examples
>  ```javascript
> var obj1 = {hello:'world',derp:'cool'}, obj2 = {hello:'dude',cool:'beans'};
> $mn.data.mergeKeys(obj1, obj2); //= {hello:2,derp:1,cool:1}
>  ```
> 
> 

---

### <a name="function-toArray"></a>function toArray([<i>keys</i>[, <i>args...</i>]])
> #### Parameters
>  * **keys** <i>[optional]</i>
>    * (<i>Boolean</i>) Specifies if the result will be an array of keys (true), or an array of objects (false)
>    * (<i>Object</i>) The first object to convert
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) Objects to add to Array
> 
> #### Return value
> * (<i>Array</i>) If *keys* is false or an Object, than all array elements will be the properties of the supplied object(s).
> 		If *keys* is true, than all array elements will be the keys of all the properties of the supplied object(s).
> 
> #### Description
> Convert Object(s) to an Array/Array of keys
> 
> #### See Also
>  * <a href="Namespace-devoir.data#function-extract">devoir.data.extract</a>
>  * <a href="Namespace-devoir.data#function-toLookup">devoir.data.toLookup</a>
> 
> #### Examples
>  ```javascript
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
>  ```
> 
> 

---

### <a name="function-walk"></a>function walk(data, callback)
> #### Parameters
>  * **data** 
>    * (<i>Object</i>) Object to walk
>  * **callback** 
>    * (<i>Function</i>) <a href="Function-devoir.data.walk.callback#type-Function">&gt;&gt;&gt;</a> Callback to be called for every property on the object tree
> 
> #### Return value
> * (<i>Boolean|undefined</i>) **false** if walk was canceled (from callback). Undefined otherwise.
> 
> #### Description
> Walk an object, calling a callback for each property. If callback returns **false** the walk will be aborted.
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

