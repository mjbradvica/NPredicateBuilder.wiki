## Overview  

NPredicateBuilder is a library that allows you to build dynamic queries for Entity Framework that are built to be easily testable, and to reduce boiler plate code in repositories/DALs. 

## Dependencies  

Depending on if you are targeting EF6 or EFCore, NPredicateBuilder will have a dependency on which version you are using. NPredicateBuilder also has a dependency on the LinqKit library to allow queries to work properly in Entity Framework, to learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation  



## Queries  

Queries are constructed from the BaseQuery class. There are the equivalent on a LINQ Where clause and consist of predicates that may be chained together. NPredicateBuilder allows you to test each clause individually. You create a separate class for each ```DBSet<T>``` entity where T is the type you want to query against. 

### Example  

Assuming I had a person class that consisted of the following:  

```csharp
public class Person
{
     public Guid Id { get; set; }
     public string FirstName { get; set; }
     public string LastName { get; set; }
     public int Age { get; set; }
}
```

I would derive from the BaseQuery class and construct my queries like so:  

```csharp
public class PersonQueries : BaseQuery<Person>
{
     public PersonQueries AndWithId(Guid id)
     {
         AddAndCriteria(x => x.Id == id);
         return this;
     }

     public PersonQueries AndFirstNameIsBob()
     {
         AddAndCriteria(x => x.FirstName == "Bob");
         return this;
     }

     public PersonQueries OrAgeGreaterThanOrEqualToTwenty()
     {
         AddOrCriteria(x => x.Age >= 20);
         return this;
     }

     public PersonQueries OrAgeLessThanOrEqualTo(int age)
     {
         AddOrCriteria(x => x.Age <= age);
         return this;
     }

}  
```  

The ```return this;``` allows you to use the query in a Fluent API when constructing a query that contains many clauses. Please note that any expression that you query against must translate to a proper SQL statement. Joins are perfectly legal to go through navigational properties.  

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

