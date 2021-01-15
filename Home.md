## Overview  

NPredicateBuilder is a library that allows you to build dynamic queries for Entity Framework that are built to be easily testable, modular, and reduce repetition. NPredicateBuilder turns multiple LINQ Where and OrderBy methods into a single method call that makes your queries far more compact and easier to read. A base package allows to you run queries against LINQ-to-Objects, and a separate package allows you to run queries against Entity Framework. These packages have been split because the later has a dependency on EF.

## Simplicity

NPredicateBuiler is dead simple. There are two bases classes, and two extensions methods to use. That's it. 

## Dependencies  

NPredicateBuilder has a single dependency on LinqKit. This is used to expand the Expressions into a form that LINQ-To-Entities can translate to the correct SQL. To learn more about LinqKit, you can visit their GitHub page [here](https://github.com/scottksmith95/LINQKit). 

## Installation
  
Install-Package NPredicateBuilder -Version 4.0.0  
Install-Package NPredicateBuilder.EF -Version 4.0.0








