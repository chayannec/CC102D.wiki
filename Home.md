
#include <stdio.h>
#include <math.h>

 
void main() {
    int arr[]={1,2,3};
    int i, j;
    int a[3], b[3], c[3];
   
    for (i=0; i<3; i++){

        float X1, X2;
        printf("ingrese coeficientes enteros de menor a mayor: \n");
        scanf("%d%d%d", &a[i], &b[i] ,&c[i]);
        
        if((pow(b[i],2) - 4*a[i]*c[i])>0){
            X1=((-b[i]) + sqrt(pow(b[i],2) - 4*a[i]*c[i]))/(2*a[i]);
            X2=((-b[i]) - sqrt(pow(b[i],2) - 4*a[i]*c[i]))/(2*a[i]);
            printf("las raices existen en los reales y son: \n");
            printf("raiz 1: %.2f\n", X1);
            printf("raiz 2: %.2f\n", X2);
        }
        else if((pow(b[i],2) - 4*a[i]*c[i])==0){
            X1=(-b[i])/(2*a[i]);
            printf("Es trinomio cuadrado perfecto\n");
            printf("la raice existe en los reales y es: \n");
            printf("raiz: %.2f\n", X1);
        }
        else {
            printf("la ecuaciC3n no tiene solucion en los reales.\n");
        }
        
     
    }
    
    for (j=0; j<3; j++){
        
        printf("M%d=[%d, %d, %d]\n", j+1, a[j], b[j], c[j]);
    }
    
}   