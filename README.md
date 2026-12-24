# Volumio network music player on Raspberry Pi 4 with ZK-502MT2.0 stereo amplifier, in a bridge-shaped case

> 📖 **Full article with step-by-step explanations (in Italian):**  
> **[Lettore di rete Volumio su Raspberry Pi con ZK-502MT2.0 - www.emgi.it](https://www.emgi.it/2026/12/23/lettore-volumio-zk-502mt2-casse-passive/)**
>
> More electronics, Arduino, ESP32, Home Assistant and 3D printing projects at **[www.emgi.it](https://www.emgi.it)**

![Volumio on Raspberry Pi with stereo amp](images/cover.png)

> The enclosure is designed and checked on the computer. Images are renders. Some dimensions are assumptions: see [Measure before you print](#measure-before-you-print).

A stereo network player that runs **Volumio on a Raspberry Pi 4**, with a **ZK-502MT2.0** amplifier, in a bridge-shaped 3D printed case: the 12 V power supply is in the base, two pillars carry the cables, and the electronics sit in the bridge on a slide-out tray. For a 2.1 system with a DAC and wooden speakers see the [ZK-MT21 player](https://github.com/snckwf/network-music-player-zk-mt21-raspberry-pi).

## What it does

- plays music from the network, web radio and USB with Volumio, controlled from a phone or browser
- drives two passive speakers, with treble (`alti`), volume and bass (`bassi`) knobs
- shows the current track on a **1.3" OLED display**
- **shutdown and reboot buttons**, hold for 2 seconds
- **back-lit front lettering**
- Raspberry Pi USB and LAN ports open at the back
- no screws on the front

![Exploded view](images/esploso.png)

## Hardware

| Part | Qty | Notes |
|---|---|---|
| Raspberry Pi 4 + microSD | 1 | heatsink up to 10 mm; no DAC, the 3.5 mm jack is used |
| ZK-502MT2.0 amplifier | 1 | stereo, three potentiometers |
| 12 V 10 A power supply | 1 | up to 200×100×45 mm, in the base |
| 5 V 5 A power supply | 1 | 95×52×30 mm, Raspberry Pi only |
| LM2596 step-down | 2 | LEDs at 5 V, slower fans |
| SH1106 1.3" I2C OLED | 1 | powered from 3.3 V |
| 12×12×7.3 tactile button, round cap | 2 | on a 41×16 mm piece of perfboard |
| 40×40×10 fan | 2 | both blow in |
| 5 V white LED strip | ~30 cm | two pieces of 100 mm, one of 50, one of 33 |
| Rectangular spring terminal | 2 | 25×16 mm cut-out, screws 30 mm apart |
| 230 V panel socket, T2A fuse, KCD1-101 switch | 1 | 29×20 and 19×13 mm cut-outs |
| M3×5.7 heat-set insert | 21 | 4.2 mm hole |
| TPU filament | ~8 g | five feet, plus flexible glue |
| Countersunk M3 screws | – | 13 of 8 mm, 4 of 10, 4 of 16, 4 of 20 with 8 nuts |

## Measure before you print

| What | Value used | How to check |
|---|---|---|
| Amplifier potentiometers | 17.4 mm pitch, 7.4 mm holes (M7 bushing) | print `dima_ampli` (8 min) and fit the amplifier |
| Potentiometer shafts | Ø 6 mm | try one knob |
| Buttons and mains switch | 12.5 mm hole, 19×13 mm cut-out | print `dima_fori` (8 min) |
| OLED board | 30.4×28.5 mm hole spacing | calipers |
| Power supplies | 200×100×45 and 95×52×30 mm | calipers |
| Raspberry Pi ports | 0.7 mm side clearance, 0.9 mm above and below | offer up the back panel before closing |

## Wiring

![Wiring diagram](images/wiring.png)

| Signal | Raspberry Pi | Notes |
|---|---|---|
| Display VCC / GND | pin 1 (3.3 V) / pin 6 | not 5 V |
| Display SDA / SCL | GPIO2 / GPIO3 | I2C |
| Shutdown | GPIO12 (pin 32) | to GND, hold 2 s |
| Reboot | GPIO13 (pin 33) | to GND, hold 2 s |
| Buttons common | pin 34 (GND) | |

- Raspberry Pi 3.5 mm jack → amplifier AUX.
- One speaker per output. **Never join the two output negatives together or to ground.**
- Set the LED step-down to **5 V with a multimeter before connecting the LEDs**.
- Check whether your amplifier returns to AUX by itself at power-on. The larger ZK-MT21 does not: the fix is in [that project](https://github.com/snckwf/network-music-player-zk-mt21-raspberry-pi).

⚡ **230 V**: Fuse and switch go on the live wire, earth to the 12 V power supply. The KCD1-101 switch opens **one wire only**: **always unplug before opening**. Base and mains cover in PETG, better V-0 flame retardant, never PLA. If you are not familiar with mains voltage, ask an electrician.

## Enclosure

About 312×156×212 mm, **1.2 kg of filament and 48 hours**, no supports (from trial slicing). **A large bed is needed**: bridge, front and back are 305 to 312 mm long; the files are set up for a 420 mm bed. 0.2 mm layers, 3 perimeters, 20 % infill, PETG except for the knobs (PLA) and the feet (TPU).

| Part | Colour | Time | Grams |
|---|---|---|---|
| `base` | purple | 9 h 50 min | 250 |
| `piloni` (pillars) | yellow | 8 h 42 min | 215 |
| `ponte` (bridge) | yellow | 11 h 15 min | 347 |
| `frontale` (front) | translucent yellow + purple | 4 h 21 min | 57 + 20 |
| `retro` (back) | purple | 2 h 52 min | 71 |
| `supporto_frontale` (front support) | dark | 3 h 32 min | 95 |
| `vassoio` (tray) | dark | 3 h 14 min | 77 |
| `calotta_230V` (mains cover) | black | 2 h 03 min | 49 |
| `convogliatore` (air duct) | dark | 1 h | 12 |
| `manopola` ×3 (knobs) | purple + yellow, PLA | 26 min | 6 + 1 |
| `piedini_tpu` (5 feet in one file) | TPU, 100 % infill | 40 min | 8 |

![Inside the bridge](images/interno_ponte.png)

### TPU feet

Five TPU feet, one at each corner and one in the centre, keep the player steady and damp vibration. They are 20 mm wide, tapering to 16 mm, and 6 mm high. They are glued into 21 mm recesses, 1.5 mm deep, so they stick out 4.5 mm. `piedini_tpu.stl` holds all five: print them solid, wide face on the bed.

![TPU feet under the base](images/piedini.png)

### Two-colour front

The front is one 3 mm piece, printed face up: 2.2 mm of translucent yellow, then 0.8 mm of purple with empty lettering.

- **Single-colour printer**: use `frontale.stl` with 0.2 mm layers, **first layer included**. Pause **before layer 12** (2.40 mm in the preview), swap yellow for purple, purge and resume without moving the part.
- **Multi-colour printer**: use the 3MF files, colours already assigned.

`frontale_music_player_petg_pla.3mf` is purple PLA on yellow PETG, both at 230 °C. These two usually bond poorly, so it is an **experiment**. `frontale_music_player_petg_petg.3mf` is the safer all-PETG version. The support behind the front must be dark, or light leaks between the labels.

![Front panel](images/frontale.png)

## Assembly

1. Fit the inserts, then socket, switch, terminals and 12 V power supply in the base. Pull the cables through the pillars and screw them on.
2. Screw the bridge on the pillars, from inside.
3. Mount the amplifier on the front with its own three potentiometer nuts.
4. Slide in front and amplifier from the back, then the support with LEDs, display and buttons.
5. Slide in the tray with Raspberry Pi, power supply, mains cover and step-downs.
6. Close with the back panel, fans and air duct already on it.
7. Lightly sand and degrease feet and recesses, then glue the five TPU feet, wide face in, with a flexible adhesive suited to TPU.

## Which passive speakers

At 12 V the amplifier can deliver about **18 W per channel into 4 Ω** and half of that into 8 Ω (calculated, not measured).

| Feature | Look for | Why |
|---|---|---|
| Type | passive, two-way | the amplifier is already in the player |
| Impedance | 4 Ω, 6 Ω is fine too | 8 Ω gets about half the power |
| Sensitivity | at least 85 dB, better 87 or more | every extra 3 dB is worth twice the watts |
| Power handling | at least 20 to 30 W each | some margin over the calculated 18 W |
| Woofer | 10 to 13 cm | fits a box of about 15×25 cm |
| Wall mounting | sealed or front-ported, with bracket | a rear port needs space behind it |

### Five ready-made pairs, by budget

Prices seen in Italy on 23/12/2026; they may change. The choice is based on datasheets and published measurements.

| Budget | Speakers | Price per pair | Key data | Notes |
|---|---|---|---|---|
| under €80 | [Lonpoo LP42](https://www.amazon.it/dp/B077HTXCNV) | €78.38 | 4–8 Ω, 10 cm woofer | rear port, slightly bright, no wall mount stated |
| about €100 | [Edifier P12](https://www.kirstein.it/HiFi/Casse-Acustiche-Hi-Fi/Edifier-P12-Diffusori-da-Scaffale.html) | €89.99 + €10.99 shipping | 6 Ω, 5–20 W | built-in wall mount, small rooms |
| about €150 | [Indiana Line Nano.2](https://www.extrasound.it/indiana-line-nano-2-diffusori-compatti-2-vie-bass-reflex-con-staffa-a-parete) | €154 | for 20–60 W amplifiers | very small, bracket included |
| about €320 | [Dali Kupid](https://www.audiomaxitalia.com/store/diffusori-bookshelf/diffusore-da-standparete-dali-kupid) | €323 | 4 Ω, 83 dB, for 40–120 W amplifiers | low sensitivity: limited volume with this amplifier |
| over €450 | [Canton CD 220.3](https://altovolume.it/prodotto/canton-cd-220-3-coppia-diffusori-compatti-in-alluminio/) | €458, made to order | 4–8 Ω, 86.5 dB | sealed aluminium box, 10 cm deep, good on a wall |

### Or buy the drivers and build them

| Part | Look for | Example | Price each |
|---|---|---|---|
| Woofer | 4 Ω, 30 W or more, flange up to 125 mm, cut-out up to 102 mm, Fs 55–65 Hz, Qts 0.40–0.50, Vas 4–6 L | [SB Acoustics SB12PFC25-4](https://www.axiomedia.it/it/midwoofer/1951/sb12pfc25-4-4-midwoofer-sb-acoustics-4-ohm.html) | €25.39 |
| Tweeter | dome, 4 Ω, flange up to 100 mm, Fs below 1000 Hz, at least as sensitive as the woofer | [SB Acoustics SB26STC-C000-4](https://www.axiomedia.it/it/tweeter/1969/sb26stc-c000-4-tweeter-26mm-sb-acoustics-4-ohm.html) | €27.95 |
| Crossover | two-way, 4 Ω, 2500–3000 Hz, 12 dB/octave, up to 110 mm wide | [YLY-2088 adjustable, 4-16 Ω, 70×50×25 mm](https://it.aliexpress.com/item/1005009535303437.html) | €4.83 |

Sealed box of about 4 L net, roughly 15×25 cm. Two speakers come to about €116 without shipping, wood and terminals: **one and a half times the price of the ready-made Lonpoo**. The tweeter is 4 dB louder than the woofer, so it needs an attenuator: about 1.5 Ω in series and 6.8 Ω in parallel with the tweeter. The −3 dB point is about 95 Hz. Attenuator and −3 dB point are calculated, not measured. The crossover is the same model used with the ZK-MT21 player. The seller does not state its crossover frequency: adjust it by ear with the jumpers, A and B for bass, C and D for treble.

## Shutdown and reboot buttons

`raspberry/` contains a small Python service (standard library only), the same as in the ZK-MT21 player. Checked in simulation on a PC (32 tests passed): do the dry run (`--prova`) before installing it.

1. Enable SSH on `volumio.local/dev`.
2. Copy the `raspberry` folder to `/home/volumio/pulsanti` with `scp`.
3. Dry run, nothing is shut down: `sudo python3 pulsanti_volumio.py --prova`
4. Install: `sudo bash installa.sh`, then reboot once.

Full instructions are in `raspberry/LEGGIMI.md` (Italian). Where it says "giallo" (yellow), here the button is white.

## Files

| Folder | Content |
|---|---|
| `enclosure/` | STL, two-colour 3MF, STEP, FreeCAD model, print instructions (`stampa.md`, Italian) |
| `raspberry/` | Python service for the two buttons |
| `images/` | renders and wiring diagram |
| `downloads/` | everything in one zip, STL and 3MF only in another, and a preview STL with all the parts |

Volumio is a trademark of its owner. This is an independent project, not affiliated with or endorsed by Volumio.

Last modified: 24/12/2026

## License

- Code: [MIT](LICENSE)
- 3D models, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

---

**Author:** Massimiliano Sandrin - **[eMGi.it](https://www.emgi.it)** · Questions and comments below the article on the website.
