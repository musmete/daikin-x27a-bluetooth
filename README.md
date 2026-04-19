# Daikin VRV — X27A Bluetooth Service Bridge

Wireless Bluetooth access to Daikin VRV outdoor unit service data using a cheap HC-05 module wired to the X27A diagnostic port. Works with the official **Daikin Service Monitoring Tool** Android app.

> **Technical analysis & reverse engineering by [Claude](https://claude.ai) (Anthropic AI)**  
> Field implementation & hardware: [musmete](https://github.com/musmete)

---

## What This Does

The X27A port on Daikin VRV outdoor units exposes the DIII-NET service bus at TTL level. Normally you need a wired RS-232 Service Checker. This project replaces that with a $3 HC-05 Bluetooth module so you can connect wirelessly with your phone.

```
[Daikin VRV Outdoor Unit]
        |
     X27A port (9600 8E1 TTL)
        |
    [HC-05 Module]  ← configured as "BTSC"
        |
   Bluetooth SPP
        |
  [Android Phone]
        |
  Daikin Service Monitoring Tool app
```

---

## Protocol

| Parameter | Value |
|-----------|-------|
| Port | X27A (diagnostic connector on outdoor PCB) |
| Baud Rate | **9600** |
| Data Bits | **8** |
| Parity | **Even (E)** — must match exactly |
| Stop Bits | **1** |
| Logic Level | 5V (X27A) / 3.3V (HC-05) |
| Frame | `[CMD 0x03][ADDR 0x40][SUB][CS]` CS = `(~sum) & 0xFF` |
| BT Name | **BTSC** — the app filters by this exact name |
| BT Protocol | Classic Bluetooth SPP |

### Sub-commands
| Sub | Description |
|-----|-------------|
| 0x00 | System status |
| 0x10 | Parameters |
| 0x20 | Sensors |
| 0x21 | Additional sensors |
| 0x30 | Settings |

Temperature: `T = raw_value * 0.5 - 20 °C` (0xFE / 0xFF = invalid)

---

## HC-05 Configuration

Enter AT mode by holding the KEY button while powering up (LED blinks slowly every 2s).  
Connect USB-TTL at **38400 baud**, then:

```
AT                    -> OK
AT+NAME=BTSC          -> OK    (app looks for exactly this name)
AT+UART=9600,0,2      -> OK    (9600 baud, 1 stop bit, Even parity)
AT+ROLE=0             -> OK    (slave mode)
AT+RESET              -> OK    (save & reboot)
```

After reset: LED blinks fast (0.5s) = discoverable. Open the Service Monitoring Tool — it finds **BTSC** automatically.

---

## Wiring

> ⚠️ **X27A Pin 2 is 5V logic. You MUST use a voltage divider before connecting to HC-05 RX or you will damage the module.**

| X27A Pin | Signal | HC-05 Pin | Notes |
|----------|--------|-----------|-------|
| Pin 1 | 5V ref | — | Do not connect |
| Pin 2 | TX out (5V) | RXD | Via voltage divider (see below) |
| Pin 3 | RX in | TXD | Direct connection OK |
| Pin 4 | GND | GND | Common ground |
| Pin 5 | 12V | — | Do NOT connect |

### Voltage Divider for Pin 2 → HC-05 RXD

```
X27A Pin 2 (5V)
      |
    [10kΩ]
      +-----------> HC-05 RXD  (~3.3V)
    [20kΩ]
      |
     GND

Ratio: 20k/(10k+20k) = 0.667  →  5V * 0.667 = 3.33V ✓
```

---

## Photos

### HC-05 Module with Connector Wiring
![HC-05 connector](img1_hc05_connector.jpg)

### HC-05 Connected to X27A Cable
![HC-05 cable](img2_hc05_cable.jpg)

### X27A Connector on Daikin VRV PCB
![VRV PCB](img3_vrv_pcb.jpg)

---

## Works With Other Modules Too

Any Classic BT SPP module with configurable parity works as a drop-in:

| Module | AT Command | Notes |
|--------|-----------|-------|
| HC-05 | `AT+UART=9600,0,2` | Proven working |
| HC-06 | `AT+BAUD4P=2` | Different syntax |
| JDY-30 | `AT+UART=9600,0,2` | Same as HC-05 |
| ESP32 | `Serial.begin(9600, SERIAL_8E1)` | Native, no AT needed |
| ESP8266 | `SERIAL_8E1` | 3.3V safe, no divider needed |

Requirements for any module:
1. Classic Bluetooth SPP (not BLE)
2. Configurable UART parity = **Even**
3. 3.3V logic input (use divider for 5V)
4. Device name = **BTSC**

---

## Troubleshooting

| Problem | Cause & Fix |
|---------|-------------|
| App can't find BTSC | Wrong name — re-run `AT+NAME=BTSC` |
| Connects but garbled data | Parity mismatch — verify `AT+UART=9600,0,2` |
| No data at all | TX/RX swapped — swap Pin 2 / Pin 3 |
| HC-05 gets hot / dies | Missing voltage divider on Pin 2 |
| Intermittent disconnects | Power issue — use dedicated 5V supply |
| AT not responding | Not in AT mode — hold KEY while powering up |

---

## Credits

- **Technical analysis & reverse engineering:** [Claude](https://claude.ai) (Anthropic AI)  
  Protocol derived from: DIII-NET bus traffic analysis + Daikin Service Monitoring Tool APK reverse engineering. No official documentation used.
- **Hardware & field testing:** [musmete](https://github.com/musmete)

---

## License

MIT — use freely, credit appreciated.
