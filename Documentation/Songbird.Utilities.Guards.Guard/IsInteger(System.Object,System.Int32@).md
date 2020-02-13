# IsInteger(System.Object, System.Int32@)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given value to be convertible to int.
## Parameters
|Name|Summary|
|-|-|
|value|The value to be checked.|
|retVal|The converted value.|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` could not be converted to int.

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter your age: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.IsInteger(entry, out int age);  
        //from this point on it is assured that age is initialized to the correct value;  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
