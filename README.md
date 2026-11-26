<div align="center">

# LomiNoki

**The cutesy table duo.** Two small desk robots, Lomi and Noki, with screen faces that show their feelings, keep your study timer and play your music.

</div>

---

## About

LomiNoki (LNR, the LomiNoki Robots) is a pair of table robots in the spirit of Eilik and other desk companions, but built from scratch and kept affordable.

- **Lomi** is the girl
- **Noki** is the boy

Each one sits on a wooden octagon base, its face lives on a colour screen, and its mood changes with what's happening around it, like how much battery it has, whether it's charging, or whether something gets too close.

The bodies and casings are 3D printed, and the bases are wood with LEDs that glow when charging.

## Concept sketches

Early concept sketches. **#1 is the chosen design**: a rounded screen head with floppy ears, a little round body and arms, sitting on its base. These may change depending on how viable the build turns out to be.

<p align="center">
  <img src="design/sketches/sketch-1.png" alt="Concept #1, chosen: screen head with floppy ears on a round body" width="24%">
  <img src="design/sketches/sketch-2.png" alt="Concept #2: round head with side ear discs and a chest ring" width="24%">
  <img src="design/sketches/sketch-3.png" alt="Concept #3: boxy screen head with round side ears" width="24%">
  <img src="design/sketches/sketch-4.png" alt="Concept #4: cat-eared hood on a round brick base" width="21%">
</p>

### Notebook page

The first brainstorm for LomiNoki.

<p align="center">
  <img src="design/notebook-page.jpg" alt="Handwritten notebook page listing LomiNoki ideas and emotions" width="60%">
</p>

## Version 1

- **Robot face** that cycles through cute expressions by default
- **Emotions** linked to battery, charging and proximity (see below)
- **Pomodoro timer**: tap its head to switch the screen to a timer, pick 5 / 15 / 25 min, hold to start
- **Bluetooth speaker** for music and podcasts from your phone
- **Music visualiser**: the screen turns into moving audio visuals while music plays
- **USB-C charging**, with the base LEDs lighting up when it's plugged in

## Emotions

| Emotion | When |
|---|---|
| 😊 Happy | Greeting you, and when the battery is at a decent level |
| 😢 Sad | Low battery. It asks *"will you charge me?"* |
| 🤩 Excited | You said yes and plugged it in. The base LEDs light up |
| 😨 Scared | You said no, or something comes too close (proximity sensor) |

## Parts (v1)

| Part | Job |
|---|---|
| ESP32-WROVER | Brain, Bluetooth audio, Wi-Fi for later |
| 2.4" ST7789 colour screen | The face |
| MAX98357A amp + 3 W speaker | Voice and music |
| TTP223 touch sensor | Tap for the timer |
| VL53L0X distance sensor | Scared reaction |
| LiPo battery + USB-C charging board | Power |
| LED ring | Base glow while charging |
| Wooden octagon base + 3D-printed body | Shell |

Target budget: under ₹5,000.

## Roadmap

- [ ] v1 breadboard: face, emotions and battery moods
- [ ] Pomodoro timer on tap
- [ ] Bluetooth speaker + visualiser
- [ ] 3D-printed body and wooden base
- [ ] v2: Talking Tom style listen and repeat (mic)
- [ ] v2: phone web page as a trackpad, Pong and more one-hand games
- [ ] Lomi and Noki personalities: different faces, voices and colours
- [ ] Final dimensions

---

Made by Aamna Khan.
