# IsNegative(System.Int32)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given `value` to be negative, throwing an Exception if it is not.
## Parameters
|Name|Summary|
|-|-|
|value|The value to be checked.|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` is positive. 0 is considered positive.

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter a negative integer: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.IsInteger(value, out int value);  
        Guard.IsNegative(value);  
        //from this point on it is assured that age is initialized with a valid value  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
