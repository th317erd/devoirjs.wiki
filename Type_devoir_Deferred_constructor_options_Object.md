### <a href="Type_devoir_Deferred_constructor_options_Object.md#type-Object"></a>(Object) parameter options

 * **raw** (<i>false</i>): if true, deferred resolution arguments will be passed as a single array to any bound resolution / rejection listeners. By default resolution arguments will be passed directly to any bound listeners in the order provided to "resolve"
 * **immediate** (<i>false</i>): if true, this deferred will call its callback immediately, and also call any listeners immediately upon resolution / rejection. Default is to call callback and listeners on "nextTick"

