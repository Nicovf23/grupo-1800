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
  componentes solo arriba. DRC **0 errores**, paridad esquemático-PCB 0.
- **Falta**: 5 conexiones por rutear a mano (C8-U1 BTST, R6-U1 MID, I2C_SCL a U1,
  MOT_nFAULT a U5, MOT_B U5-J4) y unir 11 islas de GND. Avisos de serigrafía sin limpiar.
- Sin cosido de vías GND en rejilla (quitado a pedido); los vertidos GND de F.Cu/B.Cu se unen
  al plano In1 por los pads y pocas vías.
- Verificar en el visor 3D la orientación del XT30, del USB-C y del interruptor SW1.
- Limitación conocida: el BTS723GW necesita Vbb >= 7.0 V; con la 2S casi vacía las luces
  pueden apagarse.

## Fabricación
`fabricacion_PRELIMINAR/` — **NO FABRICAR**: la placa aún no está terminada ni revisada.
