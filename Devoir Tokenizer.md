## <a name="Tokenizer"></a>Class devoir.Tokenizer

### <a name="constructor"></a>member function devoir.Tokenizer.constructor([<i>options</i>])

> #### Parameters
> * **options** <i>(Object)</i><br>
>   Optional. Options object. Acceptable properties are:<br>
>    * **skipWS** = false: If true ignore whitespace completely
>    * **tokenTypes** = (default token types): User specified token types. This is an object, whose keys are the name of the "type" specified. Each sub-object contains at least an "order", and a "pattern" property:<br>
>      * **order**: Numerical order of token type. Token types are sorted by this order (desc) before parsing.
>      * **pattern**: RegExp or function for pattern matching. Note: <a href="Devoir+Tokenizer#parse">devoir.Tokenizer.parse</a> internally uses RegExp.exec and tests the offset of each match, meaning all RegExp instances used in pattern matching MUST have the global flag set. If this is a function it takes three arguments: input, offset, lastToken and must return an array for any successful match, or falsy for any non-match.
>      * **success** (optional): A function to call upon successful match. The arguments to this function are provided as the array returned from a *pattern* match. If the return value is not an object, it will be used as the "value" property of the parsed token. If the return value IS an object, it will be used AS the parsed token (type, offset and other properties will be added by the parser).
>      * **fail** (optional): A function to call when the match fails
>    * All other properties are added to "this" context of the Tokenizer and parser, and are visible inside each token type pattern matcher.
>
> #### Return value
> * **return** <i>(Tokenizer)</i><br>
>   A new Tokenizer instance, ready for parsing
>
> #### Description
> The Tokenizer class assists in string parsing by converting strings to arrays of tokens. Tokens consist of a
> token type, an offset, and optionally one or more values. The Tokenizer has built in helpers for parsing strings, numbers, whitespace, etc...
> New token "type" parsers can easily be added by the user via RegExp or function.
> The Tokenizer works by running parts of any provided string through all available
> token "types" until it finds a match. Tokens "types" are tested against the input string in a specified order.
>
> #### Examples
> ```javascript
> var tokenizer = new devoir.Tokenizer({
>  skipWS: false,
>  tokenTypes: {
>    'MyCustomHelloTokenType': {
>      order: 0, //test our token type before any other token type is tested
>      pattern: function(input, offset) {
>        //Match any "hello" as a "MyCustomHelloTokenType" token
>        if (input.substr(offset, 5).toLowerCase() === 'hello')
>          return ['hello'];
>      }
>    },
>    'MyCustomCurlyBraceTokenType': {
>      order: 1,
>      pattern: /\{([^}]+?)\}/g, //Match anything inside curly braces
>      success: function(fullMatch, insideMatch) {
>        //Instead of using the "fullMatch" for the token value, use what is inside the curly braces
>        return {
>          value: insideMatch,
>          rawValue: fullMatch
>        };
>      }
>    },
>    'MyCustomWhitespaceSkipper': {
>      order: 2,
>      pattern: /\s+/g,
>      success: function() {
>        //Don't add this token to the final output
>        return this.skip();
>      }
>    },
>    'MyCustomAbortOperation': {
>      order: 3,
>      pattern: /<<<end>>>/g,
>      success: function() {
>        //Any time we match an "<<<end>>>" in our input, immediately
>        //abort all remaining parsing
>        return this.abort();
>      }
>    }
>  }
> });
> var tokens = tokenizer.parse("some stuff hello {value here} more stuff <<<end>>> none of this will ever be reached by the parser");
> ```
>


---

### <a name="match"></a>member function devoir.Tokenizer.match(offset, match[, <i>skipTypes</i>[, <i>caseInsensitive</i>]])

> #### Parameters
> * **offset** *(Number)*<br>
>   Offset into parsed tokens to start matching at
> * **match** *(String, Array)*<br>
>   String value, or Array of tokens to match against. If a string is specified, each token.value is added to a string and tested against *match* for a match. If an array is specified, the array must contain an object or a function at each index; each object must the keys you wish to match against (such as "type", and/or "value", etc...) to match each token against. If a function is found, it is called with a single argument "token"; the match will fail if anything other than "true" is returned
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of string will be skipped during the match
> * **caseInsensitive** <i>(Boolean)</i><br>
>   Optional. If true, match will be case insensitive (only applies to String *match* matches)
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if match was successful, false otherwise
>
> #### Description
> Match parsed tokens, starting at offset, skipping any token "types" specified in *skipTypes*
>
> #### Examples
> ```javascript
> var tokenizer = new devoir.Tokenizer({
>  skipWS: false
> });
> tokenizer.parse("hello = world");
> //Test match, skipping WhiteSpace tokens
> tokenizer.match(0, "hello=world", ['WhiteSpace']); //true
> tokenizer.match(0, [
>  {
>    type: 'Identifier',
>    value: 'hello'
>  },
>  {
>    type: 'Punctuation',
>    value: '='
>  },
>  {
>    type: 'Identifier',
>    value: 'world'
>  }
> ], ['WhiteSpace']); //true
> ```
>


---

### <a name="matchTokens"></a>member function devoir.Tokenizer.matchTokens(tokens, match[, <i>skipTypes</i>[, <i>caseInsensitive</i>[, <i>offset</i>]]])

> #### Parameters
> * **tokens** *(Array)*<br>
>   Array of tokens to match against
> * **match** *(String, Array)*<br>
>   String value, or Array of tokens to match against. If a string is specified, each token.value is added to a string and tested against *match* for a match. If an array is specified, the array must contain an object or a function at each index; each object must the keys you wish to match against (such as "type", and/or "value", etc...) to match each token against. If a function is found, it is called with a single argument "token"; the match will fail if anything other than "true" is returned
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of string will be skipped during the match
> * **caseInsensitive** <i>(Boolean)</i><br>
>   Optional. If true, match will be case insensitive (only applies to String *match* matches)
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into array to start matching
>
> #### Return value
> * **return** <i>(Boolean)</i><br>
>   True if match was successful, false otherwise
>
> #### Description
> Match parsed tokens, skipping any token "types" specified in *skipTypes*. This is the same as <a href="Devoir+Tokenizer#match">devoir.Tokenizer.match</a> except the tokens are provided via *tokens* argument instead of using the tokens gathered by the parser
>


---

### <a name="join"></a>member function devoir.Tokenizer.join([<i>startOffset</i>[, <i>endOffset</i>[, <i>skipTypes</i>]]])

> #### Parameters
> * **startOffset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start joining<br><br>
>   *Default value = 0*
> * **endOffset** <i>(Number)</i><br>
>   Optional. Non-inclusive offset into tokens array to stop joining<br><br>
>   *Default value = (end of token array)*
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of strings will be skipped during the match
>
> #### Return value
> * **return** <i>(String)</i><br>
>   All tokens(.value || .rawValue) joined into a string
>
> #### Description
> Join all token "value"s (or "rawValue"s if value doesn't exist) specified by range into a single String
>


---

### <a name="joinTokens"></a>member function devoir.Tokenizer.joinTokens(tokens[, <i>startOffset</i>[, <i>endOffset</i>[, <i>skipTypes</i>]]])

> #### Parameters
> * **tokens** *(Array)*<br>
>   Array of tokens to join
> * **startOffset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start joining<br><br>
>   *Default value = 0*
> * **endOffset** <i>(Number)</i><br>
>   Optional. Non-inclusive offset into tokens array to stop joining<br><br>
>   *Default value = (end of token array)*
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of strings will be skipped during the match
>
> #### Return value
> * **return** <i>(String)</i><br>
>   All tokens(.value || .rawValue) joined into a string
>
> #### Description
> Join all token "value"s (or "rawValue"s if value doesn't exist) specified by range into a single String. This is the same as <a href="Devoir+Tokenizer#join">devoir.Tokenizer.join</a> except the tokens are provided via the *tokens* argument
>


---

### <a name="get"></a>member function devoir.Tokenizer.get(count[, <i>offset</i>[, <i>skipTypes</i>]])

> #### Parameters
> * **count** *(Number)*<br>
>   Number of tokens to retrieve
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start. A negative offset starts from the end of the token array and moves backwards. -0 is the last token in the array.<br><br>
>   *Default value = 0*
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of strings will be skipped
>
> #### Return value
> * **return** <i>(Array)</i><br>
>   Array of tokens
>
> #### Description
> Get *count* number of tokens starting from *offset*. A negative *offset* gets the tokens starting from the end of the token array and working backwards; -0 is the last token in the array.
>


---

### <a name="getTokens"></a>member function devoir.Tokenizer.getTokens(tokens, count[, <i>offset</i>[, <i>skipTypes</i>]])

> #### Parameters
> * **tokens** *(Array)*<br>
>   Tokens to retrieve from
> * **count** *(Number)*<br>
>   Number of tokens to retrieve
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start. A negative offset starts from the end of the token array and moves backwards. -0 is the last token in the array.<br><br>
>   *Default value = 0*
> * **skipTypes** <i>(Array of String)</i><br>
>   Optional. If specified, any "type" string in this array of strings will be skipped
>
> #### Return value
> * **return** <i>(Array)</i><br>
>   Array of tokens
>
> #### Description
> Get *count* number of tokens starting from *offset*. A negative *offset* gets the tokens starting from the end of the token array and working backwards; -0 is the last token in the array.
> This is the same as <a href="Devoir+Tokenizer#get">devoir.Tokenizer.get</a> except the tokens are provided via the *tokens* array instead of from the parser
>


---

### <a name="indexOf"></a>member function devoir.Tokenizer.indexOf(types[, <i>offset</i>])

> #### Parameters
> * **types** *(Array of String)*<br>
>   Types of tokens to stop at. If any type starts with an exclamation point (i.e. "!WhiteSpace"), then the match will be negated (i.e "!WhiteSpace" will match anything other than "WhiteSpace")
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start. A negative offset starts from the end of the token array and moves backwards. -0 is the last token in the array.<br><br>
>   *Default value = 0*
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Absolute offset where match is found, or -1 if no match is found
>
> #### Description
> Return the absolute offset into the tokens array for any token matching any one of *types*
>


---

### <a name="indexOfTokens"></a>member function devoir.Tokenizer.indexOfTokens(tokens, types[, <i>offset</i>])

> #### Parameters
> * **tokens** *(Array)*<br>
>   Array of tokens to search
> * **types** *(Array of String)*<br>
>   Types of tokens to stop at. If any type starts with an exclamation point (i.e. "!WhiteSpace"), then the match will be negated (i.e "!WhiteSpace" will match anything other than "WhiteSpace")
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into tokens array to start. A negative offset starts from the end of the token array and moves backwards. -0 is the last token in the array.<br><br>
>   *Default value = 0*
>
> #### Return value
> * **return** <i>(Number)</i><br>
>   Absolute offset where match is found, or -1 if no match is found
>
> #### Description
> Return the absolute offset into the *tokens* array for any token matching any one of *types*. This is the same as <a href="Devoir+Tokenizer#indexOf">devoir.Tokenizer.indexOf</a> except the tokens are provided via the *tokens* argument instead of via the parser
>


---

### <a name="parse"></a>member function devoir.Tokenizer.parse(input[, <i>offset</i>[, <i>tokenTypes</i>]])

> #### Parameters
> * **input** *(String)*<br>
>   String to parse
> * **offset** <i>(Number)</i><br>
>   Optional. Offset into string to start parsing<br><br>
>   *Default value = 0*
> * **tokenTypes** <i>(Array)</i><br>
>   Optional. Token types to use **instead** of token types Tokenizer was constructed with
>
> #### Return value
> * **return** <i>(Array)</i><br>
>   Array of parsed tokens
>
> #### Description
> Parse an *input* string and convert it into an array of tokens
>


---

