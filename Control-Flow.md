# Control flow 
## Conditional Statements  
Conditional statements used to check whether the statements in the blocks are executed or not . Conditional statement create the block of statements . If the expression given is -   
**true** - Execute the set of statements in the block.  
**false** - the statements inside that block will not executed .
**else** - if the expressions are false then the else block statements will execute at last . 

There are different types of conditional statements . These are --  
### 1. if without else  
flow chart -  
This conditional statement is use for the basic codes where only need to make decision by giving one condition . If the expression in the condition is -  
**true** - execute the statements in the block .  
**false** - will not execute the statement .  

**Syntax**  
`if(condition)begin  `
`Statements ;  `
`end  `

_Note_  
For more than one statement in conditional blocks , need to use begin end block. Statements inside the begin end block execute in sequential manner .  

**snap**  


***

### 2. if else 
This conditional statement has two set of statements, one in the `if` block other one in the else block . If the expression in the `if` block is true , statements inside it will execute or if the expression is false ,statements inside the `else` block will execute.  
`else` block doesn't check any expression to execute statements inside it , it just execute after if expression false .  
**Syntax**  
`if(condition) begin  `  
`Statement1;`  
`Statement2;`  
`------`  
`StatementN;  `  
`end  `  
`else begin  `  
`Statement1;  `  
`Statement2;  `  
`---------  `  
`StatementN;`  
`end `  
  
**snap**  

***
 
###3. if else ladder  
This conditional statement help us to decide among multiple options or expression . As soon as the expression become true , the statements inside it execute and remaining code blocks bypassed . If none of the expression is true , the else block execute .   
else block is an optional block in the ladder . It is use to avoid the confusion in code .  
**Syntax**  

`if(condition) begin  `  
`Statement1;`  
`Statement2;`  
`------`  
`StatementN;  `  
`end  `  
`elseif begin  `  
`Statement1;`  
`Statement2;`  
`------`  
`StatementN;  `  
`end   `  
  
`else begin  `  
`Statement1;  `  
`Statement2;  `  
`---------  `  
`StatementN;`  
`end `  

**snap** 


***
In systemverilog , there are three version of conditional statement is updated . These are -  
###4. uniqueif  
This is the updated conditional statement . In uniqueif conditional statement, unlike the if else block the compiler read all the blocks sequentially either block is true or not .  
**Syntax**  
`uniqueif(condition)begin  `  
`Statements;  `  
`end   `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  
 

There are three possibilities to know the working of unique if block and these are 
**a. Only one expression is true**   
If only expression is true uniqueif conditional statement will work same as the basic if else block . 
**snap of comparison**  - paste two snaps - unique if and if else 

 
**b. None of the condition is true**  
**flow chart**  
with else -  else block statements execute .
without else - The complier will read all the conditional blocks and gives warning.  
  
**snap of unique if ** - with and without else and if


**c. More than one condition is true**  
The compiler read all conditional blocks sequential whether the expression is true or not.If more than one conditional block is true , as the output compiler execute the statements which are inside the first true block and also gives a warning.   


**Uniqueif v/s if** 
|S.No|uniqueif|if|
|:----|:-------|:--|
|1.|



**snap**

### 5.unique0if  
Unique0if is the same as unique if but unlike unique if does not report a violation if none of the conditions is true. unique0if is not synthesizable because it does not display a warning in the output, so the programmer can't be able to read the dead code or the error in the code properly.  
**Syntax**  
`unique0if(condition)begin  `  
`Statements;  `  
`end   `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  


***

### 6.priority if   
priority if executes conditions sequentially. To get the clarity of working on priority if, three conditions are specified and these are -  
**a. only one conditional expression is true**  
 When only one condition is true, the priority if block is as same as the if else if ... block.
`module priorityif_1;`
`int a;`
`byte b;`
`int c;`
`initial begin`
 `$display ("The default size of a = ",$bits(a));`
 `$display ("The default size of b = ",$bits(b));`
 `$display ("The default size of c = ",$bits(c));`
 `$display ("-----------------------------------");`
 `a = 10; //assign value`
 `b= 12;  // assign value`
 `c=13;   // assign value`
 `priority if (a == $bits(a))begin`
   `$display ("Inside the priority if block");`
   `$display ("Here , value assign to a = default size of a ");`
 `end`
 `else if ($bits(a)== $bits(c))begin`
   `$display ("Inside the first else if block ");`
   `$display ( " Default size of a = default size of c ");`
 `end`
 `else if (a>b)begin`
   `$display ("Inside the second else if block ");`
   `$display ("value of a is greater than b ");`
 `end`
 `$display ("-----------------------------");`
`$display ("Out from the block ");`
`end`
`endmodule`














