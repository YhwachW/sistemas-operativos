---
title: "Ejercicio de práctica · Memoria (100 pts)"
subtitle: "Capacidad del programa, procesos A, B, C y fragmentación · 45 min"
---

## Problema 1 (20 pts) · ¿Se puede cargar el programa?

Un sistema posee una memoria física de **128 KB** dividida en marcos de página de **1.024 bytes**. Un programa tiene un código de **61.440 bytes**, datos de **40.000 bytes** y una pila de **28.700 bytes**. ¿Se puede cargar este programa en memoria? Justifique.

## Problema 2 (55 pts) · Procesos A, B, C

Un sistema computacional cuenta con **32 MB** de RAM, bloques de **2.048 bytes**, y ejecuta:

- **Proceso A:** 1.250.000 bits
- **Proceso B:** 9.000 palabras de 64 bytes cada una
- **Proceso C:** 300 KB

i) ¿Cuántos bloques tiene la RAM y cuántas páginas cada proceso? (10 pts)

ii) Reparta los bloques en forma proporcional y compruebe que no se exceda la RAM. (10 pts)

iii) ¿Qué tipo de paginación es? Justifique. (5 pts)

iv) Si el acceso al disco es **4 ms** y la transferencia **16 ms**, ¿cuánto tiempo acumula A en fallas de página? (8 pts)

v) Determine la **fragmentación interna acumulada** de A. (10 pts)

vi) Si el tiempo de ejecución promedio es **50 ms** por página, ¿cuál es el **tiempo de permanencia** de A? (7 pts)

vii) ¿Cuántos bytes ocupa el **mapa de bits**? (5 pts)

## Problema 3 (25 pts) · Fragmentación

Un SO usa paginación con páginas de **4.096 bytes** y una memoria física de **16 MB**. Llega un proceso de **50.000 bytes** y después otro de **24.576 bytes**. Calcule la **fragmentación interna** de cada proceso y la **fragmentación externa**.

<div class="salto"></div>

# Pauta

## Problema 1

| Paso | Cálculo | Pts |
|---|---|---|
| Conversión | 128 KB = 128 × 1024 = **131.072 B** | 4 |
| Marcos | 131.072 / 1.024 = **128 marcos** | 4 |
| Código | 61.440 / 1.024 = **60 páginas** | 3 |
| Datos | 40.000 / 1.024 = 39,06 → **40 páginas** | 3 |
| Pila | 28.700 / 1.024 = 28,03 → **29 páginas** | 3 |
| Conclusión | 60 + 40 + 29 = **129 páginas > 128 marcos → NO se puede cargar** (falta 1 marco) | 3 |

> Trampa: si sumas los bytes (130.140 B < 131.072 B) parece que cabe, pero cada parte ocupa páginas **completas**.

## Problema 2

**i)** Bloques = 32 × 1024 × 1024 / 2.048 = 33.554.432 / 2.048 = **16.384**

| Proceso | Bytes | ÷ 2.048 | Páginas |
|---|---|---|---|
| A | 1.250.000 / 8 = 156.250 | 76,29 | **77** |
| B | 9.000 × 64 = 576.000 | 281,25 | **282** |
| C | 300 × 1024 = 307.200 | 150 exacto | **150** |
| | | Σ | **509** |

**ii)** Truncando:

| Proceso | Cálculo | Bloques |
|---|---|---|
| A | 77 / 509 × 16.384 = 2.478,52 | **2.478** |
| B | 282 / 509 × 16.384 = 9.077,19 | **9.077** |
| C | 150 / 509 × 16.384 = 4.828,29 | **4.828** |
| | Σ | 16.383 ≤ 16.384 ✓ |

Ubicación física: A en bloques **0 – 2.477**, B en **2.478 – 11.554**, C en **11.555 – 16.382**.

**iii)** Cada proceso recibe más bloques que páginas (2.478 ≥ 77, etc.) → **paginación anticipada**: se cargan todas las páginas de una vez y **no hay víctimas**.

**iv)** 77 × (4 + 16) = **1.540 ms**

**v)**

- Bloques libres: 2.478 − 77 = 2.401 → 2.401 × 2.048 = **4.917.248 B**
- Última página: 77 × 2.048 − 156.250 = 157.696 − 156.250 = **1.446 B**
- **Total: 4.918.694 B ≈ 4,69 MB**

**vi)** 77 × 50 + 1.540 = 3.850 + 1.540 = **5.390 ms**

**vii)** 16.384 / 8 = **2.048 B = 2 KB**

## Problema 3

| | Proceso 1 (50.000 B) | Proceso 2 (24.576 B) |
|---|---|---|
| Páginas | 50.000 / 4.096 = 12,2 → **13** | 24.576 / 4.096 = **6** exacto |
| Interna | 13 × 4.096 − 50.000 = 53.248 − 50.000 = **3.248 B** | **0 B** |

(Marcos de la RAM: 16 × 1024 × 1024 / 4.096 = 4.096; los dos procesos caben.)
**Fragmentación externa = 0** para ambos: con paginación cualquier marco libre sirve.
