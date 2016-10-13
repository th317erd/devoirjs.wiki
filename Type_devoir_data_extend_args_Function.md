### <a href="Type_devoir_data_extend_args_Function.md#type-Function"></a>(Function) parameter args...(key, value, src, dstValue, dst)
> #### Parameters
>  * **key** 
>    * (<i>String</i>) Key of object(s) being copied
>  * **value** 
>    * (<i>*</i>) Value being copied
>  * **src** 
>    * (<i>Object</i>) <a href="Type_devoir_data_extend_args_Object.md#type-Object">&gt;&gt;&gt;</a> Objects to copy into base object. First object in the argument list is the base object.
>  * **dstValue** 
>    * (<i>*</i>) Value of same key at destination, if any
>  * **dst** 
>    * (<i>Object</i>) <a href="Type_devoir_data_extend_args_Object.md#type-Object">&gt;&gt;&gt;</a> Objects to copy into base object. First object in the argument list is the base object.
> 
> #### Return value
>  * None
> 
> #### Description
> If the second argument is a function and the bitwise flag "FILTER" is set then this function will be the callback used to filter the keys of objects during copy
> 
> 