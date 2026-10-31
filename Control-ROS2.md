# Control en ROS 2

Fuente: [`ros2_ws/src/brazo_control/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_control)
y [`brazo_interfaces/`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/tree/main/ros2_ws/src/brazo_interfaces)
· Páginas relacionadas: [Modelo URDF](Modelo-URDF), [Cinemática inversa](Cinematica-inversa).

El [modelo URDF](Modelo-URDF) describe **cómo es** el brazo. Este paquete lo pone **a funcionar**:
expone el brazo como lo expone un robot industrial y agrega encima lo que el proyecto necesita —ir a
un punto, memorizar poses, reproducirlas y correr la demostración sola—.

## 1. La interfaz es la estándar, a propósito

El controlador ofrece la acción **`control_msgs/FollowJointTrajectory`**, que es lo que hablan los
drivers de ABB, UR o Fanuc, lo que consume MoveIt y lo que implementa `joint_trajectory_controller`.
No es una interfaz inventada para este proyecto.

```
  demo  ──ir_a_punto──►  planificador  ──FollowJointTrajectory──►  controlador  ──►  /joint_states
 (cliente)               (inversa +                               (hoy simula;             │
                          trayectoria)                             mañana, hardware)       ▼
                                                                                   robot_state_publisher
                                                                                        → RViz 2
```

La separación no es decorativa. **Debajo del controlador hoy hay una simulación cinemática y mañana
hay un puente serie a la EDU-CIAA, o un `hardware_interface` de `ros2_control`.** Cuando eso pase,
el planificador, la demostración y RViz no se tocan. Ese es el motivo de que el nodo exista
separado, y es la razón por la que en la industria todo se construye sobre esa acción.

| Interfaz | Tipo | Qué hace |
|---|---|---|
| `follow_joint_trajectory` | acción estándar | ejecuta una trayectoria, con la guarda aplicada antes de aceptarla |
| `ir_a_punto` | acción propia | lleva el TCP a un punto resolviendo la inversa; rechaza con motivo |
| `resolver_inversa` | servicio | consulta pura: qué ángulos para un punto, sin mover nada |
| `memorizar_pose` | servicio | guarda la pose actual con un nombre |
| `ir_a_pose` | servicio | reproduce una pose guardada |

## 2. Movimiento guardado

El controlador revisa **la trayectoria entera, punto por punto, antes de aceptar la meta**: ventanas
de recorrido ([ADR-010](ADR-010-ventanas-de-recorrido)) y guarda contra la caja base. Si un solo
punto no pasa, rechaza la trayectoria completa y dice cuál y por qué.

En la taxonomía del control supervisor esto tiene nombre: es ***guarded motion***, uno de los cuatro
modos junto con el control manual, el *trade control* y el *shared control*. El brazo es un
**telesistema de presencia remota**: el operador manda y el sistema no ejecuta lo que lo dañaría.
Vale registrar que el proyecto ya operaba así —la guarda del joystick es lo mismo— sin haberlo
nombrado.

## 3. Rechazar, no saturar

Si el punto pedido no es alcanzable, la acción se aborta con el motivo y el brazo se queda donde
está ([ADR-011](ADR-011-cinematica-inversa-cerrada)):

| Motivo | Cuándo |
|---|---|
| `fuera de alcance` | más allá de los 292,8 mm geométricos |
| `fuera de ventana: hombro` | el ángulo existe pero el tope no lo permite |
| `el brazo chocaria la caja` | la pose entra en el volumen de la base |

No se proyecta al borde porque el borde es irregular: parte lo fija la caja y parte el tope del
hombro, y proyectar sobre él no tiene significado físico claro.

## 4. Trayectorias, no sólo caminos

Cada movimiento se interpola con el **polinomio de quinto orden** `s(t) = 10t³ − 15t⁴ + 6t⁵`, que
arranca y termina con velocidad y aceleración nulas. La duración, si no se pide una, es **la mínima
que respeta los dos topes**:

- la **aceleración de la punta**, 0,98 m/s², que es el supuesto cuasi-estático sobre el que está
  calculado todo el par;
- la **velocidad de cada articulación**, que no son iguales entre sí: la base está limitada a
  1,74 rad/s por firmware y la muñeca llega a 8,82 rad/s por su relación de transmisión.

Si se pide una duración más corta que esa mínima, el movimiento se rechaza y el mensaje dice cuál es
el mínimo. Un traslado de 200 mm no puede durar menos de 1,09 s.

## 5. Qué se guarda al memorizar

**Ángulos de articulación, no coordenadas.** Reproducir una pose guardada no necesita inversa, no
puede fallar por alcance y no arrastra el error del modelo; la inversa sirve para *calcular* un
destino, y lo que se guarda es el resultado. Las poses viven en `config/poses.yaml` y el servicio
las escribe ahí, de modo que sobreviven al apagado.

## 6. Pruebas

El paquete trae ocho pruebas que corren con `colcon test`, **sin levantar ROS**, porque la
cinemática y el perfil están en módulos que no dependen de él:

| Prueba | Qué verifica |
|---|---|
| Casos de control de la directa | 515 mm vertical, 325 mm estirado, base a 90° |
| La inversa deshace a la directa | error < 10⁻⁹ m en todo el espacio alcanzable |
| Nunca hay dos ramas | el codo siempre cae en 0°–120° |
| Cada frontera informa su motivo | alcance, ventana y caja, por separado |
| La guarda | la pose que mete la muñeca en la caja con los cuatro ejes en ventana |
| El perfil | arranca y termina con velocidad nula |
| El tiempo mínimo | respeta el tope de aceleración y el de velocidad de cada eje |

## 7. Lo que falta

1. **El puente al hardware**: un `hardware_interface` de `ros2_control`, o un nodo puente
   equivalente, sobre el canal que documenta [Enlace con la PC](Enlace-con-la-PC). Es lo único que
   hay que escribir para que todo esto mueva el brazo real.
2. **La pinza**, que hoy se publica abierta y fija: abrir y cerrar es del firmware y acá haría falta
   un servicio más.
3. **Encadenar tramos** en una sola trayectoria, para que la demostración no se detenga entre pasos.
