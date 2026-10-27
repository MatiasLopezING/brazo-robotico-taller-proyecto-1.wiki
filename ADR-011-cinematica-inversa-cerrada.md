# ADR-011: Cinemática inversa en forma cerrada, y rechazo de los puntos inalcanzables

- **Estado**: Aceptada
- **Fecha**: 2026-10-27
- **Autores**: Matias Lopez (02670/0)

## Contexto

Hasta ahora el brazo se maneja **empujando cada eje**: el joystick manda velocidad de articulación
([ADR-005](ADR-005-joystick-como-velocidad)) y la muñeca compensa con una resta
([ADR-004](ADR-004-mando-y-muneca-asistida)). Con eso alcanza para la tarea del enunciado, y por eso
la cinemática inversa no había hecho falta hasta acá.

El grupo decidió agregar dos funciones que sí la necesitan: **memorizar posiciones y volver a
ellas**, y **automatizar la demostración**. Las dos piden lo mismo: dado un punto, qué ángulos.

El cálculo quedó resuelto y verificado en `Cinematica_inversa_brazo.ipynb`. Lo que este ADR decide
no es si la inversa existe —existe y es cerrada— sino **con qué método se implementa** y **qué hace
el sistema cuando el punto pedido no es alcanzable**, que es el caso que va a aparecer seguido: la
banda útil a la altura de agarre son 90 mm de los 293 que llega el brazo.

## Problema

Con qué método resolver la inversa en el firmware, y qué hacer cuando no hay solución.

## Opciones Consideradas

La decisión tiene dos ejes que se resuelven por separado: el **método** y la **política** ante un
punto inalcanzable.

### Método

#### Opción A — Forma cerrada

- **Descripción**: resolver el triángulo hombro-codo-muñeca con `arccos` y `atan2`, aprovechando que
  `L1 = L2` y que la orientación de la pinza está dada.
- **Ventajas**: una sola pasada, sin iteraciones, sin punto de partida, sin riesgo de no converger y
  con costo acotado: entra en el lazo de control. Son unas doce líneas y se auditan a mano.
- **Desventajas**: atada a esta geometría; si los eslabones dejaran de ser iguales hay que rehacer
  la cuenta con la ley del coseno, y si se agregara un eje, no sirve más.
- **Evidencia**: `directa(inversa(punto))` devuelve el punto con error de 1,7 · 10⁻¹³ mm en 5 000
  puntos al azar.

#### Opción B — Método numérico iterativo

- **Descripción**: partir de la pose actual e iterar con el jacobiano hasta converger, que es lo que
  hace `ikine_LM` del *Robotics Toolbox*.
- **Ventajas**: no depende de la geometría; serviría igual si el brazo cambiara.
- **Desventajas**: necesita punto de partida, puede no converger, tiene costo variable —malo dentro
  de un lazo de control— y cerca de la singularidad del codo estirado se vuelve inestable
  ([jacobiano](Jacobiano), §3). Para un micro sin unidad de punto flotante rápida es caro.
- **Evidencia**: se probó, converge a la misma solución, y por eso se usa como verificación cruzada
  y no como implementación.

#### Opción C — Tabla de posiciones precalculadas

- **Descripción**: no resolver nada en el micro: guardar sólo ángulos de posiciones memorizadas.
- **Ventajas**: lo más simple y robusto; es, de hecho, lo que se recomienda para *reproducir* una
  posición.
- **Desventajas**: no permite pedir un punto que no se haya visitado antes, que es justamente lo que
  habilita automatizar la demostración por coordenadas.

### Política ante un punto inalcanzable

#### Opción D — Rechazar la orden

- **Ventajas**: coherente con la guarda, que ya rechaza incrementos del joystick; el brazo se queda
  donde está, que es siempre una pose válida; y el motivo del rechazo se puede informar.
- **Desventajas**: si el operador pide un punto apenas afuera, no pasa nada y hay que corregir a
  mano.

#### Opción E — Saturar al punto alcanzable más cercano

- **Ventajas**: el brazo siempre hace algo, y da sensación de respuesta continua.
- **Desventajas**: el borde del espacio alcanzable **no es una circunferencia**: parte la fija la
  caja, parte el tope del hombro y parte el alcance. Proyectar sobre esa frontera irregular puede
  hacer que el brazo se deslice en una dirección que el operador no pidió, y esconde el error en vez
  de informarlo.

## Comparativa Resumida

| Criterio | A: cerrada | B: numérica | C: sólo tabla |
|---|---|---|---|
| Costo de cómputo | **acotado, una pasada** | variable, iterativo | nulo |
| Puede fallar en tiempo de ejecución | **no** | sí, si no converge | no |
| Permite pedir un punto nuevo | **sí** | sí | no |
| Sensible a la singularidad del codo | **no** | sí | — |
| Atada a esta geometría | sí | no | sí |

## Decisión

Se adopta la **opción A** para el método y la **opción D** para la política.

| | |
|---|---|
| Método | forma cerrada, triángulo isósceles, dos ramas evaluadas |
| Selección de rama | **no hace falta**: la ventana del codo deja una sola rama útil |
| Punto inalcanzable | **se rechaza la orden**, con el motivo: fuera de alcance, fuera de ventana o chocaría la caja |
| `α` con el vaso tomado | **90°**, sin excepción |
| `α` con la pinza vacía | libre; criterio sugerido, la que deja más margen a los topes |
| Antes de cerrar la pinza | volver a `α = 90°` |

Se adopta además, como **recomendación a la parte de firmware** —la decisión es de ellos—, que al
memorizar una posición se guarden los **ángulos de articulación** y no las coordenadas.

## Rationale

El método se elige solo una vez que se mira dónde corre: dentro de un lazo de control, en un
microcontrolador sin coprocesador de punto flotante. Ahí un algoritmo de **costo acotado que no
puede fallar** vale más que uno general: la opción B es más flexible y esa flexibilidad no compra
nada, porque la geometría del brazo está congelada por las piezas impresas.

La opción C se descarta como método pero se adopta como **mecanismo de reproducción**, que es una
distinción que conviene no perder: la inversa sirve para *calcular* un destino a partir de un punto
deseado; una vez calculado, lo que se guarda es el resultado. Así reproducir una posición no depende
del modelo, no puede fallar por alcance y no arrastra error de calibración.

Rechazar en vez de saturar es la misma lógica que ya se adoptó para la guarda: **el sistema no
inventa una orden que el operador no dio**. Y tiene además un respaldo teórico, no sólo de
coherencia: *cualquier punto del espacio de configuración se puede mapear al espacio de trabajo,
pero lo inverso no es necesariamente cierto*. Que haya puntos pedidos sin solución es la naturaleza
del problema, no una falla del método, y lo correcto es informarlo. Y acá pesa la forma del borde: si fuera una
circunferencia, saturar sería natural; con un borde donde el límite lo pone la caja en un lado y el
tope del hombro en el otro, proyectar es una operación sin significado físico claro.

Sobre `α`, lo que se decide no es el valor sino **de dónde sale**: con el vaso tomado es un
requerimiento de la tarea y no se negocia; con la pinza vacía es un grado de libertad real, y
gastarlo en alejarse de los topes es lo que menos sorpresas trae cuando aparezca el error de
calibración.

## Implicaciones

- **Positivas**: queda habilitado ir a una posición pedida y automatizar la demostración; el
  firmware recibe un algoritmo corto y determinista; y el rechazo informa **por qué** no se puede,
  que sirve para depurar y para la defensa.
- **Negativas**: la inversa queda atada a `L1 = L2` y a la estructura actual; cualquier cambio de
  geometría obliga a rehacerla. Y el operador puede pedir puntos que el brazo rechace sin hacer
  nada, lo que exige que la interfaz muestre el motivo.
- **Riesgos**:
  - *La precisión real no es la del cálculo*. **Mitigación**: la calibración del cero de cada eje, y
    tener presente que cerca del borde exterior hacen falta 2,1 grados de codo por milímetro.
  - *Moverse con la pinza vacía en una orientación distinta de 90° y olvidar volver antes de
    agarrar*. **Mitigación**: el paso de cierre exige `α = 90°`; si no, rechaza.
  - *La trayectoria entre dos puntos no está resuelta*. **Mitigación**: interpolar en el espacio de
    articulaciones, que por construcción no puede salirse de las ventanas.
- **Acciones**:
  - Implementar la inversa y la política de rechazo en el firmware (David y Lautaro).
  - Definir qué se guarda al memorizar una posición, con la recomendación de arriba (David y
    Lautaro).
  - Calibrar el cero de cada eje y medir el juego, al montar (Matias).

## Consecuencias Observadas

Pendiente de implementación. El cálculo ya dejó dos resultados que no se esperaban: que la ventana
del codo de [ADR-010](ADR-010-ventanas-de-recorrido) convierte la inversa en una **función** —ningún
punto del plano tiene dos soluciones útiles— y que **ninguno de los dos bordes de la banda útil es
el alcance del brazo**: el interior lo fija la caja y el exterior, el tope del hombro.

## Alternativas Futuras

Si alguna vez se agregara un eje —un giro de muñeca sobre su propio eje, por ejemplo— la forma
cerrada deja de alcanzar y hay que ir a la opción B, con la tabla de Denavit-Hartenberg que ya está
armada ([DH](Denavit-Hartenberg)).

Y si se quisiera mandar **velocidad cartesiana** en vez de velocidad de articulación, el método
tiene nombre: *resolved-rate motion control*, que resuelve `q̇ = J⁻¹ẋ` e integra. Hay que saber que
en lazo abierto **acumula error** —al ser integración pura, un movimiento pedido en una sola
dirección produce desvíos en las otras— y que la corrección es realimentar la diferencia de pose. Y
cerca de la singularidad de codo hay tres salidas conocidas: inversa amortiguada, pseudo-inversa, o
eliminar columnas y bloquear esas articulaciones. En todos los casos la señal sería un cambio de
alcance del proyecto, no un problema de este cálculo.

## Referencias

- `Cinematica_inversa_brazo.ipynb`, secciones 1 a 8.
- [Cinemática inversa](Cinematica-inversa) y [Jacobiano](Jacobiano) en esta wiki.
- Informe de Avance 1, requerimiento 3.1.4.

## Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-10-27 | Creación | Matias Lopez |
