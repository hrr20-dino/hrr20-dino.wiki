# Interacting with Flux:
## Pulling information:
* import the store you need from client/app/flux/stores, currently `TaskStore`, `RoutineStore` or `UserStore`
* use a getter, currently `getTasks()`, `getRoutines()` or `getUsers()`
  * pass in an optional params object, like: `{ id: 1234 }` or `{ name: 'fred' }`
* add an event listener to the React component's `componentDidMount()` method along with a callback function if you want to pull data whenever the store updates:

```JavaScript
  componentDidMount() {
    RoutineStore.addChangeListener(this.onChange);
  }
  
  onChange() {
    this.setState({
      routines: RoutineStore.getRoutines()
    });
  }
```

* be sure to remove the event listener when the component is destroyed

```JavaScript
  componentWillUnmount() {
    RoutineStore.removeChangeListener(this.onChange);
  }
```

