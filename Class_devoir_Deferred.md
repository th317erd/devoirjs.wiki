## <a href="Class_devoir_Deferred.md#class-Deferred"></a>class Deferred
### <a href="Class_devoir_Deferred.md#constructor-constructor"></a>constructor constructor(callback[, <i>options</i>])
> #### Parameters
>  * **callback** 
>    * (<i>Function</i>) Callback function. If specified call as soon as the deferred is created. If the "immediate" flag is specified, call the callback immediately upon construction, otherwise call on "nextTick"
>  * **options** <i>[optional]</i>
>    * (<i>Object</i>) Devoir Deferreds
> 
> #### Return value
> * (<i>Deferred</i>) A new Deferred instance
> 
> #### Description
> Devoir Deferreds
> 
> #### Examples
>  ```javascript
> function loadFile(fileName) {
>  var fs = require('fs');
>  return new devoir.Deferred(function(resolve, reject) {
>    fs.loadFile(fileName, function(err, contents) {
>      if (err) {
>        reject(err);
>        return;
>      }
>       resolve(contents);
>    });
>  });	
> }
>  ```
>  ```javascript
> function longTask() {
>  var def = new devoir.Deferred();
>  setTimeout(function() {
>    def.resolve();
>  }, 6000);
>  return def.promise();
> }
>  ```
>  ```javascript
> function loadFile(fileName) {
>  var fs = require('fs');
>  return new devoir.Deferred(function(resolve, reject) {
>    fs.loadFile(fileName, function(err, contents) {
>      if (err) {
>        reject(err);
>        return;
>      }
>       resolve(contents);
>    });
>  });	
> }
> function loadMultipleFiles(fileNames) {
>  //Create an array of deferreds
>  var deferreds = [];
>  for (var i = 0, il = fileNames.length; i < il; i++) {
>    deferreds.push(loadFile(fileNames[i]));
>  }
>   //Create a new deferred that will resolve when all other deferreds have resolved
>  //If anyone of the deferreds fail the entire deferred chain will fail
>  return devoir.Deferred.all(deferreds);
> }
>  ```
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-always"></a>method always(callback[, <i>notificationCallback</i>])
> #### Parameters
>  * **callback** 
>    * (<i>Function</i>) Callback function to call if deferred gets resolved or rejected
>  * **notificationCallback** <i>[optional]</i>
>    * (<i>Function</i>) Callback function to call if deferred gets a progress notification event
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred that can be used for chaining. See <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> #### Description
> Call *callback* if deferred gets resolved or rejected. Call *notificationCallback* if deferred gets a progress notification
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#alias-catch"></a>method catch()
> * Alias of method <a href="Class_devoir_Deferred.md#function-fail">fail</a>
---
### <a href="Class_devoir_Deferred.md#alias-done"></a>method done()
> * Alias of method <a href="Class_devoir_Deferred.md#function-then">then</a>
---
### <a href="Class_devoir_Deferred.md#function-fail"></a>method fail(errorCallback)
> #### Parameters
>  * **errorCallback** 
>    * (<i>Function</i>) Callback function to call if deferred is rejected
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred that can be used for chaining. See <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> #### Description
> Call *errorCallback* if deferred is rejected
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-immediate"></a>method immediate([<i>set</i>])
> #### Parameters
>  * **set** <i>[optional]</i>
>    * (<i>Boolean</i>) If specified, set **"immediate"** mode according to boolean value. If not specified, return "immediate" mode state
> 
> #### Return value
> * (<i>Boolean</i>) If *set* is not specified, return the current **"immediate"** mode state
> 
> #### Description
> Get/Set this deferred's **"immediate"** mode. In **"immediate"** mode all callbacks are called immediately, instead of "nextTick", which is the default
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-notification"></a>method notification(notificationCallback)
> #### Parameters
>  * **notificationCallback** 
>    * (<i>Function</i>) Callback function to call if deferred gets a progress notification event
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred that can be used for chaining. See <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> #### Description
> Call *notificationCallback* if deferred gets a notification event
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-then">devoir.Deferred.then</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-notify"></a>method notify([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Arguments to notify this deferred with. These will be passed on to any bound notification callbacks
> 
> #### Return value
> * (<i>undefined</i>) None
> 
> #### Description
> Notify this deferred with a progress update (usually a Number between 0 and 1, but is not required to be a number)
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-progress"></a>method progress()
> #### Parameters
>  * None
> 
> #### Return value
> * (<i>*</i>) The current progress (usually a Number) of this deferred
> 
> #### Description
> Get the progress for this deferred as set by notifications
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-notify">devoir.Deferred.notify</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-promise"></a>method promise()
> #### Parameters
>  * None
> 
> #### Return value
> * (<i>Deferred</i>) A read-only clone of this deferred
> 
> #### Description
> Return a special clone deferred object that can be used as a normal "view" into this deferred, but can not be updated / modified (read only)
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-proxy"></a>method proxy(deferred)
> #### Parameters
>  * **deferred** 
>    * (<i>Deferred</i>) The deferred to proxy events to
> 
> #### Return value
> * (<i>Deferred</i>) A new Deferred that can be used for chaining
> 
> #### Description
> Proxy the resolution / rejection / notifications of this deferred to the deferred specified by *deferred* argument
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-resolve">devoir.Deferred.resolve</a>
>  * <a href="Class_devoir_Deferred.md#function-reject">devoir.Deferred.reject</a>
>  * <a href="Class_devoir_Deferred.md#function-notify">devoir.Deferred.notify</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-raw"></a>method raw([<i>set</i>])
> #### Parameters
>  * **set** <i>[optional]</i>
>    * (<i>Boolean</i>) If specified, set "raw" mode according to boolean value. If not specified, return "raw" mode state
> 
> #### Return value
> * (<i>Boolean</i>) If *set* is not specified, return the current **"raw"** mode state
> 
> #### Description
> Get/Set this deferred's **"raw"** mode. In **"raw"** mode all callbacks are called with a single array of arguments as the argument to any callbacks instead of passing arguments as supplied to resolve/reject/notify
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-reject"></a>method reject([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Arguments to reject this deferred with. These will be passed on to any bound reject callbacks
> 
> #### Return value
> * (<i>undefined</i>) None
> 
> #### Description
> Reject this deferred with the arguments provided
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-resolve"></a>method resolve([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Arguments to resolve this deferred with. These will be passed on to any bound resolve callbacks
> 
> #### Return value
> * (<i>undefined</i>) None
> 
> #### Description
> Resolve this deferred with the arguments provided
> 
> 
---
### <a href="Class_devoir_Deferred.md#alias-state"></a>method state()
> * Alias of method <a href="Class_devoir_Deferred.md#function-status">status</a>
---
### <a href="Class_devoir_Deferred.md#function-status"></a>method status()
> #### Parameters
>  * None
> 
> #### Return value
> * (<i>String</i>) **"pending"** if the deferred is still pending, **"fulfilled"** if the deferred has been resolved, or **"rejected"** if the deferred has been rejected
> 
> #### Description
> Get the status of this deferred
> 
> 
---
### <a href="Class_devoir_Deferred.md#function-then"></a>method then(successCallback[, <i>errorCallback</i>[, <i>notificationCallback</i>]])
> #### Parameters
>  * **successCallback** 
>    * (<i>Function</i>) Callback function to call when deferred has resolved
>  * **errorCallback** <i>[optional]</i>
>    * (<i>Function</i>) Callback function to call when deferred is rejected
>  * **notificationCallback** <i>[optional]</i>
>    * (<i>Function</i>) Callback function to call when deferred gets a notification update
> 
> #### Return value
> * (<i>Deferred</i>) Return a new deferred that can be used for chaining (if *successCallback* returns a deferred, this deferred wont resolve until the one returned by *successCallback* resolves)
> 
> #### Description
> Call *successCallback* when deferred resolves (or *errorCallback* if deferred is rejected), passing arguments as provided to <a href="Class_devoir_Deferred.md#function-resolve">devoir.Deferred.resolve</a> (unless the "raw" option is set, and then all arguments will be provided in a single array)
> 
> #### See Also
>  * <a href="Class_devoir_Deferred.md#function-resolve">devoir.Deferred.resolve</a>
> 
> 
---
### <a href="Class_devoir_Deferred.md#static-function-all"></a>static method all(deferreds)
> #### Parameters
>  * **deferreds** 
>    * (<i>Array</i>) Array if deferreds to wait on
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred wrapping all deferreds provided by the argument *deferreds*
> 
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. If any one of the deferreds is rejected the entire chain is rejected
> 
> 
---
### <a href="Class_devoir_Deferred.md#static-function-every"></a>static method every(deferreds)
> #### Parameters
>  * **deferreds** 
>    * (<i>Array</i>) Array if deferreds to wait on
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred wrapping all deferreds provided by the argument *deferreds*
> 
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. This deferred will not resolve / reject until ALL deferreds have resolved / rejected. If anyone of the deferreds has been rejected than the whole chain is rejected
> 
> 
---
### <a href="Class_devoir_Deferred.md#static-function-race"></a>static method race(deferreds)
> #### Parameters
>  * **deferreds** 
>    * (<i>Array</i>) Array if deferreds to wait on
> 
> #### Return value
> * (<i>Deferred</i>) A new deferred wrapping all deferreds provided by the argument *deferreds*
> 
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. This deferred will be resolved/rejected as soon as any one of the deferreds is resolved or rejected
> 
> 
---
### <a href="Class_devoir_Deferred.md#static-function-reject"></a>static method reject([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Any arguments you wish to reject the deferred with
> 
> #### Return value
> * (<i>Deferred</i>) A new rejected deferred
> 
> #### Description
> Create an immediately rejected deferred with any arguments passed to reject. This is the same as: `var def = new devoir.Deferred(undefined, {immediate: true});def.reject(args...);`
> 
> 
---
### <a href="Class_devoir_Deferred.md#static-function-resolve"></a>static method resolve([<i>args...</i>])
> #### Parameters
>  * **args...** <i>[optional]</i>
>    * (<i>*</i>) Any arguments you wish to resolve the deferred with
> 
> #### Return value
> * (<i>Deferred</i>) A new resolved deferred
> 
> #### Description
> Create an immediately resolved deferred with any arguments passed to resolve. This is the same as: `var def = new devoir.Deferred(undefined, {immediate: true});def.resolve(args...);`
> 
> 
---
