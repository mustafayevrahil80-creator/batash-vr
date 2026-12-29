<p align="center"><img src="media/banner.jpg" alt="Batash VR: hand-controlled VR on an ordinary Android phone" width="100%"></p>

<p align="center">
<a href="../../raw/main/download/BatashVR.apk"><b>Download the APK</b></a> ·
<a href="#install">Install</a> ·
<a href="README.bn.md">বাংলা</a> ·
<a href="https://discord.gg/nnP5bwHVqQ">Discord</a> ·
<a href="../../issues">Report a problem</a>
</p>

<p align="center"><a href="DONATE.md"><kbd>&nbsp;💛 Support Batash VR&nbsp;</kbd></a></p>

<h3 align="center">Latest version: 0.26 (28 December 2026)</h3>

<p align="center">To see which version you have, open your phone's <b>Settings → Apps → Batash VR</b>. If your number is lower, download the APK again and install it over the old one. <a href="CHANGELOG.md">What is new</a></p>

Batash VR turns an ordinary Android phone into a VR headset that you control with your bare hand. App windows float in your own room, and you point, pinch and drag them. There is no controller to buy.

A Meta Quest 3S costs about 50,000 taka in Bangladesh. This project is one person's attempt to get something like it out of a phone they already own.

<p align="center"><img src="media/kopa.gif" alt="Kopa: cutting flying blocks with a katana over a river" width="480"></p>
<p align="center"><sub>Kopa, the built-in block-cutting game. This clip was rendered on a computer from the game code of an earlier version.</sub></p>

## What it does

- **Follows your hand with the phone's back camera.** Touch thumb and index finger together to click, or tap a window with one finger.
- **Follows your head without a gyroscope.** The app watches how your room moves in the camera picture. It was built on a phone that has no gyroscope at all.
- **Floats windows in your room:** YouTube, a browser, notes, a calculator, photos, a clock and a teleprompter. Leave a window in one spot of the room, or let it come along with you.
- **Cinema:** watch videos on a big screen in a dark hall, including 360° and 3D videos.
- **Kopa:** cut flying blocks with a katana by a river in the early light. There is no music, only birds, water, wind and the sound of your cuts. A short lesson shows you how to play.
- **Onubad:** look at English text and read it in Bangla, on the phone itself.
- **Bangla typing:** write "ami valo asi" and get Bangla letters.
- **Places:** swap your room for a starry night, a lake, a snowy forest and more.
- **Mouse, keyboard and controller:** connect one to your phone and use it in place of your hand. This is new and not yet tried on a real phone.
- **English or Banglish menus,** and a tutorial inside the app.
- **Recording:** save what you see as an upright 9:16 video, ready to post.

| The menu | Places |
| --- | --- |
| <img src="media/menu.jpg" alt="The menu floating in a room"> | <img src="media/places.jpg" alt="Choosing a place, with the starry night around you"> |

<sub>Pictures come from an emulator and from earlier versions, so details may look different.</sub>

## What you need

- Android 9 or newer. Nearly all phones of recent years are 64-bit; for older 32-bit phones there is a file of its own
- A working back camera
- For the full VR view: any phone VR box that leaves the back camera uncovered. A short lens setup matches the picture to your eyes. You can also try the app with the phone in your hand.

> [!NOTE]
> Batash VR is young. It is made and tested on one phone, a Honor X7e (Helio G81 Ultra, 6 GB RAM, Android 16), held in the hand and in a Shinecon G10 headset. Version 0.26 ran at a steady 30 fps there. Users have reported 0.25 running well on a Samsung Galaxy S20 FE and with problems on an Infinix GT 30 Pro. If you try it on another phone, please [tell us how it went](../../issues/new?template=phone-report.yml).

## Install

1. On your phone, download [BatashVR.apk](../../raw/main/download/BatashVR.apk) (63 MB), now version 0.26. If your phone says the app does not fit it, it may be an older 32-bit phone: take [BatashVR-32bit.apk](../../raw/main/download/BatashVR-32bit.apk) (57 MB). That file has not been tried on a phone yet.
2. Open the file. Android asks you to allow installs from your browser: allow it, then go back and tap **Install**.
3. Google Play Protect may warn that it does not know the app, because it does not come from the Play Store.
4. Open Batash VR and allow the camera.

To update, install the new APK over the old one. Your settings stay. The menus are in English. You can switch them to Banglish, which is Bangla in English letters.

## How to use it

| To do this | Do this |
| --- | --- |
| Aim | Look at the thing |
| Click | Touch thumb and index finger together |
| Scroll | Hold the pinch and move your hand up or down |
| Move a window | Hold the bar under it and turn |
| Bring a window closer or push it away | Hold the bar and pull or push your hand |

Good light helps the camera see your hand.

## Opening other Android apps

Opening other apps in Batash VR's floating windows currently requires [Shizuku](https://shizuku.rikka.app/). Batash VR does not support this feature without Shizuku or by using root directly.

1. Install Shizuku and follow its [official setup guide](https://shizuku.rikka.app/guide/setup/).
2. Start Shizuku with Wireless debugging on Android 11 or newer, or choose Shizuku's root mode on a rooted phone. Root mode still requires Shizuku to be installed and running.
3. Open Batash VR and try the app windows.

This integration has not been tested and may not work on every phone. Do not grant root access to Batash VR; root mode, when available, is for starting Shizuku.

## Known problems

- In 0.26 hand tracking inside the game Kopa can be worse than before.
- Windows can still shift a little when you turn your head or walk.
- Hand tracking can go wrong for a moment. Very fast hand moves can lose the hand.
- The view brightens suddenly when you leave Kopa.
- The phone gets warm. Version 0.26 used about 15% of the battery an hour and reached 40 °C.
- Mouse, keyboard and controller have not been tried on a real phone yet.
- The "Computer" button does not work yet for visitors: it needs a Windows program that is not published.
- Opening your other phone apps in a window needs Shizuku. We have not tested it, and [one user reports](https://github.com/P-Tanjim/batash-vr/issues/7) that the apps do not open.
- Walking around works only roughly, and not at all inside the places.

## Privacy

Hand and head tracking run on your phone, and so does Onubad. Three things use the internet: web pages and YouTube, voice typing, and Google's text reader (ML Kit), which sends Google usage statistics but not your pictures or text. The app asks for the camera to see your hand and room, and for the microphone for voice typing and recording.

## Help and news

Join the [Batash VR Discord](https://discord.gg/nnP5bwHVqQ) to ask for help, report a bug, suggest an idea or hear about new versions first. Testers whose phone has a gyroscope or a wide camera are very welcome. English and Bangla are both fine.

## Like it?

Give the repository a ⭐ so that more people find it, and follow the account to see what comes next. What changed in each version is in the [changelog](CHANGELOG.md).

If you want to help with money, see [how to support Batash VR](DONATE.md). The app stays free.

## Using or sharing it? Credit is required

Batash VR is made by **[P-Tanjim](https://github.com/P-Tanjim)**. It is free to use, but if you show, share or use it in anything public, such as a video, post or project, you must say who made it and link here:

```
Batash VR by P-Tanjim: https://github.com/P-Tanjim/batash-vr
```

Please do not present it as your own. The full terms are in [LICENSE.md](LICENSE.md).

## Work by others

The source code of Batash VR is not published. The app uses work by others, listed with their licences in [CREDITS.md](CREDITS.md).

Batash VR is not connected to Meta or Google.
