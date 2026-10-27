# Cinemática inversa

Fuente: [`Cinematica_inversa_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Cinematica_inversa_brazo.ipynb)
· Decisión: [ADR-011](ADR-011-cinematica-inversa-cerrada) · Páginas relacionadas:
[Cinemática directa](Cinematica), [Jacobiano](Jacobiano).

La [cinemática directa](Cinematica) contesta dónde queda el vaso para cada juego de ángulos. Esta
página contesta la inversa: **dado un punto, qué ángulos**. Es el cálculo que hace falta para que el
brazo vaya a una posición pedida en vez de ser empujado eje por eje, y habilita memorizar posiciones
y automatizar la demostración.

El vocabulario sigue el de la materia Introducción a la Robótica: **espacio de configuración** para
el de los ángulos, **espacio de trabajo** para el de los puntos alcanzables —que es lo que dibuja la
figura— y **TCP** (*tool center point*) para el punto entre las mordazas, que acá se llama
simplemente «la punta».

![Mapa del espacio alcanzable y libertad de la orientación](img/inversa.png)

## 1. Tres desacoples y el problema queda en un triángulo

La inversa de un brazo cualquiera no tiene solución cerrada en general. Que acá la tenga es la misma
estructura que simplificó la directa, leída al revés: el problema se parte en tres pasos y cada uno
saca una variable.

| Paso | Qué saca | Cómo |
|---|---|---|
| La base | `q1` | `q1 = atan2(y, x)`, y el radio `r = √(x²+y²)` |
| La pinza | la posición de la muñeca | `rm = r − L3·sen α`, `zm = z − L3·cos α` |
| Los dos eslabones | `q2` y `q3` | el triángulo hombro-codo-muñeca |

Que existan puntos sin solución no es un defecto del método sino la naturaleza del problema:
*cualquier punto del espacio de configuración se puede mapear al espacio de trabajo, pero lo inverso
no es necesariamente cierto*. Por eso rechazar la orden, y no inventar una respuesta, es lo único
que se puede hacer sin mentir.

La bibliografía avisa de una ambigüedad en la base —girar 180° y alcanzar el punto «de espaldas»—
que **este brazo no tiene**: el hombro arranca en 50° desde la vertical, siempre inclinado hacia
adelante, así que el radio nunca es negativo.

Como `L1 = L2 = 120 mm`, el triángulo es isósceles y la cuenta evita la ley del coseno:

```
d     = √(rm² + (zm − 190)²)          distancia del hombro a la muñeca
semi  = arccos( d / (L1+L2) )         media apertura del codo
medio = atan2(rm, zm − 190)           hacia dónde apunta la muñeca, desde la vertical

q2 = medio ∓ semi      q3 = ± 2·semi      q4 = α − q2 − q3
```

El `arccos` hace de test de alcance: si `d > 240 mm` el argumento se pasa de 1 y no hay solución.
Y el `±` son las dos ramas, codo abajo y codo arriba. La forma general por ley del coseno coincide
con esta simplificación hasta 10⁻¹³ grados, verificado en el cuaderno: si alguna vez los eslabones
dejaran de ser iguales, hay que volver a la general.

## 2. Nunca hay que elegir rama

Todo manual dice que la inversa de un brazo plano tiene dos soluciones y que hay que elegir una.
Acá **la elección ya la hizo el tope mecánico**: la ventana del codo va de 0° a 120°
([ADR-010](ADR-010-ventanas-de-recorrido)) y la rama de codo arriba necesita `q3 < 0`.

| Radio a z = 70 | Codo abajo | Codo arriba |
|---|---|---|
| 210 mm | hombro 90,0°, codo 87,6° — **útil** | hombro 177,6° — fuera de ventana |
| 250 mm | hombro 94,2°, codo 63,6° — **útil** | hombro 157,8° — fuera de ventana |
| 288 mm | hombro 109,9°, codo 21,4° — **útil** | hombro 131,3° — fuera de ventana |

Barriendo todo el plano: de los 29 390 puntos con solución geométrica, **ninguno tiene dos
soluciones útiles**. La inversa de este brazo es una **función**, y el firmware no necesita lógica
de selección de rama. Es una consecuencia de ADR-010 que no se había notado al elegir la ventana.

## 3. Qué limita el espacio alcanzable

Las cuatro fronteras del conjunto alcanzable no son todas iguales, y conviene saber cuál manda en
cada lugar: no es lo mismo que al brazo le falte largo a que le falte recorrido.

| Radio a z = 70 | Estado |
|---|---|
| hasta 198 mm | el brazo **chocaría la caja** |
| 199 a 288 mm | **alcanzable** |
| 289 mm | **fuera de ventana**: el hombro pediría 110,9° contra un tope de 110° |
| desde 293 mm | fuera de alcance |

**Ninguno de los dos bordes de la banda útil es el alcance del brazo.** Geométricamente la punta
llegaría a `√(240² − 120²) + 85 = 292,8 mm`; los últimos 5 mm los come el recorrido del hombro, no
el eslabón. Y el borde interior lo pone la propia base.

## 4. Sub-actuado y, a la vez, redundante

Las dos palabras que describen a este brazo parecen contradecirse y no lo hacen: valen en espacios
distintos.

**Es sub-actuado.** Imponer una pose completa en el espacio son seis componentes y el brazo tiene
cuatro articulaciones; con menos de seis grados de libertad la receta estándar es **llevar el
problema a forma cuadrada eliminando filas**, o sea aceptar que algunos grados de libertad
cartesianos no son controlables. Eso es lo que hace este cálculo: controla `x`, `y`, `z` y **una**
componente de orientación —el ángulo `α` de la pinza en el plano del brazo— y renuncia a las otras
dos. En el cuaderno del [jacobiano](Jacobiano) esa renuncia está escrita en código: la verificación
contra el toolbox usa `mask=[1, 1, 1, 0, 1, 0]`, que es la lista de qué filas se conservan.

**Y a la vez es redundante para la tarea que tiene.** Fijado lo anterior quedan tres articulaciones
en el plano para dos coordenadas: sobra una, y lo que sobra es la **orientación de la pinza**.
Fijarla en 90° no es una conveniencia de cálculo, es el requerimiento de la tarea:
**mientras la pinza sostiene el vaso, `α` tiene que ser 90°** o el líquido se derrama. Pero con la
pinza vacía queda libre, y eso tiene un precio medible:

| | Banda útil a z = 70 |
|---|---|
| Pinza horizontal, `α = 90°` | 198 a 288 mm → **90 mm** |
| Pinza libre, `α` entre 50° y 130° | 160 a 302 mm → **142 mm** |

Fijar la pinza cuesta **52 mm**. Con la pinza vacía el criterio adoptado es la orientación que
**deja más margen a los topes**, que mantiene al brazo lejos de los límites donde un error de
calibración lo hace chocar:

| Punto | α más cómoda | Margen con esa α | Margen con α = 90° |
|---|---|---|---|
| r = 200 mm | 97° | 23,1° | 15,6° |
| r = 250 mm | 113° | 29,9° | 15,8° |
| r = 288 mm | 125° | 18,8° | **0,1°** |
| r = 170 mm | 111° | 4,1° | sin solución |

Con una consecuencia práctica que el firmware tiene que respetar: **antes de cerrar la pinza sobre
el vaso hay que volver a `α = 90°`**. La libertad es sólo para moverse vacío.

## 5. Cerca del borde, la inversa se endurece

No todos los puntos alcanzables se alcanzan con la misma precisión:

| Radio | Codo | Punta por grado de codo | Grados por milímetro |
|---|---|---|---|
| 210 mm | 87,6° | 2,02 mm | 0,50 |
| 250 mm | 63,6° | 1,37 mm | 0,73 |
| 285 mm | 27,3° | 0,59 mm | 1,68 |
| 288 mm | 21,4° | 0,47 mm | **2,11** |

Lo que aparece ahí tiene nombre propio: es la **singularidad de codo**, la configuración en la que
el centro de la muñeca y los centros de rotación del hombro y del codo quedan alineados. Es el mismo
fenómeno que mide el número de condición del [jacobiano](Jacobiano), dicho en unidades que se
entienden solas. La consecuencia es de calibración, no de cálculo: la inversa es exacta, pero ahí el
error que produce el juego de los engranajes se multiplica. Para trabajo fino conviene quedarse en
el medio de la banda, o mover el hombro en vez del codo.

## 6. Verificación

| Comparación | Resultado |
|---|---|
| `directa(inversa(punto))` contra el punto, 5 000 puntos alcanzables al azar | 1,7 · 10⁻¹³ mm |
| Ley del coseno contra la simplificación del isósceles | 1,7 · 10⁻¹³ grados |
| Solución cerrada contra la **inversa numérica** del *Robotics Toolbox* (`ikine_LM`) | misma solución, hasta el segundo decimal de grado |

El método numérico llega al mismo resultado iterando desde un punto de partida; el cerrado lo da en
una cuenta, sin punto de partida y sin riesgo de no converger.

## 7. Lo que le queda al firmware

El algoritmo son unas doce líneas, sin iteraciones y sin librerías: dos `atan2`, un `arccos`, una
raíz y cuatro comparaciones.

| Requerimiento | Valor |
|---|---|
| Entrada | punto `(x, y, z)` y orientación de pinza `α` |
| Salida | `(q1, q2, q3, q4)` o **rechazo con motivo** |
| Ramas a evaluar | las dos; una siempre cae fuera de ventana |
| Si el punto no es alcanzable | **se rechaza la orden** y el brazo se queda donde está |
| `α` con el vaso tomado | fija en 90°, sin excepción |
| `α` con la pinza vacía | libre; criterio sugerido, la que deja más margen a los topes |
| Antes de cerrar la pinza | volver a `α = 90°` |
| Costo de cómputo | una sola pasada acotada: sirve dentro del lazo de control |

Sobre **memorizar posiciones**, la recomendación desde la cinemática —la decisión es de la parte de
firmware— es **guardar los ángulos de articulación y no las coordenadas**: reproducir una posición
guardada no necesita entonces inversa, no puede fallar por alcance y no arrastra el error del
modelo. La inversa sirve para *calcular* el destino a partir de un punto deseado; lo que se guarda
es el resultado.

## 8. Camino y trayectoria

Este cálculo resuelve **puntos sueltos**, que no es lo mismo que resolver el movimiento:

- **Camino**: la secuencia de puntos a recorrer, en orden. Es lo que da la inversa aplicada a una
  lista de destinos.
- **Trayectoria**: el mismo camino **con marca temporal** en cada punto, y con la exigencia de ser
  *suave*: velocidad y aceleración continuas.

La suavidad no es estética. **El dimensionamiento supone movimiento cuasi-estático**, con un tope de
aceleración de la punta de 0,98 m/s² que sale del criterio del 10 % para despreciar el término
dinámico; una interpolación lineal entre dos ángulos tiene velocidad discontinua en los extremos, o
sea aceleración infinita en el papel, y viola el supuesto sobre el que está calculado todo el par.

Con un **polinomio de quinto orden** —`s(τ) = 10τ³ − 15τ⁴ + 6τ⁵`, con velocidad y aceleración nulas
en los extremos— los picos salen de la forma: `v = 1,875·Δ/T` y `a = 5,77·Δ/T²`. Eso le impone al
firmware un **tiempo mínimo por tramo**:

| Tramo | Duración mínima | Si dura 2 s |
|---|---|---|
| Traslado de 200 mm | 1,09 s | 289 mm/s² |
| Bajar 100 mm hasta el vaso | 0,77 s | 144 mm/s² |
| Recorrido radial completo, 90 mm | 0,73 s | 130 mm/s² |

La secuencia que ya está animada gira la base en 2 s, así que **respeta el supuesto del
dimensionamiento con un margen de 3,4 veces**. Y queda una regla corta: ningún tramo de 200 mm en
menos de 1,1 segundos.

## 9. Lo que falta

1. **La calibración del cero de cada eje**, que es lo que convierte estos ángulos en anchos de pulso
   y lo que de verdad va a fijar la precisión.
2. **La trayectoria completa de la tarea**, con el perfil de §8 aplicado tramo por tramo y
   verificado contra el tope de velocidad de cada servomotor, que no son iguales entre sí.
3. **Medir el juego de los engranajes**, que define cuánto vale realmente la precisión cerca del
   borde exterior.
4. **La interferencia del brazo consigo mismo**, pendiente del modelado 3D.
