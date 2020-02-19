# CustomGuard\<TInput, TResult>(TInput, System.Func{TInput, System.Boolean}, System.Func{TResult}, System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Performs the specified `check` on the given `value`. Executing the `onSuccess` function if it passes, otherwise throwing an exception with the given `message`.
## Type parameters
|Name|Summary|
|-|-|
|TInput|The type of the `value` to be checked.|
|TResult|The return type of `onSuccess`for further processing.|
## Parameters
|Name|Summary|
|-|-|
|value|The value to check.|
|check|The check to perform.|
|onSuccess|The success response.|
|message|The error message.|
## Returns
value of type `TResult` returned by `onSuccess`.
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`check`, `onSuccess` is null

## Example
```c#  
//param coming from outside source  
public bool Validate(ComplexObject input)  
{  
    try  
    {  
        var isValid = Guard.CustomGuard(input, c=>c.IsValidState(), () => true, "Input is not in a valid state.");   
        if(isValid)  
        {  
            //from this point on it is assured that input is in a valid state  
        }  
    }catch(GuardClauseViolationException ex)  
    {  
        //Errorhandling here  
    }  
}  
```
