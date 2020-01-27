The update of an entity in the database uses CrudServices's `UpdateAndSave` method.
In web applications this has a typical two-stage update consisting of
1. `ReadSingle<EntityOrDto>(key)` to show the user the current state, some of which will be editable.
2. `UpdateAndSave(Data)` or `UpdateAndSave(JsonPatchDocument)` to update the entity.

The RazorAppPage application contains multiple examples of the use of the `UpdateAndSave` method:
### Updates of DDD-styled entity classes
- [Pages/Home/ChangePubDate](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/RazorPageApp/Pages/Home/ChangePubDate.cshtml.cs) - updates book's PublishedOn property.
- [Pages/Home/AddReview](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/RazorPageApp/Pages/Home/AddReview.cshtml.cs) - adds a new review to the book.
- [Pages/Home/AddPromotion](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/RazorPageApp/Pages/Home/AddPromotion.cshtml.cs) - adds/updates a price promotion on a book.
- [Pages/Home/RemovePromotion](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/RazorPageApp/Pages/Home/RemovePromotion.cshtml.cs) - removes a price promotion on a book (**See note 4**).
### Updates of standard-styled entity classes
- [Pages/Authors/Edit](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/RazorPageApp/Pages/Authors/Edit.cshtml.cs) - updates an `Author` entity using the AutoMapper Save mapping.

### Example of JSON Patch
See article [Pragmatic Domain-Driven Design: supporting JSON Patch in Entity Framework Core](https://www.thereformedprogrammer.net/pragmatic-domain-driven-design-supporting-json-patch-in-entity-framework-core/) for more on this.


**Potential security issue with standard-styled entity classes**  
For standard-styled entity classes, or any updates done by AutoMapper it is really important to use the
`[ReadOnly(true)]` attribute to mark those properties you DON'T want updated in the database (see 
[this doc](https://github.com/JonPSmith/EfCore.GenericServices/wiki/GenericServices-and-DTOs#readonlytrue---tells-genericservices-which-properties-are-only-for-read-not-write)).  
Otherwise **you have a vulnerability**, as the values that you showed but didn't expect to change, like the title, could be changed by someone hacking the HTTP request.

*NOTE: You do not need `[ReadOnly(true)]` when using DDD-styled entity classes.*

## Notes
1. If the entity class has any methods that return `void` or `IStatusGeneric` then it will look at these to do the update. Otherwise it tries to use AutoMapper.
2. If there are methods in the entity it will try to match the DTOs name, (minus a 
[set of possible DTO endings](https://github.com/JonPSmith/EfCore.GenericServices/blob/master/GenericServices/Internal/Decoders/DecodedDto.cs#L197)) with a method. If there is a match it will set this as the default method to use.
3. You can state exactly what type/name of method/AutoMapper you want to use, by providing a second parameter to the command, e.g. `_service.UpdateAndSave(Data, "UpdatePublishedOn")`. This is useful if there are multiple methods that will match the DTO non-read-only properties (*See [How GenericServices matches a DTO to a DDD method](https://github.com/JonPSmith/EfCore.GenericServices/wiki/DDD-entity-patterns#how-genericservices-matches-a-dto-to-a-ddd-method) for more on this)*.  
The options for the second parameter are:
   - **methodName** - use a specific named static method, e.g. "AddPromotion"
   - **methodName(n)** - use a specific named static method with n parameters, e.g. "AddPromotion(3)"
   - **AutoMapper** - use AutoMapper's save mapping to copy the DTO into the entity
4. For methods with no parameters, e.g. `RemovePromotion()` method in `Book` entity, you must define the method name either by:
   - Creating a DTO name that will select the method (see note 2)
   - Providing a second parameter of the call, e.g. `_service.UpdateAndSave(Data, "RemovePromotion")`
   - or by providing a PerDtoConfig to the DTO with the `UpdateMethod` overriden with the name.


