## <a href="Namespace_devoir_data.md#namespace-data"></a>namespace data
### <a href="Namespace_devoir_data.md#function-extend"></a>function extend([<i>flags</i>[, <i>args...</i>]])
> #### Parameters
>  * **flags** <i>[optional]</i>
>    * (<i>Object</i>) Will be considered the first of <b>args</b>
>    * (<i>Boolean</i>) If true this is a deep copy
>    * (<i>Number</i>) This is a bitwise combination of flags. Flags include: devoir.data.extend.DEEP, devoir.data.extend.NO_OVERWRITE, and devoir.data.extend.FILTER. If the 'FILTER' flag is specified the 2nd argument is expected to be a function to assist in which keys to copy
>  * **args...** <i>[optional]</i>
>    * (<i>Object</i>) Objects to copy into base object. First object in the argument list is the base object.
>    * (<i>Function</i>) If the second argument is a function and the bitwise flag "FILTER" is set then this function will be the callback used to filter the keys of objects during copy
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
### <a href="Namespace_devoir_data.md#function-extract"></a>function extract(key[, <i>args...</i>])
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
> Extracts elements from an Array of Objects (not parts from a String). This is not the same as 
> 
> #### See Also
>  * 
>  * <a href="Namespace_devoir_data.md#function-toLookup">devoir.data.toLookup</a>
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
### <a href="Namespace_devoir_data.md#function-toLookup"></a>function toLookup(key, data)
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
>  * <a href="Namespace_devoir_data.md#function-extract">devoir.data.extract</a>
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
### <a href="Namespace_devoir_data.md#function-mergeKeys"></a>function mergeKeys([<i>objects...</i>])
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
### <a href="Namespace_devoir_data.md#function-toArray"></a>function toArray([<i>keys</i>[, <i>args...</i>]])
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
>  * <a href="Namespace_devoir_data.md#function-extract">devoir.data.extract</a>
>  * <a href="Namespace_devoir_data.md#function-toLookup">devoir.data.toLookup</a>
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
