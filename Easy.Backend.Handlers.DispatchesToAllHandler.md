# Motivation
This handler wraps IDispatcher.DispatchToAllHandlers call. It is needed if in the end of one pipeline should trigger several preregistered pipelines. Good sample here the following flow. You got an order and should start several independent flows: charge user, send him confirmation email, lock items on warehouse. However some of these might be called independently. In conjuction with ChainedHandler it allows to flexible handle flows.

# Usage sample
```C#
    class ChargeUserHandler: IHandler<Order, EmptyObject, CancellationTokenExecutionContext>
    {

    }

    class LockItemsHandler: IHandler<Order, EmptyObject, CancellationTokenExecutionContext>
    {

    }

    class NotifyUserHandler: IHandler<Order, EmptyObject, CancellationTokenExecutionContext>
    {

    }

    class OrderHandler:IHanlder<Order, EmptyObject, CancellationTokenExecutionContext>
    {

        public EmptyObject Handle(Uri input, CancellationTokenExecutionContext context)
        {
            var handler = new DispatchesToAllHandler<string, CancellationTokenExecutionContext>();
            handler.Handle(json, context)
        }
    }

    void InitDI()
    {
        container.RegisterType<IHandler<Order, EmptyObject, CancellationTokenExecutionContext>, ChargeUserHandler, "Charge user">();
        container.RegisterType<IHandler<Order, EmptyObject, CancellationTokenExecutionContext>, LockItemsHandler, "Lock Items">();
        container.RegisterType<IHandler<Order, EmptyObject, CancellationTokenExecutionContext>, NotifyUserHandler, "Notify User">();
        container.RegisterType<IHandler<Order, EmptyObject, CancellationTokenExecutionContext>, OrderHandler>();
    }
```