# Modelo URDF y ROS 2

Fuente: [`ros2_ws/src/brazo_description/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_description)
· Páginas relacionadas: [Cinemática directa](Cinematica),
[Cinemática por Denavit-Hartenberg](Denavit-Hartenberg), [Jacobiano](Jacobiano).

**URDF** es el formato con el que la industria describe un robot, y lo leen ROS 2, MoveIt, Gazebo,
MATLAB (`importrobot`), PyBullet, Isaac y RoboDK. Tener el brazo en URDF convierte la tabla de
Denavit-Hartenberg en algo que **otras herramientas pueden usar**, y permite verlo y moverlo en
RViz 2 antes de que exista el prototipo.

![El brazo del URDF en tres poses de la tarea](img/urdf.png)

## 1. Qué describe el modelo

Cuatro articulaciones de giro más la pinza, con los ángulos **en la misma convención que los
cuadernos**, de modo que el valor de cada junta es directamente el ángulo documentado:

| Junta | Eje | Qué mide | Ventana ([ADR-010](ADR-010-ventanas-de-recorrido)) | Par en la junta |
|---|---|---|---|---|
| `base` | z | giro del brazo entero | −180° a 180° | 0,467 N·m |
| `hombro` | y | desde la vertical | 50° a 110° | 2,80 N·m |
| `codo` | y | desde el eslabón anterior | 0° a 120° | 1,40 N·m |
| `muneca` | y | desde el eslabón anterior | −108° a 40° | 0,62 N·m |
| `dedo_izq` / `dedo_der` | y | cierre de cada mordaza, con `mimic` | 0° a 62° | 0,47 N·m |

Los pares no son nuevos: son los 9,52 kg·cm del MG996R multiplicados por la relación de la
[transmisión](Transmision-por-engranajes), y las velocidades son los 0,17 s/60° de la hoja de datos
divididos por esa misma relación, con el tope de firmware de 1,74 rad/s en la base.

El enlace `punta` es el punto que calculan los cuadernos, entre las dos mordazas; `base_link` está
en la mesa, con z hacia arriba.

> **El URDF no inventa cotas.** Lo genera `genera_urdf.py` a partir de
> [`brazo_parametros.py`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/brazo_parametros.py),
> que es la única fuente de cotas del proyecto: no hay dos versiones del brazo.

### Una sola fuente de verdad

Las mismas cotas aparecen en varios archivos por razones legítimas —los cuadernos las derivan y las
explican, el URDF las necesita en su formato, el nodo de ROS 2 corre instalado y sin acceso al
repositorio, y la página de matrices es un archivo solo que funciona sin conexión—, y eso es una
fuente de error silencioso: si mañana [ADR-010](ADR-010-ventanas-de-recorrido) cambia una ventana,
una copia puede quedar atrasada sin que nadie se entere.

El proyecto lo resuelve en dos pasos: lo que se puede **generar** se genera —el URDF sale de los
parámetros—, y lo que no, se **comprueba**. `verifica_parametros.py` revisa 65 valores repartidos
entre el URDF, el nodo, la página y los dos cuadernos, y dice exactamente cuál quedó desincronizado.

**No lleva bloques `<inertial>`**, a propósito: las piezas todavía no están modeladas en 3D, así que
no hay masas ni tensores de inercia medidos y no se inventan. El modelo sirve para visualizar,
verificar cinemática y planificar; para simular dinámica en Gazebo hay que agregarlos.

## 2. Verificación

El URDF es una tercera escritura del mismo brazo —después de la fórmula geométrica y de la tabla
DH—, así que lo que importa es que las tres digan lo mismo. `verifica_urdf.py` recorre la cadena con
un lector propio, de `xml` y `numpy`, sin ROS, y cruza contra las otras dos implementaciones:

| Comparación | Discrepancia máxima |
|---|---|
| Lector propio contra la fórmula del firmware, 5 000 poses | 1,5 · 10⁻¹⁶ m |
| `yourdfpy` contra la fórmula del firmware, 1 000 poses | 1,1 · 10⁻¹⁶ m |
| URDF contra la tabla DH del *Robotics Toolbox* | 2,0 · 10⁻¹⁶ m |

Son tres lectores independientes del archivo contra dos implementaciones independientes de la
cinemática, todas de acuerdo en el orden del épsilon de máquina.

## 3. Cómo verlo

Hace falta ROS 2 —probado con Jazzy, Humble funciona igual—; en Windows, dentro de WSL 2 con Ubuntu.

```
cd ~/ros2_ws && colcon build --packages-select brazo_description && source install/setup.bash
```

```
ros2 launch brazo_description display.launch.py
```

Se abre RViz 2 con el brazo y una ventana de sliders, uno por articulación, **con los topes del URDF
ya puestos**: no deja salirse de las ventanas de recorrido. Con `modo:=tarea` en vez de los sliders
corre `tarea.py`, un nodo que publica en `/joint_states` la secuencia completa —bajar, cerrar,
levantar, girar la base 47°, bajar, abrir—, resolviendo **cada cuadro con la cinemática inversa
cerrada**. No es una animación: si una pose no cerrara dentro de las ventanas, el nodo lo avisa al
arrancar. Las 420 poses de la trayectoria cierran.

Sin instalar ROS, el mismo archivo se abre con `yourdfpy` en Python o con `importrobot` en MATLAB.

## 4. Qué decisión queda registrada

**ROS 2 no va dentro del robot.** La EDU-CIAA es un LPC4337 con `sAPI`, bare metal: no corre ROS 2.
Existe micro-ROS para Cortex-M, pero es un proyecto en sí mismo y metería en el camino crítico un
riesgo que el Taller no necesita. El modelo URDF corre en la computadora, para describir, verificar
y mostrar; el control sigue en el microcontrolador.

Tampoco se usa **MoveIt 2**: planifica trayectorias libres de colisión, y esta tarea es un
*pick-and-place* a radio constante con solución cerrada. Usarlo sería esconder un cálculo exacto
detrás de un planificador.

## 5. Lo que falta

1. **Mallas de las piezas reales.** Hoy cada eslabón es un prisma de dibujo; con los STL del
   modelado 3D se reemplazan las geometrías `<box>` por `<mesh>` y el modelo pasa a servir para
   **verificar interferencias**, que es el pendiente que ningún cálculo cinemático contestó.
2. **Masas e inercias**, que son lo que habilita Gazebo y el cálculo dinámico.
3. **`ros2_control` y un nodo puente por puerto serie**, si alguna vez se quiere mover el brazo real
   desde ROS 2. El resto ya está: el [control en ROS 2](Control-ROS2) expone el brazo por la
   interfaz estándar y lo único que falta debajo es el hardware.
