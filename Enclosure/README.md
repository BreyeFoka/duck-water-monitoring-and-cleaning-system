# Enclosure

A two-part 3D-printed box for the controller electronics: a base that screws flat to a post or wall near the pond, and a lid with a gasket groove.

| File | Use |
| --- | --- |
| `duck_pond_enclosure.sc` | SolidCraft source, fully parametric |
| `duck_pond_enclosure.3mf` | Ready to slice: base and lid already lie on their print faces |
| `duck_pond_enclosure.step` | For other CAD programs |

## Base (150 × 110 × 60 mm, 3 mm walls)

- Standoffs (6 mm tall, 2.5 mm pilot holes) for the ESP32 DevKit, the 2-channel relay module and the LM2596 buck converter
- Six 12.5 mm holes for PG7 cable glands on the face that points down when mounted: 12 V in, pump, valve, turbidity sensor, high float, low float
- Two mounting tabs with 5.5 mm screw holes
- Four corner bosses with 4.2 mm holes for M3 heat-set inserts

## Lid (154 × 114 × 4 mm)

- 2 mm overhang on every side so rain runs off
- 2 × 1.5 mm groove underneath, over the wall, for a gasket cord
- 16 mm hole for the "CLEAN POND" push button, 8 mm hole for a 5 mm LED holder
- No buzzer hole, to keep water out; the buzzer is audible through the lid

## Before printing

The board hole spacings are common sizes, not measured from our boards. Check yours and change the parameters in SolidCraft if they differ:

| Parameter | Default | What it is |
| --- | --- | --- |
| `esp_hx`, `esp_hy` | 47 × 23.5 mm | ESP32 hole spacing |
| `relay_hx`, `relay_hy` | 44.5 × 33.5 mm | Relay module hole spacing |
| `buck_hx`, `buck_hy` | 30 × 16 mm | Buck converter hole spacing (two diagonal holes) |
| `esp_x/y`, `relay_x/y`, `buck_x/y` | | Board positions |
| `L`, `W`, `H`, `wall` | 150, 110, 60, 3 mm | Box size and wall thickness |
| `n_gland`, `gland_sp`, `gland_d` | 6, 21 mm, 12.5 mm | Cable glands |

Print in PETG or ASA. PLA softens and breaks down in the sun.

## Hardware

- 6 × PG7 cable glands
- 4 × M3 heat-set inserts and 4 × M3 × 8 screws for the lid
- 2 mm rubber or foam gasket cord (about 50 cm)
- 16 mm waterproof push button
- 5 mm LED panel holder
- M2.5 screws for the boards
- 2 screws to mount the box
