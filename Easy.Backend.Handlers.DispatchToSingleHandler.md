# Motivation
This handler just wraps IDispatcher.DispatchToHandler call. It is needed if in the end of  one pipeline you should trigger another pipeline. Another words, it is a kind of 'if' element.
Good sample here the following flow.
You download .json, identify what is this .json. And then you need trigger different flows, basing on .json content. In conjuction with ChainedHandler it allows to flexible handle flows. 

# Usage sample
    class OrderHandler: IHandler<string, EmptyObject, CancellationTokenExecutionContext>
    {

    }

    class InvoiceHandler: IHandler<string, EmptyObject, CancellationTokenExecutionContext>
    {

    }

    class InputHandler:IHanlder<Uri, EmptyObject, CancellationTokenExecutionContext>
    {

        public EmptyObject Handle(Uri input, CancellationTokenExecutionContext context)
        {
            var json = httpClient.Download();
            var itemType = IdentifyInput(json);
            context.ResolverHint = itemType.ToString();
            var handler = new DispatchToSingleHandler<string, CancellationTokenExecutionContext>();
            handler.Handle(json, context)
        }
    }

    void InitDI()
    {
        container.RegisterType<IHandler<string, EmptyObject, CancellationTokenExecutionContext>, OrderHandler, ItemType.Order.ToString()>();
        container.RegisterType<IHandler<string, EmptyObject, CancellationTokenExecutionContext>, InvoiceHandler, ItemType.Invoice.ToString()>();
        container.RegisterType<IHandler<Uri, EmptyObject, CancellationTokenExecutionContext>, InputHandler>();
    }

Consider registration of 2 different implementations of the same interface using different names. The same names are used in InputHandler.Handle to make a hint for DI container, how the dependency should be resolved.