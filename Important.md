## Important

There is available to send no-limited amount of arguments in a unftion in JavaScript. To provide this, You should generate this code before any function disctiption.

JS code: 

      function A (a, b)
      {
        return a * b;
      }
      A(1,2,3,4);

VM code:
      
      PushAddr 2
      Jmp 
      Push <need arguments count (= nac)> _//in this case nac=2_
      Subt _//we have already push in the stack sent arguments count (= sac), in this case sac = 4_
      Load subt _//the name "subt" of variable is just for example_
      Push subt
      Push 0
      Less
      JmpFalse 7 _//here we chack if the nac < sac_
      Pop
      Push
     
      
      
      