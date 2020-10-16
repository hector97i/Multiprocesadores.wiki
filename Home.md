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

> DO I=1,N  
>   A(I) = A(I) + B(I) * C  
> ENDDO  

En el código de FORTRAN anterior, el cual comenzó con esta técnica, tenemos un ciclo con 4 iteraciones con una sola operación. Para paralelizar de mejor manera el código podemos reescribirlo de esta manera.

> DO I=1,N,4  
>         A(I) = A(I) + B(I) * C   
>         A(I+1) = A(I+1) + B(I+1) * C   
>         A(I+2) = A(I+2) + B(I+2) * C   
>         A(I+3) = A(I+3) + B(I+3) * C  
> ENDDO  

La mayoría de compiladores realizan esta optimización automáticamente.


