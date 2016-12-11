**Note**: You can use mock data by instantiating the imported data store with an options object that contains `{ mock: true }`.  Otherwise you're working with live data from Express and Postgres.  For example:

```JavaScript
import UserStore from '../../flux/stores/user-store';

// use UserStore for live data or...
const mockUserStore = UserStore({ mock: true });
```

## Pulling data:
* import the store you need from client/app/flux/stores, currently `TaskStore`, `RoutineStore` or `UserStore`
* use a getter, currently `getTasks()`, `getRoutines()` or `getUsers()`
  * pass in an optional params object, like: `{ id: 1234 }` or `{ name: 'fred' }`
* get your initial data 
* add an event listener to the React component's `componentDidMount()` method along with a callback function if you want to pull data whenever the store updates:

```JavaScript
  componentDidMount() {
    RoutineStore.addChangeListener(this.onChange);
  }
  
  onChange() {
    RoutineStore
      .getRoutines()
      .then((routines) => {
        this.setState({
          routines: routines
        });
      });
  }
```

* be sure to remove the event listener when the component is destroyed

```JavaScript
  componentWillUnmount() {
    RoutineStore.removeChangeListener(this.onChange);
  }
```
* to get the initial data you can do pretty much the same thing as the `onChange` invocation above, but in the constructor after initializing the class instance's state variable:

```JavaScript
  constructor() {
    super(props);

    this.state = {
      routines: []
    };

    RoutineStore
      .getRoutines()
      .then((routines) => {
        this.setState({
          routines: routines
        });
      });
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

* `.add<Thing>(object)` ex:
```JavaScript
TaskActions.addTask({ 
  name: 'harmonica',
  description: 'play some harp for 20 minutes'
});
```

* `.update<Thing>(object)` ex:
```JavaScript
UserActions.updateUser({
  id: 1234, 
  data: { name: 'Richard' }
})
```

* `.remove<Thing>(object)` ex:
```JavaScript
RoutineActions.removeRoutine({ id: 1234 })
```

These actions will most likely trigger an update in their respective store, so any listeners will go off when these actions finish.

## API Reference

## Stores
### `UserStore.getUsers(queryObject)`
Get user data, by default the 10 most recently updated  if `queryObject` is omitted.
### `UserStore.getCurrentUser()`
Returns the currently logged in user;
### `TaskStore.getTasks(queryObject)`
Get task data, by default the 10 most recently updated  if `queryObject` is omitted.
### `RoutineStore.getRoutines(queryObject)`
Get task data, by default the 10 most recently updated  if `queryObject` is omitted.

See [the flux documentation](https://facebook.github.io/flux/docs/overview.html#content) for more information.