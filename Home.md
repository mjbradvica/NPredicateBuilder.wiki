## Overview  

NPredicateBuilder is a library that allows you to build queries for Entity Framework that are built to be easily testable, modular, and reduce repetition. NPredicateBuilder turns multiple LINQ Where and OrderBy methods into a single method call that makes your queries far more compact and easier to read. A base package allows to you run queries against LINQ-to-Objects, and a separate package allows you to run queries against Entity Framework. These packages have been split because the later has a dependency on EF.

## Why NPredicateBuilder?

You can turn this:

```csharp
            var results = people
                .Where(x => x.Name != "Joe")
                .Where(x => x.Age >= 10)
                .Where(x => x.IsEligible)
                .OrderBy(x => x.Name)
                .ThenBy(x => x.Age)
                .ToList();
```

into this...

```csharp
          var predicateBuilder = people
                .NPredicateBuilderWhere(query)
                .NPredicateBuilderOrder(order)
                .ToList();
```

Even better, you can take every single "Where" and "Order" that is duplicated in your entire application and turn them into a single predicate.

All of these can be easily unit tested individually.

And all of this only takes five minutes to learn.

## Simplicity

NPredicateBuiler is dead simple. There are two bases classes, and two extensions methods to use. That's it. 

## Dependencies  

NPredicateBuilder has a single dependency on LinqKit. This is used to expand the Expressions into a form that LINQ-To-Entities can translate to the correct SQL. To learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation
  
Install-Package NPredicateBuilder -Version 4.0.0  
Install-Package NPredicateBuilder.EF -Version 4.0.0








