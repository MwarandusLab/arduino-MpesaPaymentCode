# M-Pesa Payment Code (Arduino)

An Arduino sketch that actuates a **relay on payment confirmation**, with prompts on an I2C LCD — the controller side of an M-Pesa-gated vending/access device.

---

## What it does

Initializes an I2C LCD and a relay, shows system prompts, and switches the relay when a payment is confirmed (e.g. an M-Pesa till/paybill transaction relayed to the Arduino) to dispense or unlock.

## Tech stack

| | |
|---|---|
| MCU | Arduino |
| Display | I2C LCD `LiquidCrystal_I2C` (0x3F, 16x2) |
| Output | Relay |
| Payment | M-Pesa (till/paybill) confirmation |

## Project structure

```
MpesaPaymentCode.ino   Payment confirmation → relay actuation + LCD prompts
```

## Getting started

1. Open in Arduino IDE; install `LiquidCrystal_I2C`.
2. Wire the LCD and relay; integrate your M-Pesa confirmation source and upload.

---

© MwarandusLab. All rights reserved.
