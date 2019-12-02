# Redux 
Redux is a predictable state container for JavaScript apps, it helps the developer to write applications to behave consistently. 

In larger apps with many moving pieces, state management becomes a big concern. Reduce does it well without performance concerns or trading off testability. 

Think of the "Redux Store" to a bank vault. It holds the state of your application, and keeps it safe. 
  - First Redux principle: have a single source of truth: the state of your whole application is stored in an object free within a single Redux store. 

Go to the bank, or use Redux, with an `action` in mind. 
  - Second Redux principle: State is read-only: the only way to change the state is to emit an action, an object describing what happened. 

In Redux terms, the money you spend is your `state`. So, your reducer knows what to do, and it always returns your `new state`.
  - Third Redux principle: to specify how the state tree is transformed by actions, you write pure reducers. 

The three pivotal elements to any Redux application are the `store`, the `reducer`, and an `action`.

# Testing Redux using Jest and Enzyme 

