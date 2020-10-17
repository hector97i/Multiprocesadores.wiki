
## Imagen a color a escala de grises

Para convertir una imagen a escala de grises podemos hacer una suma con pesos entre sus componentes RGB. Para comenzar debemos de copiar el componente del head de la imagen al nuevo. 

![](https://user-images.githubusercontent.com/43556352/96320491-2307d300-0fd8-11eb-9ede-1a0dcf89e2dc.jpg)

 Existen dos aproximaciones para este problema. Realizarlo moviendo datos directamente con apuntadores a memoria o reservar un bloque de memoria para manejar dentro del mismo la conversión final.

```C
unsigned char* arr_in = (unsigned char*)malloc(2782080*sizeof(unsigned char));
    unsigned char* arr_out = (unsigned char*)malloc(2782080*sizeof(unsigned char));

  int j= 0;
  while(!feof(image)){
        *(arr_in + j) = fgetc(image);
        *(arr_out + j) = *(arr_in + j);
        j++;
    }
    printf("%d\n", j);
    int count = 0;
    #pragma omp parallel for schedule(guided)
    for(int i = 0; i < 2782080; i+=3){

            b = *(arr_in + i);
            g = *(arr_in + i + 1);
            r = *(arr_in + i + 2);
            unsigned char pixel = 0.21*r+0.72*g+0.07*b;
            *(arr_in + i) = pixel;
            *(arr_in + i + 1) = pixel;
            *(arr_in + i + 2) = pixel;
            count += 3;
            if(count == ancho*3){
                i+=2;
                count = 0;
            }

    }
    

    #pragma omp parallel for schedule(guided)
    for(int i = 0; i < alto; i++){
        for(int j = 0; j < (ancho*3); j+= 3){
            *(arr_out + (i*((ancho*3)+2))+j) = *(arr_in + (i*((ancho*3)+2))+ (ancho*3) - j);
            *(arr_out + (i*((ancho*3)+2))+j + 1) = *(arr_in + (i*((ancho*3)+2))+ (ancho*3 )- j - 1);
            *(arr_out + (i*((ancho*3)+2))+j + 2) = *(arr_in + (i*((ancho*3)+2))+ (ancho*3) - j - 2);
        }
    }
    
    
    #pragma omp parallel for schedule(guided)
    for(int i = 0; i < 2782080; i++){
        fputc(*(arr_out + i), outputImage);
    }
```


Los resultados varian debido a que un ciclo for escribe en memoria la imagen de una manera no secuencial y por lo tanto dependiendo de la diferencia de tiempo de procesamiento entre cada hilo ocasiona distorsiones en la imagen.

Aquí podemos ver el resultado sin y con malloc.

![](https://user-images.githubusercontent.com/43556352/96320487-1edbb580-0fd8-11eb-9a63-245d4c8deddf.jpg)
![](https://user-images.githubusercontent.com/43556352/96320490-226f3c80-0fd8-11eb-83bd-01a594086bcc.jpg)

