# ADR-009: Reducir la caja base al mínimo y completar el criterio de vuelco con lastre

- **Estado**: Aceptada
- **Fecha**: 2026-10-17
- **Autores**: Matias Lopez (02670/0)

## Contexto

[ADR-006](ADR-006-fuente-como-lastre-de-la-base) resolvió el vuelco metiendo la fuente ATX dentro de
una caja impresa que hace de base. El criterio es `m_base · R_base ≥ 1,5 · τ_hombro`, con
`τ_hombro = 11,96 kg·cm`, y se satisfizo eligiendo una caja de **25 × 25 cm**: con radio de 12,5 cm
bastan 1,44 kg, que la fuente aporta sola.

Al calcular la cinemática directa apareció lo que esa decisión no había mirado. El brazo apoya en una
mesa, y **el vaso se toma y se deposita sobre esa misma mesa**: es la referencia física del sistema y
no hace falta ninguna plataforma auxiliar. Con el vaso en la mesa, la caja deja de ser solo un
pedestal y pasa a ser un **obstáculo**: todo lo que quede a menos de su radio es inalcanzable, porque
el brazo chocaría contra su propia base.

Una caja de 25 × 25 cm tiene un radio de esquina de 177 mm. Eso deja el radio útil del brazo, a la
altura de agarre, en 262 a 293 mm: **31 mm**.

## Problema

Cómo satisfacer el criterio de vuelco sin que la base se coma el espacio de trabajo.

## Opciones Consideradas

### Opción A — Dejar la caja de 25 × 25 cm

- **Descripción**: no tocar nada; el vaso se apoya en la mesa y se acepta el espacio de trabajo que
  quede.
- **Ventajas**: ninguna decisión nueva; la fuente alcanza como lastre sin agregar nada.
- **Desventajas**: **31 mm de radio útil**. Como los dos puntos de la tarea se separan girando la
  base, ese recorrido radial funciona como margen de tolerancia para apoyar el vaso, y 31 mm es
  menos de lo que se puede garantizar apoyando un vaso a mano.
- **Evidencia**: barrido de la sección 6 del cuaderno de cinemática.
- **Costo**: nulo.

### Opción B — Apoyar el vaso en plataformas a la altura de la tapa

- **Descripción**: dos plataformas de unos 100 mm junto a la caja, de modo que el vaso quede a la
  altura de la tapa. Es lo que el cuaderno de dimensionamiento sugería.
- **Ventajas**: el mejor espacio de trabajo de todas las opciones, 121 mm de radio útil, sin tocar la
  mecánica.
- **Desventajas**: agrega dos piezas que no son parte del robot, y la demostración deja de ser «toma
  un vaso de la mesa» para ser «toma un vaso de una plataforma». Además la tapa **no llega** hasta
  donde el brazo alcanza: las plataformas serían mobiliario inventado para que el cálculo cierre.
- **Costo**: dos piezas impresas o de madera.

### Opción C — Reducir la caja a lo justo para la fuente y agregar lastre

- **Descripción**: la caja se dimensiona por la fuente —150 × 86 × 140 mm en formato PS/2— y queda en
  **164 × 154 × 100 mm**. El radio baja, así que el criterio de vuelco pide más masa, y esa masa se
  agrega con una chapa de acero atornillada al piso de la caja.
- **Ventajas**: el obstáculo baja de 177 a **112 mm de radio**, y el radio útil pasa de 31 a
  **90 mm**. El vaso se apoya en la mesa, sin mobiliario auxiliar.
- **Desventajas**: hay que conseguir y mecanizar una chapa; la base queda más pesada y con menos
  huella, lo que la hace más sensible a un empujón lateral aunque cumpla el criterio.
- **Evidencia**: con `R = 77 mm` —la semidimensión menor, que es el peor caso de vuelco— hacen falta
  **2,33 kg**. Una fuente ATX pesa entre 1,2 y 2,0 kg, de modo que faltan entre 0,33 y 1,13 kg: una
  chapa de acero de 164 × 154 mm y **entre 2 y 6 mm** de espesor.
- **Costo**: un recorte de chapa.

### Opción D — Bajar el pedestal de 90 mm

- **Descripción**: acercar el hombro a la mesa reduciendo el pedestal sobre la tapa.
- **Ventajas**: con la caja grande, bajarlo de 90 a 50 mm lleva el radio útil de 31 a 49 mm.
- **Desventajas**: no alcanza por sí sola, y toca una cota de la estructura. El mínimo mecánico es de
  unos 50 mm, porque la rueda de 60 dientes del hombro mide 90 mm de diámetro.
- **Costo**: rediseño del soporte.

## Comparativa Resumida

| Criterio | A: caja 25 × 25 | B: plataformas | C: caja mínima | D: bajar pedestal |
|---|---|---|---|---|
| Radio útil a la altura de agarre | 31 mm | 121 mm | **90 mm** | 49 mm |
| El vaso se apoya en | la mesa | una plataforma | **la mesa** | la mesa |
| Piezas que agrega | ninguna | dos plataformas | **una chapa** | ninguna |
| Toca la mecánica ya documentada | no | no | la caja | el soporte |
| Cumple el vuelco | sí, sin lastre | sí, sin lastre | **sí, con lastre** | sí, sin lastre |

## Decisión

Se adopta la **opción C**. La caja base pasa a medir **164 × 154 × 100 mm**, dimensionada por la
fuente, y lleva una **chapa de acero de 6 mm** atornillada al piso, que es el espesor necesario con el
extremo liviano del rango de masas de una fuente ATX.

| | |
|---|---|
| Caja | 164 × 154 × 100 mm, paredes de 7 mm, piso y tapa de 5 |
| Radio de vuelco (peor caso) | 77 mm |
| Radio de esquina (el obstáculo) | 112 mm |
| Masa necesaria | 2,33 kg |
| Lastre | chapa de acero de 164 × 154 × 6 mm, ≈ 1,2 kg |
| Radio útil del brazo a la altura de agarre | 198 a 288 mm |

## Rationale

La opción B es la que más espacio de trabajo da, y se descarta igual. El motivo no es técnico sino de
honestidad del montaje: la tapa de la caja **no llega** hasta donde el brazo alcanza, así que esas
plataformas no son parte del robot, son mobiliario agregado para que el cálculo cierre. Un brazo que
sólo funciona si se le construye el escenario alrededor resuelve menos de lo que parece.

La opción A es la que menos trabajo da y la que peor resultado deja: 31 mm de tolerancia para apoyar
un vaso a mano es pedirle al operador una precisión que el resto del diseño evita deliberadamente —la
pinza autocentra justamente para no depender de eso.

La C invierte el planteo de [ADR-006](ADR-006-fuente-como-lastre-de-la-base): aquella decisión
satisfizo `m·R` subiendo **R**, porque era gratis; ahora que R tiene un costo —tapa el espacio de
trabajo— conviene subir **m**, que cuesta un recorte de chapa. La fuente sigue siendo el lastre
principal, así que la decisión de ADR-006 no se revierte, se refina.

Se acepta a sabiendas el peor criterio en huella: la base queda más chica y más pesada, de modo que un
empujón lateral la mueve más fácil. Cumple el criterio de vuelco con FS 1,5, que es lo que se exigía,
pero conviene no apoyarse en el brazo durante la demostración.

## Implicaciones

- **Positivas**: el radio útil se triplica, de 31 a 90 mm; el vaso se toma de la mesa sin mobiliario
  auxiliar; la caja usa menos filamento.
- **Negativas**: hay que conseguir y cortar una chapa; el conjunto pesa entre 2,3 y 3,2 kg; la caja
  reducida deja menos lugar interior para el cableado y el fusible.
- **Riesgos**:
  - *La fuente que se consiga pesa menos de lo previsto*. **Mitigación**: el espesor de la chapa se
    define después de pesarla; la tabla de la sección 5 del cuaderno da el espesor para cada masa.
  - *La caja reducida no entra el cableado, el capacitor y el portafusible*. **Mitigación**:
    verificarlo al modelar; si no entra, la salida es alargar la caja en la dirección larga, que es
    la que **no** fija el criterio de vuelco.
  - *Un empujón lateral mueve el conjunto*. **Mitigación**: pies de goma, y no apoyarse en la mesa
    durante la demostración.
- **Acciones**:
  - Pesar la fuente y recortar la chapa al espesor que corresponda (Matias).
  - Modelar la caja con el alojamiento de la chapa y la salida de cables (Matias).
  - Verificar que el capacitor, el fusible y el conector entren en el volumen reducido (Ariana).

## Consecuencias Observadas

Pendiente de implementación. El cálculo ya dejó dos erratas corregidas en el cuaderno de
dimensionamiento: `Z0 = 9 cm` no va de la mesa al hombro sino que es el pedestal sobre la tapa, y la
frase «la caja levanta el hombro unos 12,5 cm» confunde el radio de la caja con su altura.

## Alternativas Futuras

Si al modelar la caja reducida no entraran los componentes, la salida es alargarla en la dirección
de 154 mm, que no es la que fija el criterio de vuelco —ese lo fija la semidimensión menor— y que
además es perpendicular al brazo en la pose de trabajo. La señal sería un problema de armado, no de
alcance.

## Referencias

- `Cinematica_brazo.ipynb`, secciones 5 y 6.
- [Cinemática por Denavit-Hartenberg](Denavit-Hartenberg) — verificación independiente de la
  cadena sobre la que se mide el obstáculo.
- `Dimensionamiento_brazo.ipynb`, sección 10 — el criterio de vuelco original.
- Informe de Avance 1, requerimiento 3.3.8.

## Historial

| Fecha | Cambio | Autor |
|---|---|---|
| 2026-10-17 | Creación | Matias Lopez |
| 2026-10-31 | El recorrido radial de la opción adoptada pasa de 91 a **90 mm**: el barrido que lo produjo aceptaba poses a ±1 mm de la altura de agarre. La decisión no cambia | Matias Lopez |
