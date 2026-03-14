# PRACTICA 1 HERRAMIENTAS COMPUTACIONALES

## EJERCICIOS

### 1.
### Muestra el comando utilizado y explica su funcionamiento.
#### El comando utilizado para crear una nueva branch es: git checkout -b GAEL_CRUZ/Practica_1
#### Este comando git checkout permite crear una nueva rama y añadiendo -b nos cambia a ella directamente.

### ¿ Cómo podemos cambiarnos a la rama principal (main), o a cualquier otra?
#### Con el comando git switch main podemos ir a la rama principal y con git switch (nombre de la rama) podemos cambiar a la rama que especifiquemos.

### 3.
### ¿Qué es el lenguaje ensamblador?
Es un lenguaje de bajo nivel que sirve como interprete para poder darle instrucciones a la computadora. En lugar de utilizar lenguaje en maquina o algun otro como el lenguaje binario, se usan comandos con palabras abreviadas que luego se traducen a lenguaje maquina y asì darle instrucciones a la computadora.

### ¿Cuáles son las dos arquitecturas de procesadores más comunes y cuáles son las principales diferencias?
Las arquitecturas màs comunes para procesadores son x86 y ARM.
Sus principales diferencias son que x86 usa un lenguaje llamado sisc, mientras que ARM usa un lenguaje llamado risc. Ademàs, de que ARM tiene menos consumo energetico que x86 por lo que es mejor para usarlo en celulares, y en cambio x86 suele ser utilizado en computadoras.

### ¿Cuál es la diferencia entre un lenguaje de programación compilado y otro interpretado?
Cuando escribimos codigo en un lenguaje compilado este tiene que pasar por un programa llamado el compilador que traduce el codigo que escribimos a lenguaje maquina y lo manda al procesador, en cambio en un lenduaje interpretado, el codigo que vayamos escribiendo llega a un software llamado el inteprete que se encarga de traducir el codigo a lenguaje de maquina, pero lo hace en el mismo momento, lo cual lo hace màs lento que un lenguaje compilado.

### ¿Qué comando puede uno utilizar para conocer la arquitectura del procesador?
Con el comando iscpu se puede ver gran cantidad de informaciòn sobre la arquitectura del procesador de la computadora. 

### ¿Qué es el kernel del sistema?
Es como la pieza central del sistema operativo se encarga de conectar el hardware y el software y hace que sean posibles muchas de las funciones comunes que usamos en el dia a dia en una computadora como permitir conectar una pantalla o un teclado.

### Escoge dos comandos que interactuen con el Kernel, y muestra los resultados
Con el comando free podemos verr la cantidad de memoria RAM de la computadora, cuanta esta libre y cuanta esta en uso.
 free
               total        used        free      shared  buff/cache   available
Mem:        16316608      559552    15807784        3584      151332    15757056
Swap:        4194304           0     4194304

Con el comando uname -a se muestra el nombre el dispositivo, la version del kernel y del hardware.
uname -a
Linux DESKTOP-PKHK 6.6.87.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun  5 18:30:46 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux

