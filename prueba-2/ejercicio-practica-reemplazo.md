---
title: "Ejercicio de práctica · Reemplazo de páginas (100 pts)"
subtitle: "Tablas LRU, Óptimo y FIFO, entradas/salidas, tiempo de fallas y turnaround · 45 min"
---

## Problema 1 (60 pts) · LRU y Óptimo

Un proceso tiene **3 marcos** asignados (inicialmente vacíos) y genera la siguiente cadena de referencias:

**1 · 2 · 3 · 4 · 1 · 2 · 5 · 1 · 2 · 3 · 4 · 5 · 4 · 2**

El acceso al disco es **10 ms**, la transferencia **40 ms** y la ejecución de cada referencia **30 ms**.

i) Construya la tabla de reemplazo con **LRU** y marque las fallas. (15 pts)

ii) Construya la tabla de reemplazo con **Óptimo** y marque las fallas. (15 pts)

iii) Para cada algoritmo indique **entradas** y **salidas** (víctimas). (10 pts)

iv) Calcule el **tiempo de fallas** de cada algoritmo. (10 pts)

v) Calcule el **turnaround** de cada algoritmo e indique cuál conviene. (10 pts)

## Problema 2 (25 pts) · FIFO con 3 y 4 marcos

Con la cadena **1 · 2 · 3 · 4 · 1 · 2 · 5 · 1 · 2 · 3 · 4 · 5** y algoritmo **FIFO**:

i) Haga la tabla con **3 marcos** y cuente las fallas. (10 pts)

ii) Haga la tabla con **4 marcos** y cuente las fallas. (10 pts)

iii) ¿Qué observa? ¿Cómo se llama este fenómeno? (5 pts)

## Problema 3 (15 pts) · Tiempo efectivo de acceso

El acceso a memoria es **200 ns** y atender una falla de página toma **8 ms**. Si la probabilidad de falla es **p = 0,001**, calcule el **TEA** en nanosegundos.

<div class="salto"></div>

# Pauta

## Problema 1

**i) LRU** (se saca la usada hace más tiempo, mirando hacia atrás)

| Ref. | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 | 4 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M1 | 1 | 1 | 1 | 4 | 4 | 4 | 5 | 5 | 5 | 3 | 3 | 3 | 3 | 2 |
| M2 | | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 4 | 4 | 4 | 4 |
| M3 | | | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 5 | 5 | 5 |
| Falla | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | | | ✱ | ✱ | ✱ | | ✱ |

**11 fallas**

**ii) Óptimo** (se saca la que se usará más tarde o nunca, mirando hacia adelante)

| Ref. | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 | 4 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 3 | 4 | 4 | 4 | 4 |
| M2 | | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 |
| M3 | | | 3 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 |
| Falla | ✱ | ✱ | ✱ | ✱ | | | ✱ | | | ✱ | ✱ | | | |

**7 fallas**

> En la ref. 4 sale el 3 (se vuelve a usar recién en la posición 10). En la ref. 3 (posición 10) sale el 1, que ya no se usa más.

**iii)** Entradas = fallas · Salidas = fallas − marcos

| | Entradas | Salidas | E + S |
|---|---|---|---|
| LRU | 11 | 11 − 3 = 8 | **19** |
| Óptimo | 7 | 7 − 3 = 4 | **11** |

**iv)** T_f = (E + S) × (10 + 40)

- LRU: 19 × 50 = **950 ms**
- Óptimo: 11 × 50 = **550 ms**

**v)** TAT = T_f + 14 × 30 = T_f + 420

- LRU: 950 + 420 = **1.370 ms**
- Óptimo: 550 + 420 = **970 ms** → conviene **Óptimo** (aunque en la práctica no se puede implementar, porque requiere conocer el futuro).

## Problema 2

**i) 3 marcos**

| Ref. | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M1 | 1 | 1 | 1 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | 5 |
| M2 | | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 3 | 3 | 3 |
| M3 | | | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 4 | 4 |
| Falla | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ | | | ✱ | ✱ | |

**9 fallas**

**ii) 4 marcos**

| Ref. | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M1 | 1 | 1 | 1 | 1 | 1 | 1 | 5 | 5 | 5 | 5 | 4 | 4 |
| M2 | | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 5 |
| M3 | | | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 2 |
| M4 | | | | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 |
| Falla | ✱ | ✱ | ✱ | ✱ | | | ✱ | ✱ | ✱ | ✱ | ✱ | ✱ |

**10 fallas**

**iii)** Con **más marcos hay más fallas** (9 → 10). Es la **anomalía de Belady**, que puede ocurrir con FIFO. No ocurre con LRU ni con Óptimo.

## Problema 3

8 ms = 8.000.000 ns

TEA = (1 − 0,001) × 200 + 0,001 × 8.000.000 = 199,8 + 8.000 = **8.199,8 ns**

(Una falla cada mil accesos hace la memoria unas 41 veces más lenta.)
