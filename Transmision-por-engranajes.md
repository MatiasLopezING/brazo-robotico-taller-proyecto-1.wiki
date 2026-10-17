# Transmisión por engranajes

Fuente: [`Dimensionamiento_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Dimensionamiento_brazo.ipynb),
sección 6 · Decisión: [ADR-001](ADR-001-transmision-por-engranajes).

Es la pieza central del diseño. Sin ella el brazo de 32,5 cm no existe, el riel de 5 V no alcanza y
haría falta comprar otros servomotores.

## 1. El principio

El servomotor no llega al par que pide el hombro, y los cinco MG996R ya estaban comprados. La salida
es interponer un **par de engranajes rectos** entre el servomotor y la articulación.

Es el mecanismo de un cambio de bicicleta: con un plato chico y un piñón grande se pedalea más
vueltas y la rueda gira menos, pero sube la cuesta.

```
τ_junta = r · τ_servo        θ_junta = θ_servo / r        r = z_junta / z_servo
```

Con 20 dientes en el servomotor y 60 en la articulación, el servomotor gira 3 vueltas por cada
vuelta de la articulación y **la articulación recibe 3 veces el par**.

## 2. Por qué el intercambio conviene

Regalar velocidad no cuesta nada, y eso es lo que hace viable la solución. El MG996R gira a 361 °/s
en vacío a 4,9 V; con 3:1 la articulación todavía da 120 °/s. Y el límite del líquido ya obligaba a
mover el brazo lento: los tramos tardan entre 2 y 4 segundos, lo que pide unos 45 °/s.

> **El límite del líquido ya había quitado la velocidad antes de que la transmisión la cobrara.**

## 3. La base y la muñeca van al revés

El hombro y el codo van sobrados de recorrido y les falta par, así que reducen. La base y la muñeca
son al revés: les sobra par y les falta recorrido.

- La **muñeca** tiene que compensar al mismo tiempo lo que se movieron el hombro y el codo para
  mantener el recipiente derecho, o sea la suma de los dos recorridos.
- La **base** barre el espacio de trabajo: con 180° solo alcanza un semicírculo; con 360° el brazo
  toma y deposita en cualquier dirección.

En las dos, el par de engranajes se monta invertido —la rueda grande en el servomotor y la chica en
la articulación—: la articulación gira más que el servomotor a costa de una parte del par.

Con esa combinación, **tres piezas impresas distintas resuelven las cuatro transmisiones**, porque
las parejas se repiten montadas en un sentido o en el otro.

| Dientes | Diámetro primitivo | Masa calculada |
|---|---|---|
| 20 | 30 mm | 4,8 g |
| 30 | 45 mm | 10,9 g |
| 60 | 90 mm | 43,6 g |

Las masas se derivan de la geometría (`m = π·(módulo·z/2)²·ancho·ρ·infill`, con PETG a 1270 kg/m³ y
45 % de material efectivo) y no se suponen: van montadas lejos del hombro, así que pesan el doble o
el triple que un gramo de eslabón. Una estimación a ojo cambia el resultado final — la primera
versión del cuaderno suponía 35 g iguales para todas y daba un brazo 2 cm más largo del que
verifica.

## 4. Verificación

| Articulación | Dientes | Par en la junta | Par en el servo | × FS 2 | MG996R | Margen | Barrido |
|---|---|---|---|---|---|---|---|
| Base | 60:30 | 0,97 kg·cm | 1,94 | 3,88 | 9,52 | 145 % | 360° |
| **Hombro** | **20:60** | **11,96 kg·cm** | **3,99** | **7,97** | **9,52** | **19 %** | **60°** |
| Codo | 20:30 | 5,92 kg·cm | 3,95 | 7,89 | 9,52 | 21 % | 120° |
| Muñeca | 30:20 | 1,62 kg·cm | 2,42 | 4,85 | 9,52 | 96 % | 270° |
| Pinza | directa | — | 0,92 | 1,84 | 9,52 | 417 % | 62° |

**El hombro vuelve a cerrar.** El par que debe entregar su servomotor baja de 11,96 a 3,99 kg·cm;
con el factor de seguridad son 7,97 contra los 9,52 disponibles. El brazo de 32,5 cm es viable sin
cambiar de servomotor y alimentándolo con 5 V.

**El codo deja de ser crítico.** Pasa de verificar al límite a tener 21 % de margen, y con 20:30 en
vez de 20:40 conserva 120° de recorrido en lugar de 90°.

**El recorrido alcanza.** La muñeca debe cubrir los 60° del hombro más los 120° del codo, y dispone
de 270°. Ese margen es el que absorbe el riesgo del supuesto de los 180° de barrido.

Esos 180° son el peor caso. Con la ventana efectivamente adoptada
([ADR-010](ADR-010-ventanas-de-recorrido)) la muñeca recorre **148°**, de −108° a +40°: los 60° y
los 120° de esta tabla dicen *cuánto* barre cada eje, y es ADR-010 el que dice *desde dónde*.

### Los dientes

El caso dimensionante no es el brazo trabajando sino **el servomotor trabado contra un obstáculo**.
La fuerza sobre el diente depende solo de la rueda montada en el servomotor, de modo que el peor
caso son los piñones de 20. Con el criterio de flexión de Lewis, `σ = F/(b·m·Y)` con `Y ≈ 0,32`:

| Articulación | Piñón | Diámetro | Fuerza | Tensión |
|---|---|---|---|---|
| Base | 60 | 90 mm | 20,8 N | 3,6 MPa |
| **Hombro** | **20** | **30 mm** | **62,3 N** | **10,8 MPa** |
| Codo | 20 | 30 mm | 62,3 N | 10,8 MPa |
| Muñeca | 30 | 45 mm | 41,5 N | 7,2 MPa |

Contra los **15 MPa** admisibles en PETG impreso. Con módulo 1 no verifica: de ahí sale el módulo
1,5 mm con 12 mm de ancho de diente.

## 5. Lo que la transmisión le cuesta al resto del proyecto

- **Masa.** Entre 38 y 77 g por articulación, ya incluidos en el cálculo de pares. La de 77 g es la
  de la base, y no pesa para ninguna junta.
- **Juego entre dientes.** El servomotor mide su posición *antes* de la transmisión, así que **el
  juego no lo corrige nadie** y aparece como error en la articulación. Por eso los agujeros de
  montaje del servomotor van ovalados: permiten acercar los ejes hasta eliminarlo.
- **Sentido de giro invertido.** Dos ruedas engranadas giran en sentidos opuestos.

> **Requerimiento de firmware.** El firmware trabaja en **ángulos de articulación** y convierte a
> ancho de pulso recién en la capa más baja, aplicando la relación de transmisión y el cambio de
> signo. La fórmula de la muñeca, `q4 = 90° − q2 − q3`, está escrita entre ángulos de articulación,
> no de servomotor.

## 6. El supuesto que falta verificar

El reparto de recorrido depende de **cuántos grados gira el MG996R**. La hoja de datos del
fabricante indica 120°; la publicación del proveedor y el ensayo de un comprador indican 180° con
pulsos de 500 a 2500 µs. Se adopta **180°** y queda registrado como supuesto a verificar en el
primer ensayo.

> Si el barrido real fuera de 120°, el hombro quedaría con 40° útiles, que probablemente no alcancen.
> La mecánica no cambia: cambia la cantidad de dientes.
