---
title: "Formulario básico · Prueba 2"
subtitle: "Unidades 7, 8, 9 y 10 · solo fórmulas"
---

## Conversiones

| | |
|---|---|
| 1 KB · 1 MB · 1 GB | 1.024 B · 1.048.576 B · 1.073.741.824 B |
| bits → bytes | bits ÷ 8 |
| palabras → bytes | palabras × bytes por palabra |
| ms → min | ÷ 60.000 |
| hex → dec | 0x1A3F = 1·16³ + 10·16² + 3·16 + 15 |

## Unidad 7 · Sincronización

| | |
|---|---|
| Valor inicial del semáforo | mutex = **1** · aviso/orden = **0** · N cupos = **N** |
| `wait(S)` | S > 0 → S − 1 · S = 0 → bloquea |
| `signal(S)` | hay bloqueados → despierta uno · si no → S + 1 |
| Orden de los wait | primero el **contador**, después el **mutex** |
| Productor-consumidor | vacíos = N · llenos = 0 · mutex = 1 |
| Lectores-escritores | rw_mutex = 1 · mutex = 1 · cont = 0 |
| Filósofos sin deadlock | sala = n − 1 = 4 |
| Bernstein (S1 ∥ S2) | R1∩W2 = W1∩R2 = W1∩W2 = ∅ |

## Unidad 8 · Interbloqueo

| | |
|---|---|
| Libres | instancias − asignadas |
| Disponible | total − Σ asignación |
| Detección (paso) | si Solicitud[i] ≤ Work → Work = Work + Asignación[i] |
| Comprobación | Work final = total |
| Sin deadlock garantizado | instancias ≥ n(m − 1) + 1 |
| Sin ciclo | seguro |
| Ciclo, recursos de 1 instancia | inseguro irreversible (deadlock) |
| Ciclo, recurso con varias | inseguro reversible (reducir) |

## Unidad 9 · Memoria principal

| | |
|---|---|
| Marcos en RAM | RAM / tamaño de bloque |
| Páginas | ⌈ tamaño en bytes / tamaño de página ⌉ |
| Reparto proporcional | aᵢ = ⌊ (pᵢ / Σp) × marcos ⌋ |
| Tipo de paginación | aᵢ ≥ pᵢ → anticipada · aᵢ < pᵢ → por demanda |
| Tiempo de fallas (anticipada) | páginas × (acceso + transferencia) |
| Frag. última página | páginas × pág − tamaño |
| Frag. interna acumulada | (aᵢ − pᵢ) × bloque + (pᵢ × bloque − tamaño) |
| Frag. externa con paginación | 0 |
| Permanencia | páginas × ejec. por página + tiempo de fallas |
| Ubicación física | proceso k: bloques Σa anteriores … Σa anteriores + aₖ − 1 |
| Mapa de bits | marcos / 8 bytes (÷ 1.024 → KB) |
| ¿Cabe el programa? | ⌈código/pág⌉ + ⌈datos/pág⌉ + ⌈pila/pág⌉ ≤ marcos |
| Base y límite | válida si lógica < límite · física = base + lógica |
| Bits de desplazamiento | d = log₂(tamaño de página) |
| Bits de página | p = bits de dirección − d · nº de páginas = 2ᵖ |
| Tamaño tabla de páginas | 2ᵖ × bytes por entrada |
| Página y desplazamiento | p = ⌊lógica / pág⌋ · d = lógica − p × pág |
| Dirección física | marco(p) × pág + d |

## Unidad 10 · Memoria virtual

| | |
|---|---|
| Reemplazos (salidas) | fallas − marcos |
| Tiempo de fallas | (fallas + reemplazos) × (acceso + transferencia) |
| Con bit de modificación | (fallas + víctimas modificadas) × (acceso + transferencia) |
| Turnaround | tiempo de fallas + nº referencias × ejec. por página |
| TEA | (1 − p) × t_mem + p × t_falla |
| p máxima (degradación ≤ k %) | p ≤ k% × t_mem / (t_falla − t_mem) |
| Víctima FIFO | la que entró primero |
| Víctima Óptimo | la que se usa más tarde (o nunca) |
| Víctima LRU | la que hace más tiempo que no se usa |

## Disco (por si acaso)

| | |
|---|---|
| Capacidad | superficies × pistas × sectores × bytes por sector |
| Clusters | ⌈ tamaño / cluster ⌉ |
| FAT | clusters × bytes por entrada (redondear al paquete) |
| Área de datos | capacidad − directorio − FAT |
| Transferencia | tamaño / velocidad (manda el más lento) |
