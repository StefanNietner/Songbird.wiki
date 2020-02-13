# NotNullOrWhitespace(System.String)
Contained in [Songbird.Utilities.Guards.Guard](Songbird.Utilities.Guards.Guard)

Checks the given string to not be NULL or a whitespace string
## Parameters
|Name|Summary|
|-|-|
|value|The string to be checked|
## Exceptions
Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException  
`value` was NULL or whitespace.

## Example
```c#  
//param coming from outside source  
public static void Main(string[] args)  
{  
    Console.Write("Enter your name: ");  
    try  
    {  
        string entry = Console.ReadLine();  
        Guard.NotNullOrWhitespace(entry);  
        //from this point on it is assured that entry has a value;  
    }  
    catch(GuardClauseViolationException ex)  
    {  
        //ErrorHandling here  
    }  
}  
```
