# Carrito SMD (Carrito Don Julio, versión 2S) — PRELIMINAR

Proyecto KiCad 10 (abrir `proyecto/carrito_smd.kicad_pro`). Sustituye a las placas rev D / rev E.

## Qué es
- Auto RC / Bluetooth sobre el chasis **GT-RC S V1.1**: placa en forma de H 97.5 x 92 mm,
  4 agujeros M3 sobre los postes del chasis.
- Batería **LiPo 2S** (XT30) con cargador **BQ25887** por **USB-C** (balanceo por JST-XH).
  El USB-C también programa el ESP32 (USB nativo).
- **ESP32-S3-WROOM-1** (Bluetooth / Wi-Fi), antena en el borde delantero.
- Motor DC con **DRV8874** (puente H integrado): límite 3.5 A NORMAL / **5.5 A SPORT**
  (el ESP32 lo conmuta con Q2 sobre VREF). Servo de dirección 9 g a 5 V.
- Luces con 2 x **BTS723GW**: faros blancos, traseras rojas, **luces rojas Sport** y freno.
- Botón **SPORT**, RESET, BOOT y LED de estado.
- Piezas del profesor: AP63203WU, APH0630T4R7M, MBRA340T, 1N5819HW, SMF24CA, SMF3.3,
  BTS723GW, ESD5Z3.3T.

## Estado (2026-12-10)
- Esquemático: 5 hojas, ERC 0 errores. PDF en `documentacion/`.
- PCB: 4 capas (F.Cu señales + GND, In1 plano GND, In2 señales + VBAT_SW, B.Cu señales + GND),
  componentes solo arriba. **100 % ruteada**: DRC 0 errores, 0 sin conectar, paridad 0.
- Reglas: separación 0.2 mm en todas las clases, pista mín. 0.1 mm (solo en la bomba de carga
  de U5), vías de señal 0.4/0.2 mm y de potencia 0.8/0.4 mm (aptas JLCPCB 4 capas).
- Ruteo limpiado: las pistas de potencia se ensancharon dejando 0.3 mm de aire donde cabía,
  y se quitaron los estrechamientos (MOT_A/B >= 0.3 mm, VBAT_SW >= 0.3 mm, +5V a 0.5 mm).
  Siguen algo finos tramos de VBUS y +BATT junto al cargador por falta de espacio.
- Quedan 117 avisos de serigrafía (texto sobre cobre o solapado), sin limpiar todavía.
- Verificar en el visor 3D la orientación del XT30, del USB-C y del interruptor SW1.
- Limitación conocida: el BTS723GW necesita Vbb >= 7.0 V; con la 2S casi vacía las luces
  pueden apagarse.

## Fabricación
`fabricacion_PRELIMINAR/` — **NO FABRICAR**: la placa está ruteada pero falta la revisión técnica y tu aprobación.
