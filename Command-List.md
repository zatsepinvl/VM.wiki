## Command List: 

### General
* **`Init <var_name>`** _initialize varialbe into the VM memory;_
* **`Push <value>`** _push value into the stack;_
* **`Load <var_name>`**  _pop value from stack and assign it to the varialbe;_
* **`PushAddr <first_code_id>`** _push function in the stack;_
* **`Call <var_name>`** _call function;_
* **`Return <value>`** _come back from the current context and add to the stack value;_
* **`Pop`** _just pop a value from the stack;_


***

### Moving
* **`Jmp <value>`** _offset pointer to the value_
* **`JmpAbs <code id>`** _move pointer to code id_
* **`JmpFalse <value>`** _pop value from stack and offset pointer to the value if it's false_
* **`JmpAbsFalse <code id>`** _pop value from stack and move pointer to code id if it's false_
* **`JmpTrue <value>`** _pop value from stack and offset pointer to the value if it's true_
* **`JmpAbsTrue <code id>`** _pop value from stack and move pointer to code id if it's true_


***

### Boolean
* **`Greater`** _pop two values (a and b) and push true if a > b or false if a < b_
* **`GreaterEq`** _pop two values (a and b) and push true if a >= b or false if a < b_
* **`Less`** _pop two values (a and b) and push true if a < b or false if a > b _
* **`LessEq`** _pop two values (a and b) and push true if a <= b or false if a > b_
* **`Equal`** _pop two values (a and b) and push true if a == b or false if a != b_
* **`NotEqual`** _pop two values (a and b) and push true if a != b or false if a == b_
* **`StrictEqual`** _pop two values (a and b) and push true if a === b or false if a !== b_
* **`NotStrictEqual`** _pop two values (a and b) and push true if a !== b or false if a === b_


***

### Math
* **`Add`** _pop two values from the stack, add it and push back;_
* **`Mult`** _pop two values from the stack, multiply it and push back;_
* **`Subt`** _pop two values from the stack, subtract the second from the first and push back into the stack;_
* **`Div`** _pop two values from the stack, divide the first value into the second values and push back the result;_
* **`Sqrt`** _pop value from the stack, calculate the root of value push back the result;_
* **`Pow`** _pop two values from the stack, raise the second value to power (the first value) and push back the result;_

***


