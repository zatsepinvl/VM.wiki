## Important

There is available to send no-limited amount of arguments in a function in JavaScript. To provide this, You should generate this code before any function disctiption.

JS code: 

      function A (a, b)
      {
        return a * b;
      }
      A(1,2,3,4);

VM code:
      
      PushAddr 2
      Jmp 31
      
      //suppoort code:

      Push <need arguments count (= nac)> //in this case nac=2
      Subt //we have already push in the stack sent arguments count (= sac), in this case sac = 4
      Load subt //the name "subt" of the variable is just for example, in this case subt = 2
      Push subt
      Push 0
      Greater
      JmpFalse 7 //here we chack if the nac < sac and pop unnecessary values from the stack
      Pop
      Push subt
      Push 1
      Subt
      Load subt
      Jmp -9
      Push subt
      Push 0
      Less
      JmpFalse 7 //here we chack if the nac > sac and push in stack undefined value's
      Push undefined
      Push subt
      Push 1
      Add 
      Load subt
      Jmp -9

      //finish support code

      Init b
      Load b
      Init a
      Load a
      Push a
      Push b
      Mult
      Return
      Load A
      Push 1
      Push 2
      Push 3
      Push 4
      Push 4 //push in the stack sac
      Call A
      
      
      
     
      
      
      