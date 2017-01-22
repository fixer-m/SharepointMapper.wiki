## Mapping Examples
Your entity classes should implement interface ISharepointItem.

### Mapping list to entity
You can map List to entity class by Name or Guid via SharepointList attribute.  
```csharp
[SharepointList("CustomersListName")]
class Customers : ISharepointItem`
```
### Mapping field to property 
You can map Sharepoint field to property by InternalName via SharepointField attribute.  
Shmapper supports almost every field type available.  
```csharp
[SharepointField("TitleInternalName")]
public string Title { get; set; }
```
For best perfomance property type should be equivavalent to Sharepoint data type.  
But you can map string property fo Numeric value in Sharepoint. 

### Mapping complex field types
To map complex data types, use second parameter of SharepointField:  
BindData.LookupId - to map LookupId of field  
BindData.LookupValue - to map LookupValue of field  
```csharp
[SharepointField("Customer", BindData.LookupId)]
public int CustomerId { get; set; }

[SharepointField("Customer", BindData.LookupValue)]
public string CustomerName { get; set; }
```