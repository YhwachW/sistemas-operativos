---
title: "Formulario Prueba 2 · Unidades 7, 8, 9 y 10"
subtitle: "Sistemas Operativos (UTEM, prof. J. Morris) · sin algoritmo del banquero · revisado con las pautas 2009-2026"
---

> **Unidad 7** = Sincronización (ejemplos clásicos, cap. 7 de Silberschatz) · **8** = Interbloqueo · **9** = Memoria principal · **10** = Memoria virtual.
> 📌 = lo que **pidió el profesor** en una prueba anterior, con la forma en que lo resuelve la pauta.

## Lo que más se ha preguntado (P2 2024-2 y 2025-2, Exámenes 2025-1 y 2026-1, Recuperativas 2024-2 y 2026-1)

| Pregunta típica | Pts | Prueba |
|---|---|---|
| **RAM de X MB, procesos A, B, C (y D)**: marcos, páginas, reparto proporcional, tipo de paginación, tiempo de fallas, fragmentación acumulada, permanencia, ubicación física, mapa de bits | 30-40 | P2 24-2, P2 25-2, Ex. 26-1, Rec. 26-1 |
| **Reemplazo LRU / Óptimo** con 3 marcos, tabla *Página \| Entradas \| Salidas \| Total*, tiempo y turnaround | 10-30 | P2 24-2, Ex. 25-1, P2 25-2, Rec. 26-1 |
| **Fragmentación interna y externa** con páginas de 2.048 B (31.566 B y 18.432 B en 8 MB) | 15-20 | Rec. 24-2, Rec. 26-1 |
| **¿Cabe el programa?** (código + datos + pila) | 20 | P2 24-2 |
| **Grafo de asignación**: 4 condiciones, ciclos, estado | 10-25 | Rec. 24-2, Rec. 26-1 |
| **Condición de carrera** (variable X = 34.657) y **semáforos** (estacionamiento de 5 autos) | 15-20 | Ex. 25-1, Ex. 26-1 |
| **Rutina de falla de página** · base y límite · sin memoria virtual · selección múltiple | 10-25 | P2 25-2, P1 25-2, P1 09/22, Ex. 25-1 |

## Unidad 7 · Sincronización

**Condición de carrera:** el resultado depende del orden en que se intercalan los procesos. `X = X + 1` son 3 instrucciones (LOAD, ADD, STORE): si se intercalan, se **pierde una actualización**.

📌 **Ex. 2026-1 (20 pts), "X = 34.657, dos procesos la incrementan a la vez":** ambos leen 34.657 y ambos escriben 34.658 → se pierde un incremento (debía quedar 34.659). Es un problema de **exclusión mutua**: la variable compartida es la **sección crítica**. Se evita con un **semáforo binario**: `wait(mutex); X = X + 1; signal(mutex);`

**Sección crítica, 3 requisitos:** (1) **exclusión mutua**, (2) **progreso**, (3) **espera limitada** (sin inanición).

| Operación | Qué hace (BACI / curso) |
|---|---|
| `wait(S)` = P = *down* | Si S > 0, resta 1 y sigue. Si S = 0, el proceso **se bloquea** en la cola de S |
| `signal(S)` = V = *up* | Si hay bloqueados, **despierta a uno**; si no, suma 1 |
| Libro (con negativos) | `wait`: S−−, si S < 0 se bloquea · `signal`: S++, si S ≤ 0 despierta · **\|S\| negativo = nº esperando** |

| Patrón | Valor inicial | Uso |
|---|---|---|
| Exclusión mutua (mutex) | **1** | `wait(m); SC; signal(m);` |
| Aviso / orden ("B después de A") | **0** | A: `x; signal(s);` · B: `wait(s); y;` |
| Contar recursos (N cupos) | **N** | `wait(cupos); usar; signal(cupos);` |
| Turnos en cadena | el primero en **1**, el resto en **0** | cada uno espera el suyo y hace `signal` al del siguiente |

**Regla de oro:** primero `wait` del semáforo **que cuenta**, después `wait(mutex)`. Al revés → **deadlock**.

📌 **Ex. 2025-1 (15 pts), estacionamiento de 5 autos con una barrera** (la pauta lo pide en C o Python):
`cupos = 5` (contador) y `barrera = 1` (mutex). Auto: `wait(cupos); wait(barrera); entrar; signal(barrera); … estacionado …; wait(barrera); salir; signal(barrera); signal(cupos);`

| | BACI | Python | C (POSIX) |
|---|---|---|---|
| Contador | `semaphore s = 5;` | `threading.Semaphore(5)` | `sem_t s; sem_init(&s, 0, 5);` |
| wait / signal | `wait(s); signal(s);` | `s.acquire()` / `s.release()` | `sem_wait(&s)` / `sem_post(&s)` |
| Mutex | `binarysem m = 1;` | `threading.Lock()` · `with m:` | `pthread_mutex_lock / unlock` |
| Procesos | `cobegin { p(1); p(2); }` | `Thread(target=f).start()` + `join()` | `pthread_create` + `pthread_join` |

**Productor-consumidor (búfer de N):** `vacios = N`, `llenos = 0`, `mutex = 1`. Productor: `wait(vacios); wait(mutex); poner; signal(mutex); signal(llenos);` · Consumidor: `wait(llenos); wait(mutex); sacar; signal(mutex); signal(vacios);`

**Lectores-escritores (prioridad lectores):** `rw_mutex = 1`, `mutex = 1`, `cont = 0`. Escritor: `wait(rw_mutex); escribir; signal(rw_mutex);` · Lector: `wait(mutex); cont++; if (cont == 1) wait(rw_mutex); signal(mutex);` leer `wait(mutex); cont--; if (cont == 0) signal(rw_mutex); signal(mutex);` → **inanición del escritor**.

**Filósofos (5 palillos):** si todos toman el izquierdo a la vez → **deadlock**. Soluciones: máximo **4** sentados (`sala = 4`) · **asimétrica** · tomar **los dos o ninguno** (monitor).

**Monitor:** exclusión automática (uno dentro a la vez). `waitc(c)`: duerme y **suelta el monitor** · `signalc(c)`: despierta a uno; **si nadie espera, se pierde** (no se acumula como `signal`).

📌 **P1 2025-2:** en un **multiprocesador con memoria común**, el principal problema del SO es **proteger sus propias secciones críticas** (varias CPU ejecutan código del SO a la vez).

**Bernstein:** S1 ∥ S2 si R(S1)∩W(S2) = W(S1)∩R(S2) = W(S1)∩W(S2) = ∅.

## Unidad 8 · Interbloqueo

**4 condiciones (todas a la vez):** **exclusión mutua** (los recursos no se comparten a la vez) · **retención y espera** (cada proceso retiene un recurso y solicita otro que tiene otro proceso) · **sin expropiación** / "no apropiativo" (el SO no puede arrebatar un recurso retenido) · **espera circular** (escribir el ciclo: P1 → R1 → P2 → R2 → P1).

**Grafo:** `(Pi,Rj)` = Pi **pide** Rj · `(Rj,Pi)` = Rj **asignado** a Pi. Libres = instancias − asignadas. Recurso con instancias y **sin flechas** = no participa.

| En el grafo | Nombre del curso | ¿Deadlock? |
|---|---|---|
| Sin ciclos (📌 Rec. 2026-1: "no existen esperas circulares") | **Seguro** ("totalmente seguro") | No |
| Ciclo y **todos** sus recursos con 1 instancia (📌 Rec. 2024-2) | **Inseguro irreversible** | **Sí** |
| Ciclo con algún recurso de **varias** instancias | **Inseguro reversible** | Depende: **reducir** el grafo |

📌 **Cómo responde la pauta (Rec. 2024-2, 25 pts):** revisa **las 4 condiciones aplicadas al grafo** (20 pts), escribe **todos los ciclos** y concluye el **estado** (5 pts).

**Reducción:** repetir "un proceso cuyas solicitudes caben en lo libre termina y libera todo". Los que no terminan: en un ciclo = **interbloqueados**; esperan a uno de ellos sin formar ciclo = **bloqueados por arrastre**.

**Algoritmo de detección** (varias instancias; **no es el banquero**: usa las **solicitudes actuales**): `Work = Disponible`; buscar i no terminado con **Solicitud[i] ≤ Work** → `Work += Asignación[i]`. Los que no terminan **están en deadlock**. **Grafo de espera:** solo con 1 instancia; Pi → Pj si Pi espera a Pj; deadlock ⟺ ciclo.

**Sin deadlock garantizado:** n procesos con máximo m c/u → **instancias ≥ n(m − 1) + 1**. 📌 Un estado inseguro lo causan los **recursos escasos** (Ex. 2025-1).

| Estrategia | Idea | Costo |
|---|---|---|
| **Prevención** | Romper una condición | Baja utilización |
| **Evitación** | Asignar solo si queda seguro | Saber los máximos |
| **Detección + recuperación** | Dejar que ocurra y romperlo | Revisar y deshacer trabajo |
| **Ignorar** (avestruz) | Suponer que no pasa | Windows / Linux |

**Romper cada condición:** exclusión mutua → recursos compartibles · retención y espera → pedir **todo al inicio** o soltar antes de pedir · sin expropiación → si le niegan, **suelta lo que tiene** · espera circular → **numerar** recursos y pedir en **orden creciente**.
**Recuperación:** abortar todos los del ciclo o de a uno (prioridad, tiempo ejecutado/restante, recursos, interactivo o batch) · **expropiar**: víctima, *rollback*, evitar **inanición**.

## Unidad 9 · Memoria principal

**Unidades:** 1 KB = 1.024 B · 1 MB = 1.024 × 1.024 = 1.048.576 B · 1 GB = 1.073.741.824 B · 1 B = 8 bits. Pasar **todo a bytes**: bits ÷ 8 · palabras × bytes por palabra · KB × 1.024.

### 📌 El problema "RAM de X MB, procesos A, B, C" (como lo hace la pauta)

| Paso | Fórmula | Ej. 64 MB, bloques de 4.096 B |
|---|---|---|
| 1. Bloques en RAM | `RAM en bytes / bloque` | 64·1.024·1.024 / 4.096 = **16.384** |
| 2. Páginas (**hacia arriba**) | `⌈ bytes / bloque ⌉` | A: 3.601.333 bits /8 /4.096 = 109,9 → **110** |
| 3. Reparto proporcional (**truncar**) | $a_i = \lfloor p_i / \sum p \cdot m \rfloor$ y **comprobar** $\sum a_i \le m$ | aA = 110/736 · 16.384 = **2.448** |
| 4. Tipo de paginación | **aᵢ ≥ pᵢ** → **anticipada / por adelantado**; aᵢ < pᵢ → por demanda | anticipada |
| 5. Tiempo de fallas | `páginas × (acceso + transferencia)` | 110 × (8 + 12) = **2.200 ms** |
| 6. Frag. interna **acumulada** | `(aᵢ − pᵢ) × bloque` + `(pᵢ × bloque − tamaño)` | 2.338·4.096 + 410 = **9.576.858 B ≈ 9,1 MB** |
| 7. Permanencia | `pᵢ × ejec. por página + tiempo de fallas` | 110 × 60 + 2.200 = **8.800 ms** |
| Mapa de bits | `bloques / 8` bytes (÷ 1.024 → KB) | 262.144 / 8 / 1.024 = **32 KB** |

- **Frase de la pauta en el paso 5:** *"No existen páginas víctimas: es paginación anticipada (los bloques asignados son más de los que necesita el proceso y se cargan todas las páginas de una vez), por lo tanto el tiempo es solo de fallas al comenzar la ejecución."*
- **Ubicación física** (P2 2024-2, Rec. 2026-1): los procesos se ubican **uno tras otro**: A en los bloques **0 … aA − 1**, B en **aA … aA + aB − 1**, C a continuación. Tabla de páginas de A: página j → bloque j (B: página j → bloque aA + j). Dibujar memoria lógica, tabla de páginas y memoria física.
- ⚠️ Las pautas redondean 109,9 páginas antes de multiplicar (410 B) y en el Ex. 2026-1 escriben 8.200 ms (es **8.800**). Escribe el cálculo y el valor exacto.

### Otros cálculos que han salido

| 📌 Pregunta | Cómo se resuelve |
|---|---|
| **¿Cabe el programa?** (P2 24-2: RAM 64 KB, marcos 512 B; código 32.768, datos 16.386, pila 15.870 B) | Marcos = 65.536/512 = 128. Páginas de **cada parte por separado, hacia arriba**: 64 + 33 + 31 = **128 ≤ 128 → sí cabe** |
| **Fragmentación interna** (Rec. 24-2 y 26-1: páginas 2.048 B, procesos 31.566 B y 18.432 B, RAM 8 MB) | 31.566/2.048 = 15,4 → **16 páginas**; 15 llenas = 30.720; última usa 846 B → interna = 2.048 − 846 = **1.202 B**. 18.432/2.048 = 9 exactas → **0 B** |
| **Fragmentación externa con paginación** | **Siempre 0** (cualquier marco libre sirve) — también en selección múltiple |
| **Base y límite** (P1 25-2: base 0x3000, límite 0x0C00, lógica 0x0B20) | Válida si `lógica < límite` (0x0B20 < 0x0C00 ✓); `física = base + lógica` = **0x3B20**; si no, **trap** (interrupción de protección) |

| Qué | Fórmula |
|---|---|
| Dirección paginada | p = ⌊lógica / pág⌋ · d = lógica mod pág · **física = marco(p) × pág + d** |
| Bits | d = `log₂(tamaño de página)` · p = m − d · nº de páginas = 2^p |
| Tabla de páginas | 2^p entradas × bytes por entrada |
| Frag. interna (libro) | `páginas × pág − tamaño` (solo la última) · promedio ½ página |
| Enlace (binding) | compilación/carga → lógica = física · **ejecución** → lógica ≠ física (MMU) |

**Particiones variables:** **first fit** = primer hueco que sirve · **best fit** = el más chico que sirve · **worst fit** = el más grande. **Externa:** hay memoria total pero no contigua (regla del 50 % ⇒ **⅓** inutilizable) → compactación (requiere reubicación **dinámica**).
**Carga dinámica** (se carga al llamarse; sin el SO) vs. **enlace dinámico** (stub, bibliotecas compartidas; **con** el SO).

## Unidad 10 · Memoria virtual

### 📌 Reemplazo de páginas (como lo hace la pauta)

1. Dibujar la tabla: fila de referencias, una fila por marco, `*` en cada falla. 2. Contar **fallas**. 3. Tabla **Página | Entradas | Salidas | Total** (entrada = cada vez que la página entra; salida = cada vez que sale como víctima). 4. **Tiempo = total × (acceso + transferencia)**. 5. Si lo piden, **turnaround = tiempo de fallas + nº de referencias × ejec. por página**.

| Qué | Fórmula |
|---|---|
| Reemplazos (salidas) | `fallas − marcos` (si se llenan todos) |
| Tiempo de fallas | `(fallas + reemplazos) × (acceso + transferencia)` |
| Con bit de modificación | `(fallas + víctimas modificadas) × (acceso + transferencia)` |
| Turnaround | `tiempo de fallas + referencias × ejecución` |
| TEA | $(1-p)\,t_{mem} + p\,t_{falla}$ · degradación ≤ k %: $p \le \dfrac{k\% \cdot t_{mem}}{t_{falla} - t_{mem}}$ |

| 📌 Prueba | Datos | Resultado de la pauta |
|---|---|---|
| P2 2025-2 (30 pts) | LRU, 3 marcos, 20 refs, 20 + 30 ms, 60 ms/pág | 12 fallas, total 21 → **1.050 ms**; turnaround 1.050 + 20·60 = **2.250 ms = 0,0375 min** |
| P2 2024-2 (20 pts) | Óptimo, 3 marcos, 21 refs, 1,6 + 22 ms | 10 fallas, total 17 → **401,2 ms** |
| Ex. 2025-1 / Rec. 2026-1 | LRU, 3 marcos, 0,5 + 0,6 **ns** | 16 fallas → 29 × 1,1 = **31,9 ns** · 14 fallas → 25 × 1,1 = **27,5 ns** |

Ojo con las **unidades** (ms, ns) y con convertir si lo piden (1 min = 60.000 ms). Las páginas que no aparecen en la cadena tienen 0 entradas y 0 salidas.

**Víctima:** **FIFO** → la que **entró** hace más tiempo · **Óptimo** → la que se usará **más tarde** (o nunca); no implementable, sirve de **referencia** · **LRU** → la que hace **más tiempo que no se usa** (mirar hacia atrás).
**Belady:** en FIFO, más marcos pueden dar **más** fallas (1,2,3,4,1,2,5,1,2,3,4,5: 9 con 3 marcos, 10 con 4). LRU y Óptimo son **algoritmos de pila**: nunca. LRU se implementa con **contadores** (buscar el menor) o **pila** (víctima en el fondo).

📌 **Rutina de falla de página (P2 2025-2, 10 pts), respuesta de la pauta:**
1. Encontrar en qué lugar del **disco** está la página que falló.
2. Encontrar un **marco libre** en memoria principal: (A) si existe, pasar al punto 3; (B) si no, usar el **algoritmo de reemplazo** para seleccionar a la **víctima**; (C) **escribir en disco la víctima** y actualizar la tabla de paginación.
3. **Leer la página** desde el disco, ponerla en el marco obtenido y **actualizar la tabla** de paginación.
4. **Volver al proceso** del usuario (reiniciar la instrucción).

📌 **Selección múltiple (Ex. 2025-1):** ejecutable = secciones de **código de máquina que el cargador lleva a memoria principal** · fragmentación externa con paginación = **cero** · estado inseguro lo causan los **recursos escasos** · **por demanda privilegia el espacio en memoria; por adelantado privilegia el tiempo de acceso** · intercambiar un proceso **por partes** = **paginación por demanda**.

📌 **Sin memoria virtual (P1 2009 y 2022-2):** no puede haber procesos **más grandes que la memoria física** (deben cargarse completos). **Sí** puede haber multiprogramación, limitada a los procesos que quepan **completos a la vez**.

**Por demanda** (lazy swapper; **pura** = parte sin páginas) vs. **anticipada** (todo al inicio). **Bit válido-inválido:** i ⇒ **falla de página** (trap). **Hardware:** bit v/i · swap · reinicio de instrucciones. **Global** (víctima de cualquiera; más rendimiento) vs. **local** (solo las suyas; predecible). **Hiperpaginación:** más tiempo paginando que ejecutando → bajar la multiprogramación.

## Por si acaso: disco (cap. 11, salió en las P2 2024-2 y 2025-2)

| 📌 Pregunta | Fórmula |
|---|---|
| Capacidad del disco | superficies × pistas × sectores × bytes por sector |
| Clusters | capacidad / tamaño de cluster · archivo: `⌈ tamaño / cluster ⌉` |
| Directorio · FAT | entradas × tamaño · `clusters × bytes por entrada`, **redondeado al paquete** (ej. 50 B → 512 B) |
| Área de datos | capacidad − directorio − FAT |
| Overhead del archivo | FAT de su cadena (redondeada al paquete) + su entrada de directorio |
| Transferir RAM → disco (1 GB, 6 GB/s y 150 MB/s) | `tamaño / velocidad` de cada uno; **manda el más lento**: 1.024 / 150 ≈ **6,83 s** |
