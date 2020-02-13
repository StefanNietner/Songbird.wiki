# IsPositive(System.Int32, System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given `value` to be positive, throwing an Exception if it is not.
## Parameters
|Name|Summary|
|-|-|
|value|The value to be checked.|
|message|The given error message.|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` is negative.

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter your age: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.IsInteger(value, "Please enter a valid age.", out int age);  
        Guard.IsPositive(age);  
        //from this point on it is assured that age is initialized with a valid value  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
