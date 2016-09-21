## <a name="Deferred"></a>Class devoir.Deferred

### <a name="constructor"></a>member function devoir.Deferred.constructor([<i>callback</i>[, <i>options</i>]])

> #### Parameters
> * **callback** <i>(Function)</i><br>
>   Optional. Callback function. If specified call as soon as the deferred is created. If the "immediate" flag is specified, call the callback immediately upon construction, otherwise call on "nextTick"
> * **options** <i>(Object)</i><br>
>   Optional. Options object. There are two possible options:<br>
>    * "raw": (default false), if true, deferred resolution arguments will be passed as a single array to any bound resolution / rejection listeners. By default resolution arguments will be passed directly to any bound listeners in the order provided to "resolve"
>    * "immediate": (default false), if true, this deferred will call its callback immediately, and also call any listeners immediately upon resolution / rejection. Default is to call callback and listeners on "nextTick"
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new Deferred instance
>
> #### Description
> Create a new Deferred. If a callback is provided it will be called as soon as the deferred is fully initialized (on nextTick), or immediately if immediate mode is true.
> This callback will be provided three arguments which are all functions: resolve, reject, and notify<br>
> * resolve: is called to resolve this deferred, optionally passing any arguments you wish to resolve the deferred with
> * reject: is called to reject this deferred, optionally passing any arguments you wish to reject the deferred with
> * notify: is called to update the progress of this deferred. Normally there would only be one numerical argument in the range 0-1, but any arguments are valid (progress will be set to arguments provided)
>
> #### Examples
> ```javascript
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
> ```
> ```javascript
> function longTask() {
>  var def = new devoir.Deferred();
>  setTimeout(function() {
>    def.resolve();
>  }, 6000);
>  return def.promise();
> }
> ```
> ```javascript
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
> ```
>


---

### <a name="then"></a>member function devoir.Deferred.then(successCallback[, <i>errorCallback</i>[, <i>notificationCallback</i>]])

> #### Parameters
> * **successCallback** *(Function)*<br>
>   Callback function to call when deferred has resolved
> * **errorCallback** <i>(Function)</i><br>
>   Optional. Callback function to call when deferred is rejected
> * **notificationCallback** <i>(Function)</i><br>
>   Optional. Callback function to call when deferred gets a notification update
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   Return a new deferred that can be used for chaining (if *callback* returns a deferred, this deferred wont resolve until the one returned by *callback* resolves)
>
> #### Description
> Call *successCallback* when deferred resolves (or *errorCallback* if deferred is rejected), passing arguments as provided to <a href="Devoir+Deferred#resolve">devoir.Deferred.resolve</a> (unless the "raw" option is set, and then all arguments will be provided in a single array)
>


---

### <a name="done"></a>member function devoir.Deferred.done()


> #### Return value is not defined
>
> #### Description
> This is an alias to <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>
> #### See Also

> * <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>


---

### <a name="catch"></a>member function devoir.Deferred.catch(errorCallback)

> #### Parameters
> * **errorCallback** *(Function)*<br>
>   Callback function to call if deferred is rejected
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred that can be used for chaining. See <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>
> #### Description
> Call *errorCallback* if deferred is rejected. This is an alias for <a href="Devoir+Deferred#fail">devoir.Deferred.fail</a>
>
> #### See Also

> * <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>


---

### <a name="fail"></a>member function devoir.Deferred.fail(errorCallback)

> #### Parameters
> * **errorCallback** *(Function)*<br>
>   Callback function to call if deferred is rejected
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred that can be used for chaining. See <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>
> #### Description
> Call *errorCallback* if deferred is rejected
>
> #### See Also

> * <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>


---

### <a name="notification"></a>member function devoir.Deferred.notification(notificationCallback)

> #### Parameters
> * **notificationCallback** *(Function)*<br>
>   Callback function to call if deferred gets a progress notification event
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred that can be used for chaining. See <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>
> #### Description
> Call *notificationCallback* if deferred gets a notification event
>
> #### See Also

> * <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>


---

### <a name="always"></a>member function devoir.Deferred.always(callback[, <i>notificationCallback</i>])

> #### Parameters
> * **callback** *(Function)*<br>
>   Callback function to call if deferred gets resolved or rejected
> * **notificationCallback** <i>(Function)</i><br>
>   Optional. Callback function to call if deferred gets a progress notification event
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred that can be used for chaining. See <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>
> #### Description
> Call *callback* if deferred gets resolved or rejected. Call *notificationCallback* if deferred gets a progress notification
>
> #### See Also

> * <a href="Devoir+Deferred#then">devoir.Deferred.then</a>
>


---

### <a name="resolve"></a>member function devoir.Deferred.resolve([<i>args...</i>])

> #### Parameters
> * **args...** <i>(*)</i><br>
>   Optional. Arguments to resolve this deferred with. These will be passed on to any bound resolve callbacks
>
> #### Return value
> * **return** <i>(undefined)</i><br>
>   None
>
> #### Description
> Resolve this deferred with the arguments provided
>


---

### <a name="reject"></a>member function devoir.Deferred.reject([<i>args...</i>])

> #### Parameters
> * **args...** <i>(*)</i><br>
>   Optional. Arguments to reject this deferred with. These will be passed on to any bound reject callbacks
>
> #### Return value
> * **return** <i>(undefined)</i><br>
>   None
>
> #### Description
> Reject this deferred with the arguments provided
>


---

### <a name="notify"></a>member function devoir.Deferred.notify([<i>args...</i>])

> #### Parameters
> * **args...** <i>(*)</i><br>
>   Optional. Arguments to notify this deferred with. These will be passed on to any bound notification callbacks
>
> #### Return value
> * **return** <i>(undefined)</i><br>
>   None
>
> #### Description
> Notify this deferred with a progress update (usually a Number between 0 and 1, but is not required to be a number)
>


---

### <a name="promise"></a>member function devoir.Deferred.promise()

> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A read-only clone of this deferred
>
> #### Description
> Return a special clone deferred object that can be used as a normal "view" into this deferred, but can not be updated / modified (read only)
>


---

### <a name="status"></a>member function devoir.Deferred.status()

> #### Return value
> * **return** <i>(String)</i><br>
>   "pending" if the deferred is still pending, "fulfilled" if the deferred has been resolved, or "rejected" if the deferred has been rejected
>
> #### Description
> Get the status of this deferred. Can be one of "pending", "fulfilled", or "rejected"
>


---

### <a name="state"></a>member function devoir.Deferred.state()

> #### Return value
> * **return** <i>(String)</i><br>
>   "pending" if the deferred is still pending, "fulfilled" if the deferred has been resolved, or "rejected" if the deferred has been rejected
>
> #### Description
> Alias for <a href="Devoir+Deferred#status">devoir.Deferred.status</a>
>
> #### See Also

> * <a href="Devoir+Deferred#status">devoir.Deferred.status</a>
>


---

### <a name="progress"></a>member function devoir.Deferred.progress()

> #### Return value
> * **return** <i>(*)</i><br>
>   The current progress (usually a Number) of this deferred
>
> #### Description
> Get the progress for this deferred as set by notifications
>
> #### See Also

> * <a href="Devoir+Deferred#notify">devoir.Deferred.notify</a>
>


---

### <a name="proxy"></a>member function devoir.Deferred.proxy(deferred)

> #### Parameters
> * **deferred** *(Deferred)*<br>
>   The deferred to proxy events to
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new Deferred that can be used for chaining
>
> #### Description
> Proxy the resolution / rejection / notifications of this deferred to the deferred specified by *deferred* argument
>
> #### See Also

> * <a href="Devoir+Deferred#resolve">devoir.Deferred.resolve</a>
> * <a href="Devoir+Deferred#reject">devoir.Deferred.reject</a>
> * <a href="Devoir+Deferred#notify">devoir.Deferred.notify</a>
>


---

### <a name="immediate"></a>member function devoir.Deferred.immediate([<i>set</i>])

> #### Parameters
> * **set** <i>(Boolean)</i><br>
>   Optional. If specified, set "immediate" mode according to boolean value. If not specified, return "immediate" mode state
>
> #### Return value
> * **return** <i>(Deferred, Boolean)</i><br>
>   If *set* argument is specified, *this* is returned. If *set* is not specified, return the current "immediate" mode state
>
> #### Description
> Get/Set this deferred's "immediate" mode. In "immediate" mode all callbacks are called immediately, instead of "nextTick", which is the default
>


---

### <a name="raw"></a>member function devoir.Deferred.raw([<i>set</i>])

> #### Parameters
> * **set** <i>(Boolean)</i><br>
>   Optional. If specified, set "raw" mode according to boolean value. If not specified, return "raw" mode state
>
> #### Return value
> * **return** <i>(Deferred, Boolean)</i><br>
>   If *set* argument is specified, *this* is returned. If *set* is not specified, return the current "raw" mode state
>
> #### Description
> Get/Set this deferred's "raw" mode. In "raw" mode all callbacks are called with a single array of arguments as the argument to any callbacks instead of passing arguments as supplied to resolve/reject/notify
>


---

### <a name="static-all"></a>static function devoir.Deferred.all(deferreds)

> #### Parameters
> * **deferreds** *(Deferred)*<br>
>   Array if deferreds to wait on
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred wrapping all deferreds provided by the argument *deferreds*
>
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. If any one of the deferreds is rejected the entire chain is rejected
>


---

### <a name="static-race"></a>static function devoir.Deferred.race(deferreds)

> #### Parameters
> * **deferreds** *(Deferred)*<br>
>   Array if deferreds to wait on
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred wrapping all deferreds provided by the argument *deferreds*
>
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. This deferred will be resolved/rejected as soon as any one of the deferreds is resolved or rejected
>


---

### <a name="static-every"></a>static function devoir.Deferred.every(deferreds)

> #### Parameters
> * **deferreds** *(Deferred)*<br>
>   Array if deferreds to wait on
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new deferred wrapping all deferreds provided by the argument *deferreds*
>
> #### Description
> This will create a new deferred that waits on the status of ALL deferreds passed to it. This deferred will not resolve / reject until ALL deferreds have resolved / rejected. If anyone of the deferreds has been rejected than the whole chain is rejected
>


---

### <a name="static-resolve"></a>static function devoir.Deferred.resolve([<i>args...</i>])

> #### Parameters
> * **args...** <i>(*)</i><br>
>   Optional. Any arguments you wish to resolve the deferred with
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new resolved deferred
>
> #### Description
> Create an immediately resolved deferred with any arguments passed to resolve. This is the same as: `var def = new devoir.Deferred(undefined, {immediate: true});def.resolve(args...);`
>


---

### <a name="static-reject"></a>static function devoir.Deferred.reject([<i>args...</i>])

> #### Parameters
> * **args...** <i>(*)</i><br>
>   Optional. Any arguments you wish to reject the deferred with
>
> #### Return value
> * **return** <i>(Deferred)</i><br>
>   A new rejected deferred
>
> #### Description
> Create an immediately rejected deferred with any arguments passed to reject. This is the same as: `var def = new devoir.Deferred(undefined, {immediate: true});def.reject(args...);`
>


---

