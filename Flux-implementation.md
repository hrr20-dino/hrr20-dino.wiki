# Interacting with Flux
See [the flux documentation](https://facebook.github.io/flux/docs/overview.html#content) for more information.
## Pulling data:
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

## Adding, updating and removing records
* import the actions you need from client/app/flux/actions, currently `TaskActions`, `RoutineActions` or `UserActions`
* trigger an action like this, using a click handler as an example:

```JavaScript
  myAddTaskHandler(data) {
    TaskActions.addTask({
      name: data.name,
      description: data.description
    });
  }
```

See the [schemas](https://github.com/hrr20-dino/hrr20-dino/wiki/Database-schemas) for the individual parameters expected for routines, tasks and users.  The signature for each function is:

* `.add<Thing>` ex: `TaskActions.addTask(data)`
* `.update<Thing>` ex: `UserActions.updateUser(params, newData)`
* `.remove<Thing>` ex: `RoutineActions.removeRoutine(params)`

These actions will most likely trigger an update in their respective store, so any listeners will go off when these actions finish.