**1. Simple Math**

JS code:

    var a = 1+4;

VM code:

    .code
    0: PushConst 1
    1: PushConst 4
    2: Add 0
    3: LoadVar a
    4: Return 0
    .entrypoint
    0

***

**2. Simple Math**

JS code:

    var a=1;
    var b=1;
    var c=a*b;

VM code:

    .code
    1: PushConst 0
    2: LoadVar a
    3: PushConst 1
    4: LoadVar b
    5: PushVar a
    6: PushVar b
    7: Mult 0
    8: LoadVar c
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