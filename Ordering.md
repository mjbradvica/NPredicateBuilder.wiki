## Ordering

Orderers are similar to queries in that you derive from the BaseOrder<T> class for each entity.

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