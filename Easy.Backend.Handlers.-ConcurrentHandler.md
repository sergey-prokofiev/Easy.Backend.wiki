# Motivation
Implements a concurrent handling of a message pattern. Inner handlers are passed as a .ctor parameters. Allof them have to have the same input, context types.  Output should be EmptyObject. Processing is started using TPL tasks. The main handler waits for completion of all tasks considering provided timeout.

# Usage Sample


    public class UploadToServerHandler : IHandler<MyEntity, EmptyObject, CancellationTokenExecutionContext>
    {
        public string Handle(MyEntity input, CancellationTokenExecutionContext context)
        {
            _httpClient.Upload(input.ToString());
            return EmptyObject.Default;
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

    public class SendEmailHandler : IHandler<MyEntity, EmptyObject, CancellationTokenExecutionContext>
    {
        public string Handle(MyEntity input, CancellationTokenExecutionContext context)
        {
            var email = emailClient.CreateEmail(input);
            emailClient.Send(email);
            return EmptyObject.Default;
        }
    }

    void InitDI()
    {
        container.RegisterType<UploadToServerHandler>();
        container.RegisterType<SendEmailHandler>();
        container.RegisterType<InsertToDBHandler>();
        container.RegisterType<IDispatcher, Dispatcher>();
        container.RegisterType<ConcurrentHandler<Uri, EmptyObject, Context>>(
            new InjectionFactory(c =>
                        new ConcurrentHandler<MyEntity, EmptyObject, CancellationTokenExecutionContext>(new []{
                            container.Resolve<UploadToServerHandler>(),
                            container.Resolve<SendEmailHandler>(),
                            container.Resolve<InsertToDBHandler>()) } );
    }


    void Process(IDispatcher dispatcher, MyEntity entity)
    {
        dispatcher.DispatchToHandler(entity, context);
    }

In this sample all 3 tasks will be executed concurrently.