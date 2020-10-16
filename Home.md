# Tarea 2.1
## Uso e instalación de OpenMP en OSX Mojave

En OSX, además de contar con Appstore para gestionar el software de la computadora, existen otros manejadores de paquetes parecidos a los que existen en Linux. En este caso usaremos Homebrew, el manejador con más paquetería y diversidad.

Para instalar Homebrew abrimos una terminal y usamos el siguiente comando de bash.

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

Una vez instalado, hacemos una instalacion de paquetes normal.

`brew update`  
`brew install libomp`

Una vez terminada la instalación procedemos a compilar nuestro código.

Debido al uso de XCode en Mac, la forma correcta de compilar código es la siguiente.

`clang -Xpreprocessor -fopenmp -lomp myfile.c`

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

## Imagen a color a escala de grises

Para convertir una imagen a escala de grises podemos hacer una suma con pesos entre sus componentes RGB. Para comenzar debemos de copiar el componente del head de la imagen al nuevo. 

![](https://user-images.githubusercontent.com/43556352/96320491-2307d300-0fd8-11eb-9ede-1a0dcf89e2dc.jpg)

 Existen dos aproximaciones para este problema. Realizarlo moviendo datos directamente con apuntadores a memoria o reservar un bloque de memoria para manejar dentro del mismo la conversión final.

Los resultados varian debido a que un ciclo for escribe en memoria la imagen de una manera no secuencial y por lo tanto dependiendo de la diferencia de tiempo de procesamiento entre cada hilo ocasiona distorsiones en la imagen.

Aquí podemos ver el resultado sin y con malloc.

![](https://user-images.githubusercontent.com/43556352/96320487-1edbb580-0fd8-11eb-9a63-245d4c8deddf.jpg)
![](https://user-images.githubusercontent.com/43556352/96320490-226f3c80-0fd8-11eb-83bd-01a594086bcc.jpg)

