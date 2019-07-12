## Testing

Similar to queries and orders, we can easily test our projections...

Our Person class:
```csharp
public class Person
{
     public Guid Id { get; set; }
     public string FirstName { get; set; }
     public string LastName { get; set; }
     public int Age { get; set; }
}
```

That we want to map to an PersonDto...
```csharp
public class PersonDto
{
     public Guid Id { get; set; }
     public string FullName { get; set; }
     public bool IsAdult { get; set; }
}
```

Using our Projection...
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

We would write our test as the following...
```csharp
[TestClass]
public class PersonProjectionTests
{
     [TestMethod]
     public void ToPersonDto_ProjectsCorrectly()
     {
           var person = new Person
           {
                Id = Guid.NewGuid(),
                FirstName = "Bob",
                LastName = "Bobbert",
                Age = 25
           }; 
           var projection = PersonProjections.ToPersonDto();
 
           var dto = projection.Compile().Invoke(person);

           Assert.AreEqual(person.Id, dto.Id);
           Assert.AreEqual("Bob Bobber", dto.FullName);
           Assert.IsTrue(dto.Age);
     }
}


