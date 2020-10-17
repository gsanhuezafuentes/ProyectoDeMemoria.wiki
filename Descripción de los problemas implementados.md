# Problemas de optimización en RDA

La aplicación incorpora dos problemas. Estos son la optimización del diseño de RDA basado en la selección del diámetro de tuberías (_Pipe Optimizing_) y la optimización del régimen de bombeo (_Pumping Schedule_).

## _Pipe Optimizing_

_Pipe Optimizing_ es un problema de diseño cuyo objetivo es minimizar el costo de inversión en la construcción de las tuberías. Para ésto, se busca aquella combinación de diámetros que disminuyan el costo de la construcción de las tuberías a la vez que se cumplen las restricción de presión mínima impuesta sobre la red. La siguiente ecuación es presentada en [[1]](#1) y muestra la función a optimizar.

$$ \text{Costo de inversión} = \sum_{i=1}^{N} (C_i \times D_i \times L_i) $$

En la ecuación anteriormente presentada el termino $C_i$ se refiere al costo unitario de la tubería $i$, el término $D_i$ corresponde al diámetro de la tubería y finalmente $L_i$ hace referencia su longitud. Como se mencionó anteriormente, el problema debe satisfacer la siguiente restricción:

$$ H_i \geq H_{min} $$

donde $H_i$ corresponde a la presión sobre la tubería $i$ y $H_{min}$ a la presión mínima de la red.

La solución retornada por el algoritmo utilizado, en este caso GA, se puede ver en la siguiente figura. En dicha solución los valores que toman la variable de decisión corresponden al índice a una tabla donde se encuentra el diámetro y el costo de la tubería. El largo de la tubería esta configurado en el archivo de configuración de red (El archivo con extensión inp). 

![](images/problemas_implementados/pipe_optimizing/representacion_solucion_monoobjetivo.svg)

## _Pumping Schedule_

_Pumping Schedule_ [[2]](#2) [[3]](#3) es un problema de operación que tiene como objetivos optimizar tanto el costo energético, así como el costo de mantención de los equipos de bombeos. A continuación se expresan las ecuaciones utilizadas para calcular los objetivos y las restricciones.

<a id="101"></a> 
Para el cálculo de los **costos energéticos** se ocupa la siguiente ecuación:

$$ C_E(S) = \sum_{n=1}^{NP}\sum_{t=0}^{NT-1}(P_c(t) \times E_c(n, t) \times S(n, t)) $$

donde:
*	$C_E(S)$: Costos energético.
*   $NP$: El numero de bombas.
* 	$NT$: Número de periodos de simulación. El máximo son 24 horas.
* 	$P_c(t)$: La tarifa energética en el periodo $t$.
* 	$E_c(n, t)$: Consumo energético de la bomba $n$ en el tiempo $t$.
* 	$S(n,t)$: El estado de la bomba. 1 si esta encendida y 0 si esta apagada.

Para calcular el consumo energético de la bomba $n$ se utiliza la siguiente formula:

$$ E_c(n, t) = \frac{10^{-3} \times \gamma \times Q(n, t) \times h(n, t)}{e(n, t)} $$

donde:

*	$\gamma$: Peso del agua.
*   $Q(n, t)$: Flujo a través de la bomba $n$ en el tiempo $t$
* 	$h(n, t)$: Altura manométrica de la bomba.
* 	$e(n, t)$: Eficiencia de la bomba $n$ en el tiempo $t$.
* 
<a id="102"></a>
Para cálcular el **costo de mantenimiento** se cálcula el número de encendido y apagados de todas las bombas en el periodo de tiempo analizado. Matemáticamente la función para calcular dicho costo corresponde a:

$$ C_N(S) = \sum_{n=1}^{NP}\sum_{t=0}^{NT-1}r_t $$

donde:
*   $C_N(S)$: Costo de mantenimiento.
*   $r_t$: Valor indicando si en el periodo $t$ hubo un cambio de estado en la bomba desde apagado a encendido. Este valor es 1 cuando la bomba ha sido encendida.

La funciones de los [costos energeticos](#101) y los [costos de mantenimiento](#102) deben cumplir las siguientes restricciones:
% restricciones asociadas a la conservación de la masa y la energía; la presión mínima, el caudal en la bomba $n$ y el nivel de agua almacenado en el reservorio en un periodo de tiempo especifico.

**Conservación de la masa**:

$$ \sum q_{in}-q_{out} = C_j $$

donde:
*   $q_{in}$: Flujo de entrada.
*   $q_{out}$: Flujo de salida.
*   $C_j$: Consumo del nodo $j$.

**Conservación de la energía**:
$$ \sum h_f - \sum E_p = 0 $$

donde:
*   $h_f$: Perdida de energía por fricción.
*   $E_p$: Energía aportada por la bomba.

**Perdida de carga por fricción**:
$$ h_f = \frac{10.67 \times L_q^{1.85}}{CH^{1.85} \times D^{4.87}} $$

donde:
*   $L_q$: Largo de la tubería.
*   $CH$: Coeficiente de Hazen-Williams.
*   $D$: Diámetro de la tubería.
  
**Presión mínima**:

$$ H_i \geq H_{min}$$


donde:
*   $H_i$: Presión en el nodo $i$.
*   $H_{min}$: Presión mínima.

**Caudal**:

$$ Q_{i,t} \leq Q_i^{max}$$


donde:
*   $Q_{i,t}$: Caudal del nodo $i$ en el tiempo $t$.
*   $Q_i^{max}$: Caudal máximo del nodo $i$.

**Nivel de depósito**:
$$ TS_{i, NT} \geq TS_{i, 0} $$

donde:
*   $TS_{i, NT}$: Nivel del reservorio $i$ en el periodo de tiempo $NT$.
*   $TS_{i, 0}$: Nivel del reservorio $i$ en el tiempo $0$.

En la siguiente figura se muestra como se codifica la solución a este problema, ésta es propuesta en [[3]](#3). Como se puede observar la solución cuenta con 24 variables de decisión correspondiente a las 24 horas del día. Cada variable es un índice a la matriz de combinaciones posibles para cada bomba. Posteriormente, se genera una matriz binaria en donde cada fila es una bomba, cada columna es el periodo y el valor es el estado de la bomba en dicho periodo. Esta matriz binaria es usada para calcular el número de cambios de estado en las bombas de la ecuaciónde los [costos de mantenimiento](#102), así como para obtener el estado de la bomba en el periodo $t$ en la ecuación de los [costos energeticos](#101) referente al termino $S(n, t)$.

![](images/problemas_implementados/pump_schedule/representacion_solucion_multiobjetivo.svg)

## Referencias

<a id="1">[1]</a> 
Pereyra, G., Pandolfi, D., & Villagra, A. (2017). Diseño y optimización de redes de distribución de agua utilizando algoritmos genéticos. Informes Científicos Técnicos - UNPA, 9(1), 37–63. https://doi.org/10.22305/ict-unpa.v9i1.236

<a id="2">[2]</a> 
Makaremi, Y., Haghighi, A., & Ghafouri, H. R. (2017). Optimization of Pump Scheduling Program in Water Supply Systems Using a Self-Adaptive NSGA-II; a Review of Theory to Real Application. Water Resources Management, 31(4), 1283–1304. https://doi.org/10.1007/s11269-017-1577-x

<a id="3">[3]</a>
Gutiérrez-Bahamondes, J. H., Salgueiro, Y., Silva-Rubio, S. A., Alsina, M. A., Mora-Meliá, D., & Fuertes-Miquel, V. S. (2019). jHawanet: An open-source project for the implementation and assessment of multi-objective evolutionary algorithms on water distribution networks. Water (Switzerland), 11(10). https://doi.org/10.3390/w11102018