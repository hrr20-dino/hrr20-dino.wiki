## Pro-tips

* When iterating through an array and displaying each item in a JSX component, do something like the following:

When iterating through an array and displaying each item in React, use `map` and not `forEach`:

```JavaScript
  render() {
    return (
      <div>
        <ul>
        {
          this.state.users.map((user) => {
            return (
              <li key={user.id}>{user.name}</li>
            );
          })
        }
        </ul>
      </div>
    );
  }
```