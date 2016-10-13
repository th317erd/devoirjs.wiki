### <a name="type-Function"></a>(Function) parameter callback(thisPath, value, key, data)
> #### Parameters
>  * **thisPath** 
>    * (<i>String</i>) full key path in dot notation (i.e. 'property.child.name')
>  * **value** 
>    * (<i>Object</i>) Current property value
>  * **key** 
>    * (<i>String</i>) Key name of current property
>  * **data** 
>    * (<i>Object</i>) Current property parent object
> 
> #### Return value
> * (<i>Boolean|undefined</i>) **false** if walk was canceled (from callback). Undefined otherwise.
> 
> #### Description
> Walk an object, calling a callback for each property. If callback returns **false** the walk will be aborted.
> 
> 