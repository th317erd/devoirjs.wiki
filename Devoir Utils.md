## <a name="utils"></a>devoir.utils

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
