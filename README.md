# version-hand
The version-hand is a Planck style keyboard with 2x 2u keys in the center. It is intended to be a hand-wired keyboard.
The version-hand uses an RP2040 Promicro and qmk firmware.
There are 47 keys with the switches being the Akko Creamy Cyan.

## Wiring Diagram

This is a rough wiring diagram connecting the GPIO pins to the key matrix. The rows start from 0 and end at 11 while the columns are numbered 0 to 3.

<img width="978" height="704" alt="Wiring diagram" src="https://github.com/user-attachments/assets/d81ad249-fd4d-42b5-a6c6-023876822dec" />


## CAD

The case is divided into two pieces, with a base and a 3mm plate. There is a small gap made in the base in the center to accomodate the RP2040 board.

#### Plate with switches

### Top view

<img width="939" height="392" alt="image" src="https://github.com/user-attachments/assets/ac281a05-1a0c-476e-8426-a0725bbc1dff" />

### Base

#### Side view 

<img width="965" height="657" alt="image" src="https://github.com/user-attachments/assets/9870b534-4d05-410d-be63-29eb5b45748c" />

#### Top view

<img width="937" height="409" alt="image" src="https://github.com/user-attachments/assets/8e8b9e6e-9aad-479a-8e39-c331b921c714" />

### Assembly

#### Side view

<img width="1124" height="642" alt="image" src="https://github.com/user-attachments/assets/307f8162-6079-41fb-b6c2-818b6a583a53" />

#### Top view

(There are 1u keycaps used, which will be replaced by 2u in the build.)
<img width="913" height="370" alt="image" src="https://github.com/user-attachments/assets/d920fd34-8007-4845-8210-34901de23ae2" />

## Firmware

The version-hand uses QMK firmware. The firmware is not fully developed, as layers will require further testing.

A sample firmware has been included in the repository.

## Bill of Materials

| MPN | Quantity | Unit Price (USD) | Ext. Price (USD) | Link |
|---|---:|---:|---:|---|
| ProMicro RP2040 | 1 | $3.23 | $3.23 | https://robu.in/product/promicro-rp2040-blackboard-proxy/ |
| 1N4148 Diodes | 60 | $0.044 | $2.63 | https://robu.in/product/1n4148-onsemi-100v-1v10ma-4ns-200ma-do-35-switching-diodes-rohs/ |
| 24 AWG Solid Core Black Insulated Wire | 5 | $0.10 | $0.52 | https://robu.in/product/24-awg-solid-core-insulated-wire-pvc/ |
| 24 AWG Solid Core Red Insulated Wire | 5 | $0.10 | $0.52 | https://robu.in/product/24-awg-solid-core-insulated-wire-pvc-red/ |
| Akko Creamy Cyan Switches (Pack of 45) | 1 | $13.57 | $13.57 | https://stackskb.com/store/akko-creamy-cyan-switch-pack-of-45-pre-order/ |
| Black DSA Keycaps (1u) (Pack of 10) | 5 | $1.78 | $8.88 | https://neomacro.in/products/dsa-blank-keycaps?variant=51613911744790 |
| Black DSA Keycaps (2u) (Pack of 2) | 1 | $0.94 | $0.94 | https://neomacro.in/products/dsa-blank-keycaps?variant=51613911843094 |
| Gateron Banana Jelly Switch (Pack of 10) | 1 | $2.30 | $2.30 | https://neomacro.in/products/gateron-banana-jelly-switch?_pos=6&_sid=c3a147fde&_ss=r |
| 3mm Laser Cut Acrylic Plate from Robu | 1 | $2.33 | $2.33 | https://robu.in/product/online-laser-cutting-service/ |
| Shipping Charges | — | $2.00 | $2.00 | — |
| **Total** | | | **$36.92** | |
