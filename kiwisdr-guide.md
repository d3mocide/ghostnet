# GhostNet KiwiSDR Receive-Only Guide

A practical guide for monitoring GhostNet networks using a KiwiSDR receiver.
Distilled from GhostNet Version 1.5 by S2 Underground.

---

## What Is a KiwiSDR?

A KiwiSDR is a web-accessible HF software-defined radio (SDR) receiver covering
10 kHz–30 MHz. It is a **receive-only** device — no transmit license is required
to use it. You can access your own KiwiSDR locally, or use publicly-listed remote
KiwiSDR nodes via [kiwisdr.com/public](http://kiwisdr.com/public) to reach
frequencies you cannot receive from your own location.

This makes it an ideal tool for monitoring GhostNet traffic without any transmit
capability or amateur radio license.

---

## What You Can Monitor on a KiwiSDR

| Signal Type | Purpose |
|---|---|
| JS8Call (HF data) | Primary GhostNet message traffic |
| RTTY (45.45 baud) | Blind broadcasts during missed check-ins |
| SSB Voice | Emergency-only backup (40m, LSB) |
| ALE (Ion2G) | Automatic Link Establishment scanning |

---

## Key GhostNet Frequencies

### Weekly Nets (JS8Call)

| Network | Frequency | Day / Time (UTC) |
|---|---|---|
| GhostNet North America | 7.107 MHz | Thursday 0100–0130Z |
| GhostNet Europe | 7.107 MHz | Thursday 1800–1830Z |
| GhostNet Australia | 7.107 MHz | Thursday 0700–0730Z |

**IMPORTANT:** 7.107 MHz is **not** the standard JS8Call dial frequency. You must
tune your decoder software to this frequency specifically.

### Data Bridges (JS8Call on 20m and 80m — Saturdays)

| Bridge | Frequency | Time (UTC) |
|---|---|---|
| NA–Europe (JS8, 20m) | 14.107 MHz | Sat 1800–1900Z |
| NA–Australia (JS8, 20m) | 14.107 MHz | Sat 1200–1300Z |
| NA–Australia (JS8, 80m) | 3.575 MHz | Sat 1330–1400Z |
| EUR–Australia (JS8, 20m) | 14.107 MHz | Sat 2000–2100Z |
| EUR–Australia (JS8, 80m) | 3.575 MHz | Sat 2130–2200Z |
| AUS–South Pacific (JS8, 20m) | 14.107 MHz | Sat 0800–0900Z |
| AUS–South Pacific (JS8, 40m) | 7.107 MHz | Sat 0900–0930Z |

### RTTY Windows (missed check-in broadcasts)

| Network | Frequency | Time (UTC) | Baud |
|---|---|---|---|
| North America | 7.077 MHz | Thu 0200–0230Z | 45.45 |
| Europe | 7.077 MHz | Thu 1900–1930Z | 45.45 |
| Australia | 7.077 MHz | Thu 0800–0830Z | 45.45 |

### Emergency Voice (last resort only)

| Network | Frequency | Time (UTC) | Mode |
|---|---|---|---|
| North America | 7.190 MHz | Thu 0230–0300Z | LSB |
| Europe | 7.190 MHz | Thu 1930–2000Z | LSB |
| Australia | 7.190 MHz | Thu 0830–0900Z | LSB |

### GhostNet ALE Frequencies (Ion2G — Saturdays, ALE windows)

| Channel | Frequency (USB) |
|---|---|
| 01GHOSTNET | 3598.5 kHz |
| 02GHOSTNET | 7104.5 kHz |
| 03GHOSTNET | 7106.5 kHz |
| 04GHOSTNET | 7108.5 kHz |
| 05GHOSTNET | 10128.5 kHz |
| 06GHOSTNET | 14111.5 kHz |
| 07GHOSTNET | 14113.5 kHz |
| 08GHOSTNET | 14115.5 kHz |
| 09GHOSTNET | 18108.5 kHz |
| 10GHOSTNET | 28108.5 kHz |

ALE windows occur on Saturdays: NA–EUR at 1900–2000Z, NA–AUS at 1300–1330Z,
EUR–AUS at 2100–2130Z, AUS–SPac at 0930–1000Z.

---

## Setup: KiwiSDR + JS8Call (Receive Only)

### What You Need

- A KiwiSDR (local hardware or a public remote node)
- A PC running Windows or Linux
- **VB-Audio Cable** (virtual audio cable, free) — pipes KiwiSDR audio into JS8Call
- **JS8Call** software (free)
- **BKTTimeSync** (or GPS dongle) — accurate time is required for JS8 to decode
- **FLDigi** — for decoding RTTY during missed check-in windows

### Step-by-Step

#### 1. Access the KiwiSDR

- Local unit: open a browser and go to `http://<your-kiwisdr-ip>:8073`
- Remote unit: browse public nodes at [kiwisdr.com/public](http://kiwisdr.com/public)
  and choose one geographically close to the region you want to monitor.

#### 2. Tune to a GhostNet Frequency

In the KiwiSDR web interface:
- Enter the frequency (e.g., `7107` kHz) in the frequency box.
- Set the mode to **USB** (JS8Call uses USB for all HF data modes, even on 40m).
- Set the passband to approximately **2.8 kHz** (default is fine).

> **Note on JS8Call offset:** JS8Call signals appear as tones *within* the audio
> passband. The dial frequency is 7.107 MHz; individual stations transmit at
> different audio offsets (0–2500 Hz) within that passband. You do not need to
> retune — JS8Call software decodes all offsets simultaneously.

#### 3. Route Audio into JS8Call

- Install and enable **VB-Audio Cable**.
- In the KiwiSDR web interface: click the audio output icon and select
  **VB-Audio Cable Input** as the output device. This routes the SDR audio
  into the virtual cable.
- Alternatively, use the KiwiSDR's built-in audio stream (some nodes support
  direct audio URL piping).

#### 4. Sync Your Clock

JS8Call requires your PC clock to be accurate to within ~2 seconds.

- Run **BKTTimeSync** with a GPS dongle or internet NTP source before starting JS8.
- You can also enable JS8Call's internal **Auto Time Drift** correction
  (File → Settings → Reporting → Auto-correct time drift). This works
  completely off-grid by syncing to received transmissions.

#### 5. Configure JS8Call

1. Install JS8Call. When asked to select a rig, choose **"None"** (receive only).
2. Go to **File → Settings → Audio**.
3. Under **Input**, select **VB-Audio Cable Output** (the cable's output is
   JS8Call's input — they are named from opposite perspectives).
4. Set the dial frequency in JS8Call to match what you tuned on the KiwiSDR
   (e.g., 7.107 MHz).
5. Messages will begin appearing in the RX window as stations transmit.

#### 6. Monitor GhostNet Groups

All GhostNet stations monitor these JS8Call groups. Filter your inbox to watch for:

| Group Tag | Purpose |
|---|---|
| `@GHOSTNET` | General routine message traffic |
| `@GN[CCC][SS]` | Regional traffic (e.g., `@GNUSASC` = South Carolina, USA) |
| `@GSTFLASH` | Emergency FLASH traffic — highest priority |

In JS8Call, go to **File → Settings → Groups** and add `@GHOSTNET` and
`@GSTFLASH` to your monitored groups list.

---

## Setup: KiwiSDR + FLDigi (RTTY Decode)

Used during RTTY windows (Thu 0200–0230Z NA, 1900–1930Z EUR, 0800–0830Z AUS)
to receive blind broadcasts on 7.077 MHz.

1. Tune the KiwiSDR to **7.077 MHz, USB**.
2. Route audio through VB-Audio Cable (same as above).
3. Install and open **FLDigi**.
4. In FLDigi: **Configure → Sound Card → Devices** → set Input to
   **VB-Audio Cable Output**.
5. Set mode to **RTTY**, 45.45 baud, 170 Hz shift (standard RTTY settings).
6. Click the RTTY signal on the waterfall display to center the decoder.

---

## Using a Remote KiwiSDR for DX Monitoring

Because propagation varies by region, using a remote KiwiSDR near the transmitting
stations dramatically improves decode rates.

| If you want to monitor... | Use a KiwiSDR located in... |
|---|---|
| GhostNet North America (40m) | Eastern USA or Canada |
| GhostNet Europe (40m) | Western/Central Europe |
| GhostNet Australia (40m) | Eastern Australia |
| NA–EUR Data Bridge (20m) | Mid-Atlantic, UK, or US East Coast |
| NA–AUS Data Bridge (80m) | Pacific region |
| EUR–AUS Data Bridge (20m) | Southeast Asia or Indian Ocean region |

Remote KiwiSDRs allow receive-only monitoring of nets in other regions, even
without a local HF antenna. This is particularly useful for monitoring 80m bridges
which require both continents to be in darkness simultaneously (around 1200–1400Z).

---

## Persistent Monitoring (24/7 Receive)

Running a receive-only JS8Call setup around the clock is feasible and encouraged.
JS8Call requires minimal CPU and can decode traffic at any hour. Operational tips:

- Turn off **Heartbeat Auto-Reply** and all **Auto-Reply** features when
  receive-only (you have no transmitter anyway, but this prevents software
  errors).
- Check in early (30–60 min before the comm window) to verify gear is working
  before the net fills up.
- JS8Call's **store-and-forward relay** means you may receive messages
  originated far beyond your receive range, relayed through intermediate stations.

---

## JS8 Troubleshooting Checklist

**No signals decoding?**

1. Confirm the KiwiSDR is actually receiving signal (look for traces on the
   waterfall in the browser).
2. Confirm VB-Audio Cable is selected as the output device *in the KiwiSDR
   browser tab* (not just installed on the PC).
3. In JS8Call, confirm the Input audio source is **VB-Audio Cable Output**.
4. Run BKTTimeSync or enable Auto Time Drift — mismatched clocks are the
   most common decode failure. Messages must fall within the green lines on
   the JS8Call waterfall to decode.
5. Verify you are tuned to the correct frequency and the KiwiSDR mode is set
   to **USB**.

---

## GhostNet Schedule Quick Reference

All times UTC (Zulu). Thursday nets are for regional check-ins; Saturday bridges
are for inter-continental links.

```
THURSDAY
  0100–0300Z   GhostNet North America     40m  7.107 / 7.077 / 7.190 MHz
  0700–0900Z   GhostNet Australia         40m  7.107 / 7.077 / 7.190 MHz
  1800–2000Z   GhostNet Europe            40m  7.107 / 7.077 / 7.190 MHz

SATURDAY
  1200–1400Z   NA–Australia Data Bridge   20m/80m  14.107 / 3.575 MHz
  1800–2000Z   NA–Europe Data Bridge      20m      14.107 MHz
  0800–1000Z   AUS–South Pacific Bridge   20m/40m  14.107 / 7.107 MHz
  2000–2200Z   EUR–Australia Bridge       20m/80m  14.107 / 3.575 MHz
```

---

## OPSEC / EMCON Considerations for Receive-Only Stations

A KiwiSDR or SDR receiver emits no RF by itself, placing you at **EMCON Level 1**
(receive-only, no emissions). However:

- Consumer KiwiSDR hardware and laptops have Bluetooth and WiFi emitters.
  At elevated threat levels, disable all wireless interfaces not in use.
- Some KiwiSDR units share their public IP and GPS location. Disable GPS
  position sharing on public KiwiSDR nodes if operational security is a concern
  with your local unit.
- Receive-only operations are generally authorized at all EMCON levels up
  through EMCON 3, per the USMC EP EMCON SOP referenced in GhostNet v1.5.

---

## Key Groups and Naming Convention

```
@GHOSTNET          General GhostNet traffic
@GSTFLASH          FLASH emergency — retransmit immediately by any means
@GN[CCC][SS]       Regional: 3-letter country code + 2-letter state/region
                   Example: @GNUSATX = Texas, USA
                            @GNGBRENG = England, UK
```

---

*GhostNet © 2024 S2 Underground — CC BY-NC-SA 4.0*
*This guide distilled from GhostNet Version 1.5 for receive-only KiwiSDR users.*
