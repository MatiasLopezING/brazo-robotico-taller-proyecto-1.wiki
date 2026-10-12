# Esquemático y pines

Fuente: [`diseño_esquemático.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/dise%C3%B1o_esquem%C3%A1tico.ipynb)
· [`esquemático_versión_final.pdf`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/esquem%C3%A1tico_versi%C3%B3n_final.pdf)
· Informe de Avance 1, sección 4.5 y Anexo A · Decisión: [ADR-007](ADR-007-pines-segun-sapi-servo).

![Circuito esquemático](img/esquematico.jpg)

## 1. Herramienta y organización del plano

Se adoptó **KiCad v10.0**, por tratarse de un entorno de código abierto y por ser el estándar en el
que están documentados los esquemáticos oficiales de la EDU-CIAA-NXP, lo que facilita la
correspondencia directa con los conectores de expansión P1 y P2.

El plano integra los tres bloques funcionales:

- **Bloque de mando:** dos joysticks analógicos KY-023 y el pulsador de la pinza.
- **Bloque de procesamiento:** los conectores P1 y P2 de la EDU-CIAA-NXP.
- **Bloque de potencia y actuación:** los cinco servomotores, la etapa de desacople y la protección.

La conexión entre bloques se hace **por etiquetas de red**, no por cables dibujados: dos puntos con
la misma etiqueta están conectados aunque no haya trazo entre ellos.

![Interfaces entre bloques](img/interfaces.png)

## 2. Interfaces eléctricas

| Señal | Origen | Destino | Tipo | Rango |
|---|---|---|---|---|
| Eje X del joystick A | Joystick A | Entrada del conversor A/D | Analógica | 0 a 3,3 V |
| Eje Y del joystick A | Joystick A | Entrada del conversor A/D | Analógica | 0 a 3,3 V |
| Eje X del joystick B | Joystick B | Entrada del conversor A/D | Analógica | 0 a 3,3 V |
| Eje Y del joystick B | Joystick B | Entrada del conversor A/D | Analógica | 0 a 3,3 V |
| Estado de la pinza | Pulsador | Entrada digital (GPIO) | Digital | 0 o 3,3 V |
| Consigna de posición | Salida PWM | Cinco servomotores | Digital, 50 Hz | Pulso de 1,0 a 2,0 ms |
| Diagnóstico | Puerto serie de la placa | Computadora de desarrollo | Serie asincrónica | Nivel de la placa |

**Restricción que gobierna el bloque de mando.** Las entradas del conversor A/D del LPC4337 admiten
como máximo 3,3 V. Los módulos de joystick suelen alimentarse con 5 V, y en ese caso entregarían
hasta 5 V en el extremo del recorrido, por encima del máximo admitido. Por eso se alimentan desde
**los 3,3 V de la placa**: el extremo del recorrido coincide con el fondo de escala del conversor y
no hace falta divisor resistivo.

## 3. Mapa de pines adoptado

### Conector P1 — entradas analógicas, alimentación lógica y salidas de modulación

| Pin | Señal en la placa | Red del plano | Función |
|---|---|---|---|
| 1 | `+3.3V` | — | alimentación de los joysticks A y B |
| 7 | `GNDA` | `GND` | retorno de masa de las entradas analógicas |
| 9 | `CH3` | `JOY_A_X` | eje X del joystick A → giro de la base |
| 11 | `CH2` | `JOY_A_Y` | eje Y del joystick A → elevación del hombro |
| 13 | `CH1` | `JOY_B_X` | eje X del joystick B → flexión del codo |
| 15 | `CH0` / `DAC` | `JOY_B_Y` | eje Y del joystick B → cuarto eje |
| 35 | `T_FIL3` (SERVO3) | `PWM_MUÑECA` | PWM de 50 Hz de la muñeca |
| 36 | `T_FIL1` (SERVO0) | `PWM_BASE` | PWM de 50 Hz de la base |
| 37 | `T_FIL2` (SERVO2) | `PWM_CODO` | PWM de 50 Hz del codo |
| 39 | `T_COL0` (SERVO1) | `PWM_HOMBRO` | PWM de 50 Hz del hombro |

El pin 15 es por defecto la salida del convertidor digital-analógico; la biblioteca sAPI permite
configurar su multiplexación interna para operar como canal de entrada `CH0`.

### Conector P2 — masa, entrada digital y salida de la pinza

| Pin | Señal en la placa | Red del plano | Función |
|---|---|---|---|
| 29 | `GND` | `GND` | masa común de potencia y lógica |
| 31 | `GPIO0` | `PINZA_BTN` | entrada digital con pull-up interno para el pulsador |
| 40 | `GPIO8` (SERVO4) | `PWM_PINZA` | PWM de 50 Hz de la pinza |

Las cuatro salidas de modulación de los ejes del brazo se asignaron a P1 **porque es donde el módulo
`sapi_servo` mapea sus salidas por defecto**, y la de la pinza al pin 40 de P2. Con ese reparto no
hace falta redefinir el mapa de pines interno del driver ni migrar las conexiones físicas en la
etapa de integración — ver [ADR-007](ADR-007-pines-segun-sapi-servo).

## 4. Correspondencia servo lógico ↔ articulación

| Servo lógico sAPI | Articulación | Salida física | Pin |
|---|---|---|---|
| `SERVO0` | Base | `T_FIL1` | P1 36 |
| `SERVO1` | Hombro | `T_COL0` | P1 39 |
| `SERVO2` | Codo | `T_FIL2` | P1 37 |
| `SERVO3` | Muñeca | `T_FIL3` | P1 35 |
| `SERVO4` | Pinza | `GPIO8` | P2 40 |

## 5. Conexionado físico de los servomotores

![Módulo KY-023](img/ky023.jpg)

Entre las tiras de pines del esquemático (`J_SERVO1` a `J_SERVO5`) y los cables de los MG996R se
adopta el estándar comercial habitual: cable plano de 3 vías con ficha Dupont hembra de paso
2,54 mm.

| Pin | Señal | Color | Observación |
|---|---|---|---|
| 1 | Masa (`GND`) | marrón o negro | retorno común a la masa del sistema |
| 2 | Alimentación (`+5V`) | rojo | a la línea protegida de 5 V de la fuente externa |
| 3 | Control (`PWM`) | naranja o amarillo | señal modulada generada por la EDU-CIAA |

## 6. Pines que todavía no cierran

Los números de pin se verificaron contra la documentación oficial de la placa
([`EDU-CIAA-NXP v1.1 Board`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/codigo/documentation/CIAA_Boards/NXP_LPC4337/EDU-CIAA-NXP) y el mapeo
de Firmata, que coinciden entre sí). Las entradas analógicas y las cinco salidas PWM ya están
correctas. **Quedan tres puntos abiertos**, todos entre el plano de KiCad y el texto del informe:

| Punto | Informe 4.5 | Plano de KiCad | En la placa |
|---|---|---|---|
| Masa analógica de P1 | pin 7 (`GNDA`) ✓ | pin **6** | pin 6 es `WAKEUP`; `GNDA` está en 7, 8, 10, 12, 14, 16, 18 |
| Masa común de P2 | pin **29** | pin **33** | pin 29 es `GPIO0` y pin 33 es `GPIO4`; `GND` está en 3, 5, 7, 11, 13, 17, 19, 25, 27, 37, 39 |
| Pulsador de la pinza | pin 31, llamado `GPIO0` | pin 31 | pin 31 es `GPIO2`; `GPIO0` es el pin 29 |

Ninguno impide avanzar, pero los tres tienen que cerrarse antes del diseño del circuito impreso,
porque de ahí sale la netlist. El seguimiento está en
[Estado y pendientes](Estado-y-pendientes) y en
[`PENDIENTES.md`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/PENDIENTES.md).
