# Schemas

**users table**

id       - INTEGER       
name     - STRING   
password - STRING   
avatar   - STRING

**routines table**

id          - INTEGER       
name        - STRING   
description - TEXT    
start_time  - TIME   
end_time    - TIME    
repeat      - JSON   
completed   - BOOLEAN    
userId      - INTEGER  : foreign key -> users(id)

**tasks table**

id          - INTEGER       
name        - STRING   
description - TEXT    
completed   - BOOLEAN  
routineId   - INTEGER : foreign key -> routines(id)


**histories table**

id        - INTEGER      
date      - DATE   
completed - BOOLEAN    
userId    - INTEGER : foreign key -> users(id) 
routineId - INTEGER : foreign key -> users(id)