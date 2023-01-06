# Generate Block  
* This block is used for parallel execution.  
* Uses when the same operation or module instance is repeated multiple times.  
**Syntax**  
generate    
endgenerate     

* Inside block, can have module instance, user-defined primitives, continuous assignment, initial and always blocks.  
## genvar  
Genvar is the loop variable that can be declared inside or outside the generate block.  

There are two types of generate blocks- 
**1. Loop generate construct**  
In this type, we just generate the required module for the required number of times.  
The below example will show how to do an instantiation of the module for the required number in another module.  

**Code Snap**  

**2.Conditional generate construct**  
In this type, we will generate the required module in another module by including a conditional statement also.  
The below example will show how to do this.  
**Code snap**    
   

  
 