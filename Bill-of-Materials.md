## Introduction

This is a bill of materials for the Atom Noise Killer (version 3) board.

Latest schematics are here:
- [(github)](https://github.com/hoglet67/AtomRamAndNoiseKiller/blob/master/kicad/v3/AtomRamAndNoiseKiller.pdf)
- [(raw.githack.com)](https://rawcdn.githack.com/hoglet67/AtomRamAndNoiseKiller/8cf9a59e428b49e54b07730d826fd43220c7321f/kicad/v3/AtomRamAndNoiseKiller.pdf)

## Resistors

All resistors are standard metal film (0.3W or 0.6W) 1%

E.g. Multicomp MCMF series from Farnell

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 270R  | [Farnell 2401738](https://uk.farnell.com/multicomp/mcmf006ff2700a50/res-270r-1-600mw-axial-metal-film/dp/2401738) | 1 | R1 | min order 10 |
| 1K0  | [Farnell 2401753](https://uk.farnell.com/multicomp/mcmf006ff1001a50/res-1k-1-600mw-axial-metal-film/dp/2401753) | 1 | R2 | min order 10 |
| 10K | [Farnell 2401780](https://uk.farnell.com/multicomp/mcmf006ff1002a50/res-10k-1-600mw-axial-metal-film/dp/2401780) | 1 | R3 | min order 10  |

## Capacitors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 0.1uF multi layer axial ceramic| [Farnell 2860037](https://uk.farnell.com/vishay/a104m15x7rf5taa/cap-0-1-f-50v-20-x7r/dp/2860037) | 5 | C1-5  | min order 10 |
| 10uF >16V radial electrolytic | [Farnell 2917914](https://uk.farnell.com/panasonic/eca2am100i/cap-10uf-100v-alu-elec-radial/dp/2917914) | 1 | C6 | min order 5 |
| 100pF ceramic | [Farnell 2860076](https://uk.farnell.com/vishay/k101j10c0gf5uh5/cap-100pf-50v-5-c0g-np0/dp/2860076) | 2 | C7-8 | min order 5 | 
## Semiconductors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| SN74HCT14N |[Farnell 9591850](https://uk.farnell.com/texas-instruments/sn74hct14n/hex-schmitt-trigger-inv-74hct14/dp/9591850) | 1 | U1 | min order 5 | 
| SN74HCT08N | [Farnell 9591796](https://uk.farnell.com/texas-instruments/sn74hct08n/quad-2-input-and-74hct08-dip14/dp/9591796)| 1 | U2 | min order 5 | 
| SN74HCT245N | [Farnell 9591931](https://uk.farnell.com/texas-instruments/sn74hct245n/ic-bus-transceiver-octal-74hct245/dp/9591931) | 1 | U3 | | 
| SN74HCT573N | [Farnell 9592091](https://uk.farnell.com/texas-instruments/sn74hct573n/ic-octal-d-type-latch-74hct573/dp/9592091)| 1 | U4 | min order 5| 
| AS6C62256-55PCN | [Farnell 2253656](https://uk.farnell.com/lyontek/ly62256pl-55lli/sram-256k-32kx8-2-7-5-5v-28pdip/dp/2253656)<br/>[RS 053-8148](https://uk.rs-online.com/web/p/sram/0538148)| 1 | U5 | RS is cheaper<br/>but min order 2| 

## Sockets / Connectors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 14 pin IC socket | [Farnell 1103845](https://uk.farnell.com/multicomp/2227mc-14-03-10-f1/socket-ic-dil-0-3-14way/dp/1103845)| 2 |  | Min order 5 |
| 20 pin IC socket | [Farnell 1103848](https://uk.farnell.com/multicomp/2227mc-20-03-07-f1/socket-ic-dil-0-3-20way/dp/1103848) | 2 | | Min order 5 |
| 28 pin 0.6" IC socket | [Farnell 1103852](https://uk.farnell.com/multicomp/2227mc-28-06-07-f1/socket-ic-dil-0-6-28way/dp/1103852)| 1 | | |
| Precidip 20-way turned pin<br/>header strip | [Spiratronics](http://spiratronics.com/turned-pin-single-row-header-plug-20-way.html)| 3 | J1-6 | cut as required<br/>2x 3 pin<br/>2x 9 pin<br/>2x 10 pin | 
| Precidip 64-way turned pin<br/>socket strip | [Farnell 2839818](https://uk.farnell.com/preci-dip/310-87-164-41-001101/connector-rcpt-64pos-1row-2-54mm/dp/2839818) | 1 | J1-6 | cut as required |
| 1x3 way straight male 0.1" header | [Farnell 1593412](https://uk.farnell.com/multicomp/2211s-03g/header-1-row-vert-3way/dp/1593412)| 2 | LK1-2 | min order 50 |
| 1x2 way straight male 0.1" header | [Farnell 1593411](https://uk.farnell.com/multicomp/2211s-02g/header-1-row-vert-2way/dp/1593411)| 1 | LK3 | min order 50 |
| 1x5 way straight male 0.1" header | [Farnell 1593414](https://uk.farnell.com/multicomp/2211s-05g/header-tht-vertical-2-54mm-5way/dp/1593414) | 2 | LK4 | min order 50 |
| 0.1" jumper | [Farnell 3226076](https://uk.farnell.com/multicomp/2211s-05g/header-tht-vertical-2-54mm-5way/dp/3226076) | 4 | LK1-4 | min order 100 |

Note: The Precidip turned-pin socket strip is intended to be used to raise the height of the Noise Killer board, so that it comfortably clears the 6847. Alternatively, you can use additional turned pin IC sockets for this purpose.