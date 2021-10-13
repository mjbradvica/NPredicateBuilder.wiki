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
```

Orders are tested the exact same way...

```csharp
    [TestClass]
    public class PersonOrderTests
    {
        private PersonOrders _order;

        [TestMethod]
        public void ByName_OrdersCorrectly()
        {
            var bob = new Person { Name = "Bob" };
            var billy = new Person { Name = "Billy" };

            var people = new List<Person>
            {
                bob, billy
            };

            _order = new PersonOrders().ByName();

            var result = people
                .AsQueryable()
                .NPredicateBuilderOrder(_order).ToList();

            Assert.AreEqual(billy, result.First());
        }

        [TestMethod]
        public void ByAge_OrdersCorrectly()
        {
            var billy = new Person { Name = "Billy", Age = 10 };
            var olderBilly = new Person { Name = "Billy", Age = 14 };

            var people = new List<Person>
            {
                olderBilly, billy
            };

            _order = new PersonOrders().ByName().ThenByAge();

            var result = people
                .AsQueryable()
                .NPredicateBuilderOrder(_order).ToList();

            Assert.AreEqual(olderBilly, result.Last());
        }
    }
```