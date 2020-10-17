# Tarea 2.1
## Uso e instalación de OpenMP en OSX Mojave

En OSX, además de contar con Appstore para gestionar el software de la computadora, existen otros manejadores de paquetes parecidos a los que existen en Linux. En este caso usaremos **Homebrew**, el manejador con más paquetería y diversidad.

Para instalar Homebrew abrimos una terminal y usamos el siguiente comando de bash.

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

Una vez instalado, hacemos una instalacion de paquetes normal.

`brew update`  
`brew install libomp`

Una vez terminada la instalación procedemos a compilar nuestro código.

Debido al uso de **XCode** en Mac, la forma correcta de compilar código es la siguiente.

`clang -Xpreprocessor -fopenmp -lomp myfile.c`
