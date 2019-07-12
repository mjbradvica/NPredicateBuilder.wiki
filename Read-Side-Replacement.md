## Replacing your Read Repository  

If you are familiar with the concept of [CQRS](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation#Command_query_responsibility_segregation) you are aware of the idea of separating queries from commands. The simpliest way of doing this is splitting your repository into a read and write repository, enforcing [SRP](https://en.wikipedia.org/wiki/Single_responsibility_principle) at a data access level. NPredicateBuilder is a natural way of doing this. You can reduce all queries down to three types; retrieve an entity by identifier, retrieve all entities, and retrieve an entity or entities via custom query. NPredicateBuilder can do all three for you.

Going back to our person class...

```csharp
public class Person
{
     public Guid Id { get; set; }
     public string FirstName { get; set; }
     public string LastName { get; set; }
     public int Age { get; set; }
}
```
We know how to do custom queries through NPredicateBuilder, but need to replicate these two calls:

```csharp
var person = new DbContext().Persons.Find(id);
var people = new DbContext().Persons.ToList();
```

Replicating these is very easy through our PersonQueries class, we just add a method to apply a filter on an id, and to apply a not null filter.

```csharp
public class PersonQueries : BaseQuery<Person>
{
     public PersonQueries AndWithId(Guid id)
     {
         AddAndCriteria(x => x.Id == id);
         return this;
     }

     public PersonQueries All()
     {
          AddAndCriteria(x => x != null);
          return this;
     }
}
```

Pass in the query...

```csharp
var query = new PersonQueries().AndWithId(Guid.NewGuid());
var result = predicateBuilder.Entity(query, Finalizers.First());

var query = new PersonQueries().All();
var results = predicateBuilder.EntitiesList(query); 
```

These two methods will generate the exact same SQL as the raw DbContext calls above. Congratulations, you have now removed the entire read side of your repositories and are one step closer to SRP.
