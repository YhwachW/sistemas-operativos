---
title: "Ejercicios Prueba 2 · Unidades 7, 8, 9 y 10"
subtitle: "Sistemas Operativos (UTEM) · sin algoritmo del banquero · con soluciones"
---

> Ejercicios **nuevos** (no repiten las pruebas anteriores ni el [ensayo](ensayo.md)), al estilo de las pautas del profesor. Primero los enunciados; las **soluciones** están al final.
> Los resultados numéricos se comprobaron con [`grafo.py`](../herramientas/grafo.py), [`memoria.py`](../herramientas/memoria.py) y [`reemplazo.py`](../herramientas/reemplazo.py), y la solución del ejercicio 7 se ejecutó 300 veces con hilos reales.
> Deja escrito el procedimiento: en las pautas el puntaje está en el desarrollo.

# Enunciados

## Unidad 7 · Sincronización

### Ejercicio 1 · Condición de carrera (10 pts)

Dos procesos comparten la variable `x`, que vale **5**. P1 ejecuta `x = x + 2` y P2 ejecuta `x = x * 3`. Cada sentencia se traduce a `LOAD R, x` · operación · `STORE x, R`.

a) ¿Qué valores finales puede tener `x`? Muestra una intercalación para cada uno.
b) ¿Cuáles son correctos? ¿Cómo se llama el problema y cómo se evita?

### Ejercicio 2 · Seguimiento de un semáforo (10 pts)

Un semáforo contador `S` parte en **2**. Ocurre, en este orden:

1. P1 `wait(S)` · 2. P2 `wait(S)` · 3. P3 `wait(S)` · 4. P4 `wait(S)` · 5. P1 `signal(S)` · 6. P2 `signal(S)` · 7. P3 `signal(S)` · 8. P4 `signal(S)`

Construye una tabla con el valor de `S`, los procesos bloqueados y quién sigue después de cada paso. Hazlo con la definición del curso (S nunca negativo) y con la del libro (S puede ser negativo). ¿Qué indica un valor negativo?

### Ejercicio 3 · Lectores y escritores (15 pts)

Una base de datos la usan procesos **lectores** (solo leen) y **escritores** (modifican).

a) Escribe la solución con semáforos del **primer problema de lectores-escritores**, indicando el valor inicial de cada semáforo.
b) Un escritor está escribiendo y llegan tres lectores. ¿Dónde queda bloqueado cada uno?
c) ¿Por qué `cont` (lectores leyendo) necesita su propio mutex?
d) ¿Qué problema tiene esta solución para los escritores?

### Ejercicio 4 · Filósofos comensales (15 pts)

Cinco filósofos comparten cinco palillos. El filósofo `i` hace:

```c
wait(palillo[i]);  wait(palillo[(i+1) % 5]);  comer();
signal(palillo[i]);  signal(palillo[(i+1) % 5]);
```

a) Muestra una ejecución que produzca **interbloqueo** y explica qué condiciones de Coffman se cumplen.
b) Modifica la solución con un semáforo `sala` para que **a lo más 4** filósofos intenten comer. Justifica que no hay deadlock usando la regla **n(m − 1) + 1** de la unidad 8.
c) Nombra otras dos soluciones.

### Ejercicio 5 · Productor-consumidor (10 pts)

Búfer de **N = 3** espacios. Indica los valores iniciales de `vacios`, `llenos` y `mutex`, y escribe el productor y el consumidor. ¿Qué pasa si el **consumidor** hace `wait(mutex)` antes de `wait(llenos)` y el búfer está **vacío**?

### Ejercicio 6 · Monitor (15 pts)

Una sala de estudio tiene capacidad para **3** alumnos. Escribe un **monitor** `Sala` con los procedimientos `entrar()` y `salir()`, usando una variable condición. Luego escribe la misma solución con semáforos y explica una diferencia entre `c.signal()` del monitor y `signal` del semáforo.

### Ejercicio 7 · Orden con semáforos (15 pts)

Tres procesos imprimen, en un ciclo infinito, `"A"`, `"B"` y `"C"` respectivamente. Usando solo semáforos, haz que la salida sea siempre **A C B C A C B C …**

## Unidad 8 · Interbloqueo

### Ejercicio 8 · Grafo de asignación (20 pts)

**R1, R3 y R4 tienen 1 instancia** y **R2 tiene 2 instancias**:

> V = { (R1,P1); (R3,P1); (P1,R2); (R2,P2); (R2,P3); (P2,R3); (R4,P3); (P4,R4) }

a) Haz la tabla "tiene / pide" y la de instancias libres.
b) Encuentra los ciclos. Con la terminología del curso, ¿en qué estado está el sistema? Justifica **reduciendo el grafo**.
c) Ahora **P3 solicita R1**. Encuentra los ciclos, reduce el grafo y separa a los **interbloqueados** de los **bloqueados por arrastre**. Revisa las cuatro condiciones.

### Ejercicio 9 · Algoritmo de detección (20 pts)

> No es el banquero: aquí no hay máximos, solo lo que cada proceso **está pidiendo ahora**.

Hay recursos **A = 5, B = 4, C = 5**:

| Proceso | Asignación (A B C) | Solicitud actual (A B C) |
|---|---|---|
| P0 | 1 0 1 | 0 1 1 |
| P1 | 2 1 0 | 2 2 0 |
| P2 | 0 1 2 | 2 0 2 |
| P3 | 1 1 1 | 0 2 1 |

a) Calcula el vector Disponible.
b) Aplica el algoritmo de detección mostrando *Work* en cada paso. ¿Hay interbloqueo?
c) Si en cambio la solicitud de P2 fuera **(3, 0, 2)**, ¿hay interbloqueo? ¿Qué procesos?
d) En el caso c), ¿basta con abortar **un** proceso? ¿Cuál elegirías y con qué criterio?

### Ejercicio 10 · Cálculos cortos y prevención (15 pts)

a) Un sistema tiene **6 impresoras** y procesos que necesitan **como máximo 3** cada uno. ¿Cuántos procesos pueden ejecutarse a la vez sin riesgo de deadlock? ¿Y con 4 procesos, cuántas impresoras harían falta?
b) Para cada medida, indica qué condición de Coffman rompe y su desventaja:
   1. Los procesos piden todos sus recursos antes de empezar.
   2. Los recursos se numeran y se piden en orden creciente.
   3. Si a un proceso le niegan un recurso, suelta todos los que tiene.
c) ¿Por qué no se puede prevenir el deadlock rompiendo la exclusión mutua en una impresora?

## Unidad 9 · Memoria principal

### Ejercicio 11 · Base y límite (10 pts)

Registro base = **0x3A00** y límite = **0x0800**. Para las direcciones lógicas **0x0123**, **0x07FF** y **0x0800**, indica si son válidas y su dirección física en hexadecimal.

### Ejercicio 12 · Paginación con bits (15 pts)

Direcciones lógicas de **16 bits** y páginas de **2 KB**. La tabla de páginas del proceso es:

| Página | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Marco | 7 | 3 | 12 | 0 | — (i) | — (i) |

a) ¿Cuántos bits son de página y cuántos de desplazamiento? ¿Cuántas páginas puede tener un proceso?
b) Traduce a física (decimal y hexadecimal): **0x0C35**, **0x1A10** y **0x2F00**.

### Ejercicio 13 · Tablas y mapa de bits (10 pts)

Direcciones lógicas de **32 bits**, páginas de **4 KB**, entradas de tabla de **4 bytes** y RAM de **1 GB**.

a) ¿Cuántas entradas tiene la tabla de páginas de un proceso y cuánto ocupa?
b) ¿Cuántos marcos tiene la RAM y cuánto ocupa el mapa de bits de marcos libres?
c) Un proceso de **10.500 B** con páginas de **1.024 B**: ¿cuántas páginas usa y cuál es su fragmentación interna?

### Ejercicio 14 · First, best y worst fit (15 pts)

Huecos libres, en orden: **200 K, 600 K, 350 K, 100 K, 500 K**. Llegan, en orden, procesos de **320 K, 180 K, 460 K y 90 K**. Ubica cada proceso con los tres algoritmos. ¿Alguno falla? ¿Qué tipo de fragmentación es?

### Ejercicio 15 · RAM y procesos A, B, C (30 pts)

RAM de **256 MB** y marcos de **4.096 bytes**. Se cargan:

- **Proceso A:** 2.400.000 **bits**
- **Proceso B:** 25.000 **palabras** de 32 bytes
- **Proceso C:** 0,75 **MB**

El SO reparte **todos** los marcos en forma proporcional al número de páginas.

i) Marcos de la RAM. ii) Páginas de cada proceso. iii) Marcos asignados a cada uno (comprueba que no se exceda la RAM). iv) ¿Paginación por demanda o anticipada? ¿Habrá reemplazo? v) Con acceso **6 ms** y transferencia **14 ms**, tiempo de fallas de A. vi) **Fragmentación interna acumulada** de A, y según el libro. vii) Si cada página de A tarda **50 ms** en ejecutarse, su **tiempo de permanencia**.

## Unidad 10 · Memoria virtual

### Ejercicio 16 · Reemplazo de páginas (30 pts)

Un proceso tiene **3 marcos** (vacíos al inicio) y la cadena:

> 1, 2, 3, 2, 1, 4, 2, 5, 1, 2, 3, 4, 2, 1, 5, 2, 3, 1, 2, 4

Acceso al disco **5 ms**, transferencia **10 ms**.

a) Simula **FIFO**, **Óptimo** y **LRU** marcando las fallas.
b) Para cada uno: fallas, reemplazos y tiempo de fallas con la tabla *Página | Entradas | Salidas | Total*.
c) Si cada referencia tarda **20 ms** en ejecutarse, calcula el **turnaround** con LRU.
d) Con **4 marcos**, LRU tiene 10 fallas. ¿Puede pasar que con 4 marcos haya **más** fallas que con 3? Explica para qué algoritmo.
e) Con LRU y 3 marcos, suponga que **solo las páginas 3 y 5** se modifican. Recalcula el tiempo de fallas.

### Ejercicio 17 · Anomalía de Belady (10 pts)

Con la cadena **1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5**, cuenta las fallas de **FIFO** con **3** y con **4** marcos. ¿Qué se observa? ¿Por qué LRU no tiene este problema?

### Ejercicio 18 · Tiempo efectivo de acceso (10 pts)

Acceso a memoria **100 ns**; atender una falla de página toma **10 ms**.

a) Si la probabilidad de falla es **p = 0,0002**, ¿cuál es el TEA? ¿Cuántas veces más lento es?
b) ¿Qué probabilidad máxima de falla se tolera para que la degradación sea **menor al 10 %**?

### Ejercicio 19 · Preguntas de concepto (20 pts)

a) Describe los pasos de una **falla de página**. ¿Qué parte explica la fórmula *acceso + transferencia*?
b) Diferencia **paginación por demanda**, **por demanda pura** y **anticipada**.
c) En el ejercicio 12, ¿qué pasa al acceder a **0x2F00**? ¿Qué hace el SO?
d) **Reemplazo global vs. local**: ventaja de cada uno.
e) ¿Qué es la **hiperpaginación** (*thrashing*) y cómo se corrige?

<div class="salto"></div>

# Soluciones

## Unidad 7

### Solución 1

a) Hay **4** valores posibles:

| Caso | Intercalación | x final |
|---|---|---|
| P1 completo, luego P2 | (5 + 2) × 3 | **21** |
| P2 completo, luego P1 | 5 × 3 + 2 | **17** |
| Ambos hacen LOAD de 5; P2 guarda último | P1 guarda 7, P2 guarda 15 | **15** |
| Ambos hacen LOAD de 5; P1 guarda último | P2 guarda 15, P1 guarda 7 | **7** |

b) Solo **21 y 17** son correctos (equivalen a una ejecución en serie). En 15 y 7 se **perdió una actualización**: es una **condición de carrera**. Se evita haciendo que cada sentencia sea una **sección crítica** con exclusión mutua: `wait(mutex); x = ...; signal(mutex);` con `mutex = 1`.

### Solución 2

| Paso | Operación | S (curso) | S (libro) | Bloqueados | Comentario |
|---|---|---|---|---|---|
| 0 | — | 2 | 2 | — | |
| 1 | P1 wait | 1 | 1 | — | P1 sigue |
| 2 | P2 wait | 0 | 0 | — | P2 sigue |
| 3 | P3 wait | 0 | −1 | P3 | P3 se bloquea |
| 4 | P4 wait | 0 | −2 | P3, P4 | P4 se bloquea |
| 5 | P1 signal | 0 | −1 | P4 | despierta a P3* |
| 6 | P2 signal | 0 | 0 | — | despierta a P4 |
| 7 | P3 signal | 1 | 1 | — | nadie espera: suma |
| 8 | P4 signal | 2 | 2 | — | vuelve al inicio |

\* Con cola FIFO se despierta a P3 (el que lleva más tiempo esperando). En el libro, **un valor negativo indica cuántos procesos están esperando** (|S|).

### Solución 3

a) `rw_mutex = 1` (exclusión para escribir), `mutex = 1` (protege `cont`), `cont = 0`.

```c
void escritor() {                 void lector() {
  wait(rw_mutex);                   wait(mutex);
  /* escribir */                    cont++;
  signal(rw_mutex);                 if (cont == 1) wait(rw_mutex);  // el 1.º bloquea a escritores
}                                   signal(mutex);
                                    /* leer (varios a la vez) */
                                    wait(mutex);
                                    cont--;
                                    if (cont == 0) signal(rw_mutex); // el último libera
                                    signal(mutex);
                                  }
```

b) El **primer lector** queda bloqueado en `wait(rw_mutex)` **con `mutex` tomado**; los otros **dos** quedan bloqueados en `wait(mutex)`. Cuando el escritor hace `signal(rw_mutex)`, entra el primero, suelta `mutex` y los demás pasan.

c) Porque `cont++` y `cont--` son LOAD-ADD-STORE: varios lectores podrían modificarlo a la vez (condición de carrera) y, por ejemplo, ninguno vería `cont == 0` y `rw_mutex` nunca se liberaría.

d) **Inanición del escritor:** mientras siga llegando algún lector, `cont` nunca vuelve a 0 y el escritor espera para siempre (los lectores tienen prioridad).

### Solución 4

a) Los cinco hacen `wait(palillo[i])` a la vez: cada uno toma su palillo izquierdo y se bloquea esperando el derecho, que tiene el vecino. Se cumplen: **exclusión mutua** (un palillo, un filósofo), **retención y espera** (tiene uno y pide otro), **sin expropiación** (nadie le quita el palillo) y **espera circular** (F0 → F1 → F2 → F3 → F4 → F0).

b)

```c
semaphore sala = 4;
semaphore palillo[5] = {1, 1, 1, 1, 1};

void filosofo(int i) {
  wait(sala);                       // a lo más 4 en la mesa
  wait(palillo[i]);  wait(palillo[(i+1) % 5]);
  comer();
  signal(palillo[i]);  signal(palillo[(i+1) % 5]);
  signal(sala);
}
```

Hay **n = 4** procesos compitiendo, cada uno necesita como máximo **m = 2** palillos: n(m − 1) + 1 = 4 · 1 + 1 = **5** ≤ 5 palillos ✓. En el peor caso los 4 tienen un palillo y **sobra 1**, que completa a alguno: no hay espera circular. (Como los palillos no son intercambiables, se completa así: si los 4 sentados tienen su palillo izquierdo, el palillo libre es el izquierdo del que no está, que es el **derecho de su vecino**: ese vecino come y libera dos.)

c) **Asimétrica:** los pares toman primero el derecho y los impares el izquierdo (rompe la espera circular). **Los dos o ninguno:** un monitor donde el filósofo come solo si sus dos vecinos no están comiendo.

### Solución 5

`vacios = 3`, `llenos = 0`, `mutex = 1`.

```c
productor:                      consumidor:
  wait(vacios);                   wait(llenos);
  wait(mutex);                    wait(mutex);
  poner en el búfer;              sacar del búfer;
  signal(mutex);                  signal(mutex);
  signal(llenos);                 signal(vacios);
```

Si el consumidor hace `wait(mutex)` primero con el búfer vacío: toma el mutex y se duerme en `wait(llenos)` **con el mutex tomado**. El productor se bloquea en `wait(mutex)` y nunca puede poner nada: **deadlock**. Regla: primero el semáforo que cuenta, después el mutex.

### Solución 6

```c
monitor Sala {
  int dentro;
  condition hay_cupo;

  void entrar() {
    if (dentro == 3) hay_cupo.wait();    // duerme y suelta el monitor
    dentro = dentro + 1;
  }
  void salir() {
    dentro = dentro - 1;
    hay_cupo.signal();                  // despierta a uno, si hay
  }
  init { dentro = 0; }
}
```

> Si el despertado entra de inmediato al monitor (semántica de Hoare), el `if` basta. Si no (semántica Mesa), se usa `while`.

Con semáforos: `semaphore cupos = 3;` · alumno: `wait(cupos); estudiar; signal(cupos);`

**Diferencia:** `signal` de un semáforo **se acumula** (si nadie espera, suma 1); `c.signal()` **se pierde** si nadie espera en la condición. Por eso el monitor necesita la variable `dentro`.

### Solución 7

Semáforos `sA = 1`, `sB = 0`, `sC = 0`. C trabaja **dos veces** por vuelta: después de A le avisa a B, y después de B le avisa a A.

```c
void A() { while (1) { wait(sA); print("A"); signal(sC); } }
void B() { while (1) { wait(sB); print("B"); signal(sC); } }
void C() { while (1) {
    wait(sC); print("C"); signal(sB);   // C después de A
    wait(sC); print("C"); signal(sA);   // C después de B
} }
```

En cada momento **solo un** semáforo vale 1, así que el orden es forzado: A → C → B → C → A … (se ejecutó 300 veces con hilos y siempre dio `ACBC…`).

## Unidad 8

### Solución 8

a)

| Proceso | Tiene | Pide |
|---|---|---|
| P1 | R1, R3 | R2 |
| P2 | 1 de R2 | R3 |
| P3 | 1 de R2, R4 | — |
| P4 | — | R4 |

| Recurso | Instancias | Asignadas | Libres |
|---|---|---|---|
| R1 | 1 | 1 (P1) | 0 |
| R2 | 2 | 2 (P2, P3) | 0 |
| R3 | 1 | 1 (P1) | 0 |
| R4 | 1 | 1 (P3) | 0 |

b) **Ciclo:** P1 → R2 → P2 → R3 → P1. Pasa por **R2 (2 instancias)** ⇒ **inseguro reversible**: hay que reducir.

| Paso | Termina | Por qué | Libera |
|---|---|---|---|
| 1 | **P3** | No pide nada | 1 de R2, R4 |
| 2 | **P4** | Pide R4, ahora libre | R4 |
| 3 | **P1** | Pide R2, hay 1 libre | R1, R3, R2 |
| 4 | **P2** | Pide R3, ahora libre | R2 |

**Todos terminan: no hay interbloqueo.** La otra instancia de R2 la tiene P3, que está **fuera del ciclo** y lo rompe al terminar.

c) Ciclos: **P1 → R2 → P2 → R3 → P1** y **P1 → R2 → P3 → R1 → P1**. No hay ninguna instancia libre y **nadie** puede empezar la reducción: P1 espera R2 (en P2 y P3), P2 espera R3 (P1), P3 espera R1 (P1) y P4 espera R4 (P3).

- **Interbloqueados:** P1, P2 y P3 (están en los ciclos).
- **Bloqueado por arrastre:** **P4** (espera a P3, pero no forma parte de ningún ciclo).
- Estado: **inseguro irreversible** (interbloqueo).

| Condición | En este caso |
|---|---|
| Exclusión mutua | Cada instancia la usa un solo proceso |
| Retención y espera | P1, P2 y P3 tienen recursos y piden otro |
| Sin expropiación | El SO no le quita recursos a nadie |
| Espera circular | P1 → P3 (por R2) → P1 (por R1), y P1 → P2 → P1 |

### Solución 9

a) Σ Asignación = (4, 3, 4) ⇒ **Disponible = (5, 4, 5) − (4, 3, 4) = (1, 1, 1)**.

b)

| Paso | Proceso | Solicitud ≤ Work | Work después (+ Asignación) |
|---|---|---|---|
| — | — | — | (1, 1, 1) |
| 1 | **P0** | (0,1,1) ≤ (1,1,1) ✓ | (2, 1, 2) |
| 2 | **P2** | (2,0,2) ≤ (2,1,2) ✓ | (2, 2, 4) |
| 3 | **P1** | (2,2,0) ≤ (2,2,4) ✓ | (4, 3, 4) |
| 4 | **P3** | (0,2,1) ≤ (4,3,4) ✓ | (5, 4, 5) = total ✓ |

Todos tienen Finish = verdadero: **no hay interbloqueo**. (P1 no podía ir en el paso 2: pide B = 2 y había 1.)

c) Work = (1, 1, 1) → **P0** ✓ → (2, 1, 2). Ahora: P1 pide (2,**2**,0): falta B · P2 pide (**3**,0,2): falta A · P3 pide (0,**2**,1): falta B. **Nadie más avanza: P1, P2 y P3 están en interbloqueo.**

d) **Sí, basta con uno**, y cualquiera de los tres sirve:

| Abortar | Work tras P0 + lo liberado | Terminan |
|---|---|---|
| P1 | (2,1,2) + (2,1,0) = (4,2,2) | P2, P3 |
| P2 | (2,1,2) + (0,1,2) = (2,2,4) | P1, P3 |
| P3 | (2,1,2) + (1,1,1) = (3,2,3) | P1, P2 |

Se elige con los criterios de costo: menor prioridad, el que lleva **menos tiempo** ejecutado (se pierde menos trabajo), el que tiene **menos recursos** asignados, si es *batch* o interactivo. Por ejemplo, **P2** si es el que menos lleva, o P3 si es el de menor prioridad. Lo importante es **justificar el criterio**.

### Solución 10

a) n(3 − 1) + 1 ≤ 6 ⇒ 2n ≤ 5 ⇒ **n = 2 procesos**. Con 4 procesos: 4 · 2 + 1 = **9 impresoras**.

b)

| Medida | Condición que rompe | Desventaja |
|---|---|---|
| 1. Pedir todo al inicio | Retención y espera | Baja utilización (recursos tomados sin usarse) e **inanición** del que pide muchos |
| 2. Orden creciente | Espera circular | Hay que respetar el orden aunque el programa necesite otro; poco flexible |
| 3. Soltar todo si le niegan | Sin expropiación | Solo sirve para recursos cuyo estado se puede guardar (CPU, memoria), no para impresoras; se pierde trabajo |

c) Porque la impresora es **intrínsecamente no compartible**: si dos procesos imprimen a la vez, las hojas se mezclan. Solo se puede romper la exclusión mutua en recursos compartibles, como archivos de solo lectura. (El *spooling* la "esquiva", pero el spooler sigue usando la impresora en exclusión.)

## Unidad 9

### Solución 11

Límite 0x0800 = 2.048.

| Lógica | ¿< límite? | Física |
|---|---|---|
| 0x0123 | Sí | 0x3A00 + 0x0123 = **0x3B23** |
| 0x07FF | Sí (es la última válida) | 0x3A00 + 0x07FF = **0x41FF** |
| 0x0800 | **No** (= límite) | **Trap**: error de direccionamiento, el SO aborta el acceso |

### Solución 12

a) 2 KB = 2¹¹ ⇒ **d = 11 bits**, **p = 16 − 11 = 5 bits** ⇒ **2⁵ = 32 páginas**.

b)

| Lógica | Decimal | p = ⌊/2.048⌋ | d | Marco | Física |
|---|---|---|---|---|---|
| 0x0C35 | 3.125 | 1 | 1.077 | 3 | 3 · 2.048 + 1.077 = **7.221 = 0x1C35** |
| 0x1A10 | 6.672 | 3 | 528 | 0 | 0 · 2.048 + 528 = **528 = 0x0210** |
| 0x2F00 | 12.032 | 5 | 1.792 | — (i) | **Falla de página** (bit inválido) |

> Atajo en binario: 0x0C35 = `00001|100 0011 0101` → p = `00001` = 1 → marco 3 = `00011` → `00011|100 0011 0101` = 0x1C35.

### Solución 13

a) d = 12 bits, p = 20 bits ⇒ **2²⁰ = 1.048.576 entradas** × 4 B = **4 MB** por proceso.

b) 2³⁰ / 2¹² = **2¹⁸ = 262.144 marcos** ⇒ mapa de bits = 262.144 / 8 = **32.768 B = 32 KB**.

c) 10.500 / 1.024 = 10,25 ⇒ **11 páginas**. Fragmentación interna = 11 · 1.024 − 10.500 = 11.264 − 10.500 = **764 B**.

### Solución 14

| Proceso | First fit | Best fit | Worst fit |
|---|---|---|---|
| 320 K | 600 → queda 280 | 350 → queda 30 | 600 → queda 280 |
| 180 K | 200 → queda 20 | 200 → queda 20 | 500 → queda 320 |
| 460 K | 500 → queda 40 | 500 → queda 40 | **No cabe** (mayor hueco: 350) → espera |
| 90 K | 280 → queda 190 | 100 → queda 10 | 350 → queda 260 |

**Worst fit falla** con 460 K: hay 200 + 280 + 350 + 100 + 320 = **1.250 K libres en total**, pero ningún hueco **solo** alcanza. Es **fragmentación externa** (se resolvería con compactación).

### Solución 15

i) 256 · 1.048.576 / 4.096 = 268.435.456 / 4.096 = **65.536 marcos**.

ii)

| Proceso | Bytes | / 4.096 | Páginas |
|---|---|---|---|
| A | 2.400.000 / 8 = 300.000 | 73,24 | **74** |
| B | 25.000 × 32 = 800.000 | 195,31 | **196** |
| C | 0,75 × 1.048.576 = 786.432 | 192 exacto | **192** |
| | | Suma | **462** |

iii) $a_i = \lfloor p_i/462 \cdot 65.536 \rfloor$:

| Proceso | Cálculo | Marcos |
|---|---|---|
| A | 74/462 × 65.536 = 10.497,11 | **10.497** |
| B | 196/462 × 65.536 = 27.803,15 | **27.803** |
| C | 192/462 × 65.536 = 27.235,74 | **27.235** |
| | Total | 65.535 ≤ 65.536 ✓ (sobra 1) |

iv) Cada proceso recibe **más marcos que páginas** ⇒ **paginación anticipada**: todas las páginas se cargan una vez, **no hay reemplazo**.

v) **74 × (6 + 14) = 1.480 ms**.

vi) Marcos sin usar: (10.497 − 74) × 4.096 = 10.423 × 4.096 = 42.692.608 B. Última página: 74 × 4.096 − 300.000 = 303.104 − 300.000 = 3.104 B.
**Acumulada (pauta) = 42.695.712 B ≈ 40,72 MB.** Según el libro, solo la última página: **3.104 B**.

vii) **74 × 50 + 1.480 = 3.700 + 1.480 = 5.180 ms.**

## Unidad 10

### Solución 16

a) **FIFO** (sale la que entró primero):

```
Ref.    1 2 3 2 1 4 2 5 1 2 3 4 2 1 5 2 3 1 2 4
Marco1  1 1 1 1 1 4 4 4 4 2 2 2 2 1 1 1 3 3 3 3
Marco2    2 2 2 2 2 2 5 5 5 3 3 3 3 5 5 5 1 1 1
Marco3      3 3 3 3 3 3 1 1 1 4 4 4 4 2 2 2 2 4
Falla   * * *     *   * * * * *   * * * * *   *
```

**Óptimo** (sale la que se usará más tarde):

```
Ref.    1 2 3 2 1 4 2 5 1 2 3 4 2 1 5 2 3 1 2 4
Marco1  1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 4
Marco2    2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
Marco3      3 3 3 4 4 5 5 5 3 4 4 4 5 5 3 3 3 3
Falla   * * *     *   *     * *     *   *     *
```

**LRU** (sale la que hace más tiempo que no se usa):

```
Ref.    1 2 3 2 1 4 2 5 1 2 3 4 2 1 5 2 3 1 2 4
Marco1  1 1 1 1 1 1 1 5 5 5 3 3 3 1 1 1 3 3 3 4
Marco2    2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
Marco3      3 3 3 4 4 4 1 1 1 4 4 4 5 5 5 1 1 1
Falla   * * *     *   * *   * *   * *   * *   *
```

Ejemplo de decisión LRU en la ref. 6 (llega el 4, hay 1, 2, 3): hacia atrás, el 1 se usó en la ref. 5, el 2 en la 4 y el **3 en la 3** ⇒ sale el 3.

b)

| | Fallas | Reemplazos | Entradas + salidas | Tiempo = total × (5 + 10) |
|---|---|---|---|---|
| FIFO | **15** | **12** | 27 | **405 ms** |
| Óptimo | **10** | **7** | 17 | **255 ms** |
| LRU | **13** | **10** | 23 | **345 ms** |

Tabla de LRU:

| Página | Entradas | Salidas | Total |
|---|---|---|---|
| 1 | 4 | 3 | 7 |
| 2 | 1 | 0 | 1 |
| 3 | 3 | 3 | 6 |
| 4 | 3 | 2 | 5 |
| 5 | 2 | 2 | 4 |
| **Total** | **13** | **10** | **23** |

> Comprobación: reemplazos = fallas − marcos = 13 − 3 = 10 ✓. La página 2 entra una sola vez y nunca sale: se usa tan seguido que LRU nunca la elige.

c) **345 + 20 × 20 = 345 + 400 = 745 ms.**

d) Con **LRU y Óptimo no**: son algoritmos de pila (lo que hay con 3 marcos siempre está contenido en lo que hay con 4), así que más marcos nunca dan más fallas. Con **FIFO sí puede pasar**: es la anomalía de Belady (ejercicio 17). En esta cadena FIFO baja de 15 a 12 fallas, pero no está garantizado.

e) Salidas que **sí** se escriben: las de las páginas 3 (3) y 5 (2) = **5**. Tiempo = (13 + 5) × 15 = **270 ms** (en vez de 345). Las víctimas 1 y 4 no se modificaron: su copia en disco sigue igual y el marco se sobrescribe sin escribir.

### Solución 17

| Marcos | Fallas FIFO |
|---|---|
| 3 | **9** |
| 4 | **10** |

**Con más marcos hay más fallas**: es la **anomalía de Belady**. LRU (y Óptimo) son **algoritmos de pila**: el conjunto de páginas en memoria con *n* marcos siempre es subconjunto del que habría con *n + 1*, así que agregar marcos nunca aumenta las fallas.

### Solución 18

a) 10 ms = 10.000.000 ns. TEA = 0,9998 × 100 + 0,0002 × 10.000.000 = 99,98 + 2.000 = **2.099,98 ns ≈ 2.100 ns**: unas **21 veces** más lento.

b) TEA < 110 ns ⇒ 100 + p(10.000.000 − 100) < 110 ⇒ p < 10 / 9.999.900 ⇒ **p < 0,000001** (menos de **1 falla por cada millón** de accesos).

### Solución 19

a) (1) La MMU ve el bit **i** y hace *trap* al SO; (2) se guarda el estado del proceso; (3) se verifica que la referencia sea **legal** (si no, se aborta) y se ubica la página en disco; (4) se busca un **marco libre** (si no hay, se elige una **víctima** y se escribe en disco si está modificada); (5) se **lee la página** del disco: espera en la cola, **tiempo de acceso** (búsqueda + latencia) y **tiempo de transferencia**; mientras tanto la CPU atiende a **otro proceso**; (6) llega la interrupción del disco, se actualiza la tabla (bit **v**); (7) el proceso vuelve a la cola de listos y se **reinicia la instrucción**. El paso 5 es el que da *acceso + transferencia* por cada entrada (y lo mismo por cada salida).

b) **Por demanda:** una página se trae solo cuando se referencia (*lazy swapper*); ahorra memoria, cuesta fallas. **Pura:** el proceso parte **sin ninguna** página; la primera instrucción ya falla. **Anticipada:** se cargan todas (o un grupo) por adelantado; menos fallas durante la ejecución, más memoria y más tiempo de carga.

c) 0x2F00 está en la página 5, con bit **inválido** ⇒ **falla de página**. Si la página 5 pertenece al espacio legal del proceso, el SO la trae del disco a un marco libre (o reemplaza una víctima), actualiza la tabla y reinicia la instrucción. Si no es legal, **aborta** el proceso.

d) **Global:** la víctima puede ser de cualquier proceso; **mayor rendimiento** del sistema (es lo más usado), pero el tiempo de un proceso depende de los demás. **Local:** solo de sus propios marcos; rendimiento de cada proceso **predecible**, pero puede quedar memoria sin aprovechar.

e) Un proceso **no tiene marcos suficientes** para su conjunto de trabajo y pasa más tiempo **paginando que ejecutando**; la CPU baja, el SO sube la multiprogramación y empeora todo. Se corrige **bajando el grado de multiprogramación** (suspendiendo procesos), con reemplazo local, o asignando marcos según el **conjunto de trabajo** o la **frecuencia de fallas**.
