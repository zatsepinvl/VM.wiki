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

    A(1,1);
    function A(b)
    {
       var a = b+1;
    }
    
VM code:

    .code
    0: PushFunc 1
    1: LoadVar b
    2: PushConst 1
    3: PushVar b
    4: Add 0
    5: LoadVar a
    6: Return undefined
    7: LoadVar A
    8: PushConst 1
    9: PushConst 1
    10: PushArgCount 2
    11: Call A
    .entrypoint
    0