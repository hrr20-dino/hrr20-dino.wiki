Here are my ideas for routes and the type of http verbs associated with each:

```
/users	
GET, POST

/users/:id 
GET, PUT, DELETE

***

/routines/:userId 
**GET**
Get all of a user's routines 
**POST**
Add a new routine for a user

/routines/:userId/:routineId 
**GET**
Get a specific routine for a user 
**PUT**
Update a specific routine for a user 
**DELETE**
Delete a specific routine for a user


***


/tasks/:userId/:routineId 
**GET**
Get all tasks belonging to a specific routine for a user
**POST**
Add a new task for a user's routine

/tasks/:userId/:taskId
**PUT**
Update a specific task associated with a user's routine
(as the task id is unique for every task, there is no need to specify the routineId here.  The userId is specified for semantics only)
**DELETE**
Delete a specific task.




```