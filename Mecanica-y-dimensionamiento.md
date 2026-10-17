# Mecánica y dimensionamiento

Fuente: [`Dimensionamiento_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Dimensionamiento_brazo.ipynb)
· Informe de Avance 1, secciones 4.7 y Anexo C.

## 1. Geometría

![Geometría del brazo](img/geometria.png)

Cada longitud se mide **de un eje de giro al siguiente**, no de punta a punta de la pieza.

| Símbolo | Desde | Hasta | Valor |
|---|---|---|---|
| `Z0` | la tapa de la caja base | el eje del hombro | 9 cm |
| `L1` | el eje del hombro | el eje del codo | 12 cm |
| `L2` | el eje del codo | el eje de la muñeca | 12 cm |
| `L3` | el eje de la muñeca | la punta de los dedos | 8,5 cm |

El alcance es `L1 + L2 + L3 = 32,5 cm`, medido desde el eje de giro de la base hasta la punta de
los dedos con el brazo estirado en horizontal. `Z0` no entra en el alcance porque es una altura:
levanta el brazo para que la pinza pueda bajar a tomar el recipiente sin chocar.

> **`Z0` se mide desde la tapa de la caja, no desde la mesa.** El cuaderno de dimensionamiento lo
> rotula «de la mesa al eje del hombro», y es una errata: la caja base va debajo y mide 100 mm de
> alto, así que el eje del hombro queda a **190 mm de la mesa**. Ver
> [cinemática](Cinematica#3-la-caja-de-altura-y-de-obstáculo).

Las cinco articulaciones, con el nombre que usa el código:

| # | Nombre | Variable | Qué hace |
|---|---|---|---|
| 1 | Base | `q1` | gira el brazo entero sobre un eje vertical |
| 2 | Hombro | `q2` | levanta y baja todo el brazo |
| 3 | Codo | `q3` | pliega el antebrazo contra el brazo |
| 4 | Muñeca | `q4` | orienta la pinza para que el recipiente quede derecho |
| 5 | Pinza | `q5` | abre y cierra los dedos |

`q2` se mide **desde la vertical**: 0° es el brazo parado hacia arriba y 90° es horizontal. `q3` y
`q4` se miden **desde el eslabón anterior**, de modo que los ángulos absolutos respecto de la
vertical —los que entran en el par gravitatorio, donde quedan como un seno limpio— son las sumas
parciales `q2`, `q2+q3` y `q2+q3+q4`.

> El cuaderno de dimensionamiento dice que los tres se miden desde la vertical, y es otra errata:
> no cierra con su propia fórmula de la muñeca. La convención relativa es además la que impone la
> tabla de [Denavit-Hartenberg](Denavit-Hartenberg#los-dos-cambios-de-variable). Ver
> [cinemática](Cinematica#1-convención-de-ángulos).

## 2. La carga

| Dimensión del recipiente | Valor | Para qué se usa |
|---|---|---|
| Diámetro interior | 55 mm | define el radio `R = 27,5 mm` |
| Altura del vaso | 90 mm | |
| Nivel de agua | 44 mm | define el volumen y, por lo tanto, la masa |
| Borde libre | 46 mm | lo que queda entre el agua y el borde; acota la aceleración |

El agua ocupa un cilindro de 105 cm³, que a 1 g/cm³ son 105 g; con unos 40 g del vaso vacío dan
**145 g**. Es un límite y no un valor nominal: al definir el recipiente definitivo se lo pesa y se
verifica que no lo supere.

## 3. El método: estática en el peor caso

El momento que produce un peso respecto de un eje es `τ = m·g·d`, con `d` la distancia
**horizontal** del peso al eje. Esa distancia es máxima con el brazo **totalmente estirado en
horizontal**: todos los pesos a la vez, a su distancia máxima. No existe una pose peor, y no hace
falta calcular nada para saberlo. Con eso el problema pasa de barrer todo el espacio de trabajo a
resolver una sola cuenta.

En esa pose el par es una suma de «peso × distancia», con dos simplificaciones que no son
aproximaciones:

- una barra homogénea de masa `m` y largo `L` produce el mismo momento que esa masa concentrada
  en `L/2`, lo que es exacto para sección constante;
- cada servomotor montado en una articulación cuenta con toda su masa a la distancia de esa
  articulación.

### Qué se desprecia, y por qué se puede

El par de un brazo robótico tiene cuatro términos: inercia, Coriolis, gravedad y fricción. **El
cálculo resuelve solamente el gravitatorio.** Los otros tres dependen de la velocidad y de la
aceleración, y quedan acotados por el límite que impone el líquido.

La superficie de un líquido se pone perpendicular a la fuerza total que siente, de modo que al
acelerar se inclina un ángulo `tan θ = a/g`. De ahí salen dos límites:

| Límite | Condición | Resultado |
|---|---|---|
| Que no se derrame | `a ≤ g·h_libre/R` | 16,41 m/s² (59,1° de inclinación) |
| Que siga valiendo el cálculo estático | `a ≤ 0,10·g` | **0,98 m/s²** (5,7°) |

**Manda el segundo, por un factor de 17.** El vaso aguantaría inclinarse 59°, pero el brazo se
frena diecisiete veces antes de eso para que el término dinámico se mantenga por debajo del 10 %
del gravitatorio, que es el criterio habitual para despreciar un término.

De ahí sale el tiempo mínimo de cada tramo. Como el brazo arranca y termina quieto, lo más rápido
sin pasarse de `a_max` es acelerar la primera mitad y frenar la segunda: `T_min = 2·√(d/a_max)`.

| Distancia | T mínimo | Tiempo adoptado | Aceleración resultante |
|---|---|---|---|
| 11,0 cm | 0,67 s | 2,0 s | 0,110 m/s² (1,12 % de g) |
| 32,5 cm | 1,15 s | 4,0 s | 0,081 m/s² (0,83 % de g) |

> **Condición de validez.** Todo el dimensionamiento supone que ningún tramo acelera más de
> 0,98 m/s². Es un requerimiento del firmware: si algún tramo se ejecuta más rápido, el término
> dinámico deja de ser despreciable y hay que rehacer el cálculo.

## 4. El par en cada articulación

Con el brazo estirado en horizontal, cada articulación carga solamente lo que queda **hacia afuera**
de ella. Un detalle que resulta clave: el servomotor que mueve una articulación está montado *en*
esa articulación, o sea a distancia cero de su propio eje. **Un servomotor no se pesa a sí mismo**,
pero sí pesa para todas las articulaciones que quedan hacia adentro. Lo mismo vale para los
engranajes, y es la razón por la que la rueda de 60 dientes va en el hombro: ahí sus 44 g no cuestan
nada.

Descomposición del par en el hombro, que es el caso dimensionante:

| Término | Masa | Distancia | Momento | % |
|---|---|---|---|---|
| Eslabón 1 (brazo) | 42 g | 6,0 cm | 0,25 kg·cm | 2,1 % |
| Codo: servo + transmisión | 103 g | 12,0 cm | 1,23 kg·cm | 10,3 % |
| Eslabón 2 (antebrazo) | 42 g | 18,0 cm | 0,76 kg·cm | 6,3 % |
| Muñeca: servo + transmisión | 103 g | 24,0 cm | 2,47 kg·cm | 20,6 % |
| Pinza completa | 90 g | 28,2 cm | 2,54 kg·cm | 21,3 % |
| **Recipiente** | 145 g | 32,5 cm | **4,71 kg·cm** | **39,4 %** |
| **Total en el hombro** | | | **11,96 kg·cm** | |

El recipiente se lleva el 39 % del esfuerzo y la muñeca con su transmisión y la pinza otro 42 %.
Los eslabones aportan apenas el 8 %, así que **cambiarlos por un material más liviano no resuelve
nada**, y esa línea queda descartada.

Con el factor de seguridad de 2, el hombro pide 23,9 kg·cm y el codo 11,8, contra los 9,5 que el
MG996R entrega a la tensión de trabajo. **El brazo de 32,5 cm es inviable si cada servomotor ataca
su articulación directamente**, y ahí entra la [transmisión](Transmision-por-engranajes).

### La base es el único par que no es gravitatorio

La base gira sobre un eje vertical, de modo que la gravedad no produce ningún momento sobre ella.
Lo que tiene que vencer es la **inercia**. Para una barra que va de `a` a `b` el momento de inercia
es `J = m(a² + ab + b²)/3`, y la aceleración angular sale del mismo límite del líquido aplicado en
el punto más lejano: `α = a_max/R`.

El total da `J = 3,15·10⁻² kg·m²` y `α = 3,02 rad/s²`, o sea **0,97 kg·cm**: dos órdenes de
magnitud por debajo del hombro. Esa holgura es la que después se gasta en recorrido.

> **Segundo límite de firmware.** Girando, el recipiente siente además una aceleración centrípeta
> `ω²R` dirigida hacia el eje, y la muñeca **no puede corregirla** porque está fuera de su plano de
> giro. El mismo criterio la acota: `ω ≤ √(a_max/R) = 1,74 rad/s`, unos 100 °/s.

## 5. La pinza

Es el único servomotor que no se dimensiona por par gravitatorio sino por **fuerza de agarre**. El
recipiente se sostiene por rozamiento en las cuatro líneas de contacto de las dos mordazas en V, de
modo que `4·μ·N ≥ m·g`.

Con `μ = 0,30` —valor conservador para plástico liso sobre plástico liso— y el brazo de palanca de
22 mm que sale de la geometría, el par en el servomotor es de **0,92 kg·cm**, o 1,84 con el factor
de seguridad: un 417 % de margen. Va con transmisión directa.

La consecuencia práctica resultó la opuesta a la esperada: **el riesgo no es que se caiga el vaso
sino que la pinza lo abolle**, y el límite lo tiene que poner el firmware.

El diseño completo —por qué una V y no una mordaza que copie el vaso, la geometría y las cuatro
restricciones que la fijan— está en [La pinza](Pinza) y en
[ADR-008](ADR-008-pinza-con-mordaza-en-v).

## 6. Por qué 12 cm

Con el servomotor y la transmisión fijados, el alcance y la carga dejan de ser independientes: son
las dos caras del mismo límite.

| `L1 = L2` | Alcance | Carga máxima | Quién limita |
|---|---|---|---|
| 8 cm | 24,5 cm | 309 g | codo |
| 10 cm | 28,5 cm | 252 g | codo |
| **12 cm** | **32,5 cm** | **205 g** | codo |
| 14 cm | 36,5 cm | 156 g | hombro |
| 16 cm | 40,5 cm | 106 g | hombro |

**Quién limita cambia con el tamaño.** De 14 cm en adelante manda el hombro, que carga todo el
brazo; por debajo manda el codo, porque su par crece más rápido con la carga —la soporta a 20,5 cm
de su eje contra 32,5 del hombro, pero su transmisión solo multiplica 1,5 veces contra 3— y a 12 cm
los dos quedan prácticamente empatados. El razonamiento completo está en
[ADR-003](ADR-003-geometria-y-carga-de-diseno).

## 7. El vuelco

El par del hombro **también existe como momento de vuelco sobre la mesa**. La transmisión no
interviene: multiplica el par entre el servomotor y la articulación, pero el momento que el brazo
ejerce sobre la mesa depende de los pesos y sus distancias, no de cómo se los sostenga. El criterio
es `m_base · R_base ≥ FS · τ_hombro`, con FS 1,5.

| Radio de la base | Masa mínima |
|---|---|
| 7,0 cm | 2,56 kg |
| **7,7 cm** | **2,33 kg** |
| 10,0 cm | 1,79 kg |
| 12,5 cm | 1,44 kg |

El lastre **ya está comprado**: la fuente de computadora va dentro de una caja impresa que hace de
base ([ADR-006](ADR-006-fuente-como-lastre-de-la-base)).

La primera versión resolvía el criterio **subiendo el radio**, con una caja de 25 × 25 cm. Eso
quedó descartado al calcular la cinemática: con el vaso apoyado en la mesa, **la caja es un
obstáculo**, y una de 25 cm tapa casi todo el espacio de trabajo útil. La caja se redujo a lo justo
para alojar la fuente —164 × 154 × 100 mm— y la masa que falta se agrega con una chapa de acero
atornillada al piso, cuyo espesor depende de lo que pese la fuente que se consiga. Ver
[ADR-009](ADR-009-base-reducida-con-lastre).

## 8. Requerimientos de montaje que salen del cálculo

1. **Agujeros de montaje del servomotor ovalados**, para regular la distancia entre centros y
   eliminar el juego entre dientes.
2. **El engranaje chico se atornilla al cabezal metálico** que trae el servomotor; un estriado
   impreso en plástico se barre.
3. **Cada articulación sobre su propio eje con rodamientos.** El brazo no cuelga del eje del
   servomotor: el servomotor solo transmite giro.
4. **Engranajes impresos acostados**, con los dientes en el plano de la cama.
5. **Paso de cables por la base.** Con 360° de barrido los cables que suben se dejan holgados, con
   un tope de software que evite dar más de una vuelta en el mismo sentido.

## 9. Sobre el factor de seguridad de 2

No es un número de costumbre: cubre cuatro incertidumbres que no pueden cuantificarse con los datos
disponibles.

1. El par publicado es de **rotor bloqueado**, no continuo.
2. Está medido a la **tensión máxima** del servomotor.
3. Los engranajes tienen **dispersión de fabricación**, juego y fricción, y se desgastan.
4. Las masas son **estimaciones**, y el par sale de una hoja de datos que los clones del MG996R no
   siempre respetan.
