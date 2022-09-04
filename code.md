 module priorityif_3;
  4 int bill;
  5 initial begin
  6   bill = 6000; // assign the value
  7   $display ("Total bill = %0d",bill);
  8   $display ("------------------------");
  9   priority if (bill < 1000)begin // false
 10     $display ("Inside the priority if ");
 11     $display ("No discount");
 12   end
 13   else if (bill ==8000)begin //false
 14     $display ("Inside the first else if block ");
 15     $display ("10% discount available ");
 16   end
 17   else if (bill >8000)begin // false
 18     $display ("Inside the second else if block ");
 19     $display ("15% discount available");
 20   end
 21 $display ("Out from the conditional block");
 22 $display ("Do more shopping for more discount ......");
 23
 24 end
 25 endmodule




module priorityif_3;
int bill;
initial begin
  bill = 6000; // assign the value
  $display ("Total bill = %0d",bill);
  $display ("------------------------");
  priority if (bill < 1000)begin // false
    $display ("Inside the priority if ");
    $display ("No discount");
  end
  else if (bill ==8000)begin //false
    $display ("Inside the first else if block ");
    $display ("10% discount available ");
  end
  else if (bill >8000)begin // false
    $display ("Inside the second else if block ");
    $display ("15% discount available");
  end
$display ("Out from the conditional block");
$display ("Do more shopping for more discount ......");

end
endmodule
~
~
