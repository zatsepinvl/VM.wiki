**1. Simple Math**

JS code:

    var a = 1+4;

VM code:

    .constant    
    0: number:1    
    1: number:4  
    .variable
    1 
    .code
    0: InitVar 0
    1: PushConst 0
    2: PushConst 1
    3: Add 0
    4: LoadVar 0
    5: Return 0
    .entrypoint
    0

***

**2. Simple Math**

JS code:

    var a=1;
    var b=1;
    var c=a*b;

VM code:

    .constant
    1: number:1
    2: number:1
    .variable
    3
    .code
    0: InitVar 0
    1: PushConst 0
    2: LoadVar 0
    3: InitVar 1
    4: PushConst 1
    5: LoadVar 1
    6: InitVar 2
    7: Mult 0
    8: LoadVar 2
    9: Return 0
    .entrypoint
    0 

***

**3. Function call**

JS code:

    A();
    function A()
    {
       var a = 1;
    }
    
VM code:
    .const
    0: number:1
    .variable
    0
    .code
    0: Call 0
    1: 