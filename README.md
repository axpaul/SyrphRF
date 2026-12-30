# SyrphRF — Module VTX Analogique 5,8 GHz + OSD (30 × 30 mm)

[![KiLaunch Hardware CI](https://github.com/axpaul/SyrphRF/actions/workflows/kibot.yml/badge.svg)](https://github.com/axpaul/SyrphRF/actions/workflows/kibot.yml)

Module émetteur vidéo analogique 5,8 GHz compact (gamme `Bee` / `Wasp`) à **trous crénelés (*castellated holes*) au pas de 2,54 mm**, basé sur le **RTC6705** (sans PA externe, ~13 dBm / 20 mW), un contrôleur OSD **AT7456E** et un microcontrôleur **STM32G031G8U6**.

> **État du projet :** Phase 1 — **Schéma KiCad 10 complet & vérifié ERC** (routage PCB 4 couches à venir en Phase 2).

## Caractéristiques principales

- **Format :** 30 × 30 mm, PCB **4 couches** (`JLC04161H-7628`, impédance 50 Ω maîtrisée), assemblage **100 % face TOP** (face BOTTOM plate / plan de masse continu).
- **Émetteur RF :** RichWave `RTC6705` (QFN-40-EP), +13 dBm max (`PAOUT1` + `PAOUT2`), quartz 8 MHz (`C_L = 20 pF`), pilotage SPI 3 fils (25 bits), vidéo + **audio stéréo 6,0 / 6,5 MHz** (optionnel / DNP-friendly).
- **Filtrage & double sortie RF sans stub :** filtre passe-bande TDK `DEA165538BT-2208F1` (5,15–5,925 GHz) puis **sélecteur 0402** (`R44` 0 Ω peuplée → pad crénelé `RF_OUT` / `R45` 0 Ω DNP → connecteur `U.FL`).
- **OSD analogique :** `AT7456E` (HTSSOP-28-EP, compatible MAX7456), PAL/NTSC monochrome, quartz 27 MHz (`C_L = 12 pF`), sortie couplée DC vers le modulateur vidéo du RTC6705 + prise optionnelle `VID_OSD_OUT` (`R15` DNP).
- **MCU :** `STM32G031G8U6` (UFQFPN-28 4×4 mm, 64 MHz, horloge interne HSI16+PLL), `SPI1` vers OSD, SPI 3 fils avec résistances d'amortissement `100 Ω` vers RTC6705, `USART2` et `SWD` sortis sur pads crénelés (pas d'USB).
- **Alimentation propre (sans découpage sur le module) :** entrée `+5V` régulée (protection TVS `SMF5.0A`), rail `+5V_OSD` filtré ferrite (`FB1`), LDO faible bruit `LP5907MFX-3.3` dédié RF (`U2`, 6,5 µVrms) avec filtrage en étoile (`FB2` PA / `FB3` VCO / `FB4` DIG), et second LDO `LP5907MFX-3.3` dédié MCU (`U3`).

## Architecture des feuilles KiCad 10

| Feuille | Fichier | Contenu |
| :--- | :--- | :--- |
| Racine | [`SyrphRF.kicad_sch`](./SyrphRF.kicad_sch) | Vue hiérarchique globale, spécifications système et résumé du brochage |
| 01 | [`01_Power.kicad_sch`](./01_Power.kicad_sch) | Protection `+5V`, `PWR_FLAG` ERC, filtre `+5V_OSD`, LDOs `U2`/`U3` et filtrage RF en étoile |
| 02 | [`02_MCU.kicad_sch`](./02_MCU.kicad_sch) | `STM32G031G8U6`, reset, `BOOT0`, LED d'état, pull-ups OSD et résistances SPI |
| 03 | [`03_OSD.kicad_sch`](./03_OSD.kicad_sch) | `AT7456E`, quartz 27 MHz, couplage CVBS 75 Ω et sortie `VID_OSD` |
| 04 | [`04_RF_RTC6705.kicad_sch`](./04_RF_RTC6705.kicad_sch) | `RTC6705`, quartz 8 MHz, boucle PLL, vidéo, audio stéréo, BPF et sélecteur RF |
| 05 | [`05_Interfaces.kicad_sch`](./05_Interfaces.kicad_sch) | Brochage des 3 bords crénelés 2,54 mm (`J1`, `J2`, `J3`) et notes carte porteuse |

## Brochage des trous crénelés (pas 2,54 mm, vue TOP)

- **Bord Ouest (`J1`, 8 pins — Alim & Analogique) :** `1:+5V` · `2:GND` · `3:VID_IN` · `4:GND` · `5:AUD_L` · `6:AUD_R` · `7:GND` · `8:VID_OSD_OUT` *(optionnel)*
- **Bord Sud (`J2`, 8 pins — Numérique & Debug) :** `1:GND` · `2:UART_TX` · `3:UART_RX` · `4:SWDIO` · `5:SWCLK_BOOT0` · `6:NRST` · `7:GPIO1_SCL` · `8:GPIO2_SDA`
- **Bord Est (`J3`, 3 pins — RF isolé 50 Ω) :** `1:GND` · **`2:RF_OUT`** · `3:GND`
- **Bord Nord :** libre (dégagement pour la cage de blindage RF `BMI-S-201-F`).

> **Transition RF sur la carte porteuse :** router `RF_OUT` en guide d'onde coplanaire à plan de masse (`CPWG` 50 Ω) encadré par les masses `J3-1` / `J3-3` avec vias de couture (*via stitching*) et un léger dégagement de masse sous le demi-trou métallisé `J3-2`.

## Livrables & Documentation

- Schéma PDF complet : [`Document/SyrphRF-schematic.pdf`](./Document/SyrphRF-schematic.pdf)
- Cartouche BerryRocket : [`Cartouche_BerryRocket.kicad_wks`](./Cartouche_BerryRocket.kicad_wks)
- Index des datasheets & références : [`Document/Datasheet/README.md`](./Document/Datasheet/README.md)
- Schémas et documents de référence : [`Document/Reference/`](./Document/Reference/)
- Datasheet RTC6705 : [`Document/Datasheet/RTC6705-DST-001.pdf`](./Document/Datasheet/RTC6705-DST-001.pdf)
- Guide SPI RTC6705 : [`Document/Datasheet/RTC6705RTC6715_Programming_Guide.pdf`](./Document/Datasheet/RTC6705RTC6715_Programming_Guide.pdf)
