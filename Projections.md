## Usage  

A projection is the equivalent to a LINQ Select statement, you will create a type of Expression<Func<TIn, TOut>> that will convert from one type to another. Using the same Person class:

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
var query = new NameQueries().AndFirstNameIsBob();
var result = predicateBuilder.EntitiesList(query, PersonProjections.ToPersonDto());
```