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

support code:

      Push <need arguments count (= nac)> //in this case nac=2
      Subt //we have already push in the stack sent arguments count (= sac), in this case sac = 4
      Load subt //the name "subt" of variable is just for example
      Push subt
      Push 0
      Less
      JmpFalse 7 //here we chack if the nac < sac
      Pop
      Push
     
      
      
      