# C-5
Program result 2 numbers 
#include <stdio.h>
int main(){
int a=10, b=5, result;
printf("Bit-wise Operators with a=10 & b=5 \n");
result=a&b;
printf("a&b: %d \n", result);
result=a|b;
printf("a|b: %d \n", result);
result=a^b;
printf("a^b: %d \n", result);
result=~a;
printf("~a: %d \n", result);
return 0;
}
