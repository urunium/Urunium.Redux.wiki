# Introduction
Implementation of [redux](http://redux.js.org/) in c#, please visit [original redux](http://redux.js.org/) site for indepth introduction. Here we'll introduce the details of Urunium.Redux.

There are already available implementations of redux for dotnet:

- https://github.com/GuillaumeSalles/redux.NET
- https://github.com/pshomov/reducto
- https://github.com/lilasquared/NRedux
and more...

My goal here is to implement more object-oriented and idiomatic C# version of Redux. It is my take on redux for my specific need.

Urunium.Redux has two main interfaces:

- IReducer<TState> and
- IStore<TState>

## Reducer
Reducer has only one method `Apply`, it takes in two arguments:

- Previous state and
- Action.

Reducer returns resulting state after applying the action. Following is the definition of reducer interface:

```c#
    public interface IReducer<TState>
    {
        TState Apply(TState previousState, object action);
    }
```
*Note: A reducer should return previousState as it is if given actions isn't supported.*

## Store
Store has 3 main responsibilities:

- Store the current state (As it's name suggest)
- Notify to subscribers when state changes.
- Route ("dispatch") actions to reducer.

Following is the definition of store interface:

```c#
    public interface IStore<TState>
    {
        TState State { get; }

        void Dispatch<TAction>(TAction action);

        event EventHandler<EventArgs> StateChanged;
    }
```

# Default Store
A default implementation of store is also provided. The store takes in initial state and reducer as it's constructor parameters. For example:

```c#
Store<int> store = new Store<int>(new ArithMeticReducer(), 0);
```

Let's try to get glimpse of an end to end example. First let's define our reducer and actions:
```c#
        class ArithMeticReducer : IReducer<int>
        {
            public int Apply(int previousState, object action)
            {
                switch (action)
                {
                    case string operation when operation == "++":
                        return previousState + 1;
                    case string operation when operation == "--":
                        return previousState - 1;
                    case Add operation:
                        return previousState + operation.Addend;
                    case Subtract operation:
                        return previousState - operation.Subtrahend;
                    case Multiply operation:
                        return previousState * operation.Multiplier;
                    case Divide operation:
                        return previousState / operation.Divisor;
                }
                return previousState;
            }
        }

        class Add
        {
            public int Addend { get; }
            public Add(int addend)
            {
                Addend = addend;
            }
        }

        class Subtract
        {
            public int Subtrahend { get; }
            public Subtract(int subtrahend)
            {
                Subtrahend = subtrahend;
            }
        }

        class Multiply
        {
            public int Multiplier { get; }
            public Multiply(int multiplier)
            {
                Multiplier = multiplier;
            }
        }

        class Divide
        {
            public int Divisor { get; }
            public Divide(int divisor)
            {
                Divisor = divisor;
            }
        }
```
Now to use the above reducer we can create instance of store and dispatch actions.

```c#
        [Test]
        public void TestIncrement()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 0);
            store.Dispatch("++");
            Assert.AreEqual(1, store.State);
        }

        [Test]
        public void TestDecrement()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 4);
            store.Dispatch("--");
            Assert.AreEqual(3, store.State);
        }

        [Test]
        public void TestAdd()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 0);
            store.Dispatch(new Add(1));
            Assert.AreEqual(1, store.State);
        }

        [Test]
        public void TestSubtract()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 10);
            store.Dispatch(new Subtract(1));
            Assert.AreEqual(9, store.State);
        }

        [Test]
        public void TestMultiply()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 10);
            store.Dispatch(new Multiply(2));
            Assert.AreEqual(20, store.State);
        }

        [Test]
        public void TestDivide()
        {
            Store<int> store = new Store<int>(new ArithMeticReducer(), 10);
            store.Dispatch(new Divide(2));
            Assert.AreEqual(5, store.State);
        }
```

To get notified about change in store we can subscribe to `StateChanged` event from store.

```c#
        [Test]
        public void TestEventSubscription()
        {
            List<int> states = new List<int>();
            Store<int> store = new Store<int>(new ArithMeticReducer(), 10);
            store.StateChanged += (sender, eventargs) => states.Add(store.State);
            store.Dispatch(new Divide(2));
            store.Dispatch(new Add(1));
            store.Dispatch(new Subtract(2));
            Assert.AreEqual(4, store.State);
            Assert.AreEqual(3, states.Count);

            Assert.AreEqual(5, states[0]);
            Assert.AreEqual(6, states[1]);
            Assert.AreEqual(4, states[2]);
        }
```
Few points to be noted. Even when handling StateChanged event, the latest state is retrieved from store itself, nothing is supplied in eventargs. `sender` argument can be converted to `IStore` to get the state. Action can be any object including primitive types like string e.g.:

```c#
switch (action)
{
	case string operation when operation == "++":
		return previousState + 1;
	case string operation when operation == "--":
		return previousState - 1;
	case Add operation:
		return previousState + operation.Addend;
        ...
}
```
As in any implementation of redux it is advisable to make actions and state immutable. State in store shouldn't be mutated by actions, but rather replaced by new state.

*Note: In application development scenario, one should take dependency on IStore interface rather than concrete store implementation. This helps in unit testing as well as tweaking store as per requirement.*

