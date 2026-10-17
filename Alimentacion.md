# Alimentación

Fuente: [`Alimentacion_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Alimentacion_brazo.ipynb)
· Informe de Avance 1, sección 4.6 · Decisiones: [ADR-002](ADR-002-riel-de-5v-sin-convertidor),
[ADR-006](ADR-006-fuente-como-lastre-de-la-base).

![Arquitectura de alimentación](img/alimentacion.png)

## 1. Qué hay que alimentar

Se usa una fuente de computadora en formato ATX y **solo su riel de +5 V**. No hay convertidor: los
servomotores y la placa se alimentan de la misma tensión.

| Rama | Consumo | Qué alimenta |
|---|---|---|
| Potencia | 4,74 A en régimen | los cinco servomotores |
| Lógica | ~0,35 A | la EDU-CIAA-NXP, los joysticks y margen para agregados |

Detalle de la rama de lógica:

| Elemento | Corriente | Origen del dato |
|---|---|---|
| EDU-CIAA-NXP | ~150 mA | consumo típico con el micro, el puente USB y los LED |
| Dos joysticks | < 1 mA | cuatro potenciómetros de 10 kΩ a 3,3 V |
| Margen para agregados | 200 mA | finales de carrera, un relé o señalización |
| **Total** | **~0,35 A** | |

Los servomotores se llevan el 93 % del consumo. Las dos ramas salen del mismo riel pero **con pares
de cables distintos desde el conector de la fuente**, unidos solo ahí: si compartieran el par, los
picos de los servomotores se verían como caídas de tensión en la alimentación de la placa, que
podría reiniciarse.

## 2. Por qué alcanza con 5 V

La hoja de datos del MG996R da el par de bloqueo en dos tensiones —9,4 kg·cm a 4,8 V y 11,0 a
6,0 V— y entre ellas crece de forma aproximadamente lineal, que es lo esperable de un motor de
continua. Cruzando eso con lo que cada servomotor debe entregar:

| Acople | Dientes | Par del servo | × FS 2 | Disponible a 5 V | Disponible a 6 V |
|---|---|---|---|---|---|
| Sin transmisión | — | 11,96 | 23,92 | 9,52 ✗ | 11,00 ✗ |
| Reducción 2:1 | 20:40 | 5,98 | 11,96 | 9,52 ✗ | 11,00 ✗ |
| Reducción 2,5:1 | 20:50 | 4,78 | 9,57 | 9,52 ✗ | 11,00 ✓ |
| **Reducción 3:1** | **20:60** | **3,99** | **7,97** | **9,52 ✓** | 11,00 ✓ |

**Con 3:1 en el hombro el riel de 5 V alcanza con 19 % de margen.** Con 2,5:1 el margen cae a menos
del 1 % y con 2:1 no verifica. Sin transmisión no alcanzaría ni con 6 V.

Descontando la caída del cable, al servomotor llegan **4,89 V** y el par disponible es de
**9,52 kg·cm**. Usar los 11 kg·cm de la hoja de datos sería contar con un par que nunca va a estar.

## 3. Cuánta corriente pide un servomotor

En un motor de continua el par es proporcional a la corriente, y el servomotor además consume algo
aunque no haga fuerza: la fricción del tren de engranajes y la electrónica de control. Entre la
corriente en vacío y la de bloqueo la relación es una recta:

```
I(τ) = I_vacío + (I_bloqueo − I_vacío) · τ / τ_disponible
```

Lo importante es lo que esto evita: **no hace falta suponer que los servomotores están bloqueados**,
porque el cálculo mecánico dice qué par entrega cada uno. A 4,89 V, `I_vacío = 0,53 A` e
`I_bloqueo = 2,04 A`.

| Servomotor | Par que entrega | % del disponible | Corriente en régimen |
|---|---|---|---|
| Base | 1,94 kg·cm | 20 % | 0,84 A |
| Hombro | 3,99 kg·cm | 42 % | 1,16 A |
| Codo | 3,95 kg·cm | 41 % | 1,16 A |
| Muñeca | 2,42 kg·cm | 25 % | 0,91 A |
| Pinza | 0,92 kg·cm | 10 % | 0,68 A |
| **Suma** | | | **4,74 A** (23,7 W) |

Dos observaciones:

- **La corriente en vacío domina.** Aun sin hacer fuerza, los cinco servomotores en movimiento
  consumen 2,65 A, el 56 % del total. La transmisión bajó el par pero no toca este término, así que
  el ahorro de corriente es menor de lo esperable.
- **La base y la muñeca consumen más de lo que su articulación pide**, porque ahí los engranajes
  multiplican el recorrido en vez del par. Es el precio de los 360° de la base y los 270° de la
  muñeca.

Los cinco bloqueados a la vez darían 10,2 A, que no corresponde a ninguna situación de trabajo pero
aparece por un instante en el arranque.

## 4. El arranque escalonado

Al arrancar desde el reposo, un servomotor consume durante unos 150 ms una corriente cercana a la de
bloqueo. Si los cinco arrancan a la vez, los picos se suman.

Con una fuente de PC el pico **no es un problema de capacidad**: el riel de +5 V de cualquier ATX
entrega 20 A o más. El problema es la caída en el cable, porque el par crece con la tensión y el
brazo perdería fuerza justo cuando más la necesita.

| Condición | Corriente | Caída | V en el servo | Par disponible |
|---|---|---|---|---|
| Régimen | 4,74 A | 0,11 V | 4,89 V | 9,52 kg·cm |
| Arranque escalonado | 6,25 A | 0,15 V | 4,85 V | 9,47 kg·cm |
| Los cinco juntos | 10,19 A | 0,24 V | 4,76 V | 9,35 kg·cm |

**Ni en el peor caso el pico compromete el brazo**: con los cinco arrancando juntos el par disponible
baja a 9,35 kg·cm, todavía por encima de los 7,97 que el hombro necesita con el factor de seguridad.
Conviene decirlo explícitamente, porque con una fuente dedicada no sería así: la holgura viene de la
fuente de PC.

Aun así **el firmware escalona el arranque 150 ms entre ejes**, por dos razones que no cuestan nada:
baja el pico un 39 %, lo que reduce el esfuerzo sobre el fusible y los conectores, y deja margen por
si el servomotor real resulta más flojo que la hoja de datos. Contra los 2 segundos del tramo más
corto, el retardo es imperceptible.

## 5. El cable

Un cable fino no impide que el brazo funcione: hace que al servomotor le llegue menos tensión, y
como el par crece con la tensión, **un cable fino le quita par al brazo**. El criterio adoptado es
que la caída no supere el **3 % de la tensión**, el valor habitual en instalaciones de baja tensión,
con `R = ρ·L/S` y 2 m de conductor de ida y vuelta.

| Sección | R | Caída | |
|---|---|---|---|
| 0,50 mm² | 0,070 Ω | 0,33 V (6,6 %) | excede |
| 0,75 mm² | 0,047 Ω | 0,22 V (4,4 %) | excede |
| 1,00 mm² | 0,035 Ω | 0,16 V (3,3 %) | excede |
| **1,50 mm²** | **0,023 Ω** | **0,11 V (2,2 %)** | **OK** |
| 2,50 mm² | 0,014 Ω | 0,07 V (1,3 %) | OK |

Se adopta **1,5 mm² (AWG 16)**: es el primer valor comercial que cumple. Con el cable de 0,5 mm² que
traen los propios servomotores la caída sería del 6,6 %, más del doble del criterio.

> Una regla de armado que vale más que la sección: **conectar los servomotores en estrella desde el
> capacitor, no en cadena**. Colgados uno del otro, el último de la fila ve la caída de todos los que
> lo preceden.

## 6. El capacitor del bus

El control interno del servomotor conmuta el motor a varios kHz. Esos transitorios duran decenas de
microsegundos y la fuente, a dos metros de cable, no llega a responderlos. Con `C = I·Δt/ΔV`, para
3 A durante 100 µs con 0,2 V de hundimiento admisible hacen falta 1500 µF, y se adopta el valor
comercial de **2200 µF / 16 V**.

Se monta **lo más cerca posible de los servomotores**, no junto a la fuente: su función es cubrir lo
que el cable no deja pasar rápido.

> **Lo que el capacitor no hace.** No reemplaza al arranque escalonado. El pico de arranque dura
> 150 ms, mil quinientas veces más que un transitorio de conmutación; sostenerlo exigiría cientos de
> miles de microfaradios. Son dos herramientas para dos escalas de tiempo.

## 7. La fuente

| Ítem | Valor adoptado |
|---|---|
| Fuente | ATX de computadora, riel de +5 V (Noga ATX-500 P4) |
| Corriente en régimen | 4,74 A |
| Pico de arranque | 6,25 A, con el escalonado del firmware |
| Capacitor de bus | 2200 µF |
| Cable de potencia | 1,5 mm² (AWG 16) |
| Fusible | 8 A retardado |
| Rama de lógica | 5 V / 0,35 A, del mismo riel con cables propios |

Cualquier ATX en desuso sirve: el riel de +5 V de las más modestas entrega 20 A, cuatro veces lo que
pide el brazo. No se elige por potencia sino por que funcione.

**Cómo se enciende.** No arranca al enchufarla, espera la orden de la placa madre. Hay que puentear
**PS_ON a masa** —el cable verde del conector de 24 pines, a cualquier negro—, conviene que sea a
través de un interruptor, que pasa a ser el encendido del brazo. Si no arranca sola, las fuentes
viejas necesitan una **carga mínima**: una resistencia de 10 Ω y 10 W en el riel de +5 V alcanza.

**El riesgo que agrega.** Una fuente dedicada de 5 A, ante un error de cableado, entrega 5 A y se
protege sola. Una ATX entrega más de 20 A y va a alimentar el error hasta que algo se queme. Con
ATX, **el fusible deja de ser una buena práctica y pasa a ser obligatorio**, y tiene que estar lo
más cerca posible de la fuente.

## 8. Protecciones y reglas de cableado

Ninguna sale de un cálculo, pero todas evitan un modo de falla concreto.

| Medida | Qué previene |
|---|---|
| Fusible de 8 A retardado junto a la fuente | Un cortocircuito en el cableado de los servomotores. Retardado para que no corte con el pico de 6,2 A, y por debajo de lo que tolera el cable de 1,5 mm². |
| Tierra común entre las dos ramas | El PWM se mide contra GND. Si las masas no están unidas, los servomotores no responden o tiemblan. Es el error de cableado más frecuente. Con la ATX queda resuelto por construcción, porque su masa ya está unida al chasis y a la tierra del enchufe. |
| Pares de cables separados para potencia y lógica | Los picos de los servomotores se verían como caídas en la alimentación de la placa. |
| No alimentar los servomotores desde el USB de la EDU-CIAA | El USB entrega 0,5 A y los servomotores piden hasta 6,2 A. |
| Conector polarizado en la entrada del bus | Invertir la polaridad quema los cinco servomotores de una vez. |
| Interruptor que abra solo la rama de potencia | Permite frenar el brazo dejando la lógica viva. |

## 9. Qué hay que medir

Este diseño se apoya en **tres números de la hoja de datos** —par de bloqueo, corriente en vacío y
corriente de bloqueo— que los clones del MG996R no siempre respetan. Son el eslabón más débil.

1. **Par de bloqueo real a 5 V.** La medición más importante: el hombro usa el 84 % de lo que el
   criterio permite.
2. **Corriente en marcha sin carga.** Es el término que domina el consumo total.
3. **Corriente de bloqueo**, trabando el eje un instante breve.
4. **Corriente con la carga real**, para comparar contra la tabla de la sección 3.
5. **Caída en el cable**, en bornes del servomotor más lejano y en la pose de mayor esfuerzo.

Si los valores difieren, basta reemplazar las constantes del cuaderno y volver a ejecutarlo: todo lo
demás se recalcula solo.
