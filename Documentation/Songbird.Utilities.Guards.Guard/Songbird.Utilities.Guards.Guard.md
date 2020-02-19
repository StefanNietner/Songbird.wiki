# Songbird.Utilities.Guards.Guard
Static class for easy to use common guard clauses
## Methods
|Name|Summary|
|-|-|
[NotNull\<T>(T)](NotNull{T}(T))|Checks the given value against NULL, throwing an Exception if the given value is NULL.
[NotNull\<T>(T, System.String)](NotNull{T}(T,System.String))|Checks the given value against NULL and throws an `T:Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException` if true.
[NotNullOrEmpty(System.String)](NotNullOrEmpty(System.String))|Checks the given string to not be NULL or an empty string
[NotNullOrEmpty(System.String, System.String)](NotNullOrEmpty(System.String,System.String))|Checks the given string to not be NULL or an empty string
[NotNullOrWhitespace(System.String)](NotNullOrWhitespace(System.String))|Checks the given string to not be NULL or a whitespace string
[NotNullOrWhitespace(System.String, System.String)](NotNullOrWhitespace(System.String,System.String))|Checks the given string to not be NULL or a whitespace string
[IsInteger(System.Object)](IsInteger(System.Object))|Checks the given value to be convertible to int.
[IsInteger(System.Object, System.String)](IsInteger(System.Object,System.String))|Checks the given value to be convertible to int.
[IsInteger(System.Object, System.Int32@)](IsInteger(System.Object,System.Int32@))|Checks the given value to be convertible to int.
[IsInteger(System.Object, System.String, System.Int32@)](IsInteger(System.Object,System.String,System.Int32@))|Checks the given value to be convertible to int.
[IsInRange(System.Int32, System.Int32, System.Int32)](IsInRange(System.Int32,System.Int32,System.Int32))|Checks the given value to be between the given constraints.
[IsInRange(System.Int32, System.Int32, System.Int32, System.String)](IsInRange(System.Int32,System.Int32,System.Int32,System.String))|Checks the given value to be between the given constraints.
[IsPositive(System.Int32)](IsPositive(System.Int32))|Checks the given `value` to be positive, throwing an Exception if it is not.
[IsPositive(System.Int32, System.String)](IsPositive(System.Int32,System.String))|Checks the given `value` to be positive, throwing an Exception if it is not.
[IsNegative(System.Int32)](IsNegative(System.Int32))|Checks the given `value` to be negative, throwing an Exception if it is not.
[IsNegative(System.Int32, System.String)](IsNegative(System.Int32,System.String))|Checks the given `value` to be negative, throwing an Exception if it is not.
[IsLessThan(System.Int32, System.Int32)](IsLessThan(System.Int32,System.Int32))|Checks the given `value` to be less than the given `limit`, throwing an Exception if it is not.
[IsLessThan(System.Int32, System.Int32, System.String)](IsLessThan(System.Int32,System.Int32,System.String))|Checks the given `value` to be less than the given `limit`, throwing an Exception if it is not.
[IsGreaterThan(System.Int32, System.Int32)](IsGreaterThan(System.Int32,System.Int32))|Checks the given `value` to be greater than the given `limit`, throwing an Exception if it is not.
[IsGreaterThan(System.Int32, System.Int32, System.String)](IsGreaterThan(System.Int32,System.Int32,System.String))|Checks the given `value` to be greater than the given `limit`, throwing an Exception if it is not.
[CustomGuard\<TInput, TResult>(TInput, System.Func{TInput, System.Boolean}, System.Func{TResult}, System.Func{TResult})](CustomGuard{TInput,TResult}(TInput,System.Func{TInput,System.Boolean},System.Func{TResult},System.Func{TResult}))|Performs the specified `check` on the given `value`. Executing the `onSuccess` function if it passes, otherwise executing the `onFailure` function.
[CustomGuard\<TInput>(TInput, System.Func{TInput, System.Boolean})](CustomGuard{TInput}(TInput,System.Func{TInput,System.Boolean}))|Performs the specified `check` on the given `value`. Throwing an exception if the check fails.
[CustomGuard\<TInput>(TInput, System.Func{TInput, System.Boolean}, System.String)](CustomGuard{TInput}(TInput,System.Func{TInput,System.Boolean},System.String))|Performs the specified `check` on the given `value`. Throwing an exception with the given `message` if the check fails.
[CustomGuard\<TInput, TResult>(TInput, System.Func{TInput, System.Boolean}, System.Func{TResult})](CustomGuard{TInput,TResult}(TInput,System.Func{TInput,System.Boolean},System.Func{TResult}))|Performs the specified `check` on the given `value`. Executing the `onSuccess` function if it passes, otherwise throwing an exception.
[CustomGuard\<TInput, TResult>(TInput, System.Func{TInput, System.Boolean}, System.Func{TResult}, System.String)](CustomGuard{TInput,TResult}(TInput,System.Func{TInput,System.Boolean},System.Func{TResult},System.String))|Performs the specified `check` on the given `value`. Executing the `onSuccess` function if it passes, otherwise throwing an exception with the given `message`.
