**1. Simple Math**

JS code:

    var a=1;
    var b=2;
    var c=a*b;

VM code:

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

**2. While**

JS code:

    a = 1;
    while(a < 5)
    {
       a = a + 1;
    }

VM code:
    
    (0)*Push 1
    (1)Load a
    (2)Push a
    (3)Push 5
    (4)Less 0
    (5)JmpFalse 11
    (6)Push 1
    (7)Push a
    (8)Add 0
    (9)Load a
    (10)Jmp 2
    (11)Push indefined
    (12)Return 0  

(*) values in round brackets are just for helping in counting code lines and mustn't be in a real VM code.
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