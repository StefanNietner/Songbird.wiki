# CustomGuard\<TInput, TResult>(TInput, System.Func{TInput, System.Boolean}, System.Func{TResult}, System.Func{TResult})
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Performs the specified `check` on the given `value`. Executing the `onSuccess` function if it passes, otherwise executing the `onFailure` function.
## Type parameters
|Name|Summary|
|-|-|
|TInput|The type of the `value` to be checked.|
|TResult|The return type of `onSuccess` and `onFailure` for further processing.|
## Parameters
|Name|Summary|
|-|-|
|value|The value to check.|
|check|The check to perform.|
|onSuccess|The success response.|
|onFailure|The failure response.|
## Returns
value of type `TResult` returned by `onSuccess` and `onFailure`.
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`check`, `onSuccess` or `onFailure` is null

## Example
```c#  
//param coming from outside source  
public bool Validate(ComplexObject input)  
{  
    var isValid = Guard.CustomGuard(input, c=>c.IsValidState(), () => true, () => false);   
    if(isValid)  
    {  
        //from this point on it is assured that input is in a valid state  
    }  
}  
```
