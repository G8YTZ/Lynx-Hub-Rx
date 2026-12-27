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
| Masthead LNA, bias-T and SAW filter for the band | Antenna, LNA, coax, bias-T, SAW filter, then the tuner. |
| A small OLED display (optional) | See below. Without it, the green light does the same job. |

The wiring is in [slave/README.md](slave/README.md#wiring) and [slave/docs/remote-rx-wiring.svg](slave/docs/remote-rx-wiring.svg).

## Step 1: Get the card image

Download the image (`lynx-remote-rx.img.xz`) from the BATC: *the download link goes here*.

## Step 2: Flash the card

Raspberry Pi Imager: **Device** Raspberry Pi Zero 2 W, **Operating system** *Use custom* and the image, then the card. Unpack the `.img.xz` first and pick the `.img` if Imager won't take it (on a Mac it had to be unpacked). If it offers customisation, choose no: The card needs none.

## Step 3: At the site

1. Card in, tuner connected, power on. Within about three minutes a Wi-Fi called **Lynx-Rx-AB12** appears (the last four characters are this receiver's own).
2. Join it with a phone. The set-up page opens by itself; if it doesn't, open `http://4.3.2.1`.
3. Paste or type the **Enigma code** (the hub's joining code, which the BATC sends to members), choose the site's Wi-Fi and type its password. Town and locator are optional.
4. The set-up Wi-Fi goes away. If it comes back, join it again: The page says what went wrong.

## Step 4: Approve it on the hub

On the hub's Receivers page it appears as `lynx-rx-ab12`, asking to join, with a six-digit code (also on the display, if fitted). Check the codes match, give it a name, and press **Approve**. From then on the hub's page manages it, including the **Update** button.

More about this in [docs/HUB.md](docs/HUB.md) and [slave/card/README.md](slave/card/README.md).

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

If the picture is two dots out or has rubbish down one edge, put `OLED="sh1106"` or `OLED="ssd1306"` in `/etc/lynx-slave.conf`. `flip` turns it upside down and `off` turns it off. **STREAMING** means locked, connected, and stream data going out; it doesn't mean that anyone is watching.

## It never needs a visit

If Wi-Fi fails, or the hub stops answering, the set-up page comes back by itself and says what happened. See [slave/card/README.md](slave/card/README.md) for the full list.

## Building by hand, and the code

You don't need this to use the Hub Rx. [slave/README.md](slave/README.md) is the long guide for building a Remote Rx on a blank Pi (this is how the Direct version is installed); [slave/card/README.md](slave/card/README.md) covers building the image yourself; [slave/UPDATE-DISCIPLINE.md](slave/UPDATE-DISCIPLINE.md) holds the rules that keep the Update button working on units nobody can reach.

## Status

Started on 27 December 2026 from the `remote-rx-hub` work in [lynx-datv-receiver](https://github.com/G8YTZ/lynx-datv-receiver) (commit 58c85dd); earlier history is there. **The join command and the updater still fetch from lynx-datv-receiver.** Cards already in the field update from there, so its `remote-rx-hub` branch has to stay in place. Moving them to this repository is a separate step, to be tested on a card first.

## Licence

GNU Affero General Public License v3.
