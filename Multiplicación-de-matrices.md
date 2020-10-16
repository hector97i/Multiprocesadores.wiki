
## Multiplicacion de matrices 
### Unroll

Para paralelizar la multiplicación de dos matrices que tienen un orden secuencial en el algoritmo podemos usar el método unroll. Este paradigma permite realizar un mayor número de cálculos en menos iteraciones, de esta manera se pueden paralelizar las operaciones dentro de una misma iteración.

```FORTRAN
DO I=1,N  
   A(I) = A(I) + B(I) * C  
ENDDO  
```

En el código de FORTRAN anterior, el cual comenzó con esta técnica, tenemos un ciclo con 4 iteraciones con una sola operación. Para paralelizar de mejor manera el código podemos reescribirlo de esta manera.

```FORTRAN
DO I=1,N,4  
     A(I) = A(I) + B(I) * C   
     A(I+1) = A(I+1) + B(I+1) * C   
     A(I+2) = A(I+2) + B(I+2) * C   
     A(I+3) = A(I+3) + B(I+3) * C  
ENDDO  
```

La mayoría de compiladores realizan esta optimización automáticamente.

### Unroll and Jam

En esta técnica se realiza un unroll inicial pero se procede a interlazar los ciclos externos con los internos para tener un código mucho mejor optimizado y puede terminar en ciclos anidados lo cual significa una linealidad en las operaciones mas fácil de manejar.


### Multiplicación 

La multiplicación de dos matrices en `unroll_and_jamm.c` se realiza en las líneas de 26-38.

```C
for (int i = 0; i < n; i+=3){
        for (int j = 0; j < n; j++){
            c[i][j] = 0;
            c[i + 1][j] = 0;
            c[i + 2][j] = 0;
            for (int k = 0; k < n; k++){
                c[i][j] = c[i][j] + m[i][k] * m[k][j]; 
                c[i + 1][j]=c[i + 1][j] + m[i + 1][k] * m[k][j]; 
                c[i + 2][j]=c[i + 2][j] + m[i + 2][k] * m[k][j];               
            }
        }
    }
```

Podemos observar los ciclos anidados con multiples operaciones por cada ciclo, los cuales son posibles paralelizar.
