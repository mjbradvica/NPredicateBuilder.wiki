## Usage  

A projection, or Select statement applies a transformation to an IEnumerable<TIn> that will return an IEnumerable<TOut>. Simplifying our query projections is very easy, you will create a type of Expression<Func<TIn, TOut>> that will convert from one type to another. Similar to how we made our Filters and Orders easier to understand testable, and modular, we are now doing the same for projections. Please note that you can simplifly projections this way without NPredicateBuilder. Using the same Person class:

```csharp
public class Person
{
     public Guid Id { get; set; }
     public string FirstName { get; set; }
     public string LastName { get; set; }
     public int Age { get; set; }
}
```

If we wanted to project this into a new object...

```csharp
public class PersonDto
{
     public Guid Id { get; set; }
     public string FullName { get; set; }
     public bool IsAdult { get; set; }
}
```

We could create a Projections class...

```csharp
public static class PersonProjections
{
     public static Expression<Func<Person, PersonDto> ToPersonDto()
     {
          return person => new PersonDto
          {
               Id = person.Id,
               FullName = person.FirstName + " " + person.LastName,
               IsAdult = person.Age >= 18
          };
     }
}
```

We can just pass the projection into the end of a query...

```csharp
var context = new DatabaseContext();

var result = context.People
                    .NPredicateBuilderWhere(query)
                    .NPredicateBuilerOrder(order)
                    .Select(PeopleProjections.ToPeopleDto());
```

Note: Just remember that for LINQ-To-Enties, the object you project to must have a public parameterless constructor, and public setters. 