# Reloj digital con 74LS90, 74LS47 y NE555

Reloj digital de 24 horas hecho con circuitos integrados TTL, sin microcontrolador.

![Esquema parte 1](esquema-parte1.png)
![Esquema parte 2](esquema-parte2.png)

[Esquema completo en PDF](reloj-digital-esquema.pdf)

## Cómo funciona
- El NE555 genera los pulsos de reloj (≈[frecuencia calculada] Hz).
- Cada 74LS90 cuenta en BCD y cada 74LS47 decodifica la salida para su display de 7 segmentos.
- Los contadores de segundos y minutos reinician a 6 en las decenas (QB y QC a R0), y las horas reinician al llegar a 24.
- SW2 y SW3 aceleran los minutos (unidades y decenas) para ajustar la hora.
- En el esquema los displays están ordenados de segundos (arriba) a horas (abajo), por cómo acomoda los componentes Circuit Wizard.

## Materiales
- [lista: 1x NE555, 6x 74LS90, 6x 74LS47, 6 displays, resistencias, etc.]

## Resultado
[link o foto/video del reloj funcionando]

## Problemas y solución
[el problema del tercer display al llegar a 6 y cómo lo resolviste]
