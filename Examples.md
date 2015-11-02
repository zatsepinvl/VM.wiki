**1.**

Code on JS:

    var a = 1+4;

VM code:

    .constant    
    0 number:1    
    1 number:4  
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

**2. var c=**