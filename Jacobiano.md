# Jacobiano y singularidades

Fuente: [`Jacobiano_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Jacobiano_brazo.ipynb)
· Páginas relacionadas: [Cinemática directa](Cinematica) y
[Cinemática por Denavit-Hartenberg](Denavit-Hartenberg).

La [cinemática directa](Cinematica) contesta dónde queda el vaso para cada juego de ángulos. Esta
página contesta la pregunta que sigue, que es la que necesita el mando: **cómo se mueve el vaso
cuando se mueven las articulaciones**. El objeto que la resuelve es el **jacobiano**, la matriz que
relaciona velocidad de articulación con velocidad de la punta:

```
ẋ = J(q) · q̇
```

![Determinante, condición y elipses de velocidad](img/jacobiano.png)

## 1. Verificación con herramienta de terceros

Hasta acá todo se había verificado contra cálculos propios, que comparten el modo de razonar: un
error de concepto no se vería. La tabla de Denavit-Hartenberg se cargó entonces en el **Robotics
Toolbox de Peter Corke** (`roboticstoolbox-python`), que implementa el método con su propio código,
su propia convención de ejes y su propia álgebra.

| Comparación | Resultado |
|---|---|
| Tabla que imprime el toolbox | idéntica, columna por columna, a la documentada |
| `fkine` del toolbox contra la fórmula del firmware, 20 000 configuraciones al azar | **1,8 · 10⁻¹³ mm** |
| `jacob0` del toolbox contra el jacobiano analítico, en la pose de agarre | **2,8 · 10⁻¹⁴ mm/rad** |

Es el mismo toolbox que usa la cátedra de Introducción a la Robótica en su versión de MATLAB, de
modo que la verificación está hecha con la herramienta de referencia de la materia.

## 2. En modo de traslado el brazo es un 2R plano

Para el brazo completo `J` es de 6×4 y no es cuadrada: cuatro articulaciones no alcanzan para
imponer las seis componentes de velocidad de un cuerpo en el espacio. Pero durante el traslado la
muñeca mantiene la pinza horizontal (`α234 = 90°`, [ADR-004](ADR-004-mando-y-muneca-asistida)), y
con esa condición el último eslabón aporta una constante al radio y nada a la altura: la punta se
mueve exactamente como la muñeca y el problema queda en dos articulaciones y dos coordenadas.

```
     ⎡  L1·cos q2 + L2·cos(q2+q3)    L2·cos(q2+q3) ⎤        filas:    ṙ , ż
J =  ⎣ −L1·sen q2 − L2·sen(q2+q3)   −L2·sen(q2+q3) ⎦        columnas: q̇2, q̇3
```

Los senos y cosenos aparecen cambiados respecto de la forma de la bibliografía porque acá los
ángulos se miden desde la vertical.

> **Los dos modelos no se contradicen.** El toolbox evalúa el brazo con los cuatro ejes libres, y
> ahí mover el hombro arrastra también al último eslabón: la columna de altura vale −250 mm/rad. El
> 2R plano vale bajo la condición de pinza horizontal y da −165. La diferencia son los 85 mm del
> último eslabón, y se pasa de una a otra por regla de la cadena: como `q4 = 90° − q2 − q3`,
> `∂q4/∂q2 = ∂q4/∂q3 = −1`, así que la columna útil es la del eje **menos** la de la muñeca. Hecha
> esa cuenta, las dos coinciden hasta el último decimal.

## 3. Las singularidades

El determinante sale limpio y **no depende del hombro**:

```
det J = L1·L2·sen q3 = 14 400 · sen q3   [mm²]
```

Se anula con el **codo estirado** (`q3 = 0°`) y con el codo plegado sobre sí mismo (`180°`, fuera de
alcance). Es la **singularidad de codo** de la clasificación habitual: la configuración en la que el
centro de la muñeca y los centros de rotación del hombro y del codo quedan alineados. Que se anule significa que las dos columnas se vuelven paralelas: las dos articulaciones
empujan la punta en la misma dirección y **se pierde una dirección de movimiento**. Con el codo
estirado el brazo puede subir y bajar la punta, pero no acercarla ni alejarla.

Y hay que mirarlo de frente: **`q3 = 0` es exactamente el borde de la ventana adoptada** en
[ADR-010](ADR-010-ventanas-de-recorrido). La pregunta no es si la singularidad está en el rango
—está, en el extremo— sino si el brazo trabaja cerca.

| q3 | det J [mm²] | cond(J) | |
|---|---|---|---|
| 0° | 0 | infinita | **singular**, borde de la ventana |
| 5° | 1 255 | 57,3 | casi singular |
| **21,4°** | **5 254** | **13,2** | extremo exterior de la banda útil, r = 288 mm |
| 45° | 10 182 | 6,1 | |
| **92,8°** | **14 383** | **2,5** | extremo interior de la banda útil, r = 199 mm |
| 120° | 12 471 | 1,7 | codo al tope |

A la altura de agarre el codo trabaja entre **21° y 93°**, de modo que la pose singular queda a 21°
de la pose más estirada que el brazo realmente adopta, y el determinante nunca baja del **37 %** de
su máximo. La ventana toca la singularidad en su borde, pero el brazo no trabaja ahí.

El número que vale mirar no es el determinante sino el **número de condición** —la relación entre el
radio mayor y el menor del elipsoide de velocidad—, que dice cuánto más rígido es el brazo en una
dirección que en la otra. El otro escalar habitual para lo mismo es la medida de manipulabilidad de
Yoshikawa, proporcional al volumen del elipsoide, que para un jacobiano cuadrado es `|det J|`. En el extremo exterior vale 13: con la misma
velocidad de articulación, la punta se mueve trece veces más rápido hacia arriba que hacia afuera.
Eso explica algo que la cinemática directa había medido sin explicar: **por qué el recorrido radial
útil se satura** al alejarse. No es que se acaben los grados, es que ahí los grados casi no mueven
el radio.

## 4. Qué significa para el firmware

Acá paga una decisión ya tomada: **el joystick manda velocidad de articulación, no de punta**
([ADR-005](ADR-005-joystick-como-velocidad)). El firmware usa el jacobiano para *entender* el brazo,
pero **nunca tiene que invertirlo**, así que la singularidad no puede hacer explotar nada. Si se
hubiera elegido mandar velocidad cartesiana habría que resolver `q̇ = J⁻¹ẋ`, y con el codo estirado
eso pide velocidad articular infinita.

| Requerimiento | Por qué |
|---|---|
| No programar trayectorias rectas en el espacio con el codo cerca de 0° | ahí la punta no responde en radio y el movimiento sale a tirones |
| Tope del codo en 0°, no en valores negativos | pasado el cero el brazo cruza la singularidad y la solución cambia de rama |
| Para ajuste fino en el extremo exterior, mover el hombro y no el codo | con `cond(J) = 13` el codo casi no mueve el radio ahí |
| Si alguna vez se quisiera velocidad cartesiana, usar pseudoinversa amortiguada | es la salida estándar para no dividir por cero cerca de la singularidad |

## 5. La transpuesta: de la fuerza en la punta a los pares

`τ = Jᵀ·F` mapea una fuerza aplicada en la punta a los pares que aparecen en las articulaciones. Con
el vaso de 145 g —1,42 N hacia abajo— tiene que dar los mismos pares que el dimensionamiento obtuvo
multiplicando peso por brazo de palanca, y es una verificación cruzada de las dos cosas a la vez.

| Pose | Hombro | Codo | Muñeca |
|---|---|---|---|
| Peor caso: estirado horizontal | 4,71 | 2,97 | 1,23 kg·cm |
| Agarre a r = 250, z = 70 | 3,62 | 1,89 | 1,23 kg·cm |
| Extremo exterior, r = 288 | 4,18 | 2,54 | 1,23 kg·cm |

Contra los pares documentados en [mecánica](Mecanica-y-dimensionamiento), en el peor caso:

| Articulación | Por el vaso | Documentado | El vaso explica |
|---|---|---|---|
| Hombro | 4,71 | 11,96 kg·cm | 39 % |
| Codo | 2,97 | 5,92 kg·cm | 50 % |
| Muñeca | 1,23 | 1,62 kg·cm | 76 % |

El reparto es lo interesante: **el vaso explica menos de la mitad del par del hombro**, el resto es
el brazo cargándose a sí mismo. Por eso aligerar las piezas impresas mueve el dimensionamiento más
que cambiar de recipiente.

Y queda una observación que junta las dos mitades del cálculo: **el peor caso de par es exactamente
la pose singular**. El brazo estirado en horizontal es a la vez donde más esfuerzo hace el hombro y
donde el codo pierde autoridad sobre el radio.

## 6. Lo que falta

1. **La cinemática inversa**, que este cuaderno usaba sólo como herramienta, está documentada en
   [su propia página](Cinematica-inversa), con las dos ramas y el borde del alcance.
2. **Medir el cero de cada eje** al montar, que es lo que convierte estos ángulos en anchos de pulso.
3. **Verificar la condición en el montaje real**: el 13 del extremo exterior se calculó sobre el
   modelo, y el juego de los engranajes lo va a empeorar.
4. **El jacobiano con los cuatro ejes libres**, si alguna vez se quisiera mover la punta en una
   dirección arbitraria. Para esta tarea no hace falta.
