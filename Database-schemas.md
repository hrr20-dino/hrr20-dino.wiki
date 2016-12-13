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
userId      - INTEGER

**tasks table**

id          - INTEGER       
name        - STRING   
description - TEXT    
completed   - BOOLEAN  
routineId   - INTEGER


**histories table**

id        - INTEGER      
date      - DATE   
completed - BOOLEAN    
userId    - INTEGER  
routineId - INTEGER