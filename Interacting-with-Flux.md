**Note**: You can use mock data by calling `useMockData()` on the data store in question:

```JavaScript
import UserStore from '../../flux/stores/user-store';

UserStore.useMockData();
```

## Pulling data:
* Import the store you need from client/app/flux/stores, currently `TaskStore`, `RoutineStore` or `UserStore`
* Use `get()` to retrieve the data.  See below for more information on initializing your component's state with the data.
  * pass in an optional params object, like: `{ id: 1234 }` or `{ name: 'fred' }`
* Add an event listener to the React component's `componentDidMount()` method along with a callback function if you want to pull data whenever the store updates:

```JavaScript
  componentDidMount() {
    RoutineStore.addChangeListener(this.onChange);
  }
  
  onChange() {
    RoutineStore
      .get()
      .then((data) => {
        this.setState({
          routines: data.collection
        });
      });
  }
```
Notice how `this.state.routines` is set to a `collection` property on `data`.  Every store has exactly one collection object.  All of the standard store methods (`get`, `add`, `update`, `remove`) apply to this collection, which is really just an array.

Some stores may have additional objects stored on `data` along with custom actions for that data.  An example is the UserStore value returned by `.get()` which is `data.currentUser`.  This might be set during a login action.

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
      .get()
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
    TaskActions.add({
      name: data.name,
      description: data.description
    });
  }
```

See the [schemas](https://github.com/hrr20-dino/hrr20-dino/wiki/Database-schemas) for the individual parameters expected for routines, tasks and users.  The signature for each function is:

* `.add(object)` ex:
```JavaScript
TaskActions.add({ 
  name: 'harmonica',
  description: 'play some harp for 20 minutes'
});
```

* `.update(object)` ex:
```JavaScript
UserActions.update({
  id: 1234, 
  data: { name: 'Richard' }
})
```

* `.remove(object)` ex:
```JavaScript
RoutineActions.remove({ id: 1234 })
```

These actions will most likely trigger an update in their respective store, so any listeners will go off when these actions finish.

## API Reference

## Stores
### `UserStore.get(queryObject)`
Get user data, by default the 10 most recently updated  if `queryObject` is omitted.
### `UserStore.getCurrentUser()`
Returns the currently logged in user;
### `TaskStore.get(queryObject)`
Get task data, by default the 10 most recently updated  if `queryObject` is omitted.
### `RoutineStore.get(queryObject)`
Get task data, by default the 10 most recently updated  if `queryObject` is omitted.

See [the flux documentation](https://facebook.github.io/flux/docs/overview.html#content) for more information.