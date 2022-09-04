# Control flow 
## Conditional Statements  
Conditional statements are used to check whether the statements in the blocks are executed or not. Conditional statements create the block of statements. If the expression given is -   
**true** - Execute the set of statements in the block.  
**false** - the statements inside that block will not be executed.
**else** - if the expressions are false then the else block statements will execute at last. 

There are different types of conditional statements. These are --  
### 1. if without else  
flow chart -  
This conditional statement is used for the basic codes where only need to make a decision by giving one condition. If the expression in the condition is -  
**true** - execute the statements in the block.  
**false** - will not execute the statement.  

**Syntax**  
`if(condition)begin  `
`Statements;  `
`end  `

_Note_  
For more than one statement in conditional blocks, need to use begin end block. Statements inside the begin end block execute in a sequential manner.  

**snap**  


***

### 2. if else 
This conditional statement has two sets of statements, one in the if block and another in the else block. If the expression in the `if` block is true, statements inside it will execute or if the expression is false, statements inside the `else` block will execute.  
`else` block doesn't check any expression to execute statements inside it, it just executes after if the expression is false.  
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
This conditional statement helps us to decide among multiple options or expressions. As soon as the expression becomes true, the statements inside it execute and the remaining code blocks are bypassed. If none of the expressions is true, the else block executes.   
else block is an optional block in the ladder. It is used to avoid confusion in code.  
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
In SystemVerilog, there are three versions of a conditional statement updated. These are -  
### 4. unique if   
This is the updated conditional statement. In unique if conditional statement, unlike the if-else block the compiler read all the blocks sequentially either block is true or not.  
**Syntax**  
`unique if(condition)begin  `  
`Statements;  `  
`end   `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  
`else if (condition) begin  `  
`Statements;  `  
`end  `  
 

There are three possibilities to know the working of a unique if block and these are 
**a. Only one expression is true**   
If only the expression is true unique if conditional statement will work the same as the basic if else block. The output will be the, set of statements inside the block which is executing.  
Example - Below example shows the three conditional blocks unique if, else if, else if. Here, there are two variables declared one is bit type and the other is int type.  
size() is a default function of SV, use to get the size of the given variable. The size of a is 5 and b is 32 (default size if int data type ). So, the size of b is greater than a, which means unique if conditional expression is true . Then, compiler jumps from the conditional block code and does not execute other conditonal blocks (else if blocks).  

` bit [4:0] a;`  
 `int b ;`  
 `initial begin`  
 `unique if ($size(a)<$size(b))begin //True  `  
   `$display ("Inside the unique if block");`  
   `$display ("The size of a is smaller than b ");`  
 `end`  
 `else if ($size(a)==$size(b)) begin //False`  
   `$display ("Inside the first else if block");`  
   `$display ("Size of a = Size of b");`  
 `end`  
 `else if ($size(a)>$size(b))begin //False`  
   `$display ("Inside the second else if block");`  
   `$display ("Size of a is greater than size of b ");`  
 `end`  
 `$display ("Out from conditional block ");`  
`end`  

**output snap**









 
**b. None of the conditions is true**  
**flow chart**  
with else -  else block statements execute.  
Example - Below example s


`int  money;`  
`initial begin`  
  `money = 900;`  
`$display ("Money in account  = %0d",money);`  
`$display ("------------------------");`  
`unique if (money>1000)begin`  
  `$display ("Inside the unique if block ");`  
  `$display ("can withdraw money  ");`  
`end`  
`else if (money==0)begin`  
  `$display ("Inside the first else if block ");`  
  `$display ("Account block .");`  
`end`  
`else`  
  `$display ("Money withdrawal not allowed .");`  
  `$display ("--------------------------------");`  
  `$display ("Out of the conditional block ");  
  
`end`  



**without else** - The compiler will read all the conditional blocks and gives a warning.  
 Example -  Below example has 
`bit [3:0] a;`  
`initial begin`  
  `a =13;`  
  `$display ("The value of a = %0d", a);`  
  `$display ("------------------------");`  
  `unique if (a%2 == 0)begin  // false`  
    `$display ("Inside the unique if block ");`  
    `$display ("a is an even number");`  
  `end`     
  `else if (a <2)begin // false`  
  `$display (" Inside the else if block ");`  
  `$display ("a is smaller than 2 ");`  
`end`  
`else if (a !=13) begin // False`  
  `$display ("Inside the second else if block ");`  
  `$display ("a is not equal to 13 ");`     
`end`  
`$display ("Out of the conditional block ");`  

`end`  

  
**snap of unique if ** - with and without else and if


**c. More than one condition is true**  
The compiler read all conditional blocks sequential whether the expression is true or not. If more than one conditional block is true, the output compiler executes the statements which are inside the first true block and also gives a warning.   

`bit [3:0] a;`  
`initial begin`  
  `a = 12;`  
  `$display ("The value of a = %0d", a);`  
  `$display ("------------------------");`  
  `unique if (a%2 ==0)begin`  
    `$display ("Inside the unique if block ");`  
    `$display ("a is an even number.");`  
  `end`  
  `else if (a>0)begin`  
    `$display ("Inside the first else if block ");`  
    `$display ("a is a positive number");`  
  `end`  
  `else if (a ==12)begin`  
    `$display ("Inside the second else if block ");`  
    `$display ("Value of a =12");`  
  `end`  
  `$display ("Out from the conditional blocks");`  
  `$display ("---------------------------------");`    

`end`    
 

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
priority if executes conditions sequentially. 
**Syntax**  
`priority if (cond_expression)begin  `  
`Statements;  `  
`end  `  
`else if (cond_expression)begin  `  
`Statements;  `  
`end  `  
`-------`  
`else begin //(optional) `  
`Statements ;`  
`end `  







To get the clarity of working on priority if, three conditions are specified and these are -  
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














