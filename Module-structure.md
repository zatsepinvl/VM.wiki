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

`<command id>: <command> <argument>`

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

`<id function>: <entry point>:<arguments count>:<local variables count>`

Example:

    .function
    0: 1:0:1

***

### 5. Entry point
 Header: 

`.entrypoint`
 
Body: 

`<code id>`

Example:

    .entrypoint
    1
