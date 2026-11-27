---
title: "Formulario · clase del 26-11"
subtitle: "Para resolver a mano"
---

## 1 · ¿Cabe el programa?

| | |
|---|---|
| Marcos | RAM / marco |
| Páginas de cada parte | ⌈ código / marco ⌉ + ⌈ datos / marco ⌉ + ⌈ pila / marco ⌉ |
| Cabe si | páginas totales ≤ marcos |
| Ej. 64 KB, 512 B | 128 marcos · 64 + 33 + 31 = 128 → **sí** |

## 2 y 5 · RAM y procesos A, B, C

| | |
|---|---|
| A bytes | bits ÷ 8 · palabras × bytes · KB × 1.024 · MB × 1.024² |
| Bloques RAM | RAM en bytes / bloque |
| Páginas | ⌈ bytes / bloque ⌉ (**arriba**) |
| Reparto | aᵢ = ⌊ pᵢ / Σp × bloques ⌋ (**truncar**) |
| Comprobar | Σ aᵢ ≤ bloques |
| Tipo | aᵢ ≥ pᵢ → **anticipada** (sin víctimas) |
| Tiempo fallos | páginas × (acceso + transf.) |
| Frag. acumulada | (aᵢ − pᵢ) × bloque + (pᵢ × bloque − bytes) |
| Permanencia | páginas × ejec. + tiempo fallos |
| Ubicación | A: 0 … aA−1 · B: aA … aA+aB−1 · C: sigue |
| Mapa de bits | bloques / 8 B (÷ 1.024 → KB) |
| Ej. 64 MB | 16.384 bloques · A 110 · B 563 · C 63 (Σ 736) · aA 2.448 |
| | fallos 110 × 23 = 2.530 · frag. ≈ 9,1 MB · perm. 13.530 ms |

## 3 · LRU y Óptimo

| | |
|---|---|
| LRU saca | la usada hace **más tiempo** (mirar atrás) |
| Óptimo saca | la que se usará **más tarde** o nunca (mirar adelante) |
| FIFO saca | la que **entró primero** |
| Salidas | fallos − marcos |
| Tiempo fallos | (entradas + salidas) × (acceso + transf.) |
| Turnaround | tiempo fallos + nº refs × ejec. |
| Ej. clase | LRU 12 fallos: 21 × 50 = 1.050 · 1.050 + 1.200 = **2.250 ms** |
| | Óptimo 9 fallos: 15 × 50 = 750 · 750 + 1.200 = **1.950 ms** |

## 4 · Grafo

| | |
|---|---|
| R1-P1 | R1 **asignado** a P1 |
| P1-R2 | P1 **pide** R2 |
| Libres | instancias − asignadas |
| Sin ciclo | seguro |
| Ciclo, 1 instancia | inseguro irreversible (deadlock) |
| Ciclo, varias | inseguro reversible → reducir |
| Reducir | termina quien pide ≤ libres y libera todo |
| 4 condiciones | exclusión mutua · retención y espera · sin expropiación · espera circular |
