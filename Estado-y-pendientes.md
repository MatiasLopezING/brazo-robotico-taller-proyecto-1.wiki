# Estado y pendientes

Actualizado al **17/10/2026**, sobre la rama `main` del repositorio.

## 1. Entregas

| Entrega | Vencimiento | Estado |
|---|---|---|
| Informe inicial | 10/09/2026 | entregado |
| Informe de avance 1 — diseño de alto nivel y esquemáticos | 05/10/2026 | **entregado** |
| Informe de avance 2 — diseño de bajo nivel y circuito impreso | 05/11/2026 | pendiente |
| Informe final | 11/02/2027 | pendiente |
| Presentación | 18 y 22/02/2027 | pendiente |

![Cronograma](img/cronograma.png)

## 2. Reparto de tareas

| Integrante | Área | Hecho hasta la fecha | Próximo | Horas |
|---|---|---|---|---|
| Matias Lopez | diseño mecánico | geometría, par por articulación, selección de servomotores, diseño de la pinza, cinemática directa, ventanas de recorrido, jacobiano y singularidades, modelo URDF, cinemática inversa, paquete de control en ROS 2 | modelado 3D de las piezas, calibración del cero de cada eje, ensayos de carga y consumo | 20 |
| Ariana Ariza | hardware electrónico | esquemático, dimensionamiento de fuente y desacople, etapa de potencia | rutado y fabricación del circuito impreso en el taller ATEI | 16 |
| Lautaro Lopes | firmware de bajo nivel | controladores, generación de las cinco PWM, lectura del joystick por ADC, pulsadores | modelado 3D de piezas, pruebas de periféricos, integración con los controladores PWM | 12 |
| Juan David Alvarez | lógica de control | máquina de estados, interpolación coordinada, rampas de velocidad, coordinación de la muñeca | implementación del software por capas, depuración, documentación técnica | 12 |

Los ensayos de validación se ejecutan de a pares, de modo que ningún requerimiento sea verificado
por la misma persona que lo implementó.

## 3. Ensayos pendientes sobre el prototipo

Las verificaciones hechas hasta ahora son **de cálculo**. Los ensayos sobre componentes reales
quedan para cuando se disponga de los materiales, y son los que cierran la viabilidad del diseño.

| # | Ensayo | Por qué importa |
|---|---|---|
| 1 | **Barrido real del servomotor**, con pulsos de 500 a 2500 µs y transportador | Es el más urgente: todo el reparto de dientes supone 180°. La misma medición da la curva de ángulo contra ancho de pulso que el firmware necesita para calibrar. |
| 2 | **Par de bloqueo real a 5 V**, colgando peso de un brazo de palanca conocido | El hombro usa el 84 % de lo que el criterio permite. Si da menos de 9,5 kg·cm hay que bajar la carga. |
| 3 | **Juego de la transmisión**, moviendo la articulación a mano entre topes | Es el error que el servomotor no puede corregir, porque mide su posición antes de la transmisión. |
| 4 | **Corriente en vacío, de bloqueo y con carga real** | Es el término que domina el consumo; la hoja de datos es el eslabón más débil del cálculo eléctrico. |
| 5 | **Caída de tensión en el cable** a plena carga | Realimenta el par disponible y, con él, todo el margen del hombro. |
| 6 | **Una junta completa**: un servomotor, su par de engranajes, una varilla del largo total y 145 g en la punta | Es la primera verificación integrada de la cadena mecánica. |
| 7 | **Pesar** los engranajes impresos, el recipiente definitivo y la fuente | Confirma tres estimaciones que entran directo en el cálculo. |
| 8 | **Traslado con el recipiente cargado** a la velocidad adoptada | Verifica el criterio de aceleración de extremo a extremo. |
| 9 | **Rozamiento entre la pastilla de TPU y el vaso**, inclinando hasta que desliza | Es el único número de la pinza adoptado de tabla, y del que depende toda su verificación. |
| 10 | **Deformación de la pared al cerrar la pinza**, con el vaso definitivo | Define el tope de ángulo de cierre que va al firmware. |
| 11 | **Cero de cada eje y curva ángulo–ancho de pulso**, al montar | Toda la cinemática está escrita en ángulos de articulación; sin esto no se puede comandar. |
| 12 | **Ventana de recorrido real del hombro contra el tope mecánico** | Está elegida sobre el modelo; el tope fabricado tiene que coincidir. |
| 13 | **Pesar la fuente y medir la caja terminada** | Define el espesor de la chapa de lastre y confirma el radio de esquina que hace de obstáculo. |

## 4. Modos de falla identificados

| Modo | Consecuencia | Mitigación |
|---|---|---|
| Rotura de un diente | La articulación queda sin control y el brazo cae con el recipiente | Módulo 1,5 verificado contra el servomotor trabado; tope mecánico; juego de repuesto impreso |
| Juego excesivo | El recipiente se bambolea al cambiar de sentido; es degradación, no falla súbita | Distancia entre centros regulable; revisión periódica del engrane |
| Vuelco del conjunto | El accidente que el proyecto busca evitar | La fuente dentro de la caja-base **más una chapa de acero en el piso**: con la caja reducida el criterio `m·R ≥ 1,5·τ` pide 2,33 kg y la fuente sola no alcanza ([ADR-009](ADR-009-base-reducida-con-lastre)) |
| Barrido menor al supuesto | Con 120° el hombro queda en 40° y el espacio de trabajo no alcanza | No es falla estructural: obliga a rehacer el reparto de dientes o volver a 6 V con convertidor |
| Cable de la base enroscado | Con 360° de barrido el cableado que sube se tensa y se corta | Holgura en el paso de cables y tope de software a una vuelta por sentido |
| Movimiento más rápido que el de diseño | El término dinámico deja de ser despreciable y el dimensionamiento no vale | Límites de aceleración y de velocidad angular en el firmware |
| La pinza abolla el vaso al cerrar | El vaso pierde forma, el agarre se corre y puede derramar | Tope de ángulo de cierre en el firmware y pastilla de TPU elástica ([pinza](Pinza), §5) |

## 5. Decisiones todavía abiertas

| Decisión | Alternativas | Criterio de resolución |
|---|---|---|
| Barrido real del MG996R | 120° según la hoja de datos, o 180° según el proveedor | Define el reparto de dientes, y es **la dependencia de mayor consecuencia del proyecto**: con 120° el hombro queda con 40° en vez de 60° y hay que rehacer la ventana de [ADR-010](ADR-010-ventanas-de-recorrido) y el espacio de trabajo entero. Se mide con pulsos de 500 a 2500 µs y un transportador. |
| Uso del cuarto eje analógico | sin asignar, o ajuste fino de la muñeca sobre el ángulo calculado | Depende de si el ensayo muestra un desvío residual en la vertical del recipiente. |
| Masa de la fuente | según la unidad que se consiga | Define el espesor de la chapa de lastre: 6 mm con una fuente de 1,2 kg, 2 mm con una de 2,0 kg. |
| Recipiente definitivo | según el vaso que se consiga | Debe pesar menos de 145 g con el líquido, y conviene que su diámetro exterior caiga entre 52 y 63 mm, que es la ventana cómoda de la pinza. |
| Modelos comerciales de los componentes genéricos | según disponibilidad local | El valor eléctrico está fijado; solo resta elegir el modelo disponible. |

## 6. Inconsistencias abiertas entre documentos

Detectadas al cruzar el informe, el esquemático y los cuadernos. Ninguna impide avanzar, pero todas
tienen que cerrarse antes del informe de avance 2. El seguimiento vive en
[`PENDIENTES.md`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/PENDIENTES.md).

| # | Qué | Responsable |
|---|---|---|
| 1 | **Tres pines todavía no cierran** entre el plano y la documentación de la placa: la masa analógica de P1, la masa común de P2 y el pin del pulsador. Detalle en [Esquemático y pines](Esquematico-y-pines), §6. | Ariana |
| 2 | `diseño_esquemático.ipynb` conserva texto de versiones previas: `ANALOG_GND` en el pin 2, `GPIO_GND` en el 29, `+6V` en el código de colores de los servomotores y «las salidas de la tira P2». | Ariana |
| 3 | **Qué temporizador genera el PWM**: el informe dice `SCTimer`, el cuaderno de bajo nivel dice Timer 1/2/3 de `sapi_servo`. | David / Lautaro |
| 4 | **Los estados no coinciden** con el requerimiento 3.2.4, que pide Inicialización, Reposo y Operación manual; el diagrama implementa Reposo, Procesamiento y Pinza. | David |
| 5 | **El cuarto eje analógico** aparece como «sin asignar (reserva)» en la figura de mandos y como «control de orientación de la muñeca» en la sección 4.5. | grupo |
| 6 | `Firmware_Control_bajo_nivel.ipynb` rotula `CH1` como eje X del joystick 1; según el plano, `CH1` es el eje X del joystick **B**. Es un intercambio de etiquetas en software. | Lautaro |
| 7 | El README describe un alcance más amplio que el actual —monitoreo de gases y parada de emergencia por hardware—, que hoy figura como objetivo secundario. | grupo |
| 8 | **No hay registro fotográfico** del avance, que el requerimiento 3.4 pide explícitamente. | grupo |
| 9 | **El par y la corriente de la pinza cambian** respecto del Informe de Avance 1: 0,92 kg·cm en vez de 0,72 y 0,68 A en vez de 0,64, con el total en 4,74 A y el pico en 6,25. Hay que arrastrarlo a la Tabla 4, la Tabla 6 y el requerimiento 3.1.5 del Avance 2. | Matias |
| 10 | **La sección 7 del cuaderno de dimensionamiento quedó superada** por `Pinza_brazo.ipynb`, y todavía dice 0,72 kg·cm con brazo de palanca de 30 mm. | Matias |
| 11 | **La convención de ángulos del cuaderno de dimensionamiento es contradictoria**: dice que `q2`, `q3` y `q4` se miden desde la vertical, pero la fórmula de la muñeca solo cierra con ángulos relativos. Resuelto en [cinemática](Cinematica), §1, y confirmado por la tabla de [Denavit-Hartenberg](Denavit-Hartenberg). Corregido también en [mecánica](Mecanica-y-dimensionamiento), §1; **falta corregir el cuaderno**. | Matias |
| 12 | **`Z0 = 9 cm` está mal definido** como «de la mesa al eje del hombro»: son 90 mm de pedestal **sobre la tapa de la caja**, y el hombro queda a 190 mm de la mesa. Corregido en [mecánica](Mecanica-y-dimensionamiento), §1; falta corregir el cuaderno. | Matias |
| 13 | **«La caja levanta el hombro unos 12,5 cm»** confunde el radio de la caja con su altura. La altura la fija la fuente: unos 100 mm. | Matias |
| 14 | **La justificación de los eslabones de 12 cm atribuye los 200 mm de separación a un recorrido radial** que el brazo no tiene: son 90 mm, y los 200 salen de girar la base. | Matias |
