# Control de distribución de paquetes

**Asignatura:** UCOM250 – Organización y Arquitectura de Computadores  
**Integrantes:** Briana Chang y José Gabela  
**Año:** 2026  
**Fecha:** 1 de diciembre de 2026

---

## Descripción

Una empresa de logística necesita procesar información sobre los paquetes que administra en un centro de distribución. Al comenzar la jornada, el sistema registra 45 paquetes asociados a una operación y 60 paquetes correspondientes a un segundo registro. El programa realiza sumas y restas para representar cálculos intermedios relacionados con cantidades procesadas y diferencias. Durante la ejecución, los resultados se almacenan en distintos registros y algunos de ellos son sobrescritos para continuar el procesamiento.

Al finalizar, el sistema evalúa una operación aritmética para determinar el estado de la distribución. Cuando el resultado es diferente de cero, se almacena el código 505, que identifica la finalización del procesamiento de paquetes; si el resultado es cero, se almacena cero. El estado se conserva en una ubicación específica de memoria que permite registrar el resultado final.


### Escenario

Una empresa de logística registra dos cantidades al inicio de la jornada en su centro de distribución. La primera corresponde a 45 paquetes de una operación y la segunda a 60 paquetes de otro registro. El programa, escrito en ensamblador MIPS, carga estos valores y realiza sumas y restas para determinar el estado del procesamiento. Si el resultado del cálculo final es distinto de cero, guarda el código 505 en memoria. Si el resultado es cero, guarda 0.

El proyecto analiza las instrucciones del programa y compara su ejecución secuencial con una ejecución segmentada de cinco etapas. También identifica los riesgos que pueden surgir cuando varias instrucciones avanzan al mismo tiempo y las estrategias para resolverlos.

---

### Referencias utilizadas

1. Trini, S. (s. f.). *MIPS: Datapath*. la35.net. https://la35.net/orga/mips-datapath.html
2. Trini, S. (s. f.). *MIPS: Pipeline*. la35.net. https://la35.net/orga/mips-pipeline.html
3. *Pipeline hazards*. (s. f.). Computer Architecture, INFLIBNET Centre. https://ebooks.inflibnet.ac.in/csp2/chapter/pipeline-hazards/
4. Cornell University. (2025). *Topic 2: Processor microarchitecture*. ECE 4750 Computer Architecture. https://web.csl.cornell.edu/courses/ece4750/handouts/ece4750-T02-proc-uarch.pdf#page=63
