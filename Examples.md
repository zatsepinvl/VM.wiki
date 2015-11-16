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
    var b=2;
    var c=a*b;

VM code:

    .code
    0: PushConst 1
    1: LoadVar a
    2: PushConst 2
    3: LoadVar b
    4: PushVar a
    5: PushVar b
    6: Mult 0
    7: LoadVar c
    8: Return 0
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

    .code
    0: PushArgsNum 0
    1: Call A
    2: Function 0
    3: PushConst 1
    4: LoadVar a
    5: Return undefined
    6: Return undefined
    .function
    A 2:0
    .entrypoint
    0