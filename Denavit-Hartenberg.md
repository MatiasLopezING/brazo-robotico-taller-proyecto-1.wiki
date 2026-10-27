# Cinemática por Denavit-Hartenberg

Fuente: [`Cinematica_brazo.ipynb`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Cinematica_brazo.ipynb),
sección 3 · Página relacionada: [Cinemática directa](Cinematica).

La [cinemática directa](Cinematica) del brazo se resuelve mirando la geometría: tres ejes paralelos
hacen un brazo plano, el cuarto lo rota, y la punta es la suma de los eslabones como vectores. Eso
es lo que programa el firmware. Esta página rehace la misma cadena con **Denavit-Hartenberg**, el
método sistemático, por dos razones distintas:

- **Verificación.** El cálculo geométrico se escribió y se revisó con el mismo razonamiento, de modo
  que un error de concepto sería invisible. Denavit-Hartenberg no comparte nada: fija los sistemas
  de referencia con reglas propias, mide los ángulos desde otros ejes y compone otras matrices. Si
  las dos formulaciones coinciden, el resultado no depende de cómo se lo mire.
- **Método.** Es la herramienta estándar para cadenas seriales, y es sobre la tabla —no sobre las
  cuatro líneas de la fórmula geométrica— que se escribe todo lo que viene después: el jacobiano, la
  inversa por métodos numéricos, o cualquier eje que se agregue.

## 1. Los cuatro parámetros

La idea del método es que **la posición relativa de dos eslabones consecutivos siempre se puede
describir con cuatro números**, si los sistemas de referencia se eligen con dos reglas:

- `z_i` sobre el **eje de giro** de la articulación siguiente;
- `x_i` sobre la **normal común** entre `z_(i-1)` y `z_i`.

Con esa elección, pasar del sistema `i-1` al `i` es siempre la misma secuencia —girar y trasladar
sobre `z`, trasladar y girar sobre `x`— y nunca hacen falta más de cuatro parámetros:

| Parámetro | Qué es | Sobre qué eje |
|---|---|---|
| `θ_i` | ángulo de `x_(i-1)` a `x_i` | giro sobre `z_(i-1)` — **la variable de la articulación** |
| `d_i` | corrimiento del origen | traslación sobre `z_(i-1)` |
| `a_i` | largo del eslabón | traslación sobre `x_i` |
| `α_i` | torsión entre ejes de giro | giro sobre `x_i` |

```
A_i = Rot_z(θ_i) · T_z(d_i) · T_x(a_i) · Rot_x(α_i)
T   = A₁ · A₂ · A₃ · A₄
```

La última columna de `T` es la posición de la punta y su submatriz 3×3 es la orientación de la
pinza. De los cuatro parámetros, **uno por eslabón es la variable** —acá siempre `θ`, porque las
cuatro articulaciones son de giro— y los otros tres son **constantes de construcción**: se miden
sobre la pieza y no cambian nunca.

## 2. La tabla de este brazo

Hay cinco sistemas: el 0 en la base, sobre la mesa; el 1 en el hombro; el 2 en el codo; el 3 en la
muñeca; y el 4 en la punta de los dedos.

| i | Articulación | `θ_i` | `d_i` [mm] | `a_i` [mm] | `α_i` |
|---|---|---|---|---|---|
| 1 | base | `q1` | **190** | 0 | **−90°** |
| 2 | hombro | **`q2 − 90°`** | 0 | **120** | 0 |
| 3 | codo | `q3` | 0 | **120** | 0 |
| 4 | muñeca | `q4` | 0 | **85** | 0 |

Leída fila por fila:

1. **La base** gira `q1` sobre la vertical y el origen sube `d1 = 190 mm` hasta el hombro, que es la
   altura del hombro sobre la mesa. `a1 = 0` porque los ejes de la base y del hombro **se cortan**:
   no hay corrimiento lateral. La torsión `α1 = −90°` convierte el eje vertical de la base en el eje
   horizontal del hombro, y es la única torsión del brazo.
2. **El hombro, el codo y la muñeca** tienen los tres `d = 0` y `α = 0`: `d = 0` porque los
   eslabones no tienen corrimiento lateral, y `α = 0` porque **los tres ejes son paralelos**. Lo
   único que queda de cada fila es el largo del eslabón, en `a`.

Las tres filas con `α = 0` son, justamente, el brazo plano: **la tabla muestra sola la estructura
del brazo**. Dónde está la torsión y dónde no es lo que separa un brazo que se puede resolver a ojo
de uno que no.

### Los dos cambios de variable

La tabla no usa los ángulos del brazo tal cual, y es la parte que conviene entender:

- **`θ2 = q2 − 90°`.** El método mide `θ2` desde `x1`, que después de la torsión queda
  **horizontal**, apuntando hacia afuera; el brazo mide `q2` **desde la vertical**
  ([convención](Cinematica#1-convención-de-ángulos)). Son los mismos 90° de diferencia siempre: una
  constante de la tabla, no otro criterio.
- **`θ3 = q3` y `θ4 = q4`, sin corrección.** No es casualidad ni elección: el método mide `θ_i`
  desde `x_(i-1)`, o sea **desde el eslabón anterior**. Es exactamente la convención relativa que la
  cinemática directa tuvo que deducir de una contradicción de la documentación, y acá aparece
  impuesta por el formalismo. Con `α1 = +90°` en vez de `−90°` quedarían `θ3 = −q3` y `θ4 = −q4`: el
  signo de la torsión es lo que fija el sentido positivo de los tres ejes paralelos.

## 3. Verificación

| Comparación | Discrepancia máxima |
|---|---|
| Posición de la punta, 20 000 configuraciones al azar | 2,1 · 10⁻¹³ mm |
| Orientación del último eslabón | 1,4 · 10⁻¹⁵ |
| Posición del codo y de la muñeca | exacta a punto flotante |

Que coincidan los **sistemas intermedios** importa más que la punta: la guarda contra la caja base
no mira la punta sino el codo y la muñeca, de modo que verificarlos es verificar la guarda y no sólo
el resultado final.

### Por qué tenía que coincidir

El acuerdo no es casualidad, y se ve en el álgebra sin hacer cuentas. Las tres filas del brazo plano
tienen `d = 0` y `α = 0`, así que cada una se reduce a `A_i = Rot_z(θ_i)·T_x(a_i)`. Al multiplicar
tres de esas, los giros se acumulan —son todos sobre el mismo eje, así que los ángulos se suman— y
cada traslación sale rotada por los giros que la preceden:

```
A₂A₃A₄ = Rot_z(θ₂+θ₃+θ₄),  origen en  a₂·u(θ₂) + a₃·u(θ₂+θ₃) + a₄·u(θ₂+θ₃+θ₄)
```

con `u(φ)` el versor que apunta a `φ`. Es decir: **la suma de los eslabones como vectores, cada uno
con su ángulo absoluto**, que es palabra por palabra la fórmula geométrica. Y la primera fila, la
única con torsión, es la que aporta la rotación de la base y la altura del hombro.

Dicho de otro modo: la fórmula geométrica no es un atajo ni una aproximación, es **el producto de
matrices ya simplificado**. Denavit-Hartenberg llega al mismo lugar haciendo las cuentas que acá se
pueden saltear porque los ejes son paralelos.

## 4. Qué aporta y qué no

**No cambia nada del firmware.** La fórmula geométrica da el mismo resultado con cuatro senos y
cuatro cosenos, contra los tres productos de matrices 4×4 —192 multiplicaciones— que pide la tabla,
y se audita a mano. Tener la tabla no es razón para usarla.

Lo que aporta es confianza, y la entrada natural de lo que viene:

| Para qué | Hace falta la tabla |
|---|---|
| Cinemática inversa cerrada (dos eslabones iguales) | no |
| Inversa por métodos numéricos | sí, piden la cadena en forma matricial |
| Jacobiano, para mandar velocidad de la punta en vez de velocidad de articulación ([ADR-005](ADR-005-joystick-como-velocidad)) | sí, sale de derivar el producto — **hecho** en [Jacobiano y singularidades](Jacobiano) |
| Agregar un eje que rompa el paralelismo | sí, es la única forma razonable |
| Describir el brazo para otras herramientas (ROS 2, MoveIt, Gazebo, MATLAB) | sí: la tabla es lo que se traduce al [modelo URDF](Modelo-URDF) |

El último caso es el que vale tener presente: si a la muñeca se le sumara un **giro sobre su propio
eje** —para rotar el vaso, por ejemplo—, los ejes dejan de ser paralelos, la descomposición en brazo
plano más rotación **se rompe**, y el método pasa de verificación a necesidad. La tabla ya está
armada: sería agregarle una fila con `α = 90°`.

Y queda una lectura de método que no es menor. La convención de ángulos hubo que **deducirla** de una
contradicción de la documentación y del reparto de dientes de la transmisión. Acá la misma convención
aparece **impuesta por la tabla**, porque el método mide cada `θ` desde el eslabón anterior y no
permite otra lectura. Es la confirmación más limpia de esa decisión, y el argumento más corto para
defenderla.
