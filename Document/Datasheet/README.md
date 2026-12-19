# Datasheet & Documentation Index — RTC6705_VTX

Index des documentations techniques des composants clés du module **RTC6705_VTX** (30 × 30 mm, trous crénelés au pas de 2,54 mm, 4 couches, montage face TOP).

| Composant | Rôle | Fabricant | MPN | LCSC | Fichier local / Statut |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `U5` | Émetteur FM 5,8 GHz (+13 dBm, sans PA externe) | RichWave | `RTC6705` | *(sourcing manuel)* | [`RTC6705-DST-001.pdf`](./RTC6705-DST-001.pdf) |
| `U5` | Guide de programmation SPI (registre 25 bits) | RichWave | `RTC6705` | — | [`RTC6705RTC6715_Programming_Guide.pdf`](./RTC6705RTC6715_Programming_Guide.pdf) |
| `U4` | Contrôleur OSD monochrome PAL/NTSC | ZHONGKEWEI | `AT7456E` | `C82351` | Compatible MAX7456 (HTSSOP-28-EP, 5 V) |
| `U1` | Microcontrôleur Cortex-M0+ (64 MHz, 64 Ko Flash) | STMicroelectronics | `STM32G031G8U6` | `C432211` | UFQFPN-28 (4×4 mm) |
| `U2`, `U3` | LDO 3,3 V faible bruit (250 mA, 6,5 µVrms) | Texas Instruments | `LP5907MFX-3.3/NOPB` | `C80670` | SOT-23-5 |
| `FL1` | Filtre passe-bande RF 5,15–5,925 GHz (50 Ω) | TDK | `DEA165538BT-2208F1` | `C3155527` | SMD-4P (1,6×0,8 mm) |
| `J4` | Connecteur RF miniature 50 Ω (option sélecteur) | Hirose (HRS) | `U.FL-R-SMT-1(80)` | `C88374` | SMD U.FL / IPEX MHF1 |
| `Y1` | Quartz 27 MHz (AT7456E, `C_L = 12 pF`) | YXC | `X322527MOB4SI` | `C70595` | SMD3225-4P |
| `Y2` | Quartz 8 MHz (RTC6705) | YXC | `X32258MSB4SI` | `C2682774` | SMD3225-4P |
| `FB1`–`FB4` | Perles ferrite 600 Ω @ 100 MHz, 300 mA | Murata Electronics | `BLM15AG601SN1D` | `C76884` | 0402 |
| `L1` | Self RF bias-tee 15 nH bobinée | Murata Electronics | `LQW15AN15NJ00D` | `C94079` | 0402 |
| `SH1` | Cage de blindage RF (13,66×12,70 mm) | Laird Technologies | `BMI-S-201-F` | *(sourcing manuel)* | CMS |

## Datasheets additionnelles (options PA externes)

| Composant | Rôle | Fabricant | Fichier local |
| :--- | :--- | :--- | :--- |
| `RTC6659E` | Amplificateur de puissance (PA) RF 5,8 GHz | RichWave | [`RTC6659E-RichWave.pdf`](./RTC6659E-RichWave.pdf) |
| `HMC406` | Amplificateur de puissance (PA) RF 5,8 GHz | Hittite / Analog Devices | [`hmc406.pdf`](./hmc406.pdf) |

## Schémas et documents de référence (`../Reference/`)

| Fichier | Description |
| :--- | :--- |
| [`cq-tv260.pdf`](../Reference/cq-tv260.pdf) | Numéro 260 de la revue *CQ-TV* (document de référence radioamateur / TV, 3,9 Mo). |
| [`VTX 6705 Schematic v106.pdf`](../Reference/VTX%206705%20Schematic%20v106.pdf) | Schéma de référence d'un émetteur vidéo (VTX) basé sur RTC6705 (v1.06). |
| [`5.8G发射RTC6705原理图.pdf`](../Reference/5.8G发射RTC6705原理图.pdf) | Schéma de référence d'émission 5,8 GHz autour du RTC6705 (PDF chinois). |
| [`105355ij55nzn2flj3tl74.png`](../Reference/105355ij55nzn2flj3tl74.png) | Capture de schéma de référence RTC6705 (entrées vidéo/audio, quartz 8 MHz, adaptation RF et filtre). |
| [`schematic_full.png`](../Reference/schematic_full.png) | Schéma de référence RichWave autour du RTC6701 (2,4 GHz, `RT9167A-33PB`, filtre `LF2012-B2R4FAA`). |
| [`PXL_20250110_053416430.MP~2.jpg`](../Reference/PXL_20250110_053416430.MP~2.jpg) | Photo d'un schéma de référence RTC6705 5,8 GHz en mode SPI (`NA_RTC6705`, `RT9167A-33PB`, filtre `LF2012-B5R5FAA`, 5,8 Mo). |
