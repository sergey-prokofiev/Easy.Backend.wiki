# Motivation

Implements a [chain of responsibility pattern](https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern) using compile-time binding. So having a number of small and easy handlers it is possible to mix them in any way. Chains with up to 7 links are supported.
 
# Usage sample
```C#
    public class DownloadJsonHandler : IHandler<Uri, string, CancellationTokenExecutionContext>
    {
        public string Handle(Uri input, CancellationTokenExecutionContext context)
        {
            var json = _httpClient.Download(Uri);
            return json;
        }
    }

    public class DeserializeHandler : IHandler<string, MyEntity, CancellationTokenExecutionContext>
    {
        public string Handle(Uri input, CancellationTokenExecutionContext context)
        {
            var entity = JsonConvert.DeserializeObject<MyEntity>(input);
            return entity;
        }
    }

    public class InsertToDBHandler : IHandler<MyEntity, EmptyObject, CancellationTokenExecutionContext>
    {
        public string Handle(MyEntity input, CancellationTokenExecutionContext context)
        {
            _repositoy.Insert(input);
            return EmptyObject.Default;
        }
    }

    void InitDI()
    {
        container.RegisterType<DownloadJsonHandler>();
        container.RegisterType<DeserializeHandler>();
        container.RegisterType<InsertToDBHandler>();
        container.RegisterType<IDispatcher, Dispatcher>();
        container.RegisterType<IHandler<Uri, EmptyObject, Context>>(
            new InjectionFactory(c =>
                        new ChainedHandler<Uri, string, MyEntity, EmptyObject, Context>(
                            container.Resolve<DownloadJsonHandler>(),
                            container.Resolve<DeserializeHandler>(),
                            container.Resolve<InsertToDBHandler>()));
    }


    void Process(IDispatcher dispatcher, Uri uri)
    {
        dispatcher.DispatchToHandler(uri, context);
    }
```