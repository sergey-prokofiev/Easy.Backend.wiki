# Motivation
Primary focus of this library are backend applications that handle incoming messages in a some way. For example some service might pull a messages from the queue. Than message is deserialized, handled in some way, basing on message type, and then saved to the database. 
The main idea of the library to create small, granular and stateless 'handlers' for each step(pull, deserialize, save to DB etc.) that transforms input message to output one. And then all these handlers might be combined into a pipeline basing on business logic. Some mostly used patterns (chain of responsibility, concurrent processing of a message by different handlers etc. are implemented in the library.
This approach will allow to reuse handlers, (unit) test them easilly, and provide excellent flexibility for creating message handling pipelines.
# Interfaces
* [IHandler](Easy.Backend.Handlers.IHandler)  - base interface for all the handlers
* [ChainedHandler](https://github.com/sergey-prokofiev/Easy.Backend/wiki/Easy.Backend.Handlers.ChainedHandler) - implements a chaine of responsibility pattern
* [ConcurrentHandler](Easy.Backend.Handlers.ConcurrentHandler) - handles a input by all predefined inner handlers concurrently
* [DispatchToSingleHandler](Easy.Backend.Handlers.DispatchToSingleHandler) - dispatches an input to the only handler selected by a hint to DI container 
* [DispatchesToAllHandler](Easy.Backend.Handlers.DispatchesToAllHandler) - dispatches an input to all suitable handlers registered in DI contaner

And there are some 'helper' classes:

* EmptyObject - just an empty object to identify that nothing is returned by a handler. Just a 'void' analogue. Usually last handler in a pipeline return EmptyObject.
* IMetricAggregator - collects metrics on inputs handling to monitor service status
* IExecutionContext - provides a context for message handling
* IDispatcher - finds a handler for an input and handles it

#Usage
* Reference [Easy.Backend.Handlers](https://www.nuget.org/packages/Easy.Backend.Handlers/) package
* Configure [Common Logging](https://github.com/net-commons/common-logging) according to your log library. It is used internally for logging.
* Register all types in your DI container
* Create your custom handlers
* Configure pipelines in your DI and enjoy.