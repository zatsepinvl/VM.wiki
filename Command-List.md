## Command List: 

### General
* **`PushConst <value>`** _push constant into the stack;_
* **`LoadVar <var_name>`**  _pop value from stack and assign it to the varialbe;_
* **`PushVar <var_name>`** _push variable into the stack;_
* **`PushFunc <arg_count>`** _push function in the stack;_
* **`PushArgNum <value>`** _push number of function arguments (must be before function call);_
* **`Call <var_name>`** _call function;_
* **`Return 0`** _come back from the current context;_

***

### Boolean
* **`Greater 0`** _pop two values (a and b) and push true if a>b or false if a<b_
* **`GreaterEq 0`** _pop two values (a and b) and push true if a>=b or false if a<b_
* **`Less 0`** _pop two values (a and b) and push true if a<b or false if a>b_
* **`LessEq 0`** _pop two values (a and b) and push true if a<=b or false if a>b_
* **`Equal 0`** _pop two values (a and b) and push true if a==b or false if a!=b_
* **`NotEqual 0`** _pop two values (a and b) and push true if a!=b or false if a==b_
* **`StrictEqual 0`** _pop two values (a and b) and push true if a===b or false if a!==b_
* **`NotStrictEqual 0`** _pop two values (a and b) and push true if a!==b or false if a===b_
* **`JmpFalse <code id>`** _pop value from stack and move pointer to code id if it's false_
* **`JmpTrue <code id>`** _pop value from stack and move pointer to code id if it's true_
* **`Jmp <code id>`** _move pointer to code id_

***

### Math
* **`Add 0`** _pop two values from the stack, add it and push back;_
* **`Mult 0`** _pop two values from the stack, multiply it and push back;_
* **`Subt 0`** _pop two values from the stack, subtract the second from the first and push back into the stack;_
* **`Div 0`** _pop two values from the stack, divide the first value into the second values and push back the result;_

***


