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
without else - The complier will read all the conditional blocks and gives warning .  
  
**snap of unique if ** - with and without else and if


**c. More than one condition is true**  
Compiler read the all conditional block sequential either the expression is true or not . If the more than one conditional block is true , as the output compiler execute the statements which are inside the first true block and also gives warning.   


**Uniqueif v/s if** 
|S.No|uniqueif|if|
|:----|:-------|:--|
|1.|



**snap**

### 5.unique0if  
Unique0if is same as unique if but unlike uniqueif does not report violation if none of the condition is true . unique0if is not synthesizable because it does not display warning in the output ,so the programmer can't be able to read the dead code or the error in the code properly .  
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



