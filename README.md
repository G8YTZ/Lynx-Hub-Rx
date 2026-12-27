# Lynx Hub Rx

The **BATC Hub version** of the Lynx Remote Rx: a small receiver at another site, built from a Raspberry Pi Zero 2 W and an unmodified tuner, that sends what it receives to the **BATC hub** over SRT. From the hub, members can watch it, subscribe to it, or take it as an input to their own Lynx Rx or repeater. It reports lock, quality, callsign and what it is tuned to, and it is set up and managed from the hub's page, so nobody needs to log into it.

It can be built from a ready-made card image with no commands: The card offers its own Wi-Fi with a set-up page, asks the hub to join, and waits to be approved. It has a small display and a green light that show what it is doing.

## Two versions of the Remote Rx

| | **Hub Rx** (this repository) | **Direct Rx** |
|---|---|---|
| Sends its picture to | The BATC hub | Your own Lynx Rx |
| Set up and managed from | The hub's page | Your Lynx Rx's Config page |
| Ports to open | None, at either end | One at your Lynx Rx |
| Best for | Sharing a well-sited receiver with others | A receiver of your own, feeding your own Lynx |
| Distance | The hub is a central point on the internet | A long way from your Lynx Rx is a long hop: A Remote Rx in Australia feeding a Lynx in the UK goes there and back |
| Repository | [Lynx-Hub-Rx](https://github.com/G8YTZ/Lynx-Hub-Rx) | [lynx-datv-receiver](https://github.com/G8YTZ/lynx-datv-receiver), in its `slave` folder |

The Hub Rx is the version that will carry on being developed. The Direct Rx stays supported, and suits anyone who wants to connect to their own Lynx Rx.

## Where things are

- [slave/README.md](slave/README.md): Building a Remote Rx, from a blank SD card.
- [slave/card/README.md](slave/card/README.md): The ready-made plug-and-play card image.
- [docs/HUB.md](docs/HUB.md): How a Remote Rx joins and talks to the hub.
- [slave/UPDATE-DISCIPLINE.md](slave/UPDATE-DISCIPLINE.md): The rules that keep the Update button working on units nobody can reach.

## Status

This repository was started on 27 December 2026 from the `remote-rx-hub` branch of [lynx-datv-receiver](https://github.com/G8YTZ/lynx-datv-receiver) (commit 58c85dd), with its tests. History before that date is in that repository.

**The installer, the join command and the update mechanism still fetch from lynx-datv-receiver.** Cards already in the field update from there, so its `remote-rx-hub` branch has to stay in place. Moving them to this repository is a separate step, to be done carefully and tested on a card before anything is changed.

## Licence

GNU Affero General Public License v3.
