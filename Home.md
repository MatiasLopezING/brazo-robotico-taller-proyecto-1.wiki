# Brazo robótico teleoperado de cinco servomotores

Proyecto de **Taller de Proyecto I (E0306)** — Facultad de Ingeniería, UNLP, Departamento de
Electrotecnia. Grupo N.º 3, 2.º cuatrimestre 2026. Docente a cargo: Malena Crespi.

| Integrante | Legajo | Área principal |
|---|---|---|
| Matias Lopez | 02670/0 | dimensionamiento mecánico, transmisión, alimentación, pinza y cinemática |
| Juan David Alvarez | 03100/2 | arquitectura de firmware y máquina de estados |
| Ariana Magali Ariza | 02879/6 | circuito esquemático e interfaces eléctricas |
| Lautaro Nahuel Lopes | 02978/9 | control de bajo nivel, ADC y PWM |

## Qué es

Un brazo de cuatro grados de libertad más pinza, accionado por cinco servomotores MG996R y
gobernado por una placa EDU-CIAA-NXP. El operador lo comanda con dos joysticks analógicos y un
pulsador, sin acercar las manos al objeto.

El caso de uso adoptado es **trasladar un vaso con líquido**, que simula un residuo químico. Esa
elección impone las dos condiciones que estructuran todo el diseño: el recipiente tiene que
mantenerse vertical durante el recorrido, y el movimiento tiene que ser suave para que no se
derrame. Lo que parece un simple traslado se vuelve así un problema de control de trayectoria.

![Diagrama de bloques](img/bloques.png)

## El número que define el proyecto

El brazo mide 32,5 cm de alcance y tiene que sostener 145 g en la punta. Eso exige **11,96 kg·cm**
en el hombro, y el MG996R entrega **9,5 kg·cm** a la tensión de trabajo. Con acople directo el
brazo es inviable, y los cinco servomotores ya estaban comprados.

La salida fue interponer un **par de engranajes impresos** entre cada servomotor y su
articulación. El hombro reduce 3:1, con lo que su servomotor pasa a entregar 3,99 kg·cm y el
diseño cierra con 19 % de margen sobre un factor de seguridad de 2. Esa decisión arrastra todo lo
demás: permitió además alimentar con el riel de +5 V de una fuente de computadora sin ningún
convertidor. Está documentada en [ADR-001](ADR-001-transmision-por-engranajes) y
[ADR-002](ADR-002-riel-de-5v-sin-convertidor).

## Cifras del diseño

| | |
|---|---|
| Grados de libertad | 4 + pinza |
| Alcance horizontal | 32,5 cm (eslabones de 12 cm, muñeca de 8,5 cm) |
| Carga de diseño / máxima admisible | 145 g / 205 g |
| Servomotor | MG996R, 9,52 kg·cm a 4,89 V |
| Transmisión | engranajes rectos PETG, módulo 1,5 mm; 3 piezas distintas (20, 30 y 60 dientes) |
| Articulación crítica | hombro: 7,97 kg·cm con FS 2, de 9,52 disponibles → 19 % de margen |
| Alimentación | riel de +5 V de una fuente ATX, sin convertidor |
| Corriente | 4,74 A en régimen; 6,25 A de pico con arranque escalonado |
| Protección | fusible de 8 A retardado, capacitor de bus de 2200 µF, cable de 1,5 mm² |
| Control | 3 ejes analógicos directos; la muñeca la calcula el firmware |
| Pinza | dedos pivotantes con mordaza en V de 120°; toma de 50 a 65 mm |
| Base | caja de 164 × 154 × 100 mm con la fuente y 6 mm de chapa de acero |
| Espacio de trabajo | el vaso se toma de la mesa; radio útil de 198 a 288 mm, 102 mm de alzada |

## Por dónde seguir

- **[Mecánica y dimensionamiento](Mecanica-y-dimensionamiento)** — geometría, el método del peor
  caso, el par de cada articulación y por qué el brazo mide lo que mide.
- **[Transmisión por engranajes](Transmision-por-engranajes)** — la pieza central del diseño: qué
  resuelve, qué cuesta y cómo verifican los dientes.
- **[Alimentación](Alimentacion)** — consumo real, arranque escalonado, cable, capacitor y fusible.
- **[Esquemático y pines](Esquematico-y-pines)** — el plano, el mapa de pines y el conexionado.
- **[La pinza](Pinza)** — forma de la mordaza, geometría y por qué copiar el vaso no conviene.
- **[Cinemática directa](Cinematica)** — dónde queda el vaso para cada juego de ángulos, qué
  alcanza el brazo con los recorridos que dejó la transmisión, y por qué la base se achicó.
- **[Cinemática por Denavit-Hartenberg](Denavit-Hartenberg)** — la misma cadena con el método
  sistemático: los cuatro parámetros, la tabla del brazo y qué verifica.
- **[Cinemática inversa](Cinematica-inversa)** — dado un punto, qué ángulos: la solución cerrada,
  por qué no hay que elegir rama y qué limita el espacio alcanzable.
- **[Jacobiano y singularidades](Jacobiano)** — cómo se mueve la punta cuando se mueven las
  articulaciones, dónde el brazo pierde autoridad y la verificación con el toolbox de Corke.
- **[Modelo URDF y ROS 2](Modelo-URDF)** — el brazo en el formato que lee la industria, para verlo
  y moverlo en RViz 2, y por qué ROS no va dentro del robot.
- **[Control en ROS 2](Control-ROS2)** — el brazo expuesto como un manipulador industrial: ir a un
  punto, memorizar poses y la demostración automatizada.
- **[Firmware y control](Firmware-y-control)** — las cuatro capas, la máquina de estados y los
  requerimientos que el cálculo mecánico le impone al software.
- **[Enlace con la PC](Enlace-con-la-PC)** — el puerto por el que la computadora le habla al
  brazo: cuál es, qué habilita y qué queda por decidir.
- **[Materiales](Materiales)** — la lista de materiales y de dónde sale cada valor.
- **[Estado y pendientes](Estado-y-pendientes)** — entregas, ensayos por hacer e inconsistencias
  abiertas entre documentos.
- **[Registro de decisiones](Registro-de-decisiones)** — los once ADR del proyecto.

## Fuentes

Toda la wiki se apoya en material del repositorio. Cuando una página da un número, enlaza al
cuaderno o al informe de donde sale.

| Documento | Qué contiene |
|---|---|
| [`Dimensionamiento_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Dimensionamiento_brazo.ipynb) | geometría, pares, transmisión, pinza, vuelco |
| [`Alimentacion_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Alimentacion_brazo.ipynb) | consumo, fuente, cable, capacitor, fusible |
| [`Pinza_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Pinza_brazo.ipynb) | forma de mordaza, geometría y verificación de la pinza |
| [`Cinematica_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Cinematica_brazo.ipynb) | cinemática directa, base reducida y espacio de trabajo |
| [`Cinematica_inversa_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Cinematica_inversa_brazo.ipynb) | cinemática inversa cerrada, espacio alcanzable y redundancia |
| [`Jacobiano_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Jacobiano_brazo.ipynb) | jacobiano, singularidades y verificación con el toolbox de Corke |
| [`ros2_ws/src/brazo_description/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_description) | modelo URDF, lanzador de RViz 2 y verificación del modelo |
| [`ros2_ws/src/brazo_control/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_control) | control: trayectorias suaves, ir a un punto, memorizar poses y la demo |
| [`ros2_ws/src/brazo_interfaces/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_interfaces) | las acciones y servicios propios del brazo |
| [`brazo_parametros.py`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/brazo_parametros.py) | las cotas adoptadas: la única fuente de la que salen el URDF y el resto |
| [`verifica_parametros.py`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/verifica_parametros.py) | comprueba que ninguna copia de esas cotas haya quedado atrasada |
| [`diseño_esquemático.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/dise%C3%B1o_esquem%C3%A1tico.ipynb) | criterio del esquemático y asignación de pines |
| [`Firmware_Control_bajo_nivel.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Firmware_Control_bajo_nivel.ipynb) | ADC, zona muerta, `sapi_servo`, tiempos |
| [`Diseño_de_SW.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Dise%C3%B1o_de_SW.ipynb) | arquitectura en capas del firmware |
| [`Informe de Avance 1`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Informe_de_avance/Grupo3-InfAvance1-BrazoRob%C3%B3tico.pdf) | documento entregado el 05/10/2026 |
| [`PENDIENTES.md`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/PENDIENTES.md) | correcciones detectadas y su estado |
