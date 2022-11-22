## Introducción
En este repositorio se pondrán a prueba diversos códigos con el propósito de hacer una comparación de tiempos de ejecución en nuestro equipo de computo y un servidor en la nube. Como ya se había mencionado previamente el servidor escogido es el servidor de Google el cual mostraremos como se configurara para futuros trabajos. Hay que destacar que con las características que se mencionará tuvo un costo de $55.00 pesos aproximadamente no obstante Google nos otorga $300.00 pesos para hacer varios servidores. El costo dependerá de las características que le otorguemos como la RAM, almacenamiento, Sistema Operativo entre otras cosas.
***

## Pasos para crear un servidor en la nube
A continuación se mostraran los pasos para crear nuestro servidor.    
Google Cloud - Google Cloud Storage     
https://cloud.google.com/google/cloudstorage

> ### Datos de la Laptop
> Procesador: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz   2.30 GHz  
> RAM:  8.00 GB (7.77 GB utilizable)   
> ROM:  1.00 TB y 250 GB en disco sólido. 

> ### Configuración
> Sistema operativo: Ubuntu 18.04   
> Servidor: América del Norte    
> RAM:  8 GB     
> ROM: 15 GB

[![Captura-de-pantalla-11.png](https://i.postimg.cc/1zVZywq8/Captura-de-pantalla-11.png)](https://postimg.cc/QBDzbBSD)
[![Captura-de-pantalla-12.png](https://i.postimg.cc/50wdCJp1/Captura-de-pantalla-12.png)](https://postimg.cc/cg45pVV5)
[![Captura-de-pantalla-13.png](https://i.postimg.cc/NMhvFF6p/Captura-de-pantalla-13.png)](https://postimg.cc/cKcb5s5n)
[![Captura-de-pantalla-14.png](https://i.postimg.cc/FzNtb6nS/Captura-de-pantalla-14.png)](https://postimg.cc/jwgktMTq)
[![Captura-de-pantalla-15.png](https://i.postimg.cc/NfzCL9cm/Captura-de-pantalla-15.png)](https://postimg.cc/rK5NPpzw)
[![Captura-de-pantalla-16.png](https://i.postimg.cc/zGHthzzM/Captura-de-pantalla-16.png)](https://postimg.cc/68wfJNGL)
[![Captura-de-pantalla-17.png](https://i.postimg.cc/6QsHLkTQ/Captura-de-pantalla-17.png)](https://postimg.cc/PC4zdFWG)
[![Captura-de-pantalla-18.png](https://i.postimg.cc/9fGLxLqY/Captura-de-pantalla-18.png)](https://postimg.cc/67pVqLc8)
[![Captura-de-pantalla-19.png](https://i.postimg.cc/76wmjS38/Captura-de-pantalla-19.png)](https://postimg.cc/VSZqCrZD)
[![Captura-de-pantalla-20.png](https://i.postimg.cc/nrw2s56p/Captura-de-pantalla-20.png)](https://postimg.cc/1Vww2Wmj)
[![Captura-de-pantalla-21.png](https://i.postimg.cc/D0z5wFpx/Captura-de-pantalla-21.png)](https://postimg.cc/r0v5h6k4)
[![Captura-de-pantalla-22.png](https://i.postimg.cc/cHhXW6hK/Captura-de-pantalla-22.png)](https://postimg.cc/MMcyb6hx)

***

## Códigos
Para la sección de códigos se harán diversas pruebas con diferentes códigos para tomar el tiempo de ejecución de este. Todos los códigos se anexarán en una carpeta.

### Comparación de Actividad 1.3
En este código lo que hacemos es generar "múltiples acciones" con el fin de saber que thread fue el que nos respondió primero y en que orden fueron tomados. Se utilizaron 3, 6, 9, 18 threads para realizar estas operaciones.
[![Captura-de-pantalla-28.png](https://i.postimg.cc/HknDwRWf/Captura-de-pantalla-28.png)](https://postimg.cc/2VsKmHZw)
> * Tiempo de ejecución en LapTop:    0.002000
> * Tiempo de ejecución en servidor:  0.000344
[![Captura-de-pantalla-29.png](https://i.postimg.cc/VkhyDgd5/Captura-de-pantalla-29.png)](https://postimg.cc/v45SmW7d)
> * Tiempo de ejecución en LapTop:    0.004944
> * Tiempo de ejecución en servidor:  0.000583
[![Captura-de-pantalla-30.png](https://i.postimg.cc/fbSGFd9C/Captura-de-pantalla-30.png)](https://postimg.cc/VS1Z0d40)
> * Tiempo de ejecución en LapTop:    0.006786
> * Tiempo de ejecución en servidor:  0.000650
[![Captura-de-pantalla-23.png](https://i.postimg.cc/TYtSvN1d/Captura-de-pantalla-23.png)](https://postimg.cc/F7JGjZ08)
> * Tiempo de ejecución en LapTop:    0.004171
> * Tiempo de ejecución en servidor:  0.001198

### Comparación de Actividad 1.4
Determina  el  número  de  theards  óptimo  para  el  cálculo  de  la  solución  con  el  mayor número de puntos que permita la arquitectura de nuestro procesador. Se mostrará una gráfica para que se puedan visualizar cómo se determino el resultado y la selección de número de 
threads para cada prueba. 
[![Captura-de-pantalla-24.png](https://i.postimg.cc/VkjCbpt1/Captura-de-pantalla-24.png)](https://postimg.cc/sMgXknK0)
> * Tiempo de ejecución en LapTop:    2.001725
> * Tiempo de ejecución en servidor:  8.456709

[![Captura.png](https://i.postimg.cc/hvNx2HWp/Captura.png)](https://postimg.cc/p5YpTcdF)
[![c.png](https://i.postimg.cc/FzY3ghqY/c.png)](https://postimg.cc/BPGjJfJ3)

### Comparación de Actividad 1.5
Para este código realizaremos dos actividades un programa se encargara de realizar los procesos utilizando la memoria RAM y otro utilizara el disco duro. Cada programa utilizará 6 threads para hacer los procesos y un valor de 10000000 para calcular los valores de euler. Cada programa guardará los valores para poder observar que tan preciso son los resultados. Y  finalmente, revisaremos varias operaciones matemáticas (como la exponencial, potencia, 
trigonométricas,  etcétera)  para  corroborar  cual  es  más  lenta  en  comparación  a  la  suma  y mostraremos los resultados en una tabla con un número de pasos de 120000. 

### RAM
[![Captura-de-pantalla-25.png](https://i.postimg.cc/RV28Xs0N/Captura-de-pantalla-25.png)](https://postimg.cc/QHk0Mq13)
> * Tiempo de ejecución en LapTop:    0.003639
> * Tiempo de ejecución en servidor:  0.013663
### Disco Duro
[![Captura-de-pantalla-26.png](https://i.postimg.cc/L64fG2nW/Captura-de-pantalla-26.png)](https://postimg.cc/Lh7n1dkk)
> * Tiempo de ejecución en LapTop:     7.701824
> * Tiempo de ejecución en servidor:  30.972593

### Math
[![Captura-de-pantalla-32.png](https://i.postimg.cc/nLd6Cktn/Captura-de-pantalla-32.png)](https://postimg.cc/rdrhH5mH)
> * Tiempo de ejecución en LapTop:     0.002435
> * Tiempo de ejecución en servidor:   0.002941

### Comparación de Actividad 2.1
En este programa realizara la conversión a escala de grises utilizando threads para una mayor rapidez. Para realizar esto tendremos que utilizar una imagen en formato ".bmp". Lo que tendremos como salida es una imagen a escala de grises y el tamaño de la imagen en pixeles. El programa deberá invertir 
la  imagen  de  forma  horizontal  y  de  manera  vertical en tamaño “normal” (700x700 pixeles) y una imagen de “gran formato” (2,000 pixeles de ancho o alto). 
#### Imagen normal
[![Captura-de-pantalla-26.png](https://i.postimg.cc/L64fG2nW/Captura-de-pantalla-26.png)](https://postimg.cc/Lh7n1dkk)
> * Tiempo de ejecución en LapTop:    0.013619
> * Tiempo de ejecución en servidor:  0.003784

#### Imagen grande
[![Captura-de-pantalla-33.png](https://i.postimg.cc/Pxj2fvCd/Captura-de-pantalla-33.png)](https://postimg.cc/VSKjD69h)
> * Tiempo de ejecución en LapTop:    0.003926
> * Tiempo de ejecución en servidor:  0.000719

#### Imagen utilizada
[![imag.png](https://i.postimg.cc/rp1gS4gH/imag.png)](https://postimg.cc/Jyhb8Gf3)
#### Imagen transformada
[![img2-dd.png](https://i.postimg.cc/pLdd7skH/img2-dd.png)](https://postimg.cc/mt0R1N0X)

#### Imagen utilizada
[![ima2.webp](https://i.postimg.cc/kGXr4p2M/ima2.webp)](https://postimg.cc/vgj22X7C)
#### Imagen transformada
[![ima2-rh.png](https://i.postimg.cc/HkfC2zh3/ima2-rh.png)](https://postimg.cc/w1cPxXHs)

### Comparación de Actividad 2.2 (blurring)
En este último código lo que realizaremos es un efecto de desvanecido en la imagen o bluring. Para esto necesitamos lo mismo que el programa anterior, una imagen en formato ".bmp" y un tamaño de aproximadamente 600x600 pixeles. Una vez teniendo esto realizaremos el mismo proceso pero con un bluring más intenso para que al final hagamos un gif(se anexará a la carpeta donde se encuentran los códigos) el cual se mostrara la imagen que se le va aplicando el efecto de bluring. Lo que tenemos de salida es la imagen a escala de grises y con el efecto aplicado y el tamaño de la imagen en pixeles.
[![Captura-de-pantalla-27.png](https://i.postimg.cc/7606Pg1K/Captura-de-pantalla-27.png)](https://postimg.cc/mzZR8159)
> * Tiempo de ejecución en LapTop:    0.122460
> * Tiempo de ejecución en servidor:  0.087720
#### Imagen utilizada
[![ima.png](https://i.postimg.cc/zf37Qfwz/ima.png)](https://postimg.cc/R35w64by)
#### Imagen transformada
[![gtr35-HD-bmp-out-9x9.png](https://i.postimg.cc/fR855d9q/gtr35-HD-bmp-out-9x9.png)](https://postimg.cc/0zJpybZ7)

## Conclusiones
Como se puede observar, en algunos de los códigos la diferencia es significativa. En algunos casos los tiempos de ejecución del equipo de computo es menor a del servidor. Esto probablemente se deba a que había más aplicaciones ejecutándose al momento de correr los programas. Así mismo, podemos observar que en la mayoría los códigos corridos en la LapTop tiene una mejor respuesta, esto es lo esperado ya que al ser la nube un servicio y el trafico de datos es mayor. Además agregamos que el servicio de Google es una buena opción para tener un servidor en la nube.
