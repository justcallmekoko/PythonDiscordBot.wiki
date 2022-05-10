# Auto Role
Assigns roles to users based on time spent in the server

### Usage
```
!autorole [config|get <config>|set <config> <value>|add/remove <config> <value>|start|stop]

config: Retrieve plugin configuration for the current server
get: Retrieve specific plugin configuration key value
set: Set the value for a specific plugin configuration key
add/remove: Add or Remove a value from a specific plugin configuration key list

start: Start the referenced plugin service daemon for the current server
stop: Stop the referenced plugin service daemon for the current server
```

### Create your own Auto-Role
**Syntax:** ```!autorole add time_groups <days>:<role>```  
**Example:** ```!autorole add time_groups 90:@3Months```

### Remove an Auto-Role
**Syntax:** ```!autorole remove time_groups <days>:<role>```  
**Example:** ```!autorole remove time_groups 90:@3Months```

### Examples
**Input:** ```!autorole config```  
**Output:**   
![image](https://user-images.githubusercontent.com/25190487/167662529-a10d0648-ba6d-4901-bb46-fd2a9e7fcce0.png)

**Input:** ```!autorole get standard_groups```  
**Output:**  
![image](https://user-images.githubusercontent.com/25190487/167663306-42913b5e-e694-400d-a95b-57dd3e936ce2.png)

**Input:** ```!autorole add standard_groups @Moderator```  
**Output:**  
![image](https://user-images.githubusercontent.com/25190487/167663632-93cf1972-d82c-4598-a2b3-702cec5a84b9.png)
