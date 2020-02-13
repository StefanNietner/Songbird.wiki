# IsGreaterThan(System.Int32, System.Int32, System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given `value` to be greater than the given `limit`, throwing an Exception if it is not.
## Parameters
|Name|Summary|
|-|-|
|value|The value to be checked.|
|limit|The limit to be checked against.|
|message|The given error message.|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` is less or equal to `limit`.

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter a number above 5: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.IsInteger(value, out int value);  
        Guard.IsLessThan(value, 5, "Please enter a valid value.");  
        //from this point on it is assured that age is initialized with a valid value  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
