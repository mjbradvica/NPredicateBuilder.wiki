## Testing  

The biggest advantage to using NPredicateBuilder is the ability to test any statement individually. Unit testing is very simple and tests are easy to understand.  

The following is a NUnit example using the classes above:

```csharp
[TestClass]
public class PersonQueryTests
{
     private readonly List<Person> _people;

     [TestMethod]
     public void AndWithId_Returns_CorrectPerson()
     {
           var correctId = Guid.NewGuid();
           var firstPerson = new Person { Id = correctId };
           var secondPerson = new Person { Id = Guid.NewGuid() };
           
           _people = new List<Person> { firstPerson, secondPerson };

           var query = new PersonQueries().AndWithId(correctId);
           var results = _people.AsQueryable().Where(query.SearchExpression);

           Assert.AreEqual(1, results.Count());
           Assert.AreEqual(correctId, results.First().Id);
     }

     [TestMethod]
     public void AndFirstNameIsBob_Returns_CorrectPerson()
     {
           var correctName = "Bob";
           var firstPerson = new Person { Name = correctName };
           var secondPerson = new Person { Name = "notBobby" };
           
           _people = new List<Person> { firstPerson, secondPerson };

           var query = new PersonQueries().AndFirstNameIsBob();
           var results = _people.AsQueryable().Where(query.SearchExpression);

           Assert.AreEqual(1, results.Count());
           Assert.AreEqual(correctName, results.First().FirstName);
     }
}

