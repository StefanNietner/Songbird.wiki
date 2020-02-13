# IsInRange(System.Int32, System.Int32, System.Int32, System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given value to be between the given constraints.
## Parameters
|Name|Summary|
|-|-|
|value|The value to be checked.|
|lower|The lower constraint.|
|upper|The upper constraint.|
|message|The custom error message|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` was lower than `lower` or greater than `upper`

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter a year: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.IsInteger(value, "Please enter a valid year.", out int year);  
        Guard.IsInRange(year, 1900, 2100);  
        //from this point on it is assured that year is less than 1900 and greater than 2100;  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
