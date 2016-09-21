## <a name="data"></a>Namespace devoir.data

### <a name="extend"></a>function devoir.data.extend([<i>flags</i>[, <i>args</i>]])

> #### Parameters
> * **flags** <i>(Object, Boolean, Number)</i><br>
>   Optional. If a Boolean, specify if this is a deep copy. If an Object, will be considered the first of <b>args</b>. If a Number, this is a bitwise combination of flags. Flags include: devoir.data.extend.DEEP, devoir.data.extend.NO_OVERWRITE, and devoir.data.extend.FILTER. If the 'FILTER' flag is specified the 2nd argument is expected to be a function to assist in which keys to copy.
> * **args** <i>(Object)</i><br>
>   Optional. Objects to copy into base object. First object in the argument list is the base object.
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Base object with all other objects merged into it
>
> #### Description
> Extend (copy) objects into base object. This should ALWAYS be used instead of jQuery.extend
> because it is faster, and more importantly because it WILL NOT mangle instantiated
> sub-objects.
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
> This is not the same as 
> It extracts elements from an Array of Objects (not parts from a String).
>
> #### See Also

> * <a href="Devoir+Data#toLookup">devoir.data.toLookup</a>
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
> #### See Also

> * <a href="Devoir+Data#extract">devoir.data.extract</a>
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
>   An object where each key is a key in at least one of the objects passed in.
>   The value for each key is the number of times that key was encountered.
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
>   If 'keys' is false or an Object, than all array elements will be the properties of the supplied object(s).
>   If 'keys' is true, than all array elements will be the keys of all the properties of the supplied object(s).
>
> #### Description
> Convert Object(s) to an Array/Array of keys
>
> #### See Also

> * <a href="Devoir+Data#extract">devoir.data.extract</a>
> * <a href="Devoir+Data#toLookup">devoir.data.toLookup</a>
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

