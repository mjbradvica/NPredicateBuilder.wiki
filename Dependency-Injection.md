## Usage

NPredicateBuilder relies on a DBContext to be injected into its constructor. Assuming that you had a class derived from DBContext called "Context", here are some examples how you would configure your DI container to properly inject the context and the predicate builder in your application.  

### Autofac  
```csharp
builder.RegisterType<Context>().As<DbContext>().InstancePerLifetimeScope();
builder.RegisterType<PredicateBuilder>().As<IPredicateBuilder>();
```  
### Unity
```csharp
container.RegisterType<DbContext, Context>(TypeLifetime.PerContainer);
container.RegisterType<IPredicateBuilder, PredicateBuilder>();
```
### Structure Map
```csharp
Scan(x =>
{
    x.For<DbContext>().Use<Context>().ContainerScoped();
    x.For<IPredicateBuilder>().Use<PredicateBuilder>();
});
```
### Lamar
```csharp
var container = new Container(x =>
    {
        x.For<DbContext>().Use<Context>().Scoped();
        x.For<IPredicateBuilder>().Use<PredicateBuilder>();
    });
```
### Castle Windsor
```csharp
container.Register(Component.For<DbContext>().ImplementedBy<Context>().LifestyleScoped;
container.Register(Component.For<IPredicateBuilder>().ImplementedBy<PredicateBuilder>();
```
  