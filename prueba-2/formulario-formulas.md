---
title: "Formulario P2"
---

## Unidades

$$1\,\text{KB}=2^{10}\,\text{B}\quad 1\,\text{MB}=2^{20}\,\text{B}\quad 1\,\text{GB}=2^{30}\,\text{B}$$
$$B=\frac{\text{bits}}{8}\qquad B=\text{palabras}\cdot\text{B/palabra}$$

## ¿Cabe el programa?

$$M=\frac{RAM}{T_m}$$
$$\left\lceil\frac{\text{cód}}{T_m}\right\rceil+\left\lceil\frac{\text{datos}}{T_m}\right\rceil+\left\lceil\frac{\text{pila}}{T_m}\right\rceil\le M$$

## Procesos A, B, C

$$M=\frac{RAM}{T_b}\qquad p_i=\left\lceil\frac{B_i}{T_b}\right\rceil$$
$$a_i=\left\lfloor\frac{p_i}{\sum p}\cdot M\right\rfloor\qquad \sum a_i\le M$$
$$a_i\ge p_i\;\Rightarrow\;\text{anticipada}$$
$$T_f=p_i\,(t_a+t_t)$$
$$F_i=(a_i-p_i)\,T_b+(p_i\,T_b-B_i)$$
$$T_{perm}=p_i\,t_e+T_f$$
$$A:[0,\;a_A-1]\quad B:[a_A,\;a_A+a_B-1]$$
$$\text{mapa de bits}=\frac{M}{8}\,\text{B}$$

## Fragmentación

$$F_{int}=p\,T_p-B\qquad F_{ext}^{\,pag}=0$$

## Base, límite y bits

$$L<\text{lím}\;\Rightarrow\;F=\text{base}+L$$
$$d=\log_2 T_p\qquad n_p=2^{\,m-d}$$
$$p=\left\lfloor\frac{L}{T_p}\right\rfloor\quad d=L-p\,T_p\quad F=\text{marco}(p)\,T_p+d$$

## Reemplazo de páginas

$$R=\text{fallas}-\text{marcos}$$
$$T_f=(E+S)\,(t_a+t_t)$$
$$TAT=T_f+n_{ref}\,t_e$$
$$TEA=(1-p_f)\,t_{mem}+p_f\,t_{falla}$$

LRU ← · Óptimo → · FIFO = primero en entrar

## Falla de página

① disco → ② marco libre / víctima → ③ leer y actualizar tabla → ④ volver

## Grafo

$$\text{libres}=\text{inst}-\text{asig}$$
$$\nexists\,\text{ciclo}\Rightarrow\text{seguro}$$
$$\text{ciclo}_{1\,inst}\Rightarrow\text{inseguro irreversible}$$
$$\text{ciclo}_{n\,inst}\Rightarrow\text{inseguro reversible (reducir)}$$
$$\text{inst}\ge n(m-1)+1\;\Rightarrow\;\text{sin deadlock}$$

EM · RyE · NE · EC

---

$T_m,T_b,T_p$: tamaño de marco/bloque/página · $B$: bytes · $p$: páginas · $a$: marcos asignados · $t_a,t_t,t_e$: acceso, transferencia, ejecución · $E,S$: entradas, salidas · $p_f$: prob. de falla · $L,F$: dir. lógica, física
