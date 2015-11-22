**1. Simple Math**

JS code:

    var a = 1+4;

VM code:
    
    Init a
    Push 1
    Push 4
    Add 0
    Load a
    Push undefined
    Return 0

***

**2. Simple Math**

JS code:

    var a=1;
    var b=2;
    var c=a*b;

VM code:

    .code
    Init a
    Push 1
    Load a
    Init b
    Push 2
    Load b
    Push a
    Push b
    Mult 0
    Init c
    Load c
    Push undefined
    Return 0

***

**3. Function call**

JS code:

    
    function A(b)
    {
       var a = b+1;
    }
    A(1,1);

    or

    var A = function(b) 
    {
       var a = b+1;
    }
    A(1,1);

VM code:

    PushFunc 1
    Init b
    Load b
    Push 1
    Push b
    Add 0
    Init a
    Load a
    Push undefined
    Return 0
    Init A
    Load A
    Push 1
    Push 1
    PushArgCount 2
    Call A
    Push undefined
    Return 0