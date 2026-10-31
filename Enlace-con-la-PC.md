# Enlace con la PC

Fuente: [`EDU-CIAA-NXP Información general.pdf`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/codigo/documentation/CIAA_Boards/NXP_LPC4337/EDU-CIAA-NXP)
y `libs/sapi/documentation/PeripheralMap_EDU-CIAA-NXP.txt` · Páginas relacionadas:
[Firmware y control](Firmware-y-control), [Control en ROS 2](Control-ROS2),
[Esquemático y pines](Esquematico-y-pines).

Hasta acá el brazo se comanda con dos joysticks y un pulsador, y toda la cinemática
—[directa](Cinematica), [inversa](Cinematica-inversa), [jacobiano](Jacobiano)— vive en la
computadora sin forma de llegar al brazo. Esta página documenta el canal que cierra esa brecha, que
la placa ya tiene y que no cuesta ni un pin.

## 1. Por qué hace falta

Tres cosas lo piden, y ninguna es nueva:

- **El enunciado.** La parte 2 pide una interfaz con el usuario, que hoy figura como pendiente en
  [firmware y control](Firmware-y-control), §7. El firmware actual no tiene ninguna.
- **La cinemática no llega al brazo.** La inversa resuelve qué ángulos corresponden a un punto, y el
  [paquete de ROS 2](Control-ROS2) ya expone el brazo como un manipulador industrial —ir a un punto,
  memorizar poses, trayectorias suaves— pero contra un modelo. Su §7 lo dice: falta el puente al
  hardware, y es **lo único** que hay que escribir para que todo eso mueva el brazo real.
- **La calibración.** El cero de cada eje y la curva de ángulo contra ancho de pulso se miden al
  montar ([Estado y pendientes](Estado-y-pendientes), §3). Hacerlo a ciegas, recompilando para cada
  prueba, es mucho más lento que mandar un valor y mirar el resultado.

## 2. El puerto

La EDU-CIAA-NXP tiene **dos conectores micro-USB** —no USB-C ni mini—, y no son intercambiables:

| Conector | Para qué | Sirve como canal con la PC |
|---|---|---|
| Micro-USB de alimentación | solo energía | no |
| Micro-USB de aplicación y depuración | programación y puerto serie, por el puente USB-serie de la placa | **sí** |

El segundo es el mismo cable con el que ya se programa la placa. En la computadora aparece como un
**puerto serie virtual**, y la biblioteca sAPI que usa el firmware lo expone con un nombre propio:

```
UART_USB   USB_DEBUG
```

De modo que abrir el canal es una línea, y los ejemplos de la propia biblioteca la escriben siempre
igual:

```c
uartConfig( UART_USB, 115200 );
```

Lo que esto significa para el resto del proyecto:

- **No consume pines.** No toca P1 ni P2, así que no cambia el [mapa de pines](Esquematico-y-pines)
  ni la netlist del circuito impreso.
- **No agrega materiales.** No hay módulo, ni conector, ni cable nuevo en la lista.
- **No cambia el consumo.** El USB no alimenta nada del brazo: la regla de
  [alimentación](Alimentacion) —los servomotores no se alimentan desde el USB, que da 0,5 A contra
  los 6,2 A de pico— sigue igual.

La placa tiene además `UART_232` en los pines 23 y 25 de P1. Queda como alternativa si alguna vez se
quisiera el enlace por RS-232, pero para hablar con una computadora el USB no pide hardware y esos
dos pines sí.

## 3. Qué habilita

Tres usos, en orden de lo que cuesta implementarlos:

1. **Telemetría.** El firmware informa su estado —ángulos actuales, estado de la máquina, si la
   guarda rechazó un incremento—. Es de una sola dirección y no toca la lógica de control.
   [Esquemático y pines](Esquematico-y-pines), §2, ya lista esta interfaz, aunque sólo como
   diagnóstico.
2. **Comandar un punto.** La PC manda un destino y el brazo va. Es lo que vuelve útil la cinemática
   inversa fuera del papel.
3. **Reproducir una secuencia.** Memorizar poses y encadenarlas es lo que el
   [paquete de ROS 2](Control-ROS2) ya hace contra el modelo; con el canal abierto, lo mismo corre
   contra el brazo.

## 4. Qué no cambia

- **El joystick sigue siendo el mando principal.** El requerimiento pide operación manual, y el
  enlace con la PC se suma, no reemplaza.
- **La guarda contra la caja queda en el firmware.** Es una condición que se evalúa en cada ciclo
  antes de aplicar un incremento ([ADR-010](ADR-010-ventanas-de-recorrido)), y vale para cualquier
  origen de la orden. Una orden que llega por el puerto serie se verifica igual que una del
  joystick, y se rechaza igual si no es alcanzable ([ADR-011](ADR-011-cinematica-inversa-cerrada)).
- **Las ventanas de recorrido tampoco.** Los topes por eje son del firmware y no dependen de quién
  comanda.

## 5. Lo que hay que decidir

El canal está; el protocolo no. Son decisiones de firmware, y corresponden a quienes lo escriben:

| Decisión | Alternativas | Quién |
|---|---|---|
| Quién manda cuando los dos mandan | la PC solo con el joystick en reposo; o un modo manual y un modo remoto excluyentes, con el pulsador para alternar | David / Lautaro |
| Qué viaja en la orden | los cuatro ángulos ya resueltos en la PC; o el punto `x, y, z, α` y la inversa corre en el microcontrolador | David / Lautaro |
| Qué pasa si el enlace se corta | el brazo frena donde está; o vuelve a la pose de reposo | David / Lautaro |
| Formato de las tramas | texto legible, más fácil de depurar con cualquier terminal; o binario, más compacto | Lautaro |

El primero es el que más conviene cerrar primero, porque de él depende que el enlace sea seguro: dos
orígenes de orden sobre los mismos cinco servomotores, sin una regla de prioridad, es la forma más
fácil de que el brazo haga algo que nadie pidió.

Para la velocidad del puerto, 115200 baudios es lo que usan los ejemplos de sAPI y sobra: una orden
de cuatro ángulos son pocas decenas de bytes contra un ciclo de control de 20 ms.

## 6. Lo que falta

1. **El ADR**, cuando estén cerradas las cuatro decisiones de §5. El canal no necesita ADR —no tiene
   alternativa real que cueste algo— pero el protocolo y la regla de prioridad sí.
2. **La implementación del lado del firmware**: leer el puerto sin bloquear el ciclo de control, y
   validar cada orden contra las ventanas y la guarda antes de aplicarla.
3. **El programa del lado de la PC.** Si se usa el [paquete de ROS 2](Control-ROS2), es el nodo
   puente que su §7 ya identifica; si no, alcanza un programa chico que mande las tramas.
