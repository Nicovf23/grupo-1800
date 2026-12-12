# Carrito SMD (Carrito Don Julio, versión 2S) — APROBADO PARA FABRICAR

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

## Estado (2026-12-12)
- Esquemático: 5 hojas, ERC 0 errores. PDF en `documentacion/`.
- PCB: 4 capas (F.Cu señales + GND, In1 plano GND, In2 señales + VBAT_SW, B.Cu señales + GND),
  componentes solo arriba. **100 % ruteada**: DRC 0 errores, 0 sin conectar, paridad 0.
- Reglas: separación 0.2 mm en todas las clases, pista mín. 0.1 mm (solo en la bomba de carga
  de U5), vías de señal 0.4/0.2 mm y de potencia 0.8/0.4 mm (aptas JLCPCB 4 capas).
- Ruteo limpiado: las pistas de potencia se ensancharon dejando 0.3 mm de aire donde cabía,
  y se quitaron los estrechamientos (MOT_A/B >= 0.3 mm, VBAT_SW >= 0.3 mm, +5V a 0.5 mm).
  Siguen algo finos tramos de VBUS y +BATT junto al cargador por falta de espacio.
- Serigrafía limpia: 36 referencias recolocadas; 14 ocultas en la zona más densa (siguen en F.Fab).
  Solo quedan 7 avisos `silk_edge_clearance`: el contorno de los conectores que llegan al borde
  (XT30, USB-C, ESP32, JST balanceo); es lo esperado, el fabricante recorta esa serigrafía.
- Corregida la polaridad marcada del XT30 (J1): "+" junto al pin 1 (BATT_RAW), "-" junto al pin 2 (GND).
- Revisión 3D/mecánica: XT30 con la boca hacia el borde izquierdo, USB-C con la boca en el borde
  izquierdo (0.5 mm hacia dentro), palanca de SW1 sobresaliendo del borde inferior.
  KiCad no trae modelo 3D del XT30PW-M, del USB-C HRO TYPE-C-31-M-12 ni del JST-VH (J4): en el 3D
  se ven sin cuerpo. **Comprobar con la pieza física** que el pin 1 del XT30 es el "+".
- Limitación conocida: el BTS723GW necesita Vbb >= 7.0 V; con la 2S casi vacía las luces
  pueden apagarse.

## Fabricación
`fabricacion/carrito_smd_gerbers.zip` — gerbers + taladros, **aprobado para fabricar el 2026-12-12**
(DRC 0 errores, 0 sin conectar, paridad 0; ERC 0 errores).
- Pedir: 4 capas, 1.6 mm, 97.5 x 92 mm. Vías de 0.2 mm de taladro y pista mínima 0.1 mm (bomba de
  carga de U5): dentro de lo que admite JLCPCB en 4 capas.
- Antes de soldar: confirmar con la pieza física que el pin 1 del XT30 (J1) es el "+".
