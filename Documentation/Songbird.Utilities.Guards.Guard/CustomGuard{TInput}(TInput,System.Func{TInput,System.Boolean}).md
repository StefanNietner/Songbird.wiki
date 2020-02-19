# CustomGuard\<TInput>(TInput, System.Func{TInput, System.Boolean})
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Performs the specified `check` on the given `value`. Throwing an exception if the check fails.
## Type parameters
|Name|Summary|
|-|-|
|TInput|The type of the `value` to be checked.|
## Parameters
|Name|Summary|
|-|-|
|value|The value to check.|
|check|The check to perform.|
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
        Guard.CustomGuard(input, c=>c.IsValidState());   
        //from this point on it is assured that input is in a valid state  
    }catch(GuardClauseViolationException ex)  
    {  
        //Errorhandling here  
    }  
}  
```
