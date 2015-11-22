**1. Simple Math**

JS code:

    var a = 1+4;

VM code:

    PushConst 1
    PushConst 4
    Add 0
    LoadVar a
    Return undefined

***

**2. Simple Math**

JS code:

    var a=1;
    var b=2;
    var c=a*b;

VM code:

    .code
    PushConst 1
    LoadVar a
    PushConst 2
    LoadVar b
    PushVar a
    PushVar b
    Mult 0
    LoadVar c
    Return undefined

***

**3. Function call**

JS code:

    A(1,1);
    function A(b)
    {
       var a = b+1;
    }
    
VM code:

    PushFunc 1
    LoadVar b
    PushConst 1
    PushVar b
    Add 0
    LoadVar a
    Return undefined
    LoadVar A
    PushConst 1
    PushConst 1
    PushArgCount 2
    Call A
    Return undefined