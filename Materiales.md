# Materiales

Fuente: [`ListaMateriales.pdf`](https://github.com/MatiasLopezING/brazo-robotico-taller-proyecto-1/blob/main/Informe_de_avance/ListaMateriales.pdf).

Criterio general: **componentes de adquisición en plaza local y de reposición sencilla**
(requerimiento 3.3.10). Los componentes sin código de parte son genéricos: su valor eléctrico ya
está fijado por los cálculos, de modo que la elección del modelo comercial no altera el diseño.

| Componente | Código | Valor / característica | Formato | Cant. | De dónde sale el valor |
|---|---|---|---|---|---|
| Placa de desarrollo | EDU-CIAA-NXP | LPC4337, núcleos ARM Cortex-M4 y M0 | placa con tiras P1 y P2 | 1 | requerimiento 3.3.1 |
| Servomotor | MG996R | 11 kg·cm a 6 V; 9,5 kg·cm a 4,89 V, que es la tensión de trabajo; 55 g | caja estándar de radiocontrol | 5 | ya adquiridos; dato fijo del diseño |
| Módulo de joystick | KY-023 | dos potenciómetros de 10 kΩ y pulsador integrado | módulo con tira de pines | 2 | [ADR-004](ADR-004-mando-y-muneca-asistida) |
| Pulsador | OBSF-30 o equivalente | momentáneo, un contacto normal abierto | botón arcade de 30 mm, a presión en panel, faston 2,8 mm | 1 | tamaño elegido por estética junto a los joysticks y por montaje sin tuerca |
| Fuente de alimentación | Noga ATX-500 P4 | fuente ATX; se usa solo el riel de +5 V | caja ATX estándar, 150 × 86 × 140 mm | 1 | [ADR-002](ADR-002-riel-de-5v-sin-convertidor) y [ADR-006](ADR-006-fuente-como-lastre-de-la-base) |
| Chapa de lastre | — | acero, 164 × 154 × 6 mm, ≈ 1,2 kg | atornillada al piso de la caja | 1 | completa el criterio de vuelco con la caja reducida ([ADR-009](ADR-009-base-reducida-con-lastre)) |
| Engranajes rectos impresos | — | módulo 1,5 mm, ancho 12 mm, PETG; 20, 30 y 60 dientes | impresión 3D | 3 piezas distintas | [ADR-001](ADR-001-transmision-por-engranajes); el módulo sale de la verificación de Lewis |
| Capacitor electrolítico | — | 2200 µF, 16 V | radial | 1 | `C = I·Δt/ΔV` → 1500 µF, al valor comercial superior |
| Fusible y portafusible | — | 8 A, acción retardada | cartucho 5 × 20 mm | 1 | por encima del pico de 6,25 A y por debajo de lo que tolera el cable |
| Cable de potencia | — | sección 1,5 mm² | unipolar flexible | 2 m | caída ≤ 3 % a 4,74 A |
| Rodamientos y ejes | — | dos rodamientos y un eje por articulación transmitida | montaje sobre la estructura | 4 juegos | requerimiento de montaje: el brazo no cuelga del eje del servomotor |
| Dedos y sectores de la pinza | — | PETG; sectores de módulo 1,5 mm y 30 dientes | impresión 3D | 4 piezas | [ADR-008](ADR-008-pinza-con-mordaza-en-v) |
| Pastillas de agarre | — | TPU, 12 × 15 × 2 mm | lámina pegada a la mordaza | 4 | acotan la presión; μ queda dimensionado con 0,30, el valor del PETG, y lo que agregue el TPU —hasta 0,60— es margen, no hipótesis |
| Ejes de la pinza | — | acero M4, 22 mm | con arandela y tope | 2 | alto de mordaza + soporte + tope |

## Lo que la lista todavía no incluye

La lista cubre los componentes comprados, pero el cálculo mecánico usa además materiales que
conviene incorporar antes de la compra:

- **Perfil de aluminio en U de 20 × 10 mm** para los eslabones. El cálculo adopta una densidad lineal
  de 0,35 kg/m, que da 42 g por eslabón de 12 cm.
- **Tornillería y herrajes**, estimados en 10 g por articulación.
- **Filamento PETG** para los engranajes, la pinza y la caja-base de 164 × 154 × 100 mm.
- **Interruptor de encendido** para puentear `PS_ON` a masa, y el **conector polarizado** de entrada
  del bus.
- **Resistencia de carga mínima** de 10 Ω / 10 W, por si la fuente ATX no arranca sin consumo.

## Decisiones pendientes sobre materiales

| Decisión | Alternativas | Criterio |
|---|---|---|
| Recipiente definitivo | según el vaso que se consiga | debe pesar menos de 145 g con el líquido; se verifica en balanza antes de comprar el resto |
| Modelos comerciales de los genéricos | según disponibilidad local | el valor eléctrico está fijado; solo resta elegir el modelo disponible |
| Masa de la fuente | según la unidad que se consiga | define cuánto lastre de acero hay que agregar: con 1,2 kg hacen falta 6 mm de chapa, con 2,0 kg alcanzan 2 mm |
