# 1. Generate Block  
* This block is used for parallel execution.  
* Uses when the same operation or module instance is repeated multiple times.  
**Syntax**  
```  
generate  
genvar gv;    
endgenerate     
```
* Inside block, can have module instance, user-defined primitives, continuous assignment, initial and always blocks.  

 **genvar  **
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


***

   
# 2. Inter and intra Assignment delay  

An **inter-assignment delay** statement has a delay value on the LHS of the assignment operator. this indicates that the statement itself is executed after the delay expires, and is the most commonly used form of delay control.   

an **intra-assignment dealy** is one where there is a delay on the RHS of the assignment operator. this indicates that the statement is evaluated and values of all signals on the RHS are captured first. Then it is assigned to the resultant signal only after the delay. 


**Syntax pf the inter assignment delay**  
```  
#<delay> <LHS> = <RHS>  
    
```  

**Syntax of the intra-assignment dealy**  
```  
<delay> #<LHS> = <RHS>  
    
```  
**Example:**

```
  module tb;
reg [3:0]a;
reg [3:0]b;
initial
begin
a=1;
b=1;
$monitor("time =%0d ; a= %0d ; b = %0d",$time,a,b);
#5 a=2;
#5 b=4;
fork
 a = #5 a+b;
 #3 a = b;
 join_none

end
endmodule

``` 
Here in the above example Inter and intra-assignment delays code

![in_it drawio (1)](https://user-images.githubusercontent.com/106074838/211134133-4ce4789a-5446-4cc9-a345-f4ac1d75d0b9.png)


        Fig. - output for Inter and intra-assignment delays code



The above example is the inter and intra-assignment dealy the 5-time units a and b are assigned using blocking statement. same as the 10-time units.   
at 13-time b value is assigned to the a value. in the intra-assignment dealy  

at 15-time a and b are evaluated but not yet assigned when the blocking statement which is a value a is executed. So when RHS of a is evaluated a additional of b still has an old value of 2 and 4 will be assigned to a. $monitor does not detect a change to display the statement. 


***


# 3. Packages are not hierarchical in nature  

![import1 drawio](https://user-images.githubusercontent.com/113417083/210945059-8afa4751-cb48-4f38-92e6-afb4558a5b70.png)  

      Figure 1: General example for importing packages.
  
Let us assume the above example, in which the `pkg1` are included with 2 files. In similar way `pkg2` is imported with `pkg1` along with including 2 files and `pkg3` is imported with `pkg2`and includes two more files.  

Since `pkg1` is imported inside `pkg2`, all the files which are included in `pkg1` are visible and can be reused by the `pkg2`.   
In similar way `pkg2 `is imported in `pkg3`, hence all the files included in `pkg2`can be used by `pkg3` files. Since the `pkg1` is not imported within the `pkg3`, the files included within that `pkg1` are not available and cannot be reused by `pkg3`.  

Eventhough we have imported `pkg1`inside `pkg2`, and if we still try to import only `pkg2` and assume that `pkg1` can be internally imported by `pkg2`, that is a wrong assumption. Every time if we need to import any file we need to specify it explicitly. Importing one file just imports the files within it, but not the another import file within the program. By the above example it is very clear that `pkg3` can use only file3.txt and file4.txt as they are included files in `pkg2`and import `pkg1` was also existed within the `pkg2`but it didn't even executed as it as not been triggered.   


**IN UVMF:**  


In UVMF, for system level testbench generation there will be generation of 3 main hierarchical packages they are agent_pkg ,sub_env_pkg and env_pkg. All the files included in agent_pkg are available for sub_env_pkg as it internally imports the agent_pkg and in similar way env_pkg imports sub_env_Pkg.   
   
 ![import2](https://user-images.githubusercontent.com/113417083/210991685-3e334279-e4f5-4d51-9276-58142ab8d666.jpg)

      Figure 2: Only sub_env_pkg is imported, agent_pkg files cannot be used in env_pkg as it has not been imported.
 

 Now if we try to compile and simulate the whole code we will get compile error as the files which are included in agent_pkg are not available to use at environment level because env_pkg as not imported the agent_pkg. Eventhough agent is hierarchically below the environmrnt still it was not able to access the agent_pkg. By this it is very clear that imports are not hierarchically usable, If we want to use any internal blocks files still we have to import that file and has to reuse. 



![import3](https://user-images.githubusercontent.com/113417083/210993648-86fb774f-f7a9-4445-8635-f1fb0e6ed00b.jpg)  

       Figure 3: agent_pkg and sub_env_pkg are imported in env_pkg for sucessfull compilation.

* **NOTE:** ``For Successful compilation of generated system level code using UVMF, we have to import the agent packages in the system level environment yaml file. So that all the files from sub_env blocks and agent blocks are available and can be used by the top_env block.``      


***

# 4. What is serial protocols?
- Serial communication is a commonly used method with which to exchange data between computers and peripheral devices. Serial transmission between the sender and receiver are subject to strict protocols which provide security and reliability and have led to its longevity and it's examples are SPI,I2C,RS232 etc.
- Used in shorter distances and Serial communication is the preferred method when dealing with circuits or processors with a limited number of I/O pins.

![image](https://user-images.githubusercontent.com/110448056/208593633-95a17ffa-1af3-473f-81fd-8745ac2e941b.png)

                                  Fig.1 Working of Serial Protocols

## Basic Modes of serial data transmission

- Binary pulses are used to transmit data in serial data transmission. The binary digit one is represented by five volts or a HIGH logic. Conversely, binary zero is denoted with a logic LOW or zero volts. In order to implement serial communication, a source and destination are required. They are also referred to as the sender and receiver. Various types of serial communication can be employed and are designated as Simplex, Half Duplex, and Full Duplex

- The Simplex method implements one-way data transmission. In this scheme, only the source or destination is active at any given time. If the source is sending data, the receiver has no choice but to accept the transmission. Simplex mode is used when broadcasting television or radio signals.
- Half Duplex mode permits the source and destination to both be active, but not simultaneously. Transmission only occurs in one direction at a time. A case in point can be seen when using the Internet. When you make a request from your computer for a webpage, the server processes the request. It then becomes the sender when returning the information to your computer, which is now the receiver.
- Full Duplex mode is the world’s most widely used form of serial communication. Source and destination are both active and can send and receive data simultaneously. Your smartphone is a prime example of full duplex mode in action.

## What is parallel protocols?
- More I/O lines are needed to implement parallel communication. When data is sent in a block of 8,16 or 32 bits, each bit needs its own physical I/O line. The speed of parallel transfer is faster than serial transmission but needs a larger number of I/O lines. Parallel data transfer is used in personal computers to exchange data with internal components such as the random access memory (RAM) or the CPU.

![image](https://user-images.githubusercontent.com/110448056/208593772-74eeb0f6-e1eb-41db-a484-09a159f27400.png)

                                Fig.2 Working of Parallel Protocols


 ## Difference between Serial and Parallel Protocols:

Serial Bus | Parallel Bus
-- | --
Sends one data bit at each clock pulse | Transfers a block of data at a simultaneously
Better method for long distance communication | Mostly used for short distance communication
Slow transmission speed | Faster speed of communication
Requires a single wire for data transmission | Requires ‘n’ number of lines for transmitting ‘n’ bits
Low installation cost | Higher installation cost
Example: Computer to Computer | Example: Computer to multifunction printer  

**Serial protocol divided into  two types:**  
* Serial synchronous protocol  
* Serial asynchronous protocol     

**Serial synchronous protocol - SPI protocol**
* Used for longer distance   
* Communication done with outside chip.  
* Master and slave have different clocks because both are working in different chip.  

**Limitation**  
* serial synchronous protocol cannot be used for more distance.    

**Serial asynchronous protocol - UART**   
* UART communication happens between single line.  
* Full duplex communication  
* UART has start bit and stop bit to indicate when the data transfer done.  
* High speed communication protocol  
* If distance is more, data loss may happen.   
* UART uses 128B/130B encoding for data transmission  

---

**Parallel Protocol**     
* Parallel Synchronous protocol  
* Parallel Asynchronous protocol  

**Parallel Synchronous protocol - APB Protocol**  
* Half duplex communication  
* Working on system clock   

**Parallel Asynchronous protocol - AXI protocol**  
* Burst based transaction  
* Full duplex Communication    

---

# 5. Protected variables can be get by other classes:  

Protected variables can be assessed by using set() and get() method. In parent class protected (variable) should set.(variable) and we can access that variable in child class using get.(variable).  

Example: 
    
       class fruit;  
       rand apple;  
       rand orange;  
       protected a = tomato;  
       set.(a);  
       endclass  

       class dryfruits extend fruit;
       get.(a);
       endclass  
 
***

 
# 6. Print Table using do_print() Method:

![rand_seq](https://user-images.githubusercontent.com/110448382/211132438-1e074940-5654-45f8-a706-419744d2344b.png)  

                         Figure 1: call print() function in random sequence class

![trans_do_print](https://user-images.githubusercontent.com/110448382/211132460-23e39e7e-246b-47d4-96d7-8af1d3747380.png)  

                         Figure 2: add printing preference in do_print() function in transaction class

![output_table](https://user-images.githubusercontent.com/110448382/211132496-102c8220-0d3e-4e16-8931-69c8a23bd8a8.png)  

                         Figure 3: output in table format

  
 