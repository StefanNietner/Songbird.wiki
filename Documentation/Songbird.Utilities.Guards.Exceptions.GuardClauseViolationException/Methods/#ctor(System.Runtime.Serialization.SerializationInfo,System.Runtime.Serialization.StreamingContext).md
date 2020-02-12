# #ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)
Contained in [Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException](Songbird.Utilities.Guards.Exceptions.GuardClauseViolationException)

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

