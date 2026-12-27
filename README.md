# omarchy-momentum

Sennheiser Momentum 4 headphones in the Omarchy bar. Battery, codec, noise cancelling, transparency, anti-wind and the headphone settings, straight over Bluetooth. No Sennheiser app, no account.

- Click: open the headphone panel
- Right-click: cycle noise mode (Adaptive, Custom, Off)
- Scroll: transparency, in Custom mode

In the panel:

- **Header:** battery, and the codec and sample rate of the current audio output. Over the USB cable it shows the cable's format instead.
- **Noise:** Adaptive lets the headphones pick the noise cancelling level. Custom uses the transparency slider. Off turns noise cancelling off.
- **Transparency:** how much outside sound comes through in Custom mode, from Blocked (full noise cancelling) to Let in.
- **Anti-wind:** Off, Auto or Max.
- **Sound, Behaviour, Auto power off:** the same switches as the Sennheiser app. Settings your firmware does not have are hidden.
- **Mic:** when an app records from the headphones, they switch to call mode and sound worse until it stops. The panel names the app, or says they are stuck in call mode with nothing recording. Release cuts every app off the headphone mic and switches straight back to music mode. The app can open the mic again next time you talk to it.
- **Mic is muted:** taking the headphones off during a call or dictation mutes their mic. If the call ends before you put them back on, the mic stays muted and they say "Mute on" the next time an app records. The panel shows this, and Unmute turns the mic back on.
- **Resume music after calls:** off by default. Call mode pauses your music or video, and it stays paused afterwards. With this switch on, the widget notes what was playing when call mode started and presses play on it once music mode is back.

## Requirements

- Omarchy 4 (Quattro shell)
- The headphones paired and connected over Bluetooth. Over the USB cable alone only the audio output is shown.

## Install

```sh
omarchy plugin add https://github.com/mohak34/omarchy-momentum.git --yes
omarchy plugin enable mohak34.momentum
```

Nothing to build. The widget runs `m4.py`, a standard-library Python script that reads or changes the headphones once and exits, so nothing stays running between clicks. The one exception is the resume switch: while it is on, `m4.py resume-after-calls` runs in the background, waiting for audio events. Nothing polls either: it reads the headphones when you open the panel and once when they connect.

From a terminal:

```sh
python3 ~/.config/omarchy/plugins/mohak34.momentum/m4.py status
python3 ~/.config/omarchy/plugins/mohak34.momentum/m4.py set noise adaptive
python3 ~/.config/omarchy/plugins/mohak34.momentum/m4.py release-mic
python3 ~/.config/omarchy/plugins/mohak34.momentum/m4.py unmute-mic
python3 ~/.config/omarchy/plugins/mohak34.momentum/m4.py resume-after-calls
```

## Not supported

- **EQ, firmware updates, voice prompts:** not implemented.
- **Hi-res audio mode:** needs aptX Adaptive, which Linux does not have.
- **Charging state:** the headphones only announce it, they never answer when asked, and the script does not stay connected to listen.

## Credits

Command ids come from the reverse engineering in [DanSmith888/omarchy-momentum4](https://github.com/DanSmith888/omarchy-momentum4) and [timmo001/omarchy-momentumctl](https://github.com/timmo001/omarchy-momentumctl).

## Remove

```sh
omarchy plugin remove mohak34.momentum
```
