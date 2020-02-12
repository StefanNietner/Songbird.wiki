# Songbird.Utilities.Guards.Guard
Static class for easy to use common guard clauses
## Methods
|Name|Summary|
|-|-|
[NotNull\<T>(T)](NotNull{T}(T))|Checks the given value against NULL, throwing an Exception if the given value is NULL.
[NotNull\<T>(T,System.String)](NotNull{T}(T,System.String))|Checks the given value against NULL and throws an `T:Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException` if true.
[NotNullOrEmpty(System.String)](NotNullOrEmpty(System.String))|Checks the given string to not be NULL or an empty string
[NotNullOrEmpty(System.String,System.String)](NotNullOrEmpty(System.String,System.String))|Checks the given string to not be NULL or an empty string
[NotNullOrWhitespace(System.String)](NotNullOrWhitespace(System.String))|Checks the given string to not be NULL or a whitespace string
[NotNullOrWhitespace(System.String,System.String)](NotNullOrWhitespace(System.String,System.String))|Checks the given string to not be NULL or a whitespace string
[IsInteger(System.Object)](IsInteger(System.Object))|Checks the given value to be convertible to int.
[IsInteger(System.Object,System.String)](IsInteger(System.Object,System.String))|Checks the given value to be convertible to int.
[IsInteger(System.Object,System.Int32@)](IsInteger(System.Object,System.Int32@))|Checks the given value to be convertible to int.
[IsInteger(System.Object,System.String,System.Int32@)](IsInteger(System.Object,System.String,System.Int32@))|Checks the given value to be convertible to int.
[IsInRange(System.Int32,System.Int32,System.Int32)](IsInRange(System.Int32,System.Int32,System.Int32))|Checks the given value to be between the given constraints.
[IsInRange(System.Int32,System.Int32,System.Int32,System.String)](IsInRange(System.Int32,System.Int32,System.Int32,System.String))|Checks the given value to be between the given constraints.
[IsPositive(System.Int32)](IsPositive(System.Int32))|Checks the given `value` to be positive, throwing an Exception if it is not.
[IsPositive(System.Int32,System.String)](IsPositive(System.Int32,System.String))|Checks the given `value` to be positive, throwing an Exception if it is not.
