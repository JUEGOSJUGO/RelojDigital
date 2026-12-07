# Reloj digital con 74LS90, 74LS47 y NE555

Reloj digital de 24 horas hecho con circuitos integrados TTL, sin microcontrolador.

[Esquema completo en PDF](RelojDigital.pdf)

## Cómo funciona

- El NE555 genera los pulsos de reloj. Con R8 = 4.7 kΩ, R7 = 100 kΩ y C1 = 10 µF: $f = \frac{1.44}{(R_8 + 2R_7)\,C_1} \approx 0.7\ \text{Hz}$
- Cada 74LS90 cuenta en BCD y cada 74LS47 decodifica la salida para su display de 7 segmentos.
- Los contadores de segundos y minutos reinician a 6 en las decenas (QB y QC a R0), y las horas reinician al llegar a 24.
- SW2 y SW3 aceleran los minutos (unidades y decenas) para ajustar la hora.
- En el esquema los displays están ordenados de segundos (arriba) a horas (abajo), por cómo acomoda los componentes Circuit Wizard.

<!--
## Materiales
(pendiente)

## Resultado
(pendiente: foto o video del reloj funcionando)

## Problemas y solución
(pendiente)
-->
