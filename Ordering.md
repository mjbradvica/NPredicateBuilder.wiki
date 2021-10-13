## Ordering

Orders are constructed from the BaseOrder class. There are the equivalent to a LINQ OrderBy or ThenBy clause and consist of Funcs that may be chained together. NPredicateBuilder allows you to test each clause individually. You create a separate class for each DBSet<T> entity where T is the type you want to order.

### Example

```csharp
public class Person
{
     public Guid Id { get; set; }
     public string FirstName { get; set; }
     public string LastName { get; set; }
     public int Age { get; set; }
}
```
The four methods available have the same interface as their linq counterparts:

```csharp
   OrderBy<TKey>(Expression<Func<T, TKey>> orderExpression);

   OrderByDescending<TKey>(Expression<Func<T, TKey>> orderExpression);

   ThenBy<TKey>(Expression<Func<T, TKey>> orderExpression);

   ThenByDescending<TKey>(Expression<Func<T, TKey>> orderExpression);
```


Your order class will look very similar, and follow the same convention of ```return this;``` to enable a fluent api.  

```csharp
public class PersonOrderer : BaseOrder<Person>
{
     public PersonOrderer OrderByFirstName()
     {
          OrderBy(x => x.FirstName);
          return this;
     }

     public PersonOrderer LastNameDescending()
     {
          OrderByDescending(x => x.LastName);
          return this;
     }

     public PersonOrderer ThenByAge()
     {
          ThenBy(x => x.Age);
          return this;
     }

     public PersonOrderer ThenByLastNameDescending()
     {
          ThenByDescending(x => x.LastName);
          return this;
     }
}
```  

Creating an orderer follows the same conventions:  

```csharp
var order = new PersonOrderer()
           .OrderByFirstName()
           .ThenByAge();
```