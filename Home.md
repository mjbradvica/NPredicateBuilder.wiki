## Overview  

NPredicateBuilder is a library that allows you to build dynamic queries for Entity Framework that are built to be easily testable, and to reduce boiler plate code in Repositories/DALs. NPredicateBuilder was made to cover the [Pareto Principle](https://en.wikipedia.org/wiki/Pareto_principle) of queries, where most of what needs to be done in an application are simple Where clauses, that may be supplemented by an OrderBy or Paging operation. More complex LINQ to Entities queries may be accomplished by appending more logic to the end of an operation.  

## Order of Operations  

NPredicateBuilder follows a simple order of operations by applying all filters first, then applying the ordering if an Order object is supplied, and then a Finalizer if one is supplied. 

## LINQ to Entities Support

| Return Type       | Supported           |
| ----------------- | ------------------- |
| T                 | Yes                 |
| Task of T         | Yes                 |
| IEnumerable of T  | Yes                 |
| IQueryable of T   | Yes                 |
| List of T         | Yes                 |
| Task of List of T | Yes                 |
| Array of T        | No                  |
| Dictionary of T   | No                  |

Note: For any operation not supported below, you may still utilize the operation with the IQueryable return type.

| Operation          | Supported |
| ------------------ | --------- |
| Select             | No        |
| Select Many        | No        |
| Where              | Yes       |
| Group Join         | No        |
| Join               | Yes       |
| All                | No        |
| Any                | No        |
| Contains           | No        |
| DefaultIfEmpty     | No        |
| Distinct           | No        |
| Except             | No        |
| Union              | No        |
| OrderBy            | Yes       |
| OrderBy Descending | Yes       |
| ThenBy             | Yes       |
| ThenBy Descending  | Yes       |
| GroupBy            | No        |
| Aggregate          | No        |
| Average            | No        |
| Count              | No        |
| LongCount          | No        |
| Max                | No        |
| Min                | No        |
| Sum                | No        |
| Cast               | No        |
| OfType             | No        |
| First              | Yes       |
| First Or Default   | Yes       |
| Single             | Yes       |
| Single Or Default  | Yes       |
| Skip               | Yes       |
| Take               | Yes       |


## Dependencies  

Depending on if you are targeting EF6 or EFCore, NPredicateBuilder will have a dependency on which version you are using. NPredicateBuilder also has a dependency on the LinqKit library to allow queries to work properly in Entity Framework, to learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation

### EF6  
Install-Package NPredicateBuilder.EF -Version 1.0.2   

### EFCore
Install-Package NPredicateBuilder.EFCore -Version 1.0.2 

## Usage

### Autofac  
```csharp
builder.RegisterGeneric(typeof(NPredicateBuilder<>)).As(typeof(INPredicateBuilder<>)).InstancePerDependency();
```  

### Unity
```csharp
container.RegisterType(typeof(INPredicateBuilder<>), typeof(NPredicateBuilder<>), new TransientLifetimeManager());
```

### Structure Map
```csharp
Scan(x =>
{
    x.AddAllTypesOf(typeof(INPredicateBuilder<>))
});
```

### Lamar
```csharp
var container = new Container(x =>
    {
        x.For(typeof(INPredicateBuilder<>)).Use(typeof(NPredicateBuilder<>));
    });
```

### Castle Windsor
```csharp
container
.Register(Component.For(typeof(INPredicateBuilder<,>))
.ImplementedBy(typeof(NPredicateBuilder<,>))
.LifestylePerWebRequest());
```