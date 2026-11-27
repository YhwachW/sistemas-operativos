---
title: "Formulario Prueba 2 · Unidades 7, 8, 9 y 10"
subtitle: "Sistemas Operativos (UTEM) · sin algoritmo del banquero"
---

> **Unidad 7** = Sincronización: ejemplos clásicos (cap. 7 de Silberschatz 10.ª ed.) · **Unidad 8** = Interbloqueo · **Unidad 9** = Memoria principal · **Unidad 10** = Memoria virtual.

## Unidad 7 · Sincronización

**Condición de carrera:** el resultado depende del orden en que se intercalan los procesos. `x = x + 1` son 3 instrucciones (LOAD, ADD, STORE): si se intercalan, se **pierde una actualización**.

**Sección crítica, 3 requisitos:** (1) **exclusión mutua**, (2) **progreso** (si nadie está dentro, la decisión no se posterga), (3) **espera limitada** (sin inanición).

| Operación | Qué hace (BACI / curso) |
|---|---|
| `wait(S)` = P = *down* | Si S > 0, resta 1 y sigue. Si S = 0, el proceso **se bloquea** en la cola de S |
| `signal(S)` = V = *up* | Si hay bloqueados, **despierta a uno**; si no, suma 1 |
| Libro (con valores negativos) | `wait`: S−−, si S < 0 se bloquea · `signal`: S++, si S ≤ 0 despierta a uno · **\|S\| negativo = nº de procesos esperando** |

| Patrón | Valor inicial | Uso |
|---|---|---|
| Exclusión mutua (mutex) | **1** | `wait(m); SC; signal(m);` |
| Aviso / orden ("B después de A") | **0** | A: `x; signal(s);` · B: `wait(s); y;` |
| Contar recursos (N cupos) | **N** | `wait(cupos); usar; signal(cupos);` |
| Turnos en cadena | el primero en **1**, el resto en **0** | cada uno espera el suyo y hace `signal` al del siguiente |

**Regla de oro:** primero `wait` del semáforo **que cuenta**, después `wait(mutex)`. Al revés → **deadlock** (se duerme con el mutex tomado).

**Productor-consumidor (búfer de N):** `vacios = N`, `llenos = 0`, `mutex = 1`.
Productor: `wait(vacios); wait(mutex); poner; signal(mutex); signal(llenos);`
Consumidor: `wait(llenos); wait(mutex); sacar; signal(mutex); signal(vacios);`

**Lectores-escritores (1.ᵉʳ problema, prioridad lectores):** `rw_mutex = 1`, `mutex = 1`, `cont = 0`.
Escritor: `wait(rw_mutex); escribir; signal(rw_mutex);`
Lector: `wait(mutex); cont++; if (cont == 1) wait(rw_mutex); signal(mutex);` leer `wait(mutex); cont--; if (cont == 0) signal(rw_mutex); signal(mutex);`
→ Varios lectores a la vez, escritor solo. **Inanición del escritor** si siempre llegan lectores.

**Filósofos (5 palillos):** `wait(pal[i]); wait(pal[(i+1)%5]);` → si los 5 toman el izquierdo a la vez: **deadlock**. Soluciones: (a) máximo **4** sentados (`sala = 4`), (b) **asimétrica** (pares toman primero el derecho), (c) tomar **los dos o ninguno** (monitor).

**Monitor:** un solo proceso dentro a la vez (exclusión automática). `waitc(c)`: duerme y **suelta el monitor** · `signalc(c)`: despierta a uno; **si nadie espera, se pierde** (no se acumula como `signal`) · Hoare (BACI): el despertado entra de inmediato.

**Bernstein:** S1 ∥ S2 si R(S1)∩W(S2) = W(S1)∩R(S2) = W(S1)∩W(S2) = ∅.

## Unidad 8 · Interbloqueo

**4 condiciones (todas a la vez):** exclusión mutua · retención y espera · sin expropiación · espera circular.

**Grafo:** `(Pi,Rj)` = Pi **pide** Rj · `(Rj,Pi)` = Rj **asignado** a Pi. Libres = instancias − asignadas.

| En el grafo | Nombre del curso | ¿Deadlock? |
|---|---|---|
| Sin ciclos | **Seguro** | No |
| Ciclo y **todos** sus recursos con 1 instancia | **Inseguro irreversible** | **Sí** |
| Ciclo con algún recurso de **varias** instancias | **Inseguro reversible** | Depende: **reducir** el grafo |

**Reducción:** repetir "un proceso cuyas solicitudes caben en lo libre termina y libera todo". Los que no terminan: en un ciclo = **interbloqueados**; esperan a uno de ellos sin formar ciclo = **bloqueados por arrastre**.

**Algoritmo de detección** (varias instancias; **no es el banquero**: usa las **solicitudes actuales**, no máximos):
`Work = Disponible`; Finish[i] = (Asignación[i] == 0). Buscar i con Finish[i] = falso y **Solicitud[i] ≤ Work** → `Work += Asignación[i]`, Finish[i] = verdadero. Al final, **los Finish = falso están en deadlock**.

**Grafo de espera (wait-for):** solo con 1 instancia por recurso; Pi → Pj si Pi espera algo que tiene Pj. Deadlock ⟺ ciclo.

**Sin deadlock garantizado:** n procesos que piden máximo m instancias c/u → basta con **instancias ≥ n(m − 1) + 1**.

| Estrategia | Idea | Costo |
|---|---|---|
| **Prevención** | Romper una condición | Baja utilización |
| **Evitación** | Asignar solo si queda en estado seguro | Saber los máximos |
| **Detección + recuperación** | Dejar que ocurra, detectar y romper | Revisar y deshacer trabajo |
| **Ignorar** (avestruz) | Suponer que no pasa | Lo que hacen Windows/Linux |

**Romper cada condición:** exclusión mutua → recursos compartibles (solo lectura) · retención y espera → pedir **todo al inicio** o soltar todo antes de pedir · sin expropiación → si no le dan lo que pide, **suelta lo que tiene** · espera circular → **numerar** los recursos y pedir en **orden creciente** (la más usada).

**Recuperación:** abortar **todos** los del ciclo, o **de a uno** hasta romperlo (criterios: prioridad, tiempo ejecutado y restante, recursos usados y que necesita, cuántos hay que abortar, interactivo o batch) · **expropiar**: elegir víctima, *rollback*, evitar **inanición** (contar los rollbacks en el costo).

## Unidad 9 · Memoria principal

**Unidades:** 1 KB = 2¹⁰ = 1.024 B · 1 MB = 2²⁰ = 1.048.576 B · 1 GB = 2³⁰ B · 1 B = 8 bits.

| Qué | Fórmula |
|---|---|
| Base y límite | válida si `lógica < límite` · `física = base + lógica` · si no, **trap** |
| Enlace (binding) | compilación / carga → lógica = física · **ejecución** → lógica ≠ física (MMU) |
| Bits de desplazamiento d | `log₂(tamaño de página)` · bits de página p = m − n |
| Nº de páginas lógicas | 2^(m − n) = entradas de la tabla de páginas |
| Tamaño de la tabla | entradas × bytes por entrada |
| Dirección paginada | p = ⌊lógica / pág⌋ · d = lógica mod pág · **física = marco(p) × pág + d** |
| Marcos en RAM | `RAM / tamaño de marco` |
| Mapa de bits de marcos | `nº de marcos / 8` bytes |
| Páginas de un proceso | `⌈ bytes / tamaño de página ⌉` (bits ÷ 8 · palabras × bytes por palabra) |
| Frag. interna (libro) | `páginas × pág − tamaño` (solo la última página) · promedio ½ página |
| Distribución proporcional | $a_i = \left\lfloor \dfrac{p_i}{\sum p}\cdot m \right\rfloor$ (truncar) |
| Frag. interna **acumulada** (pauta) | `(aᵢ − pᵢ) × marco + (pᵢ × marco − tamaño)` |
| Tiempo de fallas (anticipada) | `páginas × (acceso + transferencia)` |
| Permanencia | `páginas × ejec. por página + tiempo de fallas` |

**Si aᵢ ≥ pᵢ** → paginación **anticipada**, no hay reemplazo. **Si aᵢ < pᵢ** → por demanda, con reemplazo.

**Particiones variables:** **first fit** = primer hueco que sirve · **best fit** = el más chico que sirve · **worst fit** = el más grande. First y best son mejores que worst. **Externa:** hay memoria total pero no contigua (regla del 50 %: por N bloques se pierden 0,5 N ⇒ **⅓** inutilizable) → compactación (requiere reubicación **dinámica**). **Interna:** sobra dentro del bloque asignado.

**Carga dinámica** (la rutina se carga al llamarse; no necesita al SO) vs. **enlace dinámico** (stub, bibliotecas compartidas/DLL; **sí** necesita al SO).

## Unidad 10 · Memoria virtual

| Qué | Fórmula |
|---|---|
| Reemplazos | `fallas − marcos` (si se llenan todos) |
| Tiempo en fallas (pauta) | `(fallas + reemplazos) × (acceso + transferencia)` → tabla **Página \| Entradas \| Salidas \| Total** |
| Con bit de modificación | `(fallas + víctimas modificadas) × (acceso + transferencia)` |
| Turnaround del proceso | `tiempo en fallas + nº de referencias × ejec. por referencia` |
| Tiempo efectivo de acceso | $TEA = (1-p)\,t_{mem} + p\,t_{falla}$ |
| p máxima para degradación ≤ k % | $p \le \dfrac{k\% \cdot t_{mem}}{t_{falla} - t_{mem}}$ |

**Víctima:** **FIFO** → la que **entró** hace más tiempo · **Óptimo** → la que se usará **más tarde** (o nunca); mínimo posible, no implementable, sirve de **referencia** · **LRU** → la que hace **más tiempo que no se usa** (mirar hacia atrás).

**Belady:** en FIFO, **más marcos pueden dar más fallas** (1,2,3,4,1,2,5,1,2,3,4,5: 9 fallas con 3 marcos, 10 con 4). LRU y Óptimo son **algoritmos de pila** → nunca la sufren.

**LRU:** con **contadores** (hora del último uso; hay que **buscar** el menor) o con **pila** (se mueve al tope; víctima en el **fondo**, sin buscar).

**Por demanda** (lazy swapper: solo se trae lo que se usa; **pura** = parte sin páginas) vs. **anticipada** (todo al inicio). **Bit válido-inválido:** i ⇒ **falla de página** (trap).

**Falla de página (versión corta):** trap → ¿referencia válida? (si no, abortar) → buscar marco libre (si no hay, **víctima**; escribirla solo si está **modificada**) → leer la página del disco (**acceso + transferencia**; mientras, la CPU va a otro proceso) → actualizar tabla (bit **v**) → **reiniciar la instrucción**.

**Hardware necesario:** tabla con bit v/i · memoria secundaria (swap) · reinicio de instrucciones.

**Reemplazo global** (víctima de cualquier proceso; más rendimiento, tiempo variable) vs. **local** (solo de sus marcos; predecible). **Hiperpaginación (thrashing):** más tiempo paginando que ejecutando, porque los procesos no tienen marcos para su **conjunto de trabajo**; se corrige bajando el grado de multiprogramación.
