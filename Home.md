# Home

## OpenMP: Instalación y uso en macOS Catalina

Open MP (Open MultiProcessing) es una herramienta que permite agregar paralelismo a nuestros códigos de aplicación. Consiste en un conjunto de directivas de compilación, rutinas de biblioteca y variables de entorno que influyen en el comportamiento en tiempo de ejecución de un programa.

A continuación describiremos cómo instalar la herramienta OpenMP si estamos utilizando el sistema operativo macOSCatalina, ademas de cómo com pilar y algunas instrucciones para su uso. 

### ¿Cómo instalarlo?

OpenMP se puede instalar con ayuda de Brewhome, que es un Administrador de Paquetes (Package Manager) para macOS o Linux. Brewhome se instala copiando la siguiente linea en la Terminal 

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

Al finalizar le instalación de Homebrew,para instalar OpenMP simplemente tenemos que escribir en la Terminal el comando:

 `brew install libomp`

La instalación de Homebrew y OpenMP es sencilla ya que la Terminal te lleva paso a paso hasta finalizarla.

### ¿Cómo comenzar a utilizarlo?

Para que un archivo en C utilice OpenMP se debe incluir el encabezado de OpenMP (omp.h). Para compilarlo usando gcc (también g++ y gfortran) se debe incluir durante la compilación la bandera: -fopenmp .

Los comandos para compilar un archivo en C utilizando OpenMP en la Terminal por lo tanto serían los siguientes:
 
```
gcc -fopenmp archivo.c
export OMP_NUM_THREADS=6
./a.out
```
La instrucción export `OMP_NUM_THREADS=6` lo que hace es asignar el número de "Hilos de procesamiento" en los que se va a dividir un proceso a paralelizar, este puede ser cambiado dependiendo del número de subprocesos físicos y virtuales que nos pueda dar nuestro sistema.

En el caso de que la instrucción `gcc -fopenmp archivo.c` no sea aceptada y dé el siguiente error:

`clang: error: unsupported option '-fopenmp'`

Lo que hay que hacer es cambiar esa instrucción por la siguiente:

`clang -Xpreprocessor -fopenmp test.c -lomp`

De esta manera esta manera el error debería corregirse, si no se reconoce la instrucción se deberá intentar compilar desde la carpeta donde se encuentra Clang , que es la siguiente:

`/usr/local/opt/llvm/bin`

Si esto funciona, crear un PATH a esta carpeta.

### Ejemplo

El siguiente programa utiliza 6 threads (hilos de ejecución) para imprimir "Hello World"

```C
#include <omp.h>
#include <stdio.h>
#define NUM_THREADS 6

int main (int argc, char *argv[])
{
   #pragma omp parallel
   {
     printf ("Hello world! I'm thread %d out of %d threads.\n",
             omp_get_thread_num(), omp_get_num_threads());
   }
   return 0;
}
```

El código anterior contiene el encabezado omp.h, lo cual nos permite utilizar OpenMP; igualmente vemos que la instrucción `#define NUM_THREADS 6` es incluida y esto nos permite definir cuántos hilos de procesamiento queremos utilizar. La porción de código a paralelizar debe estar incluida en la sección  `#pragma omp parallel`. 

La salida en la Terminal del programa presentado se muestra en la siguiente imagen:

![](https://github.com/MelissaMorales13/Multiprocesadores2020_1610/blob/main/PruebaHelloWorldOpenMP.png)


Se muestra qué hilo hace qué proceso, además de cómo se compiló el archivo.

