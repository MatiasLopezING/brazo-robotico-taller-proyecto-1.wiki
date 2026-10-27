# Firmware y control

Fuentes: [`Diseño_de_SW.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Dise%C3%B1o_de_SW.ipynb)
· [`Firmware_Control_bajo_nivel.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Firmware_Control_bajo_nivel.ipynb)
· Informe de Avance 1, sección 5 · Decisiones: [ADR-004](ADR-004-mando-y-muneca-asistida),
[ADR-005](ADR-005-joystick-como-velocidad).

Todo el software es firmware empotrado (*bare-metal*) sobre la EDU-CIAA-NXP, en C, sobre el proyecto
Firmware v3 con la biblioteca sAPI por encima de LPCOpen. No hay interfaz en computadora.

## 1. Estrategia de control

El control de las cinco articulaciones por parte de un humano resulta ineficiente cuando lo que se
mueve es un líquido. Se adoptó una **estrategia híbrida**:

- **Control articular voluntario.** El operador gobierna la base, el hombro y el codo directamente
  desde los joysticks.
- **Control geométrico autónomo.** El microcontrolador asume el servomotor de la muñeca: a medida
  que el hombro y el codo cambian de posición, calcula el ángulo de contra-rotación que mantiene la
  pinza perpendicular al suelo, `q4 = 90° − q2 − q3`.

![Asignación de los mandos](img/mandos.png)

> **Dos decisiones acopladas.** Que la muñeca sea automática es lo que permite comandar un brazo de
> cuatro ejes con tres entradas analógicas, y lo que hace que el recipiente no se derrame por un
> error del operador. Ver [ADR-004](ADR-004-mando-y-muneca-asistida).

## 2. Arquitectura en cuatro capas

El sistema opera con un **superbucle con retardos no bloqueantes y una máquina de estados finitos**,
aprovechando el ARM Cortex-M4 con unidad de punto flotante. El código se estructura en cuatro capas
estrictas:

| Capa | Responsabilidad |
|---|---|
| **Abstracción de hardware (HAL)** | Única capa que toca los registros del LPC4337, vía sAPI y LPCOpen. Configura el reloj del procesador, los canales del ADC de 10 bits, la generación de las cinco señales PWM a 50 Hz y la dirección de los GPIO. |
| **Controladores (drivers)** | `servos.c` guarda los límites mecánicos de cada articulación y traduce un ángulo a ancho de pulso en microsegundos. `joystick.c` adquiere el valor crudo del ADC, filtra el ruido, aplica la zona muerta y devuelve un vector de velocidad normalizado. |
| **Lógica (middleware)** | El núcleo matemático. Recibe los vectores de intención, integra las variables angulares y ejecuta la compensación trigonométrica de la muñeca. Opera solo con variables lógicas, agnóstico del hardware. |
| **Planificación y aplicación** | `main.c`: el despachador de tareas y la máquina de estados. Orquesta la ejecución con el `SysTick` y retardos no bloqueantes, sin sistema operativo en tiempo real. |

## 3. Máquina de estados

![Diagrama de estados](img/estados.png)

| Estado | Qué hace |
|---|---|
| **Reposo** | Estado por defecto al encender. Monitorea el ADC para determinar desde qué canal llegó la señal y transiciona según corresponda. |
| **Procesamiento** | Calcula la dirección de movimiento del servomotor correspondiente. Evalúa la bandera de «muñeca asistida» y, si está habilitada, calcula el ángulo de la muñeca para mantenerla normal a la base. |
| **Pinza** | Se activa al presionar el pulsador. Con la pinza cerrada se asume que sostiene una carga, de modo que **se habilita automáticamente la muñeca asistida**. |

Procesamiento y Pinza vuelven siempre de forma automática a Reposo al terminar su tarea.

## 4. Lectura de los joysticks

Cada joystick KY-023 entrega dos señales de potenciómetro. Para un ADC de 10 bits, el centro
debería dar ~512 de un fondo de escala de 1023, pero **el valor exacto se determina
experimentalmente** porque el joystick no entrega exactamente el centro.

```c
#define CENTRO_ADC      512
#define ZONA_MUERTA     30

if (valor > CENTRO_ADC - ZONA_MUERTA && valor < CENTRO_ADC + ZONA_MUERTA) {
    comando = 0;        /* el mando está en el centro o vibrando */
}
```

La **zona muerta** evita que pequeñas variaciones alrededor del centro produzcan movimiento.

### De posición absoluta a velocidad

Las lecturas se mapean a **velocidad** —incrementos angulares constantes— y no a posición absoluta.
La razón es el resorte de retorno del joystick: si el mando fijara la posición, soltarlo devolvería
el brazo de golpe a la posición central, con el recipiente cargado. Mapeando a velocidad, al soltar
el mando la velocidad se anula y **el servomotor conserva su posición**. Ver
[ADR-005](ADR-005-joystick-como-velocidad).

## 5. Generación de las señales

`sapi_servo` abstrae la generación de pulsos: `servoWrite(servoNumber, angle)` convierte el ángulo a
microsegundos y configura la comparación del temporizador. **No hace falta llamar a `servoWrite()` a
50 Hz desde el `main`**: la biblioteca mantiene la generación periódica por temporizadores. Conviene
distinguir tres escalas de tiempo:

| Escala | Valor | Quién la sostiene |
|---|---|---|
| Señal de los servomotores | 50 Hz (T ≈ 20 ms) | los temporizadores de `sapi_servo` |
| Lectura del ADC | cada 10–20 ms | el superbucle |
| Actualización del ángulo | cada 10–20 ms, con incrementos pequeños | la capa de lógica |

> **Restricción de la biblioteca.** `sapi_servo.h` indica que la implementación utiliza los
> **Timer 1, 2 y 3** para generar las señales. Mientras se use esa implementación, esos
> temporizadores no están disponibles para otras funciones que entren en conflicto.

Inicialización mínima de los cinco ejes:

```c
servoConfig(SERVO0, SERVO_ENABLE);          /* inicializa el subsistema */
servoConfig(SERVO0, SERVO_ENABLE_OUTPUT);   /* habilita cada salida */
servoConfig(SERVO1, SERVO_ENABLE_OUTPUT);
servoConfig(SERVO2, SERVO_ENABLE_OUTPUT);
servoConfig(SERVO3, SERVO_ENABLE_OUTPUT);
servoConfig(SERVO4, SERVO_ENABLE_OUTPUT);
```

## 6. Requerimientos que el cálculo le impone al firmware

Estos no salen del diseño de software sino de la mecánica y de la alimentación. Si alguno no se
cumple, el dimensionamiento del brazo deja de ser válido.

| Requerimiento | Valor | De dónde sale |
|---|---|---|
| Límite de aceleración lineal | **0,98 m/s²** en cualquier tramo | criterio del 10 % para despreciar el término dinámico ([mecánica](Mecanica-y-dimensionamiento), §3) |
| Límite de velocidad angular de la base | **1,74 rad/s** (~100 °/s) | la aceleración centrípeta que la muñeca no puede corregir |
| Arranque escalonado | **150 ms** entre ejes | baja el pico de corriente de 10,2 A a 6,25 A ([alimentación](Alimentacion), §4) |
| Tope de giro de la base | una vuelta por sentido | con 360° de barrido el cableado que sube se tensa |
| Trabajo en ángulos de articulación | la conversión a pulso se hace en la capa más baja | la transmisión invierte el sentido de giro y cambia la escala ([transmisión](Transmision-por-engranajes), §5) |
| Límites mecánicos por articulación | base 360°, hombro **50° a 110°**, codo **0° a 120°**, muñeca **−108° a +40°** | el reparto de dientes de la transmisión, ubicado en [ADR-010](ADR-010-ventanas-de-recorrido) |
| Guarda contra la caja base | ningún punto del brazo con `z < 100 mm` puede tener `r < 113 mm` | los topes por eje **no alcanzan**: con los cuatro ejes en su ventana —hombro 110°, codo 88°, muñeca −108°— la muñeca queda 65 mm por debajo de la tapa; es el 7,8 % de las poses ([cinemática](Cinematica), §5) |
| Convención de ángulos | `q2` desde la vertical; `q3` y `q4` desde el eslabón anterior | [cinemática](Cinematica), §1; es la que impone la tabla de [Denavit-Hartenberg](Denavit-Hartenberg), que mide cada ángulo desde el eslabón anterior |
| Tope de ángulo de cierre de la pinza | a calibrar con el vaso definitivo | el servomotor puede apretar 10 veces de más y abollar la pared ([pinza](Pinza), §5) |
| Pinza abierta al arrancar | posición de reposo | si arranca cerrada, el primer movimiento es contra el vaso |
| Inversa en forma cerrada, sin selección de rama | doce líneas, costo acotado, no puede no converger | la ventana del codo deja una sola rama útil ([ADR-011](ADR-011-cinematica-inversa-cerrada)); hay una implementación de referencia en [ROS 2](Control-ROS2) |
| Punto inalcanzable: rechazar la orden con el motivo | el brazo se queda donde está, que siempre es una pose válida | el borde del espacio alcanzable es irregular y saturar no tiene significado físico claro ([inversa](Cinematica-inversa), §3) |
| `α = 90°` obligatorio con el vaso tomado | si la pinza se inclina, el líquido se derrama | con la pinza vacía `α` es libre y conviene usar la que deja más margen a los topes |
| Perfil suave por tramo, con velocidad y aceleración nulas en los extremos | polinomio de quinto orden, `s = 10τ³ − 15τ⁴ + 6τ⁵` | una interpolación lineal tiene aceleración infinita en los extremos y viola el supuesto cuasi-estático del dimensionamiento |
| Tiempo mínimo por tramo: **1,1 s cada 200 mm** | `a = 5,77·Δ/T²` contra el tope de 0,98 m/s² | mantiene la aceleración de la punta dentro de lo que supone el cálculo de pares ([inversa](Cinematica-inversa), §8) |
| No interpolar rectas en el espacio con el codo cerca de 0° | el movimiento sale a tirones | ahí el brazo es singular y la punta no responde en radio ([jacobiano](Jacobiano), §3) |
| Mando por velocidad de articulación, nunca por velocidad de punta | evita invertir el jacobiano | con el codo estirado `J⁻¹` pide velocidad articular infinita ([jacobiano](Jacobiano), §4) |

## 7. Lo que falta definir

- **Qué temporizador genera el PWM.** El informe (5.1) menciona el `SCTimer`; el cuaderno de control
  de bajo nivel documenta que `sapi_servo` usa los Timer 1, 2 y 3. Si se usa esa biblioteca, solo una
  de las dos descripciones puede ser correcta.
- **Los estados.** El requerimiento 3.2.4 pide como mínimo Inicialización, Reposo y Operación manual;
  el diagrama implementado tiene Reposo, Procesamiento y Pinza. Hay que alinear uno de los dos.
- **La calibración.** El centro real de cada joystick y la curva de ángulo contra ancho de pulso de
  cada servomotor salen del primer ensayo, y todavía no hay rutina de calibración definida.
- **La interfaz con el usuario.** La parte 2 del enunciado la pide y todavía no está cubierta.
