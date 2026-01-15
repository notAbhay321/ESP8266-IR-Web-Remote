# ESP8266 IR Web Remote (Wi-Fi Universal Remote)

I had too many remotes at home (fan / lights / random stuff) and every remote needs AA/AAA batteries.  
Over time it becomes annoying + costly, and all those extra remotes also end up as e-waste.

So I made this small project using **ESP8266 + IR LED** where I can control my device from a **simple webpage** on my phone/laptop (same Wi-Fi).  
Basically a mini “universal remote” concept.

This is mainly for **personal + educational use**.

---

## What it does

- ESP8266 connects to Wi-Fi
- Hosts a local website (no internet required, only local network)
- Website has buttons like Power / Speed 1-5 / Boost / Timer / LED / Sleep
- On button click, ESP sends the IR signal using an IR LED

My remote uses **NEC protocol (32-bit)** so it worked nicely.

---

## Why I built this

- Too many remotes everywhere
- Batteries cost money and die randomly
- Old remotes keep piling up → e-waste
- This project shows we can replicate remotes and build a simple universal controller

---

## ⚠️ Note / Disclaimer

This is for **learning + personal use** only.  
Use it only on devices you own / are allowed to control.  
I’m not using any official firmware dump or brand codebase — just reading IR signals from my own remote and sending them back.

---

## How I captured the IR codes (NEC)

To scan the remote codes I used a cheap IR receiver:

- **TSOP1738 / TSOP1838 IR receiver** (costs around **₹20**)
- A resistor (around **₹1**)

Using the ESP8266 + TSOP receiver, I captured the remote button codes in Serial Monitor  
(example format: `Protocol: NEC | Code: 0xXXXXXXXX | 32 Bits`)

---

## Components used (BOM)

- ESP8266 (NodeMCU / D1 mini)
- TSOP1738 IR receiver (only for reading codes once)
- IR LED (emitter)
- PN2222A transistor (IR LED driver)
- 10k resistor (base resistor)
- 220Ω resistor (IR LED current limit)
- Jumper wires + breadboard (optional)

---

## Circuit / Wiring

### PN2222A pinout (important)
This is the black TO-92 transistor.

Hold it with the **flat side facing you** and pins down:

**Left → Emitter**  
**Middle → Base**  
**Right → Collector**  
(E – B – C)

---

### Connections

**ESP8266 D2 (GPIO4)** → **10k resistor** → **Base**  
**Emitter** → **GND**  
**Collector** → **IR LED (–)**

Then power the LED:

**3.3V** → **220Ω resistor** → **IR LED (+)**

Quick diagram:
D2(GPIO4) --[10k]--> Base (B) (even 1k resistor is fine)
GND ---------------> Emitter (E)
Collector (C) -----> IR LED (-)
3.3V --[220Ω]------> IR LED (+) (you can use either the 220ohm resistor or 100ohm would give a strong beam or 68ohm and if you choose a too low resitance then the changes of getting the ir_led burning become high)

