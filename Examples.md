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
    (4)Less
    (5)JmpFalse 6
    (6)Push 1
    (7)Push a
    (8)Add
    (9)Load a
    (10)JmpAbs 2
    (11)Stop

(*) values in round brackets are just for helping in counting code lines and mustn't be in a real VM code.
***


**3. Function call**

JS code:

    
    function A(a,b)
    {
       a = b+1;
    }
    A(1,1);

    or

    var A = function(a,b) 
    {
       a = b+1;
    }
    A(1,1);

VM code:

    PushAddr 2
    Jmp 11
    Init b
    Load b
    Init a
    Load a
    Push 1
    Push b
    Add
    Init a
    Load a
    Push undefined
    Return
    Init A
    Load A
    Push 1
    Push 1
    Call A
    Pop

***

**4. Objects**

JS code:

    
    a = new Object(); (or {} )
    a.b=1;
    var c = a.b;

    or

    a = { b: 1 };

VM code:

    PushObject
    Load a
    Push a
    Push "b"
    Push 1
    LoadProp
    Push a
    Push "b"
    PushProp
    Init c
    Load c


***


**5. Arrays**

JS code:

    
    a = new Array(); (or [] )
    a[0] = 1;

    or

    a = [ 1 ];

VM code:

    PushArray
    Load a
    Push a
    Push 0
    Push 1
    LoadProp