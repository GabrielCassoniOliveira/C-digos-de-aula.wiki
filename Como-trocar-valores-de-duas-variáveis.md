#include <stdio.h>

int main(){

int x,y,t;
printf("Digite o valor de X: ");
scanf("%d", &x);

printf("\nDigite o valor de Y: ");
scanf("%d", &y);

t = x;
x = y;
y = t;

printf("\nNovo valor de X: %d", x);
printf("\nNovo valor de Y: %d", y);

return 0;
}