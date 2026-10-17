# La pinza

Fuente: [`Pinza_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Pinza_brazo.ipynb)
· Decisión: [ADR-008](ADR-008-pinza-con-mordaza-en-v).

![Croquis de la pinza](img/pinza.png)

## 1. Qué tiene que agarrar

| Dato | Valor | De dónde sale |
|---|---|---|
| Diámetro interior del vaso | 55 mm | requerimiento 3.1.2 |
| Pared | 1 mm | adoptado; se confirma con calibre |
| **Diámetro exterior nominal** | **57 mm** | es el que ve la pinza |
| Altura / nivel de agua | 90 / 44 mm | |
| Masa llena | 145 g | límite, no valor nominal |
| Conicidad | 2,2° de semiángulo | adoptada, de 50 mm en la base a 57 en la boca |
| Rozamiento μ | 0,30 | valor conservador, plástico liso sobre plástico liso |

El recipiente definitivo sigue siendo una decisión abierta, así que **la pinza no puede quedar
atada a un diámetro**: se dimensiona para 57 mm y se verifica el rango que tolera sin cambios.

## 2. Por qué una V y no una mordaza que copie el vaso

Las tres formas posibles se comparan por una sola cifra: cuánta normal total consiguen por cada
newton que el dedo empuja hacia el eje. Tanto la fricción disponible como el par que resiste el
giro son proporcionales a esa normal.

| Mordaza | Normal total / F |
|---|---|
| Plana | 1,00 |
| **En V de 120°** | **1,15** |
| En V de 90° | 1,41 |
| Conformada, abraza ±45° | 1,11 |
| Conformada, abraza ±60° | 1,21 |
| Conformada, abraza ±75° | 1,36 |

Para una V de semiángulo β la normal total vale `F/sen β`; para una conformada que abrace ±α,
`α/sen α`. **La V gana**: una mordaza que copie el vaso y lo abrace ±60° consigue 1,21, mientras
que una V de 90° con dos caras planas consigue 1,41. La conformada recién empata abrazando más de
±75°, o sea más de 300° entre los dos dedos, que es imposible si la pinza tiene que soltar.

La ventaja real de la conformada —repartir la presión en vez de concentrarla en una línea— no hace
falta: la presión de contacto es de **0,007 MPa**, tres órdenes de magnitud por debajo de lo que
deforma una pared de plástico. Y tiene dos costos: se ata a un diámetro y a una conicidad.

> La forma de la mordaza es de segundo orden. Entre una plana y una V razonable hay un factor de
> 1,15 a 1,4; una **pastilla de TPU**, que sube μ de 0,30 a 0,60, aporta un factor de **2**. El
> rozamiento es lo que manda.

## 3. El mecanismo

Dos dedos que giran sobre ejes verticales paralelos, acoplados por **sectores dentados 1:1**, con
el servomotor moviendo uno solo. Los sectores hacen que los dedos se muevan en espejo, y eso es lo
que **autocentra** el vaso: con un solo dedo móvil el vaso se correría hacia el dedo fijo al
cerrar, y el brazo tendría que acercarse con una precisión que no tiene.

Cada dedo es un brazo que sale del pivote y termina en el vértice de una V, con la bisectriz
**perpendicular al brazo**. Esa perpendicularidad da el máximo brazo de palanca posible —si la
bisectriz apuntara al pivote, la fuerza pasaría por el eje de giro y el dedo no haría fuerza— y
hace que el **brazo de palanca sea igual al largo del dedo**, sin depender del ángulo de giro.

## 4. Geometría adoptada

| | |
|---|---|
| Ángulo de la V | 120° |
| Separación entre pivotes | 45 mm |
| Largo del dedo (= brazo de palanca) | 22 mm |
| Largo de cada cara de la V | 21 mm |
| Alto de mordaza | 15 mm |
| Pastilla de TPU | 12 × 15 × 2 mm |
| Eje del vaso, desde el plano de pivotes | 32,6 mm |
| Del eje de la muñeca al plano de pivotes | 52 mm |

El eje del vaso queda sobre la bisectriz, a `r/sen β` del vértice. Pidiendo que caiga sobre la
línea media queda una sola ecuación con una incógnita, el giro del dedo, y se resuelve sin iterar:

```
P = Lf·sen t + d·cos t    →    t = arcsen(P/√(Lf²+d²)) − arctan(d/Lf)
```

### Lo que la pinza tolera

| Vaso | Giro del dedo | Eje del vaso | Por delante de los pivotes |
|---|---|---|---|
| 50 mm | −14° | 28,5 mm | 3,5 mm |
| **57 mm** | **−22°** | **32,6 mm** | **4,1 mm** |
| 65 mm | −28° | 37,2 mm | 4,7 mm |

La misma pinza toma de **50 a 65 mm** sin tocar nada. El eje del vaso se corre 8,8 mm en todo ese
rango, lo que cambia el momento del hombro un 0,6 %: se pierde dentro del factor de seguridad. Al
comprar el vaso definitivo **conviene quedarse entre 52 y 63 mm**, que es donde el eje no se mueve
más de 5 mm respecto del nominal.

### Qué fijó la geometría

No fue el par, que sobra en todas las variantes con más del 400 % de margen, sino cuatro
restricciones geométricas:

1. **El vaso tiene que quedar delante del plano de pivotes**, o se mete entre los pivotes y choca
   con el soporte del servomotor.
2. **Los dos dedos no se pueden tocar** con el vaso más chico del rango.
3. **El servomotor tiene que entrar** en los 52 mm que quedan hasta el eje de la muñeca; el MG996R
   mide 40,7 mm.
4. **La pinza tiene que soltar**, no solo agarrar.

Entre las cinco variantes que cumplen, la de 120° es la más chica y la más liviana: pivotes a
45 mm contra 69 mm, y caras de 21 mm contra 41 mm de la V de 80°. Los dedos pesan un 40 % menos, y
esa masa cuelga a 28 cm del hombro.

## 5. Verificación

El vaso se sostiene por rozamiento en las cuatro líneas de contacto: `4μN ≥ mg`, y como por dedo
`F = 2N·sen β`, la fuerza que el dedo debe aplicar es `F = m·g·sen β / (2μ)`.

| | Valor |
|---|---|
| Resultante por dedo | 2,05 N |
| Normal por cara (son cuatro) | 1,19 N |
| Fricción disponible | 1,42 N contra 1,42 N de peso |
| **Par en el servomotor** | **0,92 kg·cm** |
| × FS 2 | 1,84 kg·cm de 9,52 → **417 % de margen** |
| Masa de la pinza completa | 77,7 g de los 90 g presupuestados |
| Giro del vaso (req. 3.1.3) | 41 mN·m disponibles contra 0,18 necesarios → **×228** |

El servomotor mueve **los dos dedos** a través de los sectores, así que entrega el doble del par de
uno. El cálculo anterior, en el cuaderno de dimensionamiento, tomaba el par de un solo dedo y usaba
un brazo de palanca de 30 mm supuesto: por eso daba 0,72 kg·cm.

### El riesgo es aplastar, no soltar

| Condición | F por dedo | Presión sobre la pastilla |
|---|---|---|
| Lo necesario | 2,05 N | 0,007 MPa |
| Con FS 2 | 4,11 N | 0,013 MPa |
| **El servomotor a pleno par** | **21,2 N** | **0,068 MPa** |

El servomotor puede apretar **diez veces más de lo necesario**. La pinza no corre riesgo de que se
le caiga el vaso: corre riesgo de abollarlo. El límite no lo puede poner el par disponible, lo
tiene que poner el firmware con un tope de ángulo de cierre calibrado contra el vaso definitivo. La
pastilla de TPU ayuda porque es elástica y convierte ese tope de ángulo en una fuerza acotada.

### Sobre el giro del vaso

Ninguna forma de mordaza da bloqueo de forma contra el giro alrededor del eje del vaso, porque
todos los contactos quedan sobre la circunferencia: lo único que lo impide es el rozamiento. Con el
par que exige la aceleración angular de la base, el margen es de ×228, de modo que el requerimiento
3.1.3 queda cubierto sin ninguna forma especial.

## 6. Lo que le impone al firmware

| Requerimiento | Valor | Por qué |
|---|---|---|
| Tope de ángulo de cierre | a calibrar con el vaso definitivo | el servomotor puede apretar 10 veces de más |
| Recorrido útil | 62° de los 180° | del vaso chico agarrado al grande suelto, con sectores 1:1 |
| Posición de reposo | pinza abierta | si arranca cerrada, el primer movimiento es contra el vaso |
| Dos estados | abierta / cerrada | la comanda un pulsador, no un eje analógico |

## 7. Lo que falta medir

1. **El rozamiento real** entre la pastilla y el vaso definitivo: es el número del que todo depende
   y el único adoptado de tabla. Se mide inclinando una pastilla con el vaso apoyado hasta que
   desliza; μ es la tangente del ángulo.
2. **La deformación de la pared** al cerrar, que define el tope de ángulo del firmware.
3. **El diámetro y la conicidad** del vaso que se compre.
4. **El juego de los sectores dentados**, que se suma al de la transmisión de la muñeca.
5. **La interferencia en tres dimensiones** al modelar: el cuaderno resuelve la planta, no el
   volumen.
