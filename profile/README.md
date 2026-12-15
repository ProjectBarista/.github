# ProjectBarista

We build open-source software that connects a **Wii U GamePad** to your PC over Wi-Fi.
Keep the game on your monitor and the map in your hands, or stream your Linux desktop to the GamePad.

## Our projects

- **[Barista](https://github.com/ProjectBarista/Barista)** pairs your GamePad, streams video and audio to it, and sends button presses, touch and motion back to your PC.
- **[Cortado](https://github.com/ProjectBarista/Cortado)** is our independent fork of [Cemu](https://github.com/cemu-project/Cemu). It puts the Wii U’s second screen on the GamePad and lets you scan amiibo with its NFC reader.
- **[libbarista](https://github.com/ProjectBarista/libbarista)** is the C and C++ SDK that connects Cortado to Barista. Use the [examples](https://github.com/ProjectBarista/libbarista/tree/main/examples) to add GamePad support to your own app.

## Connect your GamePad

Start with [Barista on Linux](https://github.com/ProjectBarista/Barista#linux) or the [Windows 11 preview](https://github.com/ProjectBarista/Barista#windows).
Barista needs exclusive use of a compatible **5 GHz Wi-Fi adapter** during a session. Windows requires a [supported USB adapter](https://github.com/ProjectBarista/Barista#supported-usb-adapters).

To play with both screens, pair your GamePad in Barista, start **Screen + controller** mode, then [set up Cortado](https://github.com/ProjectBarista/Cortado/blob/main/BUILD.md#barista-gamepad-support).

## Get involved

Tried a new Wi-Fi adapter? Share the model, chipset, operating system and how well it worked in the [Barista Discord](https://discord.gg/HNhEUW2tWj). If you hit a problem, the [troubleshooting guide](https://github.com/ProjectBarista/Barista/blob/main/docs/troubleshooting.md) shows how to collect a support report.

GamePad support is experimental. ProjectBarista is independent of and not affiliated with Nintendo.
