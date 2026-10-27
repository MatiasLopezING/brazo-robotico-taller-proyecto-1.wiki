# Registro de decisiones

Cada decisión técnica significativa del proyecto está documentada como un **ADR** (*Architecture
Decision Record*): qué se decidió, por qué, qué alternativas se descartaron y con qué evidencia. No
son documentación del sistema, sino el registro de por qué el sistema es así.

Un ADR **no se borra ni se reescribe** una vez aceptado. Si la decisión cambia, se marca `Deprecada`
y se escribe uno nuevo que la reemplaza, con referencia cruzada entre los dos.

## Índice

| ADR | Decisión | Estado | Fecha | Afecta |
|---|---|---|---|---|
| [001](ADR-001-transmision-por-engranajes) | Interponer un par de engranajes impresos entre cada servomotor y su articulación | Aceptada | 2026-09-28 | mecánica, alimentación, firmware |
| [002](ADR-002-riel-de-5v-sin-convertidor) | Alimentar desde el riel de +5 V de una fuente ATX, sin convertidor | Aceptada | 2026-09-28 | alimentación, mecánica |
| [003](ADR-003-geometria-y-carga-de-diseno) | Eslabones de 12 cm, alcance 32,5 cm y carga de diseño de 145 g | Aceptada | 2026-10-02 | mecánica, requerimientos |
| [004](ADR-004-mando-y-muneca-asistida) | Dos joysticks de dos ejes, con la muñeca calculada por firmware | Aceptada | 2026-10-02 | mando, firmware, esquemático |
| [005](ADR-005-joystick-como-velocidad) | Mapear el joystick a velocidad y no a posición absoluta | Aceptada | 2026-10-02 | firmware |
| [006](ADR-006-fuente-como-lastre-de-la-base) | Usar la fuente de computadora como lastre de la base | Aceptada | 2026-09-28 | mecánica, montaje |
| [007](ADR-007-pines-segun-sapi-servo) | Asignar los pines al mapa nativo de `sapi_servo` | Aceptada | 2026-10-03 | esquemático, firmware, circuito impreso |
| [008](ADR-008-pinza-con-mordaza-en-v) | Pinza de dedos pivotantes con mordaza en V de 120° | Aceptada | 2026-10-17 | pinza, firmware, materiales |
| [009](ADR-009-base-reducida-con-lastre) | Reducir la caja base al mínimo y completar el vuelco con lastre | Aceptada | 2026-10-17 | mecánica, materiales, espacio de trabajo |
| [010](ADR-010-ventanas-de-recorrido) | Ubicación de las ventanas de recorrido del hombro y del codo | Aceptada | 2026-10-17 | mecánica, firmware, montaje |
| [011](ADR-011-cinematica-inversa-cerrada) | Cinemática inversa en forma cerrada, y rechazo de los puntos inalcanzables | Aceptada | 2026-10-27 | firmware, operación |

## Cómo se relacionan

ADR-001 es la decisión raíz: sin la transmisión, ni la geometría de ADR-003 ni la alimentación de
ADR-002 son posibles.

```
ADR-001  transmisión por engranajes
   ├── habilita ──► ADR-002  riel de 5 V sin convertidor
   ├── habilita ──► ADR-003  eslabones de 12 cm y 145 g de carga
   └── exige ─────► trabajo en ángulos de articulación (firmware)

ADR-002 ──► ADR-006  la fuente, ya comprada, hace de lastre

ADR-004  muñeca asistida
   ├── exige ─────► 270° de recorrido en la muñeca (ADR-001)
   └── acompaña ──► ADR-005  joystick como velocidad

ADR-007  pines según sapi_servo  ──► condiciona el rutado del circuito impreso

ADR-008  pinza con mordaza en V
   ├── corrige ───► el par y la corriente de la pinza de ADR-001 y ADR-002
   └── fija ──────► la altura de agarre que usan ADR-009 y ADR-010

ADR-009  base reducida con lastre
   ├── refina ────► ADR-006: la fuente sigue siendo el lastre, pero la caja se achica
   └── habilita ──► el espacio de trabajo de ADR-010

ADR-010  ventanas de recorrido
   ├── ubica ─────► los 60° y 120° que ADR-001 dejó como cantidades
   ├── corrige ───► la justificación de los 200 mm de ADR-003
   └── deja ──────► una sola rama útil en la inversa de ADR-011

ADR-011  cinemática inversa cerrada
   ├── habilita ──► memorizar posiciones y automatizar la demostración
   └── hereda ────► de ADR-004 la pinza horizontal, y de ADR-005 el rechazo en vez de saturar
```

## Formato

Los ADR siguen la plantilla que espera la cátedra: contexto, problema, opciones consideradas con su
evidencia, comparativa, decisión, *rationale*, implicaciones, consecuencias observadas, alternativas
futuras y referencias. Las opciones descartadas se escriben en su mejor versión, no como hombres de
paja, y **todo número tiene origen**: una hoja de datos con modelo, una medición con su método, o un
cálculo con su fórmula.

Un ADR es una **foto fechada**: deja escritas las cifras que se tenían el día de la decisión. Si
un cálculo posterior las corrige, el ADR no se reescribe —se anota en su Historial y el número
vigente queda en las páginas de diseño, que sí se mantienen al día. Eso ya pasó tres veces: ADR-008
corrigió el par de la pinza que ADR-001 y ADR-002 daban por bueno, ADR-009 redujo la caja que
ADR-006 había dimensionado al revés, y ADR-010 corrigió la justificación de los 20 cm de ADR-003.
