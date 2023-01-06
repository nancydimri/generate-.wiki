# Generate Block  
* This block is used for parallel execution.  
* Uses when the same operation or module instance is repeated multiple times.  
**Syntax**  
```  
generate  
genvar gv;    
endgenerate     
```
* Inside block, can have module instance, user-defined primitives, continuous assignment, initial and always blocks.  
## genvar  
Genvar is the loop variable that can be declared inside or outside the generate block.  

 
In this type, we just generate the required module for the required number of times.  
The below example will show how to do an instantiation of the module for the required number in another module.  

**Code Snap**  
```
module mod_1;
bit [3:0]a;
bit [3:0]b;
initial begin
$display("mod_1 generate");
a=2;
b=3;
end
endmodule

module mod_2;
bit [6:0]sum;

generate
  genvar gv;  //default keyword
  for (gv=0;gv<=1;gv++)
  begin
  mod_1 mod_inst(); // instance of mod_1
  end
endgenerate

initial
begin
$display("module_2");
sum = mod_2.genblk1[0].mod_inst.a+mod_2.genblk1[0].mod_inst.b;
$display("Sum generation from mod_1[0] = %0d",sum);
// both mod_1[0] and mod_1[1] executes parallelly
sum =2*(mod_2.genblk1[1].mod_inst.a+mod_2.genblk1[1].mod_inst.b);
$display("Double of sum generation from mod_1[1]= %0d",sum);
end
endmodule  
  ```          

**Output Snap**  

<img width="793" alt="gen" src="https://user-images.githubusercontent.com/110443268/210970942-1bb400af-a82a-48a5-ba96-39c56873a89c.png">
                      
                                fig - Output for generate block


   
**Inter and intra Assignment delay **  

An inter-assignment delay statement has a delay value on the

  
 