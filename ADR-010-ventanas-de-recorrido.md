# ADR-010: Ubicación de las ventanas de recorrido del hombro y del codo

- **Estado**: Aceptada
- **Fecha**: 2026-10-17
- **Autores**: Matias Lopez (02670/0)

## Contexto

[ADR-001](ADR-001-transmision-por-engranajes) resolvió el problema de par interponiendo engranajes
entre cada servomotor y su articulación, pero el intercambio fue **par por recorrido**: el hombro
quedó con 60° de barrido en vez de 180°, y el codo con 120°.

Esos recorridos quedaron escritos como cantidades —60°, 120°— pero **nunca se dijo desde dónde**. Un
hombro que recorre de 35° a 95° y uno que recorre de 60° a 120° tienen el mismo barrido y brazos
completamente distintos.

La decisión condiciona el **tope mecánico** que se fabrica con las piezas, de modo que cambiarla
después del montaje significa reimprimir.

Dos datos la enmarcan:

- La altura de trabajo la fija el vaso: mide 90 mm y la pinza lo toma 20 mm bajo el borde
  ([ADR-008](ADR-008-pinza-con-mordaza-en-v)), así que la punta trabaja a **z = 70 mm sobre la
  mesa**.
- La caja base, ya reducida a 164 × 154 × 100 mm por
  [ADR-009](ADR-009-base-reducida-con-lastre), es un **obstáculo de 112 mm de radio**. El hombro
  queda a 190 mm de la mesa.

## Problema

Dónde ubicar los 60° del hombro y los 120° del codo, y con qué criterio.

## Opciones Consideradas

El codo se resuelve primero porque **no discrimina**: barriendo su ventana de −45° a +30° de
corrimiento el resultado no cambia, porque las poses que gana por un lado las pierde por el otro.
Queda de **0° a 120°**, con el cero en el codo estirado, que es además el único origen que no hay
que explicar.

El hombro sí discrimina, y hay dos criterios que compiten:

- **Recorrido radial útil** a la altura de agarre: cuánto puede acercar y alejar el vaso sin girar
  la base. Con los dos puntos de la tarea al mismo radio no es un requisito de movimiento sino el
  **margen de tolerancia** para apoyar el vaso a mano.
- **Alzada**: cuánto puede subir el vaso una vez agarrado, medido en r = 250 mm.

### Opción A — Hombro 35° a 95°

- **Descripción**: el hombro trabaja desde bastante inclinado hacia atrás hasta algo pasada la
  horizontal.
- **Ventajas**: la mayor alzada de todas, 292 mm sobre el agarre, porque es la única ventana que
  alcanza la pose que levanta.
- **Desventajas**: el peor recorrido radial del rango útil, 56 mm, y la pose de reposo queda
  inclinada 35°.
- **Evidencia**: radio útil de 198 a 254 mm.

### Opción B — Hombro 50° a 110°

- **Descripción**: el hombro trabaja desde algo inclinado hasta pasada la horizontal.
- **Ventajas**: 90 mm de recorrido radial, a 5 mm del máximo alcanzable, con 102 mm de alzada.
- **Desventajas**: no es el máximo de ninguno de los dos criterios.
- **Evidencia**: radio útil de 198 a 288 mm.

### Opción C — Hombro 60° a 120°

- **Descripción**: el hombro trabaja alrededor de la horizontal y más allá.
- **Ventajas**: el mayor recorrido radial, 95 mm.
- **Desventajas**: la menor alzada, 77 mm, y el brazo queda trabajando por debajo de la horizontal
  en buena parte del rango.
- **Evidencia**: radio útil de 198 a 293 mm.

### Opción D — Codo centrado, de −60° a 60°, con cualquier hombro

- **Descripción**: repartir el recorrido del codo a ambos lados del estirado.
- **Ventajas**: simétrica, y permitiría codo arriba y codo abajo.
- **Desventajas**: la mitad del rango se gasta en poses que levantan la punta en vez de acercarla, y
  obliga a un tope mecánico con origen en una posición que no es ninguna referencia física.
- **Evidencia**: no mejora el recorrido radial respecto de 0° a 120° en ninguna ventana de hombro.

## Comparativa Resumida

| Criterio | A: 35–95 | **B: 50–110** | C: 60–120 |
|---|---|---|---|
| Recorrido radial a z = 70 | 56 mm | **90 mm** | **95 mm** |
| Radio útil | 198 a 254 | 198 a 288 | 198 a 293 |
| Alzada sobre el agarre en r = 250 | **292 mm** | 102 mm | 77 mm |
| Inclinación en reposo | 35° | 50° | 60° |
| Poses que pasan la guarda contra la caja | — | 86 % | — |

El radio mínimo es 198 mm en las tres, y no lo fija el hombro: lo fija la **guarda contra la caja**.

## Decisión

Se adopta la **opción B**: hombro de **50° a 110°**, codo de **0° a 120°**. La muñeca queda entre
**−108° y +40°**, o sea 148° de los 270° que tiene.

Se adopta además una **guarda de software** contra la colisión con la caja base:

```
ningún punto del brazo con z < 100 mm puede tener r < 113 mm
```

| | |
|---|---|
| Tope del hombro | 50° a 110° |
| Tope del codo | 0° a 120° |
| Tope de la muñeca | −108° a +40° |
| Radio útil a la altura de agarre | 198 a 288 mm |
| Recorrido radial | 90 mm |
| Alzada sobre el agarre en r = 250 mm | 102 mm |

## Rationale

Las dos curvas no se comportan igual, y eso es lo que decide. **El recorrido radial se satura**: de
45° en adelante crece 83 → 90 → 93 → 95 mm, o sea 12 mm en 15° de corrimiento. **La alzada no**: cae
116 → 102 → 89 → 77 mm en el mismo tramo, y entre 35° y 40° se derrumba de 292 a 130 mm. Cuando un
criterio está plano y el otro no, conviene ubicarse en el extremo plano del primero y gastar el
margen en el segundo: eso es 50°.

El derrumbe entre 35° y 40° no es un artefacto del barrido sino geometría, y lo fija el tope de la
muñeca: la pose que levanta alto deja la muñeca en su límite de +40°, lo que obliga a `α23 = 50°`;
con ese ángulo, llegar a r = 250 mm pide el hombro en 37,5°, y cualquier ventana que arranque más
arriba pierde la pose. Es decir, la alzada de 292 mm de la opción A **no se puede conservar** junto
con un recorrido radial razonable: o se tiene la pose que levanta, o se tiene radio.

Se descarta la opción A porque esos 292 mm no los pide nadie. La tarea sólo necesita despegar el
vaso de la mesa, y 102 mm es más de lo que mide el vaso. Pagar 34 mm de tolerancia de apoyo por una
alzada que no se usa es cambiar algo que importa por algo que no.

Se descarta la opción C porque los 5 mm de recorrido radial que agrega cuestan 25 mm de alzada, y
porque deja al brazo trabajando por debajo de la horizontal en buena parte del rango, donde la
muñeca se acerca a la caja y la guarda recorta más poses.

Lo importante de esa colisión es *cómo* aparece: con el hombro y el codo **cada uno dentro de su
ventana**: con el hombro a 110°, el codo a 88° y la muñeca a −108°, los tres en su límite legal, la
muñeca queda a 35 mm de la mesa y 76 mm del eje, 65 mm por debajo de la tapa de la caja. Es decir,
los topes por eje son necesarios pero **no suficientes** —el 7,8 % de las poses que los cuatro topes
admiten choca igual— y eso no estaba identificado en ninguna parte del diseño. La guarda lo elimina con una sola condición, que el firmware evalúa en cada ciclo, y no
cuesta espacio de trabajo útil porque todo lo que descarta está dentro de la caja o debajo de la
mesa, mientras que la altura de trabajo es +70 mm.

## Implicaciones

- **Positivas**: queda definido el tope mecánico que hay que fabricar; el firmware recibe números
  concretos en vez de rangos sin origen; y queda cuantificado el espacio de trabajo real, que es
  bastante menor que el alcance nominal.
- **Negativas**: el brazo no puede ponerse vertical, así que la pose de reposo queda inclinada 50° y
  el conjunto ocupa más lugar guardado de lo que ocuparía plegado.
- **Riesgos**:
  - *La colisión con la caja*. **Mitigación**: la guarda, evaluada antes de aplicar el incremento
    del joystick.
  - *El tope mecánico real no coincide con el modelo*. **Mitigación**: verificar la ventana contra
    el montaje una vez impresas las piezas, antes de calibrar el firmware.
  - *El brazo podría interferir consigo mismo*, cosa que el cálculo no mira. **Mitigación**:
    revisarlo al modelar en tres dimensiones.
- **Acciones**:
  - Fabricar los topes mecánicos según esta ventana (Matias).
  - Implementar los topes por eje **y** la guarda (David y Lautaro).
  - Corregir en el Informe de Avance 2 la justificación de los 12 cm, que atribuye los 200 mm de
    separación a un recorrido radial que el brazo no tiene.

## Consecuencias Observadas

Pendiente de implementación. El cálculo ya dejó dos correcciones: la convención de ángulos, que la
documentación tenía contradictoria, y la justificación de la geometría de
[ADR-003](ADR-003-geometria-y-carga-de-diseno).

## Alternativas Futuras

Si el montaje mostrara que el brazo inclinado 50° en reposo es incómodo para transportar, la ventana
puede correrse hacia atrás a costa de recorrido radial, que es la opción A; si en cambio apareciera
una tarea que exige más tolerancia de apoyo, puede correrse hacia adelante a costa de alzada, que es
la opción C. En los dos casos la señal sería un problema de manipulación del prototipo, no de la
tarea.

## Referencias

- `Cinematica_brazo.ipynb`, secciones 5 a 7.
- [Cinemática por Denavit-Hartenberg](Denavit-Hartenberg) — verificación independiente de la
  cadena con la que se barrieron las ventanas.
- `Dimensionamiento_brazo.ipynb`, sección 6.3 — de dónde salen los 60° y los 120°.
- Informe de Avance 1, requerimientos 3.1.4 y 3.3.8.

## Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-10-17 | Creación | Matias Lopez |
| 2026-10-27 | [ADR-011](ADR-011-cinematica-inversa-cerrada) observa una consecuencia no prevista de esta ventana: al excluir `q3 < 0` deja una sola rama útil, de modo que la cinemática inversa es una función y el firmware no necesita elegir | Matias Lopez |
| 2026-10-31 | Corregidas las cifras del barrido. La celda que armó la tabla aceptaba poses a ±1 mm de la altura de agarre y no evaluaba el tope de la muñeca, y eso inflaba el borde exterior en 1 mm y la alzada de las ventanas bajas. Los valores exactos son 198 a 288 mm, 90 mm de recorrido radial y 102 mm de alzada; la opción A da 292 mm de alzada y no 296. **La decisión no cambia**: B sigue siendo el codo de la curva. Lo que cambia es el mecanismo del derrumbe de alzada, que lo fija el tope de la muñeca y no la condición `q3 ≥ 0`, y que ocurre entre 35° y 40° y no entre 40° y 45° | Matias Lopez |
