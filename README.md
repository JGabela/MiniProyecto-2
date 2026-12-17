# Control de distribución de paquetes

Materia: Organización y Arquitectura de Computadores | Periodo: 2026-2 | Estado: Completado

## Equipo de trabajo

[Briana Chang](https://github.com/brichang625) · [José Gabela](https://github.com/JGabela)

## Capturas / Demo

Ejecuté `codigo.txt` en MARS 4.5. La salida de la línea de comandos confirma que `$t3` y la palabra en `0x10010040` contienen 505.

![Salida de MARS · Estado 505](docs/screenshots/main.png)

![Código de distribución](docs/screenshots/codigo.png)

[Reporte del análisis](Reporte%20MiniProyecto.pdf) · [Código fuente](codigo.txt)

Traza esperada con los valores iniciales: `$t9 = 135`, `$t0 = 45`, `$t2 = 180` y `estado = 505`. El programa escribe en memoria, sin imprimir en consola.

## Funcionalidad

- [x] Cargar las palabras de los dos registros. [Commit](https://github.com/JGabela/MiniProyecto-2/commit/d012717c7006c6b3f27010fef02176d8bd8961be)
- [x] Calcular resultados intermedios con sumas y restas. [Commit](https://github.com/JGabela/MiniProyecto-2/commit/d012717c7006c6b3f27010fef02176d8bd8961be)
- [x] Guardar el código de estado según el salto condicional. [Commit](https://github.com/JGabela/MiniProyecto-2/commit/d012717c7006c6b3f27010fef02176d8bd8961be)

## Tecnologías

`MIPS32` | `MARS`

## Ejecución

```bash
git clone https://github.com/JGabela/MiniProyecto-2.git
cd MiniProyecto-2
```

Abre una copia de `codigo.txt` con extensión `.asm` en MARS. Desactiva los saltos retardados, ensambla con F3 y ejecuta paso a paso con F7. Comprueba la palabra señalada por `$s6` después de `sw`. Para probar la otra rama, reinicia y cambia `$t2` a cero justo antes de `beq`.

## Métricas de Progreso

| Indicador | Valor |
|---|---:|
| [Commits totales](https://github.com/JGabela/MiniProyecto-2/commits/main/) | 9 |
| [Issues](https://github.com/JGabela/MiniProyecto-2/issues?q=is%3Aissue) / [PRs fusionados](https://github.com/JGabela/MiniProyecto-2/pulls?q=is%3Apr+is%3Amerged) | 0 / 1 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-17 |

Rama `main`. Incluye la integración de esta documentación.

## Reflexión y Aprendizajes

- **Habilidades desarrolladas.** Aprendí a rastrear qué instrucción escribe cada registro y qué valor recibe la siguiente operación.

- **Qué funcionó bien.** Seguir la traza mostró que $t9 vale 135 y $t0 vale 45. La suma da 180 y activa la rama que guarda 505.

- **Qué se podría mejorar.** El segundo registro carga 60 en $t1, pero ese valor no participa en la suma final. Revisaría si la intención era combinar ambas cantidades y probaría el caso cero.

- **Conceptos clave aplicados.** Dependencias de datos, instrucciones de carga y escritura, bifurcaciones y segmentación del procesador.

---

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
