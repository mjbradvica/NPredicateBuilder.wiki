## Overview  

NPredicateBuilder is a library that allows you to build dynamic queries for Entity Framework that are built to be easily testable, and to reduce boiler plate code in Repositories/DALs. NPredicateBuilder was made to cover the [Pareto Principle](https://en.wikipedia.org/wiki/Pareto_principle) of queries, where most of what needs to be done in an application are simple Where clauses, that may be supplemented by an OrderBy or Paging operation. More complex LINQ to Entities queries may be accomplished by appending more logic to the end of an operation. 

## Dependencies  

Depending on if you are targeting EF6 or EFCore, NPredicateBuilder will have a dependency on which version you are using. NPredicateBuilder also has a dependency on the LinqKit library to allow queries to work properly in Entity Framework, to learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation  

