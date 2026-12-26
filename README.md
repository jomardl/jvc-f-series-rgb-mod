# JVC F-Series 29" RGB mod (AV-F2983, chassis CM-II', TB1227BN)

Adding an analogue RGB input to a JVC AV-F2983 multi-system CRT by using the **unpopulated teletext section** of the main board. The teletext decoder was never fitted on this model, but the board still routes its RGB and fast blanking (YS) lines into the jungle chip, so all the mod needs is a few resistors, a switch and some wire.

- RGB goes in through the jungle's own analogue RGB inputs (the ones meant for teletext)
- The on-screen display still works over RGB
- No SCART needed: I used three RCA sockets, because that suits the RGBS cables I already own (composite sync plus audio on RCA)

![Wiring overview](images/wiring-overview.png)

This mod is a clone of the one done on the **NEC FS68V80**, which turned out to be the same JVC chassis. Credit to that thread, and to KPackratt2k for the S-Video sync tip below. My original build thread: [Requesting Advice on RGB Mod for JVC F-Series Multi-System](https://shmups.system11.org/viewtopic.php?p=1524161#p1524161) (shmups.system11.org, 2023).

---

## The set

| | |
|---|---|
| Model | JVC AV-F2983 (29", multi-system) |
| Chassis | CM-II' |
| Main board | CKF1083 (shared with the AV-F29MX3) |
| Neck board | CKF1085 |
| Jungle (video/deflection) IC | Toshiba TB1227BN (IC201) |
| Teletext section | IC801 data slicer and its parts all marked OPT, not fitted |
| Same chassis | NEC FS68V80; probably other CM-II / CM-II' F-series sets (check your board) |

## Service manuals

| Document | Why you want it |
|---|---|
| AV-F2983 service manual | Only lists the differences from the AV-F29MX3 |
| AV-F29MX3 service manual (No. 51641, Sep. 1999) | The full parts list for this chassis |
| AV-21F9 (CM-II chassis) service manual | Same circuit **with teletext fitted**, so you can see what the empty footprints are for |
| TB1227BN datasheet | Jungle pinout, RGB and YS input levels |

Search ManualsLib or Elektrotanya by model number. The manuals are not included here.

---

## How it works

The TB1227BN has a second set of RGB inputs, intended for teletext, plus a fast blanking input (YS) that switches the picture between the normal video path and those RGB inputs.

| IC201 pin | Function | Fed from |
|---|---|---|
| 22 | Analogue YS/YM (fast blanking) | TXT_YS, through R319 |
| 23 | Analogue R in | TXT_R, through C313 (10nF) |
| 24 | Analogue G in | TXT_G, through C314 (10nF) |
| 25 | Analogue B in | TXT_B, through C315 (10nF) |

The coupling capacitors C313 to C315 are already fitted. On a set without teletext, the TXT lines just end at the empty IC801 footprint, so you feed your RGB source in there and add a switch to drive YS.

![Teletext section of the schematic, annotated](images/schematic-teletext-section.jpg)

---

## The mod

**All resistor positions below had a bridging wire (wire link) fitted at the factory. Remove the link wherever you fit a resistor.**

### 1. RGB inputs

| Position | Fit | Connect |
|---|---|---|
| R809 | 75Ω | Red |
| R811 | 75Ω | Green |
| R813 | 75Ω | Blue |

Run a shared ground wire from the RGB input ground to the board ground, as marked in the overview photo.

### 2. Fast blanking (RGB on/off switch)

| Position | Fit | Notes |
|---|---|---|
| R319 | 1.5k | On the TXT_YS line into IC201 pin 22 |
| R805 pad | (nothing fitted) | Source of **5V** for the switch |

Wire a switch between the **R805 pad (5V)** and **R319**, as shown in the photo and the annotated schematic. With the switch closed, YS goes high and the set shows the RGB input. With it open, the set shows its normal picture.

### 3. Sync

I use **composite sync** into the set's normal composite video input on the rear AV jacks. Select that AV input, close the switch, and the picture comes from the RGB lines while the composite input only supplies timing.

**If you want to take sync through the S-Video input instead:** that input only switches on when a cable is plugged in. The S-Video socket's shield is split into a ground pin and a sense pin, and a plugged-in cable joins them. With nothing plugged in, sync never arrives. Three ways round it (from KPackratt2k):

1. Plug an S-Video cable into the socket.
2. Solder a jumper between the sense pin and the ground pin. This disables the rear composite input.
3. Use a **double-pole switch**: one pole for blanking, the other to join the S-Video sense and ground pins. This is what I did first, and it works. In the end I went back to composite sync because it worked just as well with the cables I own.

### 4. Connectors

I fitted three **RCA sockets** for R, G and B in drilled holes in the rear panel, and use the existing AV jacks for composite sync and audio.

If you'd rather fit a SCART socket, this is the equivalent wiring (pins 15/11/7 for R/G/B, grounds commoned, pin 20 to the sync input, pins 2 and 6 to the audio inputs):

![SCART wiring alternative](images/scart-wiring-alternative.jpg)

---

## Bring-up

1. **Switch open:** the normal picture and the OSD should look exactly as before.
2. **Switch closed, no RGB source:** the picture should go black, with the OSD still visible.
3. **Connect the RGB source** (RGB plus composite sync), select the rear AV input, close the switch.

## Notes from the build

- **R319 and the bridging wire:** on my first attempt, fitting a resistor at R319 gave no picture at all, composite or RGB, and removing it brought composite back. Check your R319 value and wiring carefully if this happens.
- **No sync over S-Video:** see the sense pin explanation above.
- **RGB contrast:** the service menu has a separate contrast setting for the RGB input: V/C submenu, **TEXT (RGB) CONT.** (factory value +50). Adjust it there if RGB looks too bright or too dim compared with your other inputs.
- **Colour tinge in black:** my set needed **CUT OFF R** (V/C submenu) lowered to fix a slight red tinge in blacks. That's a per-set adjustment after a lot of service work, not part of the mod. Note your factory values before you change anything.

---

# Servicing notes

Both of my F-series sets are now fully serviced and running well. These are the faults I found on the AV-F2983 and what fixed them, in case they help someone with the same chassis.

## Faults and fixes

| Symptom | Cause | Fix |
|---|---|---|
| Picture shifted right, jitter | Cracked joints on Q308 (velocity modulation output, neck board) | Reflow |
| Blurry picture from cold | Aged electrolytics (C317 swollen) | Full recap |
| Zigzag distortion after 10 to 15 minutes, high-pitched buzz | Anode cap not seated firmly: light arcing | Clean and reseat the cap; silicone dielectric grease on the rubber rim only |
| Comb pattern on cold start | Broken CN00V (velocity modulation coil) header pads, cracked main board joints | Jumper wires on the pads, reflow |
| Black band on the left, H-CENT not responding | **D501** (9.1V zener) leaking, weakening the flyback pulse into IC201 pin 6 | Replace D501 (BZX55C9V1) |
| Intermittent no-start: worked cold, failed to restart when warm; IC921 pin 4 crept up to the over-voltage trip as the board warmed | Several causes stacked up: D501's untrimmed legs touching tracks under the board, cold joints, and parts in the start-up circuit around IC921 | Trim the D501 legs; replace IC921 (STR-F6656), Q922, C924, C932, the 18V zener D925 and the other diodes and resistors around pin 4; resolder every joint in the area |

## How the power supply starts (IC921, STR-F6656)

| Pin | Function | Normal running |
|---|---|---|
| 1 | Over-current / feedback | about 1.8V |
| 2 | Switch source, to R922 (0.15Ω) and R923 (0.82Ω) in parallel | 0V |
| 3 | Switch drain, to the T921 primary | about 280 to 313V |
| 4 | Chip supply (VCC) | about 19.4 to 20.6V |
| 5 | Ground (live side) | 0V |

- At switch-on, **R902 (68k)** trickle-charges **C924 (4.7µF)** on pin 4. At about **16V** the chip starts switching.
- Once running, the chip feeds itself from a winding on T921, through **D921**, **C932 (47µF)** and the regulator **Q922 (2SC1815)**, whose base is held by the **18V zener D925**.
- If pin 4 rises above about **22.5V**, the chip shuts down and **latches off** until mains is removed, holding pin 4 at about 8 to 9V. Pin 4 creeping up while the set warms is the signature of a fault in the Q922 / D925 / C932 group.
- A useful test: clip a meter on C924 (against C924's negative leg, **not** the isolated ground) before switching on, and watch where pin 4 settles.

## Parts replaced in the power supply (Mantech, South Africa)

| Ref | Part | Mantech code |
|---|---|---|
| IC921 | STR-F6656 | 340M0308 |
| Q922 | 2SC1815 (pins E-C-B from the flat face) | ME100713 |
| D925 | 18V zener (original MTZJ18A) | 14M1976 (BZX55C18) |
| D932, D929 | 15V zener (original MTZJ15A) | ME107004 |
| D927 | 6.8V zener | 13M2223 (BZX55C6V8) |
| D922 | 1SS133 | 64M0091 (1N4148) |
| D921, D926 | 1SR124-400A, EG1A (fast diodes) | 72M1730 (UF4007). Not a 1N4007 |
| C924 | 4.7µF 50V, 105°C | 72M0019 is the 85°C version |
| C932 | 47µF 35V or 50V, 105°C | |
| R931 | 1k | 65M4214-H |
| R937 | 22Ω | 72M4733 |
| D501 | 9.1V zener (original MTZJ9.1C) | 13M2224 (BZX55C9V1) |

## Lessons

- **Trim component leads after soldering.** D501's untrimmed legs caused weeks of intermittent faults.
- **Don't solder with a cracked or worn tip.** It makes cold joints that look fine. Use 63/37 leaded solder, remove the old solder, add flux, and check that joints are shiny and concave.
- **The board labels and the schematic scans don't always agree.** On my board the 18V zener on Q922's base is D925 (the large D926 is the snubber diode), the component-side labels for R921 and R923 are swapped, and R923 is printed **0.82Ω** although the schematic scan reads "82". Go by the part and the solder side.
- **Use the right ground.** The power supply parts (IC921, C909, C924, R902) are on the **live side**: measure against IC921 pin 5 or C924's negative leg. Everything else uses the isolated ground (C503 or C508 negative leg, or the tuner can).
- **Discharge C909 (330µF 400V) through a resistor** before touching the live side. Never short it directly.
- **First power-up after a repair: use a series bulb** (a 100W 230V halogen in the live wire).
- **Clip meter leads on with the set unplugged.** Never probe between IC pins with power on.

## Safety

This chassis has a **live (mains) side** around the power supply, and the tube holds a high-voltage charge. Discharge the tube before working near the anode cap, keep the mod wiring away from the power supply and flyback, and never route RGB wiring across the board's isolation boundary.

## Credits

- The NEC FS68V80 RGB mod on shmups.system11.org, which this mod copies
- KPackratt2k on shmups.system11.org, for the S-Video sense explanation
