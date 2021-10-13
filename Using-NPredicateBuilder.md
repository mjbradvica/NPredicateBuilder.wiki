## Overview

NPredicateBuiler is simple in that after you define any filters and orders you wish to use. There are only two extension methods in the library to call. The NPredicateBuilderEFWhere method will apply every filter you have added to a query, and the NPredicateBuilderEFOrder will apply any orders you have added. Since these extension methods just need to be appended to an IQueryable<T> interface, they will work with LINQ To Objects as well as LINQ To Entities. 

```csharp
     IQueryable<T> NPredicateBuilderEFWhere<T>(this IQueryable<T> queryable, BaseQuery<T> baseQuery);
   
     IOrderedQueryable<T> NPredicateBuilderEFOrder<T>(this IQueryable<T> queryable, BaseOrder<T> baseOrder);
```

You can also use the IEnumerable versions for in-memory objects...

```csharp
    IEnumerable<T> NPredicateBuilderWhere<T>(this IEnumerable<T> queryable, BaseQuery<T> baseQuery);
   
    IOrderedEnumerable<T> NPredicateBuilderOrder<T>(this IEnumerable<T> queryable, BaseOrder<T> baseOrder);
```

## Applying NPredicateBuilder

Using NPredicateBuilder is as easy as replacing current Where and OrderBy clauses with the NPredicateBuilder extension methods and passing in a BaseQuery<T> or BaseOrder<T>.

Before...

```csharp
public class PeopleRepository : IPeopleRepository
{
     private readonly DbContext _context;
 
     public PeopleRepository(DbContext context) => _context = context;

     public List<People> GetAllPeopleOverTheAgeOfFortyNamedJim()
     {
          return _context.People
                         .Where(x => x.Age > 40)
                         .Where(x => x.FirstName == "Jim")
                         .OrderBy(x => x.LastName)
                         .ToList();
     }
}

public class PeopleHandler : IPeopleHandler
{
      private readonly IPeopleRespository _peopleRepository;

      public PeopleHandler(IPeopleRepository peopleRepository)
      {
            _peopleRepository = peopleRepository;
      }

      List<People> PeopleSearch()
      {
           return _peopleRepository.GetAllPeopleOverTheAgeOfFortyNamedJim();
      }
}
```

Becomes...

```csharp
public class PeopleRepository : IPeopleRepository
{
     private readonly DbContext _context;
 
     public PeopleRepository(DbContext context) => _context = context;

     public List<People> PeopleSearch(BaseQuery<People> query, BaseOrder<People> order)
     {
          return _context.People
                         .NPredicateBuilderEFWhere(query)
                         .NPredicateBuilderEFOrder(order)
                         .ToList();
     }
}

public class PeopleHandler : IPeopleHandler
{
      private readonly IPeopleRespository _peopleRepository;

      public PeopleHandler(IPeopleRepository peopleRepository)
      {
            _peopleRepository = peopleRepository;
      }

      List<People> PeopleSearch()
      {
           //Assuming you have defined your Query and Order classes.
           var query = new PeopleQueries().AndOverForty().AndFirstNameJim();
           var order = new PeopleOrders().OrderByLastName();

           return _peopleRepository.PeopleSearch(query, order);
      }
}
```

That's all there is to it. While the differences in this example are marginal, you will see the value that NPredicateBuilder can add to your project when dealing with queries that have many Where clauses and multiple Orders. 