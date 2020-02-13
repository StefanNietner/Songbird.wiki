# GuardClauseViolationException Constructors
Constructors of the [Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException](Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException) class.
## GuardClauseViolationException()
Instantiates a new instance of the GuardClauseViolationException class with a default error message.
## GuardClauseViolationException(System.String)
Instantiates a new instance of the GuardClauseViolationException class with a specified error message.
## Parameters
|Name|Summary|
|-|-|
|message|The specified error message|
## GuardClauseViolationException(System.String, System.Exception)
Instantiates a new instance of the GuardClauseViolationException class with a specified error message and a reference to the inner exception that caused this.
## Parameters
|Name|Summary|
|-|-|
|message|The specified error message|
|innerException|The exception that is the cause of the current exception, or a null reference if no inner exception is specified.|
## GuardClauseViolationException(System.Runtime.Serialization.SerializationInfo, System.Runtime.Serialization.StreamingContext)
Initializes a new instance of the GuardClauseViolationException class with serialized data
## Parameters
|Name|Summary|
|-|-|
|info|The System.Runtime.Serialization.SerializationInfo that holds the serialized object data about the exception being thrown.|
|context|The System.Runtime.Serialization.StreamingContext that contains contextual information about the source or destination.|
## Exceptions
System.ArgumentNullException  
`info` is null.

System.Runtime.Serialization.SerializationException  
The class name is null or System.Exception.HResult is zero (0)

