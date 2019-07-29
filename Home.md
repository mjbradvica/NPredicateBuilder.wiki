## Overview  

NPredicateBuilder is a library that allows you to build dynamic queries for Entity Framework that are built to be easily testable, modular, and reduce repetition. NPredicateBuilder turns multiple LINQ Where and OrderBy methods into a single method call that makes your queries far more compact and easier to read.  

## Dependencies  

NPredicateBuilder has a single dependency on LinqKit. This is used to expand the Expressions into a form that LINQ-To-Entities can translate to the correct SQL. To learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation
  
Install-Package NPredicateBuilder -Version 3.0.0








