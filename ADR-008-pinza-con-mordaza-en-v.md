# ADR-008: Pinza de dedos pivotantes con mordaza en V de 120°

- **Estado**: Aceptada
- **Fecha**: 2026-10-17
- **Autores**: Matias Lopez (02670/0)

## Contexto

El requerimiento 3.1.3 pide que la pinza sujete el recipiente **sin que este gire** durante el
traslado, y el 3.1.2 fija el recipiente en 55 mm de diámetro interior y 145 g de masa.

Hasta ahora la pinza estaba resuelta sólo por fuerza de agarre, en media página del cuaderno de
dimensionamiento: `n·μ·N ≥ m·g` con μ = 0,30 y **un brazo de palanca de 30 mm supuesto**, lo que
daba 0,72 kg·cm. No había geometría, ni forma de mordaza, ni verificación de que el conjunto
entrara en los 85 mm que van del eje de la muñeca a la punta de los dedos, ni de que respetara los
90 g que el cálculo del brazo tiene reservados para la pinza completa con su servomotor.

El recipiente definitivo es una decisión todavía abierta («según el vaso que se consiga»), de modo
que la pinza no puede quedar atada a un diámetro.

## Problema

Qué forma de mordaza y qué mecanismo adoptar, y con qué dimensiones, de modo que la pinza sujete el
vaso sin que gire, tolere que el vaso definitivo cambie, y entre en el volumen y la masa que el
resto del diseño ya le asignó.

## Opciones Consideradas

La decisión tiene dos ejes que se resuelven por separado: la **forma de la mordaza** y el
**mecanismo**.

### Forma de la mordaza

Las tres formas se comparan por cuánta normal total consiguen por cada newton que el dedo empuja
hacia el eje, porque tanto la fricción como el par antigiro son proporcionales a esa normal.

#### Opción A — Mordaza plana

- **Descripción**: una cara plana por dedo, una línea de contacto.
- **Ventajas**: la más simple de imprimir y la más corta.
- **Desventajas**: no amplifica nada y no autocentra: sobre un cilindro liso, dos caras planas
  dejan el vaso libre de rodar hacia cualquier lado mientras los dedos se cierran.
- **Evidencia**: normal total / F = 1,00.

#### Opción B — Mordaza en V

- **Descripción**: una muesca de semiángulo β por dedo, dos líneas de contacto cada una.
- **Ventajas**: amplifica la normal por `1/sen β`, autocentra cualquier diámetro dentro del rango
  y es insensible a la conicidad del vaso.
- **Desventajas**: cuanto más cerrada la V, más profundo se mete el vaso y más grande queda la
  pinza.
- **Evidencia**: 1,41 con V de 90°, 1,15 con V de 120°.

#### Opción C — Mordaza conformada al vaso

- **Descripción**: la cara copia el radio del vaso y lo abraza un arco ±α.
- **Ventajas**: reparte la presión sobre un área en vez de concentrarla en una línea, que es el
  argumento a favor de esta opción.
- **Desventajas**: queda atada a un diámetro y a una conicidad, y hay que reimprimirla para
  cualquier otro vaso. Y amplifica menos de lo que parece.
- **Evidencia**: normal total / F = `α/sen α`, o sea 1,11 abrazando ±45° y 1,21 abrazando ±60°.
  Para empatar a una V de 90° haría falta abrazar más de ±75°, más de 300° entre los dos dedos.

### Mecanismo

#### Opción D — Un dedo móvil contra un dedo fijo

- **Ventajas**: la mitad de piezas móviles.
- **Desventajas**: el vaso se corre hacia el dedo fijo al cerrar, de modo que la posición final
  depende del diámetro. El brazo tendría que acercarse con una precisión que no tiene.

#### Opción E — Dos dedos acoplados por sectores dentados 1:1

- **Ventajas**: los dedos se mueven en espejo y el vaso queda **autocentrado** sobre la línea
  media, independientemente del diámetro.
- **Desventajas**: dos piezas impresas más y el juego de un engrane adicional.
- **Evidencia**: el sector verifica a 0,70 MPa de los 15 admisibles en PETG, con el mismo criterio
  de Lewis y el mismo módulo de 1,5 mm que los engranajes del brazo.

## Comparativa Resumida

| Criterio | A: plana | B: en V | C: conformada |
|---|---|---|---|
| Normal total por newton aplicado | 1,00 | **1,15 a 1,41** | 1,11 a 1,21 |
| Autocentra | no | **sí** | sí, en un solo diámetro |
| Tolera que cambie el vaso | sí | **sí, 50 a 65 mm** | **no** |
| Tolera la conicidad | sí | **sí** | no |
| Presión de contacto | línea | línea | área |
| Piezas a imprimir si cambia el vaso | ninguna | ninguna | las dos mordazas |

## Decisión

Se adopta la **opción B con el mecanismo E**: dos dedos pivotantes acoplados por sectores dentados
1:1, con mordaza en **V de 120°** y una pastilla de TPU pegada sobre cada cara.

| | |
|---|---|
| Separación entre pivotes | 45 mm |
| Largo del dedo (= brazo de palanca) | 22 mm |
| Cara de la V | 21 mm |
| Alto de mordaza / pastilla | 15 mm / 12 × 15 × 2 mm |
| Par en el servomotor | 0,92 kg·cm; 1,84 con FS 2, de 9,52 disponibles |
| Masa de la pinza completa | 77,7 g de los 90 g presupuestados |

## Rationale

La opción C se descarta por la evidencia, que resultó contraria a la intuición: una mordaza que
copia el vaso amplifica **menos** que una V, porque las componentes radiales de la presión se
cancelan entre sí. Su única ventaja real —repartir la presión— no compra nada acá, porque la
presión de contacto es de 0,007 MPa, tres órdenes de magnitud por debajo de lo que deforma una
pared de plástico fino. A cambio ataría el diseño a un vaso que todavía no está elegido.

La opción A se descarta por no autocentrar, que es justamente lo que evita tener que posicionar el
brazo con precisión.

Dentro de la V, el ángulo no lo decidió el par —sobra con más del 400 % de margen en todas las
variantes— sino el tamaño: una V de 80° exige pivotes a 69 mm y caras de 41 mm, contra 45 y 21 mm
de la V de 120°, y esa masa cuelga a 28 cm del hombro, la articulación más exigida del brazo. Se
acepta explícitamente el peor criterio en amplificación —1,15 contra 1,56— porque no hace falta.

Vale registrar que **lo que fijó la geometría no fue ningún cálculo de fuerza sino cuatro
restricciones geométricas**: que el vaso quede delante del plano de pivotes, que los dedos no se
toquen, que el servomotor entre, y que la pinza pueda soltar además de agarrar.

## Implicaciones

- **Positivas**: la pinza toma de 50 a 65 mm sin cambios, de modo que la compra del vaso deja de
  ser un riesgo de diseño; entra con 12 g de holgura en el presupuesto de masa; el requerimiento
  3.1.3 queda cubierto con margen ×228.
- **Negativas**: el eje del vaso se corre 8,8 mm entre los extremos del rango de diámetros, lo que
  cambia el momento del hombro un 0,6 %; el par de la pinza sube de 0,72 a 0,92 kg·cm y su
  corriente de 0,64 a 0,68 A.
- **Riesgos**:
  - *El servomotor puede apretar diez veces más de lo necesario y abollar el vaso.*
    **Mitigación**: tope de ángulo de cierre en el firmware, calibrado con el vaso definitivo, y la
    pastilla de TPU, que es elástica y convierte el tope de ángulo en una fuerza acotada.
  - *μ = 0,30 es el único número adoptado de tabla.* **Mitigación**: se mide inclinando una
    pastilla con el vaso apoyado hasta que desliza.
  - *El cuaderno resuelve la planta, no el volumen.* **Mitigación**: verificar la interferencia
    entre soporte, sectores y dedos al modelar en tres dimensiones.
- **Acciones**:
  - Medir μ y la deformación de la pared con el vaso definitivo (Matias).
  - Modelar las piezas y verificar interferencias (Matias).
  - Implementar el tope de cierre y la posición de reposo abierta (David y Lautaro).
  - Arrastrar al Informe de Avance 2 el par, la corriente y los componentes nuevos.

## Consecuencias Observadas

Pendiente de implementación. El cálculo corrigió dos errores del dimensionamiento anterior: faltaba
el factor 2 porque el servomotor mueve los dos dedos, y el brazo de palanca de 30 mm era un
supuesto que la geometría bajó a 22 mm. El margen de par pasa de 561 % a 417 %, y sigue sobrando.

## Alternativas Futuras

Si el vaso definitivo cayera fuera de la ventana de 50 a 65 mm, la geometría se recalcula con las
mismas cuatro restricciones y cambia la separación de pivotes, no el mecanismo. Si el ensayo
mostrara que la pastilla de TPU no alcanza para sujetar sin abollar, el camino es aumentar el alto
de mordaza, que reparte la misma fuerza en más área sin tocar nada más.

## Referencias

- `Pinza_brazo.ipynb`, secciones 2 a 8.
- `Dimensionamiento_brazo.ipynb`, sección 7 — el cálculo que este ADR reemplaza.
- Informe de Avance 1, requerimientos 3.1.2 y 3.1.3.

## Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-10-17 | Creación | Matias Lopez |
