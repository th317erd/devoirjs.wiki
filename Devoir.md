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

