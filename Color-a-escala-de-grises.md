
## Imagen a color a escala de grises

Para convertir una imagen a escala de grises podemos hacer una suma con pesos entre sus componentes RGB. Para comenzar debemos de copiar el componente del head de la imagen al nuevo. 

![](https://user-images.githubusercontent.com/43556352/96320491-2307d300-0fd8-11eb-9ede-1a0dcf89e2dc.jpg)

 Existen dos aproximaciones para este problema. Realizarlo moviendo datos directamente con apuntadores a memoria o reservar un bloque de memoria para manejar dentro del mismo la conversión final.

Los resultados varian debido a que un ciclo for escribe en memoria la imagen de una manera no secuencial y por lo tanto dependiendo de la diferencia de tiempo de procesamiento entre cada hilo ocasiona distorsiones en la imagen.

Aquí podemos ver el resultado sin y con malloc.

![](https://user-images.githubusercontent.com/43556352/96320487-1edbb580-0fd8-11eb-9a63-245d4c8deddf.jpg)
![](https://user-images.githubusercontent.com/43556352/96320490-226f3c80-0fd8-11eb-83bd-01a594086bcc.jpg)

