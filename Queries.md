## Queries  

Queries are constructed from the BaseQuery class. There are the equivalent to a LINQ Where clause and consist of predicates that may be chained together. NPredicateBuilder allows you to test each clause individually. You create a separate class for each ```DBSet<T>``` entity where T is the type you want to query against. 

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

### Creating Queries  

A single query is constructed using a fluent interface to chain individual statements together.  

```csharp
var query = new PersonQueries().AndWithId(id).AndFirstNameIsBob();
```

### Advanced Queries

What about queries like...

```csharp
var linqQuery = people.Where(x => x.Age >= 5 && x.Name == "Bob" || x.Name == "Stewart").ToList();
```

NPredicateBuilder has built in "And" and "Or" methods to allow you to recreate these queries.

```csharp
var predicateQuery = new PersonQueries()
                .AndIsOlderThan(5)
                .AndNameIs("Bob")
                .Or(new PersonQueries().AndNameIs("Stewart"));
```

Another example...

```csharp
var linqQuery = people
                .Where(x => x.Age < 6 || x.Age > 30)
                .Where(x => x.Name == "Bob").ToList();

var predicateQuery = new PersonQueries()
                .OrIsYoungerThan(6).OrIsOlderThan(30)
                .And(new PersonQueries().AndNameIs("Bob"));
```
