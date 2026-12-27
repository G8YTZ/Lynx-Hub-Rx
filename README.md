# Lynx Hub Rx

The **BATC Hub version** of the Lynx Remote Rx: a small receiver at another site, built from a Raspberry Pi Zero 2 W and a tuner, that sends what it receives to the **BATC hub** over SRT. From the hub, members can watch it, or take it as an input to their own Lynx Rx or repeater.

**You don't build the software.** You download a ready-made card image, flash it, plug it in at the site, and join it to the hub from a phone. Nothing is typed into the Pi, and nothing is opened on the site's router.

## Two versions of the Remote Rx

| | **Hub Rx** (this repository) | **Direct Rx** |
|---|---|---|
| Sends its picture to | The BATC hub | Your own Lynx Rx |
| How you install it | Download the card image and flash it | Build it by hand on a blank Pi, following a guide |
| Set up and managed from | The hub's page | Your Lynx Rx's Config page |
| Ports to open | None, at either end | One, at your Lynx Rx |
| Best for | Sharing a well-sited receiver with others | A receiver of your own, feeding your own Lynx |
| Distance | Through a central point on the internet | A long way from your Lynx Rx is a long hop: A Remote Rx in Australia feeding a Lynx in the UK goes there and back |
| Repository | [Lynx-Hub-Rx](https://github.com/G8YTZ/Lynx-Hub-Rx) | [lynx-datv-receiver](https://github.com/G8YTZ/lynx-datv-receiver), in its `slave` folder |

The Hub Rx is the version that will carry on being developed. The Direct Rx stays supported, and suits anyone who wants to connect to their own Lynx Rx, wherever in the world it is.

## What you need

| Part | Notes |
|---|---|
| Raspberry Pi Zero 2 W | The original Zero is too slow. |
| microSD card, 8 GB or larger | |
| 5 V 2.5 A micro-USB power supply | The official Zero supply is ideal. |
| A tuner | A Minitiouner (with its own DC supply), a Knucker or a USB PicoTuner. The card works out which is plugged in. |
| Micro-USB to mini-USB OTG cable | For a Minitiouner or Knucker. |
| Micro-USB to micro-USB OTG cable | For a PicoTuner (USB). |
| Masthead LNA, bias-T and SAW filter for the band | Antenna, LNA, coax, bias-T, SAW filter, then the tuner. |
| A small OLED display (optional) | See below. Without it, the green light does the same job. |

## Wiring

Connect everything with the power off. **Remove the LNB power U-links from a Minitiouner or PicoTuner before you connect an antenna.** A Minitiouner has little protection against a short on the coax, and most masthead LNAs run on 5 V, where LNB power is 13 V or more.

![Hub Rx wiring: Antenna, masthead LNA, bias-T and SAW filter to the tuner; tuner to the Pi's middle USB socket; Wi-Fi to the BATC hub](slave/docs/hub-rx-wiring.svg)

## Before you start: Get your Enigma code

You need an **Enigma code** to join a receiver to the hub. **Codes are only issued to BATC members.**

1. **Ask for one:** Contact Justin, G8YTZ, through [QRZ.com](https://www.qrz.com/db/G8YTZ). Give your name, your callsign and the town where the receiver will be.
2. **Wait for your code:** It is seven groups of five letters. You can make your memory card while you wait.
3. **Keep it to yourself:** The code is personal. It marks the receiver as yours, and signs you in to [Lynx Control](https://g8ytz.github.io/Lynx-Edge/control/), where you manage it. If it gets out, ask for a new one.

Not a BATC member? [Join the BATC](https://batc.org.uk), or build the [Direct version](https://github.com/G8YTZ/lynx-datv-receiver/tree/beta/slave), which needs no code.

## Step 1: Get the card image

**Download [lynx-remote-rx.zip](https://github.com/G8YTZ/lynx-datv-receiver/releases/download/remote-rx-card/lynx-remote-rx.zip)** (about 620 MB). The link goes to its [download page](https://github.com/G8YTZ/lynx-datv-receiver/releases/tag/remote-rx-card) in the Lynx receiver's repository, which also has its checksums and a smaller `.img.xz` copy.

The image itself holds no Enigma code and can't join the hub without one. The code has nothing to do with the transmission, which is never encrypted and stays in clear on the air.

## Step 2: Flash the card

1. Install Raspberry Pi Imager from raspberrypi.com/software.
2. Unpack the zip to get the `.img` (about 4.2 GB, so make sure there is room). On a Mac, double-click it. On Windows, right-click it and choose Extract All.
3. In Imager choose **Device** Raspberry Pi Zero 2 W, **Operating system** *Use custom* (at the bottom of the list) and the `.img`, then your microSD card (8 GB or larger; everything on it is erased). Check it's the right one.
4. If it offers customisation, skip it: The card needs none. Let it finish verifying.

## Step 3: At the site

1. Card in. Antenna to the tuner's top RF input (a Knucker: the lower one, nearest the board). Tuner to the Pi's middle micro-USB socket, marked USB, and power the tuner. Power the Pi through its corner socket, marked PWR IN. Within about three minutes a Wi-Fi called **Lynx-Rx-AB12** appears (the last four characters are this receiver's own).
2. Join it with a phone. The set-up page opens by itself; if it doesn't, open `http://4.3.2.1`.
3. Paste or type your **Enigma code**, choose the site's Wi-Fi and type its password. Town and locator are optional.
4. The set-up Wi-Fi goes away. If it stays off for 10 minutes, you're done. If it comes back, join it again: The page says what went wrong, such as a mistyped password. The password is kept on the receiver only and isn't sent to the hub.

## Step 4: Get it approved

1. **Tell Justin, G8YTZ, that your receiver is waiting.** He sees it on the hub, called `lynx-rx-ab12` or similar, and approves it. Until then the green light gives a double beat.
2. **Sign in to [Lynx Control](https://g8ytz.github.io/Lynx-Edge/control/)** with your Enigma code. Once approved, your receiver appears there.
3. **Set what it receives.** A new receiver starts on 437 MHz at 333 kS/s. Press **Change** to set the frequency and the symbol rate (bandwidth for a Knucker). You can manage its Wi-Fi networks there too.

**The receiver's own status page.** To see how it's getting on, use a phone or computer on the same Wi-Fi and open `http://lynx-rx-ab12.local` with the receiver's own four characters. If that doesn't open, use `http://` followed by its IP address, which the router lists. Type the `http://`, as `https://` doesn't work here.

It shows the frequency, callsign, MER, level and whether the picture is going to the hub; before that, the six-digit joining code. There is nothing to press. **It closes 4 hours after the receiver is switched on**, or 4 hours after it joins a new Wi-Fi, and then nothing is open on the site's network. The receiver carries on as normal. To see the page again, switch it off and on.

## Step 5: Watch the picture

Once it's approved you're sent a viewing link that starts with `srt://`. Open it in VLC (3.0.17 or later) with Media, Open Network Stream (File, Open Network on a Mac), or try ffplay. There is only a picture while a signal is being received.

## The green light

The Pi's green light says what the receiver is doing, whether or not a display is fitted:

| The Pi's green light | |
|---|---|
| Blinking evenly | Its set-up Wi-Fi is up |
| Double beat | On the internet, waiting for Approve or calling the hub |
| Steady | Connected to the hub, no signal |
| Fast flash | Locked, and the picture is going to the hub |
| Short flash every 2 seconds | Connected to the hub, but the tuner isn't working |

It can lag by two or three seconds.

## A small display (optional)

For anyone who wants to see the status at the site: A 128 x 64 OLED with four pins (I2C), 0.96" (SSD1306 or SSD1315) or 1.3" (SH1106). It shows the callsign, MER, level and whether the picture is reaching the hub; during set-up, which Wi-Fi to join and the six-digit code. Fit it with the power off. It is found by itself, and nothing needs switching on.

| Display | Pi pin |
|---|---|
| VCC | 1 (3.3 V) |
| SDA | 3 |
| SCL | 5 |
| GND | 6 or 9 |

Go by the names on the display, not their order: Some makers swap VCC and GND.

![OLED wiring](slave/docs/remote-rx-oled-wiring.png)

| No signal | Streaming |
|---|---|
| ![No signal](slave/docs/remote-rx-oled-nosignal.jpg) | ![Streaming](slave/docs/remote-rx-oled-streaming.jpg) |

**STREAMING** means locked, connected, and stream data going out; it doesn't mean that anyone is watching.

The display type can't be changed on the card. If the picture is out of place or has rubbish down one edge, the receiver has taken your display for the other type: Unplug it, as the receiver works just as well without, and tell Justin which one you have. The 0.96" type is the one that has been tested.

## Test version

The first instructions, from the test of 22 December 2026, are in [docs/Remote-Receiver-instructions-test-2026-12-22.pdf](docs/Remote-Receiver-instructions-test-2026-12-22.pdf). They include the recovery tests (power cycles, tuner unplugged, router off for five minutes) and what testers should report. Owners can now change frequency, symbol rate and Wi-Fi themselves, in [Lynx Control](https://g8ytz.github.io/Lynx-Edge/control/). Planned next: adding a receiver to a local repeater as an extra input, linked repeaters, a logbook and statistics.

## It never needs a visit

If Wi-Fi fails, or the hub stops answering, the set-up page comes back by itself and says what happened. See [slave/card/README.md](slave/card/README.md) for the full list.

## Status

Started on 27 December 2026 from the `remote-rx-hub` work in [lynx-datv-receiver](https://github.com/G8YTZ/lynx-datv-receiver) (commit 58c85dd); earlier history is there. **The join command and the updater still fetch from lynx-datv-receiver.** Cards already in the field update from there, so its `remote-rx-hub` branch has to stay in place. Moving them to this repository is a separate step, to be tested on a card first.

## Licence

GNU Affero General Public License v3.
