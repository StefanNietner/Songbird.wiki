# CustomGuard\<TInput>(TInput, System.Func{TInput, System.Boolean}, System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Performs the specified `check` on the given `value`. Throwing an exception with the given `message` if the check fails.
## Type parameters
|Name|Summary|
|-|-|
|TInput|The type of the `value` to be checked.|
## Parameters
|Name|Summary|
|-|-|
|value|The value to check.|
|check|The check to perform.|
|message|The error message.|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`check` is null or fails.

## Example
```c#  
//param coming from outside source  
public bool Validate(ComplexObject input)  
{  
    try  
    {  
        Guard.CustomGuard(input, c=>c.IsValidState(), "Input is not in a valid state.");   
        //from this point on it is assured that input is in a valid state  
    }catch(GuardClauseViolationException ex)  
    {  
        //Errorhandling here  
    }  
}  
```
