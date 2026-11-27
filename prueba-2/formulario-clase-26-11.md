---
title: "Formulario · ejercicios de la clase del 26-11"
subtitle: "Paso a paso, con las fórmulas y los números de la clase (y cómo ponerlo en Excel)"
---

## Tipo 1 · ¿Se puede cargar el programa? (P2 2024-2, P1)

*RAM de 64 KB, marcos de 512 B; código 32.768 B, datos 16.386 B, pila 15.870 B.*

| Paso | Fórmula | Clase | Excel |
|---|---|---|---|
| Marcos totales | `memoria física / tamaño de marco` | 65.536 / 512 = **128** | `=64*1024/512` |
| Páginas de cada parte | `⌈ bytes / tamaño de marco ⌉` (**hacia arriba**) | código 64 · datos 32,004 → **33** · pila 30,996 → **31** | `=REDONDEAR.MAS(B23/B24;0)` |
| Páginas totales | `código + datos + pila` | 64 + 33 + 31 = **128** | `=SUMA(B32:B34)` |
| Conclusión | **cabe si páginas totales ≤ marcos totales** | 128 ≤ 128 → **sí cabe** | |

> Cada parte se redondea **por separado**. Si sobra aunque sea 1 byte, ocupa una página más. (En la hoja se hizo `datos/512 + 1`; con `REDONDEAR.MAS` sirve para cualquier número.)

## Tipo 2 · RAM y procesos A, B, C: bloques y reparto (P2 2024-2, P2)

*RAM de 1.024 MB (1 GB), bloques de 4.096 B; A = 3.601.333 bits, B = 18.000 palabras de 128 B, C = 256.000 B.*

| Paso | Fórmula | Clase | Excel |
|---|---|---|---|
| a) Bloques de RAM | `RAM en bytes / bloque` | 1.073.741.824 / 4.096 = **262.144** | `=1024*1024*1024/4096` |
| Pasar a bytes | bits ÷ 8 · palabras × bytes por palabra | A = 450.166,6 → 450.167 B · B = **2.304.000 B** · C = 256.000 B | `=B22/8` · `=B23*C23` |
| b) Páginas (**hacia arriba**) | `⌈ bytes / bloque ⌉` | A 109,9 → **110** · B 562,5 → **563** · C 62,5 → **63** | `=REDONDEAR.MAS(B26/B27;0)` |
| Páginas totales | `Σ páginas` | 110 + 563 + 63 = **736** | `=SUMA(...)` |
| c) Reparto proporcional (**truncar**) | `aᵢ = (páginasᵢ / páginas totales) × bloques` | A 39.179,13 → **39.179** · B 200.525,91 → **200.525** · C 22.438,95 → **22.438** | `=TRUNCAR(B43/C43*D43)` |
| d) Comprobar | `Σ aᵢ ≤ bloques de RAM` | 262.142 ≤ 262.144 ✓ (sobran 2) | `=SUMA(G43:G45)` |

**Si piden la ubicación física:** los procesos quedan uno tras otro.

| Proceso | Bloques físicos | Tabla de páginas |
|---|---|---|
| A | 0 … aA − 1 = **0 … 39.178** | página j → bloque j |
| B | aA … aA + aB − 1 = **39.179 … 239.703** | página j → bloque 39.179 + j |
| C | **239.704 … 262.141** | página j → bloque 239.704 + j |

**Si piden el mapa de bits:** `bloques / 8` bytes → 262.144 / 8 = 32.768 B = **32 KB** (÷ 1.024).

## Tipo 3 · Reemplazo de páginas: LRU y Óptimo (P2 2025-2, P2)

*3 marcos; cadena 7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1 (20 referencias); acceso 20 ms, transferencia 30 ms, ejecución 60 ms por página.*

**Cómo armar la tabla:** fila de la cadena, una fila por marco (A, B, C), y una **X** en cada fallo.

| Algoritmo | A quién saca (víctima) |
|---|---|
| **LRU** | la página que hace **más tiempo que no se usa** (mirar hacia **atrás** en la cadena) |
| **Óptimo** | la página que se va a usar **más tarde** o nunca (mirar hacia **adelante**) |
| FIFO | la que **entró primero** |

**Tabla de entradas y salidas** (una fila por página que aparece en la cadena):

| Columna | Qué se cuenta |
|---|---|
| Entrada | veces que la página **entra** a un marco (= sus X) |
| Salida | veces que la página **sale** como víctima |
| Total | entrada + salida |

| Fórmula | |
|---|---|
| Fallos (X) | `Σ entradas` |
| Salidas (reemplazos) | `fallos − marcos` |
| **Tiempo total de fallos** | `(Σ entradas + Σ salidas) × (tiempo de acceso + tiempo de transferencia)` |
| **Turnaround** | `tiempo total de fallos + (nº de páginas de la cadena × tiempo de ejecución promedio)` |

| Resultado de la clase | Fallos | Salidas | Entradas + salidas | Tiempo de fallos | Turnaround |
|---|---|---|---|---|---|
| **LRU** | **12** | 9 | 21 | 21 × 50 = **1.050 ms** | 1.050 + 20 × 60 = **2.250 ms** |
| **Óptimo** | **9** | 6 | 15 | 15 × 50 = **750 ms** | 750 + 20 × 60 = **1.950 ms** |

> ⚠️ En la hoja de Excel, las celdas Z27 y Z28 del Óptimo repiten los valores de LRU (1.050 y 2.250). Los del Óptimo son **750 ms y 1.950 ms** (celdas Z43 y Z44).
>
> Comprobación: salidas = fallos − 3 (LRU: 12 − 3 = 9; Óptimo: 9 − 3 = 6). Si te piden minutos: 2.250 ms ÷ 60.000 = **0,0375 min**.

## Tipo 4 · Grafo de asignación (Hoja 4)

**Notación:** `R1-P1` o `(R1,P1)` = **R1 está asignado a P1** (flecha del recurso al proceso). `P1-R2` o `(P1,R2)` = **P1 solicita R2** (flecha del proceso al recurso).

| Paso | Qué hacer |
|---|---|
| 1. Tabla | qué **tiene** y qué **pide** cada proceso · **libres = instancias − asignadas** |
| 2. Ciclos | seguir las flechas P → R → P → … hasta volver al inicio |
| 3. Estado | sin ciclo → **seguro** · ciclo con recursos de **1 instancia** → **inseguro irreversible** (deadlock) · ciclo con un recurso de **varias** → **inseguro reversible** (reducir) |
| 4. Reducir | un proceso cuyas solicitudes **caben en lo libre** termina y **libera todo**; repetir |
| 5. Las 4 condiciones | exclusión mutua · retención y espera · sin expropiación · espera circular (escribir el ciclo) |

> Con solo `R1-P1; R2-P2; R2-P3` (todo asignaciones, nadie pide nada) **no hay ciclos**: el estado es **seguro**.

## Tipo 5 · RAM y procesos A, B, C: fallos, fragmentación y permanencia (P2 2025-2, P4)

*RAM de 64 MB, bloques de 4.096 B; mismos procesos A, B, C; acceso 3 ms, transferencia 20 ms, ejecución 100 ms por página.*

| Paso | Fórmula | Clase | Excel |
|---|---|---|---|
| Bloques de RAM | `64 × 1.024 × 1.024 / 4.096` | **16.384** | `=E17/4096` |
| Páginas | igual que el tipo 2 | A **110** · B **563** · C **63** · total **736** | |
| Reparto (truncar) | `(páginasᵢ / 736) × 16.384` | A **2.448** · B **12.532** · C **1.402** (Σ 16.382 ✓) | `=TRUNCAR(B37/C37*D37)` |
| Tipo de paginación | `bloques asignados ≥ páginas` → **anticipada** (no hay víctimas) | 2.448 ≥ 110 ✓ | |
| Tiempo de 1 fallo | `acceso + transferencia` | 3 + 20 = **23 ms** | `=B24+B25` |
| i) Tiempo de fallos de A | `páginas × (acceso + transferencia)` | 110 × 23 = **2.530 ms** | `=110*23` |
| Bloques libres de A | `asignados − páginas` | 2.448 − 110 = **2.338** | `=C43-B43` |
| Fragmentación de bloques libres | `bloques libres × bloque` | 2.338 × 4.096 = **9.576.448 B** | `=D43*E43` |
| Fragmentación de la última página | `páginas × bloque − tamaño en bytes` | 450.560 − 450.166,6 = **393 B** (la pauta pone 410) | `=B43*4096-B19` |
| ii) **Fragmentación interna acumulada** | `bloques libres × bloque + última página` | 9.576.448 + 393 = **9.576.841 B ≈ 9,1 MB** | |
| iii) **Permanencia** | `páginas × ejecución por página + tiempo de fallos` | 110 × 100 + 2.530 = **13.530 ms** | `=110*100+I20` |

> La pauta redondea 109,9 páginas antes de multiplicar y obtiene 410 B (total 9.576.858 B). Las dos formas redondean a **9,1 MB**; escribe el procedimiento.

## Funciones de Excel útiles

| Para | Excel en español | Ejemplo |
|---|---|---|
| Redondear **hacia arriba** (páginas) | `REDONDEAR.MAS(x;0)` | `=REDONDEAR.MAS(450167/4096;0)` → 110 |
| Redondear **hacia abajo** (reparto) | `TRUNCAR(x)` | `=TRUNCAR(110/736*16384)` → 2.448 |
| Sumar | `SUMA(rango)` | `=SUMA(G37:G39)` |
| Contar los fallos (las X) | `CONTAR.SI(rango;"X")` | `=CONTAR.SI(B15:U15;"X")` → 12 |
| Fijar una celda al copiar | `$C$18` | `=B19/$C$18` |
