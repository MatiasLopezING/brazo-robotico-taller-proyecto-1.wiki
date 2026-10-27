# Cinemática directa

Fuente: [`Cinematica_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Cinematica_brazo.ipynb)
· Decisiones: [ADR-009](ADR-009-base-reducida-con-lastre) y [ADR-010](ADR-010-ventanas-de-recorrido).

El dimensionamiento resolvió el **peor caso estático**: una sola pose, la de máximo esfuerzo. Esta
página resuelve la pregunta complementaria, que es la que necesita el firmware: **dados los cuatro
ángulos, dónde queda el vaso**.

> **El cero de alturas está en la mesa**, no en la tapa de la caja. El brazo apoya en una mesa y el
> vaso se toma y se deposita **sobre esa misma mesa**: es la referencia física del sistema. Con el
> vaso en la mesa la caja base deja de ser sólo un pedestal y pasa a ser un **obstáculo**, y eso
> cambia el resultado.

![Convención de ángulos y espacio de trabajo](img/cinematica.png)

## 1. Convención de ángulos

| Ángulo | Se mide | Cero en |
|---|---|---|
| `q1` | alrededor del eje vertical | una dirección de referencia cualquiera |
| `q2` | **desde la vertical** | brazo apuntando hacia arriba |
| `q3` | **desde el eslabón anterior** | codo estirado |
| `q4` | **desde el eslabón anterior** | muñeca estirada |

Los ángulos absolutos respecto de la vertical son las sumas parciales: `α2 = q2`, `α23 = q2+q3`,
`α234 = q2+q3+q4`.

> **Esto corrige una contradicción de la documentación.** El cuaderno de dimensionamiento dice que
> los tres ángulos se miden desde la vertical, pero también que la muñeca compensa con
> `q4 = 90 − q2 − q3`, fórmula que sólo cierra si `q3` y `q4` son relativos. Lo que desempata es el
> propio reparto de dientes: la muñeca recibió 270° para cubrir **la suma** de los recorridos del
> hombro y del codo (60° + 120° = 180°), y esa suma sólo hace falta con ángulos relativos.

## 2. La fórmula

Tres de los cuatro ejes —hombro, codo y muñeca— son **paralelos entre sí**, así que los tres
eslabones se mueven en un mismo plano; el cuarto, la base, **rota ese plano**. La cadena se parte
entonces en un brazo plano más una rotación, y la posición es la suma de los eslabones como
vectores:

```
r = L1·sen α2 + L2·sen α23 + L3·sen α234
z = Z_hombro + L1·cos α2 + L2·cos α23 + L3·cos α234
x = r·cos q1        y = r·sen q1
```

con `L1 = L2 = 120`, `L3 = 85 mm` y `Z_hombro = 190 mm` sobre la mesa (100 de caja + 90 de
pedestal).

No hace falta Denavit-Hartenberg. Ese método existe para cadenas con ejes cruzados en el espacio,
donde la geometría a ojo se vuelve inmanejable; acá la estructura es paralela y perpendicular, la
formulación geométrica es **exacta**, se audita a mano y el firmware la ejecuta sin librerías.

La cinemática de **movimiento** —cómo se mueve la punta cuando se mueven las articulaciones, y
dónde el brazo pierde autoridad— está en **[Jacobiano y singularidades](Jacobiano)**.

Que no haga falta no es razón para no hacerlo: la cadena está armada igual con el método
sistemático en **[Cinemática por Denavit-Hartenberg](Denavit-Hartenberg)**, que es la verificación
más independiente de estas cuatro líneas —otra convención de ejes, otros ángulos, otro producto de
matrices— y coincide en 2 · 10⁻¹³ mm sobre 20 000 configuraciones al azar.

### La pinza horizontal reduce el problema a dos eslabones

Durante el traslado la muñeca mantiene `α234 = 90°`. Reemplazando, el tercer eslabón **aporta una
constante al radio y nada a la altura**:

```
r = L1·sen α2 + L2·sen α23 + L3        z = Z_hombro + L1·cos α2 + L2·cos α23
```

En modo de traslado el brazo se comporta como un manipulador plano de dos eslabones, corrido 85 mm
en `r` y 190 mm en `z`.

## 3. La caja: de altura y de obstáculo

El cálculo dejó **tres erratas** del dimensionamiento corregidas:

| Decía | Corresponde |
|---|---|
| «la caja levanta el hombro unos 12,5 cm sobre la mesa» | 12,5 cm es el **radio** de la caja de 25 × 25, no su altura |
| `Z0 = 9 cm` «de la mesa al eje del hombro» | los 90 mm son el **pedestal sobre la tapa**; el hombro queda a 190 mm de la mesa |
| caja de 25 × 25 cm | el tamaño salió de subir `R` en el criterio de vuelco; alcanza con **164 × 154 mm** y lastre |

La altura de la caja la fija la fuente: una ATX en formato PS/2 mide 150 × 86 × 140 mm, de modo que
la caja no puede medir menos de unos **100 mm** de alto.

Reducir la caja es lo que recupera el espacio de trabajo, porque el obstáculo es su **radio de
esquina**. La decisión, con el criterio de vuelco y el lastre que hace falta para compensar el radio
perdido, está en [ADR-009](ADR-009-base-reducida-con-lastre); de ahí la cinemática usa dos números:

| | |
|---|---|
| Radio de esquina de la caja: el obstáculo | **112,5 mm**, contra 177 de la caja de 25 × 25 |
| Altura del hombro sobre la mesa | **190 mm**: 100 de caja + 90 de pedestal |

## 4. El espacio de trabajo real

El alcance nominal de 325 mm supone que cada eje gira lo que quiera. La transmisión dejó al hombro
con 60° y al codo con 120°, y **esos recorridos hay que ubicarlos**. La altura de trabajo es
`z = 70 mm`: el vaso mide 90 y la pinza lo toma 20 mm bajo el borde.

| Ventana del hombro | Radio útil a z = 70 | Recorrido radial | Alzada sobre el agarre en r = 250 |
|---|---|---|---|
| 35° a 95° | 198 a 255 mm | 58 mm | 296 mm |
| 40° a 100° | 198 a 272 mm | 74 mm | 296 mm |
| 45° a 105° | 198 a 282 mm | 84 mm | 116 mm |
| **50° a 110°** | **198 a 289 mm** | **91 mm** | **103 mm** |
| 55° a 115° | 198 a 292 mm | 94 mm | 90 mm |
| 60° a 120° | 198 a 293 mm | 96 mm | 77 mm |

El codo no cambia el resultado —probado de −45° a +30°, da lo mismo—, así que queda de **0° a
120°**, con el cero en el codo estirado.

La ventana del hombro sí, y hay dos cosas que compiten: cuanto más baja, más levanta el vaso;
cuanto más alta, más radio cubre. Se adopta **50° a 110°**, que es el codo de la curva. El criterio
con el que se eligió está en [ADR-010](ADR-010-ventanas-de-recorrido).

El salto de alzada entre 40° y 45° no es un error de cálculo: la pose que levanta alto necesita
`α23 > q2`, y eso deja de ser compatible con `q3 ≥ 0` cuando el hombro arranca por encima de unos
40°.

Vale una aclaración sobre cómo leer esos 91 mm. Si los dos puntos de la tarea están **al mismo
radio**, el traslado lo hace la base, y el recorrido radial no es un requisito de movimiento sino un
**margen de tolerancia** para apoyar el vaso a mano. 91 mm de tolerancia es holgado.

## 5. El brazo puede meterse en su propia base

Con la ventana elegida hay poses que **meten la muñeca dentro de la caja** con **los cuatro ejes
dentro de su ventana**. La más profunda es hombro 110°, codo 88° y muñeca −108° —los tres en su
límite legal—: deja la muñeca a 35 mm de la mesa y 76 mm del eje, o sea **65 mm por debajo de la tapa
de la caja**. Los topes por eje son entonces **necesarios pero no suficientes**, y no es un caso de
borde: respetando los cuatro topes, el **7,8 %** de las poses choca.

La guarda es una sola condición:

```
ningún punto del brazo con z < 100 mm puede tener r < 113 mm
```

es decir, nada por debajo de la tapa puede estar más cerca del eje que el radio de esquina de la
caja, 112,5 mm, redondeado hacia afuera para que el firmware trabaje con un entero y la guarda quede
del lado conservador. Descarta el 14 % del espacio de articulaciones y **no cuesta espacio de trabajo
útil**, porque lo que descarta está dentro de la caja. En la práctica alcanza con vigilar la muñeca,
que es el punto más bajo: el codo nunca baja de 149 mm.

Conviene no confundir dos números. Entre las poses que la guarda **sí** permite, el punto más bajo
del brazo es la muñeca a 29 mm de la mesa, pero ahí está a 114 mm de radio, rozando la esquina de la
caja por fuera. Lo que la guarda impide no es esa pose baja, sino las que entran.

## 6. Resultado

| | |
|---|---|
| Altura del hombro sobre la mesa | 190 mm (100 de caja + 90 de pedestal) |
| Altura de agarre | 70 mm |
| Ventana del hombro | **50° a 110°** |
| Ventana del codo | **0° a 120°** |
| Recorrido de la muñeca | de −108° a +40°, 148° de los 270° disponibles |
| Base | 360°, sin restricción |
| Radio útil a la altura de agarre | de 198 a 289 mm |
| Recorrido radial | 91 mm |
| Alzada sobre el agarre en r = 250 mm | 103 mm |
| Guarda contra la caja | ningún punto con `z < 100` puede tener `r < 113` |
| Poses que pasan la guarda | 86 % |

## 7. Lo que esto le dice a la tarea

[ADR-003](ADR-003-geometria-y-carga-de-diseno) justificó los eslabones de 12 cm diciendo que el
brazo «deposita a unos 20 cm sin mover la base». Con los recorridos reales **eso no se cumple
radialmente**: el recorrido radial disponible a la altura de agarre es de 91 mm, no de 200.

La tarea igual se cumple, por otro camino: **girando la base**. Dos puntos al mismo radio separados
un ángulo φ quedan a `2·r·sen(φ/2)`.

| Radio | Giro de base para separarlos 200 mm |
|---|---|
| 220 mm | 54° |
| 250 mm | 47° |
| 289 mm | 40° |

La base tiene 360°, así que sobra. El requerimiento 3.1.4 pide depositar «**sin desplazar la
base**» —sin mover el robot de lugar— y eso se cumple; lo que hay que corregir es la justificación,
que atribuye los 200 mm a un recorrido radial que el brazo no tiene.

Conviene además elegir los dos puntos **al mismo radio**: ahí el traslado es un giro puro de la
base, los otros tres ejes quedan quietos y el vaso se mantiene a altura constante sin que la muñeca
tenga que compensar nada.

## 8. Lo que le queda al firmware

| Requerimiento | Valor |
|---|---|
| Convención | `q2` desde la vertical; `q3` y `q4` desde el eslabón anterior |
| Tope del hombro | 50° a 110° |
| Tope del codo | 0° a 120° |
| Tope de la muñeca | −108° a +40° |
| Muñeca asistida | `q4 = 90° − q2 − q3` |
| Guarda contra la caja | evaluarla **antes** de aceptar el incremento que pide el joystick |
| Traslado preferente | girar la base con los otros tres ejes quietos |

La guarda es lo único nuevo respecto de lo que ya estaba especificado. Alcanza con vigilar la altura
de la muñeca en cada ciclo.

## 9. Lo que falta

1. **La cinemática inversa** está resuelta en [su propia página](Cinematica-inversa): tiene
   solución cerrada, y resultó que no hay que elegir entre codo arriba y codo abajo porque la
   ventana del codo deja una sola rama útil.
2. **Medir el cero de cada eje** al montar. Toda la cinemática está en ángulos de articulación; la
   correspondencia con el ancho de pulso sale del ensayo de barrido, todavía pendiente.
3. **Verificar la ventana del hombro contra el montaje real**: acá está elegida sobre el modelo, y
   el tope mecánico tiene que coincidir.
4. **La interferencia del brazo consigo mismo**, que este cálculo no mira: sólo verifica contra la
   caja y la mesa.
5. **Pesar la fuente y medir la caja** una vez construida, para confirmar el criterio de vuelco con
   el lastre y el radio de esquina que hace de obstáculo.
