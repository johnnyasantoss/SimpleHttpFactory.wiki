Simple as:

```csharp
using SimpleHttpFactory.Extensions.StructureMap;

// ...

var container = new Container()
    .ConfigureSimpleHttpFactory(f => f.AddClientFactory("test", _ => {}));

// or...

var container = new Container(c => {
    c.ConfigureSimpleHttpFactory(f => f.AddClientFactory("test", _ => {}));

    // ...
});
    
```