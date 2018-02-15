Follow this snippet.

```csharp
var cb = new ContainerBuilder();

// Use this extension method that lives in 'SimpleHttpFactory.Extensions.AutoFac'
cb.RegisterSimpleHttpFactory(f => f.AddClientFactory("test", _ => {}));

var container = cb.Build();

var factory = container.Resolve<ISimpleHttpFactory>();

// Create your fancy http client
var testClient = factory.CreateClient("test");
```