## <a name="data"></a>devoir.data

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
