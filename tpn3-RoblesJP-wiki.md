# tpn3-RoblesJP wiki

### PUNTO 2  
**¿Qué es una wiki?**  
Una sección de un repositorio para alojar documentación

**¿Para que suele usarse?**  
Para compartir información acerca del proyecto

### PUNTO 3
La diferencia entre usar una u otra es el control que se tiene sobre la memoria que usa nuestro programa.

**¿Cuáles son las características de cada una?**
| StartFragmentStatic Memory Allocation | Dynamic Memory Allocation |
|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
|  this case, variables get allocated permanently | In this case, variables get allocated only if your program unit gets active |
| Allocation is done before program execution | Allocation is done during program execution |
| It uses the data structure called stack for implementing static allocation | It uses the data structure called heap for implementing dynamic allocation |
| Less efficient |  More efficient   |
| There is no memory reusability |  There is memory reusability and memory can be freed when not required  |

Fuente: [https://www.w3schools.in/difference-in-static-and-dynamic-memory-allocation/](https://www.w3schools.in/difference-in-static-and-dynamic-memory-allocation/)

**¿En qué casos se debe usar cada una?**
Dinámica: Cuando la memoria que ocupa una variable cambia durante la ejecución del programa.
Estática: Cuando la memoria que ocupa una variable es conocida antes de la compilación y es fija.