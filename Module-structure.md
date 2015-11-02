## Module sctucture

### 1. Constants
 Header: 

`.constant`
 
Body: 

`<id>: <type>:<value>`

Example: 

    .constant     
    0: number:21
    1: string:"superString"
    2: bool:true`

***

### 2. Variables
 Header: 

`.variable`
 
Body: 

`<number of variable in global context>`

Example: 

    .variable     
    2

***
### 3. Code
 Header: 

`.code`
 
Body: 

`<id command>: <command> <argument>`

Example: 

    .code    
    0: PushConst 0
    1: LoadVar 0
    2: Return 0

***

### 4. Functions
 Header: 

`.function`
 
Body: 

`<id function>: <entry point>`

Example: 

    .code    
    0: PushConst 0
    1: LoadVar 0
    2: Return 0
    4: Call 0
    .entrypoint
    4

***
