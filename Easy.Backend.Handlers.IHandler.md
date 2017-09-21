# Motivation
The base interface of the library. All handlers should implement it. It is pretty straightforward:

	public interface IHandler<in TInput, out TOutput, in TContext> where TContext: IExecutionContext
	{
		TOutput Handle(TInput input, TContext context);
	}

Handler of some input. Takes input and context and convert it to output. It is assumed that handlers should be stateless. Context provides some general extra information about execution workaround. 
If a handler should return nothing, use EmptyObject as an output.

# Usage sample

		private class IncrementHandler : IHandler<int, int, CancellationTokenExecutionContext>
		{
			public int Handle(int input, CancellationTokenExecutionContext context)
			{
				return input + 1;
			}
		}

This class just increment input and return it.
