## Command List: 
> ("id" means identifier in an appropriate memory-table)

### General
* **`PushConst <id>`** _push constant into the stack;_
* **`InitVar <id>`** _initialize variable in VM memory;_
* **`LoadVar <id>`**  _pop value from stack and assign it to the varialbe;_
* **`PushVar <id>`** _push variable into the stack;_
* **`PushArgNum <value>`** _push number of function arguments (must be before function call);_
* **`Call <function_id>`** _call function;_
* **`Return 0`** _come back from the current context;_

***

### Math
* **`Add 0`** _pop two values from the stack, add it and push back;_
* **`Mult 0`** _pop two values from the stack, multiply it and push back;_
* **`Subt 0`** _pop two values from the stack, subtract the second from the first and push back into the stack;_
* **`Div 0`** _pop two values from the stack, divide the first value into the second values and push back the result;_

***


