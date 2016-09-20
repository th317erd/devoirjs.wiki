## <a name="devoir"></a>Namespace devoir

### <a name="id"></a>function devoir.id(obj[, <i>set</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get / set id from
> * **set** <i>(String)</i><br>
>   Optional. If specified set object id to this
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Objects id
>
> #### Description
> Get/set object id. By default every object will have a unique id. This id is stored in the objects meta properties
>
> #### See Also

> * <a href="Devoir#getMeta">devoir.getMeta</a>
> * <a href="Devoir#setMeta">devoir.setMeta</a>
> * <a href="Devoir#get">devoir.get</a>
> * <a href="Devoir#set">devoir.set</a>
>


---

### <a name="aliases"></a>function devoir.aliases(obj[, <i>set</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get / set aliases from
> * **set** <i>(Array, String)</i><br>
>   Optional. If specified as an Array, set the entire aliases array to this. If specified as a string, add this alias to the list of aliases
>
> #### Return value
> * **return** <i>(Array)</i><br>
>   List of aliases
>
> #### Description
> Get/set object aliases (from meta properties)
>
> #### See Also

> * <a href="Devoir#getMeta">devoir.getMeta</a>
> * <a href="Devoir#setMeta">devoir.setMeta</a>
>


---

### <a name="audit"></a>function devoir.audit(obj[, <i>which</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get audit information on
> * **which** <i>(String)</i><br>
>   Optional. 'meta' or 'base'. If 'meta', get audit information on meta property updates. If 'base', get audit information on base property updates. If neither is specified, get the most recently updated (meta or base, whichever is most recent)
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Meta information object, i.e {created: (timestamp), modified: (timestamp), updateCount: (count)}
>
> #### Description
> Get audit information on object
>


---

### <a name="empty"></a>function devoir.empty(obj)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to "clear"
>
> #### Return value
> * **return** <i>(Object)</i><br>
>   Same object but with all properties removed
>
> #### Description
> Delete ALL deletable properties from an object. This is useful when
> you want to "empty" an object while retaining all references to this object.
>
> #### Notes

> * This could possibly have huge performance implications
>


---

### <a name="get"></a>function devoir.get(obj, path[, <i>defaultValue</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get property from
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **defaultValue** <i>(*)</i><br>
>   Optional. Specify a default value to return if the requested property is not found, is null, undefined, NaN or !isFinite<br><br>
>   *Default value = undefined*
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Return property specified by path
>
> #### Description
> Get a property from an object and all sub-objects by evaluating a dot-notation path into an object.
>
> #### See Also

> * <a href="Devoir#set">devoir.set</a>
>
> #### Examples
> ```javascript
> var obj = {hello: {world: "!!!"}, arr:[[1,2],3,4,5]};
>  devoir.get(obj, 'hello.world'); //!!!
>  devoir.get(obj, "some.key.that.doesn't.exist", 'not found'); //not found
>  devoir.get(obj, "arr[0][0]"); //1
>  devoir.get(obj, "arr[1]"); //3
> *
> ```
>


---

### <a name="set"></a>function devoir.set(obj, path, value)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to set property on
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **value** *(*)*<br>
>   Value to set
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Return the actual final path (relative to the base object) where the property was set. This is useful if property was pushed into an array; the actual array index will be returned as part of the final path
>
> #### Description
> Set a property on an object by evaluating a dot-notation path into an object.
>
> #### Notes

> * With empty array notation in a specified path (i.e my.array.key[]) the value will be appended to the array specified
>
> #### See Also

> * <a href="Devoir#get">devoir.get</a>
>
> #### Examples
> ```javascript
> var obj = {};
>  devoir.set(obj, 'hello.world', '!!!'); //hello.world
>  devoir.set(set, "arr[]", [1]); //arr[0]
>  devoir.set(obj, "arr[0][1]", 2); //arr[0][1]
>  devoir.set(obj, "arr[]", 3); //arr[1]
> *
> ```
>


---

### <a name="getMeta"></a>function devoir.getMeta(obj, path[, <i>defaultValue</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get meta property from
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **defaultValue** <i>(*)</i><br>
>   Optional. Specify a default value to return if the requested meta property is not found, is null, undefined, NaN or !isFinite<br><br>
>   *Default value = undefined*
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Return property specified by path
>
> #### Description
> Get a meta property from an object and all sub-objects by evaluating a dot-notation path into an object. This is the same as <a href="Devoir#get">devoir.get</a> except it is used for object meta properties
>
> #### See Also

> * <a href="Devoir#setMeta">devoir.setMeta</a>
>


---

### <a name="setMeta"></a>function devoir.setMeta(obj, path, value)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to set meta property on
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **value** *(*)*<br>
>   Value to set
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Return the actual final path (relative to the base object) where the meta property was set. This is useful if meta property was pushed into an array; the actual array index will be returned as part of the final path
>
> #### Description
> Set a meta property on an object by evaluating a dot-notation path into an object. This is the same as <a href="Devoir#set">devoir.set</a> except it is used for object meta properties
>
> #### See Also

> * <a href="Devoir#getMeta">devoir.getMeta</a>
>


---

### <a name="getMetaNS"></a>function devoir.getMetaNS(obj, namespace, path[, <i>defaultValue</i>])

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to get meta property from
> * **namespace** *(String)*<br>
>   Namespace to store meta property in
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **defaultValue** <i>(*)</i><br>
>   Optional. Specify a default value to return if the requested meta property is not found, is null, undefined, NaN or !isFinite<br><br>
>   *Default value = undefined*
>
> #### Return value
> * **return** <i>(*)</i><br>
>   Return property specified by path
>
> #### Description
> Get a namespaced meta property from an object and all sub-objects by evaluating a dot-notation path into an object. This is the same as <a href="Devoir#getMeta">devoir.getMeta</a> except that the value is retrieved from a namespace
>
> #### See Also

> * <a href="Devoir#getMeta">devoir.getMeta</a>
> * <a href="Devoir#setMeta">devoir.setMeta</a>
>


---

### <a name="setMetaNS"></a>function devoir.setMetaNS(obj, namespace, path, value)

> #### Parameters
> * **obj** *(Object)*<br>
>   Object to set meta property on
> * **namespace** *(String)*<br>
>   Namespace to store meta property in
> * **path** *(String)*<br>
>   Dot notation path to evaluate
> * **value** *(*)*<br>
>   Value to set
>
> #### Return value
> * **return** <i>(String)</i><br>
>   Return the actual final path (relative to the base object) where the meta property was set. This is useful if meta property was pushed into an array; the actual array index will be returned as part of the final path
>
> #### Description
> Set a namespaced meta property on an object by evaluating a dot-notation path into an object. This is the same as <a href="Devoir#setMeta">devoir.setMeta</a> except that the value is stored in a namespace
>
> #### See Also

> * <a href="Devoir#getMeta">devoir.getMeta</a>
>


---

