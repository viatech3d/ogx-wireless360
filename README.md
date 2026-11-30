# ogx-wireless360

![ogx-wireless360](images/header.jpg)

Play your **original Xbox with Xbox 360 wireless controllers**.

You only need the official Xbox 360 Wireless Receiver for Windows and a simple adapter cable.
No soldering and no extra circuit boards: a small app on your Xbox does the rest. Your 360
controllers then work in the dashboard and in your games, with vibration and up to four players.

> **Not related to the OGX360 project.** OGX360 is a different project that uses an extra
> circuit board (a microcontroller) between the controller and the Xbox. ogx-wireless360 needs
> no extra hardware at all, just a passive cable and the app.

> [!WARNING]
> **Only tested on an original Xbox version 1.6 with a softmod.**
> It is **not known** whether it works on consoles with a **128 MB RAM upgrade** or with a
> **modchip**. It has never been tried on them. If you use it on one of those consoles, you do
> so at your own risk. Please open an issue to tell us how it went.

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/viatech3d)

If you enjoy this project, you can support it on
[Buy Me a Coffee](https://buymeacoffee.com/viatech3d). Thank you!

---

## What you need

- **The official Microsoft Xbox 360 Wireless Gaming Receiver for Windows.** The small black USB
  receiver sold for PCs. Third-party copies haven't been tested.

  <img src="images/receiver.jpg" alt="Official Xbox 360 Wireless Gaming Receiver for Windows" width="300">

- **An adapter cable from the Xbox controller port to a USB socket.** Search for "original Xbox
  to USB adapter". It's just wires inside, nothing else. Check the ends: one must **plug into
  the Xbox controller port** and the other must be a **female USB socket** (a hole where you plug
  the receiver in). Many cables sold for using Xbox controllers on a PC are the other way round
  (Xbox socket + USB plug) and won't work.

  <img src="images/adapter.jpg" alt="Original Xbox controller port to USB adapter cable" width="300">

- **Xbox 360 wireless controllers**, up to four.
- **An original Xbox that can run homebrew apps**, with a dashboard that can launch apps, such
  as XBMC4Gamers. Tested only on a **version 1.6 Xbox with a softmod**; 128 MB RAM upgrades and
  modchips are untested (see the warning above).
- **A way to copy files to your Xbox.** FTP is the easiest.

You don't need an original Xbox controller: the app can be used with a 360 controller too.

## Installing

1. Go to the [Releases](../../releases) page and download `ogx-wireless360-v1.1.0.zip`.
2. Unzip it. You'll get a folder called `ogx-wireless360`.
3. Copy that whole folder to the apps folder on your Xbox, usually `E:\Apps` or `F:\Apps`
   (wherever your dashboard looks for apps). Copy everything inside it, not just the `.xbe`.
4. Plug the receiver into one of the controller ports with the adapter cable.

The app shows up in your dashboard as **ogx-wireless360**, with its own picture.

## Pairing your controllers

If your controllers already work with this receiver (for example, you used them on a PC), skip
this.

Otherwise, pair each controller once: press the button on the receiver, then the small connect
button on the top of the controller. The lights spin for a moment and stop when they find each
other. The pairing is remembered.

## Using it

This is the **recommended and safest way**: nothing is written to your hard drive, and turning
the console off undoes everything.

1. Turn on your Xbox and open **ogx-wireless360** from your apps. You can use an original
   controller or a 360 controller.

   ![The app before turning it on](images/main-disabled.png)

2. Choose **Enable Xbox 360 controllers** and press A.

   ![Ready](images/ready.png)

3. After a 3-second countdown you're back in the dashboard. Turn on your 360 controllers and
   play. (Press any button during the countdown if you'd rather stay in the app.)

When a controller connects or disconnects, a small notice shows which player it is:

![Controller connected](images/controller-connected.png)

Good to know:

- **It stays on until you turn the console off.** Launching games and going back to the
  dashboard doesn't switch it off. When you turn the Xbox off, everything goes back to normal.
- **Up to four controllers.** The first one you turn on is player 1, the next one player 2, and
  so on.
- **Vibration works**, as long as the game uses it.
- **While it's on, your original controllers won't respond** (in games or in the app). Use the
  360 controllers.
- **To switch it off** without turning off the console, open the app again and choose
  **Disable**.

  ![The app while it's on](images/main-enabled.png)

## Settings

![Settings](images/settings.png)

- **Language:** English, Spanish, French or German. The first time, the app opens in Spanish;
  change it here.
- **Controller notifications:** turn the "controller connected" notice on or off.
- **Start when the console turns on:** optional and risky, see below. You don't need it: the
  manual way is the safest.

## Starting automatically (optional, risky, NOT recommended)

> [!CAUTION]
> **This feature is completely optional and quite risky.** It modifies the file your console
> opens when it starts. If something goes wrong (a power cut while it's working, a wrong file
> chosen, an unusual softmod setup...), **your console may no longer boot and you could be left
> with an unusable Xbox** that needs advanced repair.
>
> **The manual way is the safest one:** open the app and choose **Enable Xbox 360 controllers**
> each time you turn the console on (see [Using it](#using-it)). It never touches your hard
> drive and it's all you need. Only use the automatic start if you understand the risk and know
> how to recover a softmodded Xbox.

Instead of opening the app every time, you can let it start by itself whenever you turn the
console on. If the receiver is plugged in, your 360 controllers are switched on; if it isn't,
you just go to your dashboard as usual.

![No receiver](images/no-receiver.png)

**This changes how your console starts, so please read this first:**

- The app replaces the file your softmod opens when the console starts (on many softmods it's
  `C:\evoxdash.xbe`) with its own small starter. The original is kept right next to it as a
  backup, and another copy goes into the app's `respaldo` folder.
- The app asks you twice and you have to **hold A** to confirm, so it can't happen by accident.
  It refuses files that would be dangerous to replace, and it checks whether your softmod really
  opens the file you chose.

  ![Warning](images/autostart-warning.png)

- **Don't turn the console off while it's working.**
- **Emergency exit: turn the console on with the DVD tray open** (press the eject button to turn
  it on). The automatic start is skipped and you go straight to your dashboard.

To set it up: **Settings → Start when the console turns on**, read the warning, hold A, then
choose the file your softmod opens and the dashboard to go to afterwards (for example
`E:\Apps\XBMC4Gamers\default.xbe`).

![Choosing the file](images/autostart-browser.png)

![Last check before installing](images/autostart-confirm.png)

To undo it, choose the same option again (it now says **Yes**) and hold A. The original file is
put back exactly as it was.

If you choose **Disable** in the app, the automatic start won't switch the controllers back on
until you turn the console off and on again.

## Games

It works in the dashboard and should work with most games. Tested and working:

- Forza Motorsport (vibration and two-player split screen too)
- Dead or Alive Ultimate (DOA2)
- Dead or Alive 3
- XBMC4Gamers (the dashboard)

If you try other games, please tell us how it went, good or bad, by opening an issue.

## Something not working?

**My 360 controller doesn't do anything.**
Check that the light on the receiver is on and that the app is enabled (or that the automatic
start found the receiver). Then turn the controller off and on again.

**The console's power light blinks red and orange.**
The receiver wasn't found when a game or the dashboard started. Check the cable and the
receiver, then turn the console off and on.

**A game shows strange graphics or freezes.**
Turn the console off. That undoes everything. Then open an issue with the name of the game.

**I want to send a report.**
Open the app, go to **Diagnostic tools** and choose **View technical report**. The same
information is saved in the app's folder, in `ogx-wireless360_log.txt` and `x360exit.txt`.
Attaching those two files to your issue helps a lot.

## Questions

**Does it change my games or my hard drive?**
No, unless you turn on the automatic start (see above). Normally it only lives in memory and
it's gone as soon as you turn the console off.

**Will it work with the Xbox 360 "Play & Charge" cable or wired 360 controllers?**
No. You need the wireless receiver and wireless controllers.

## Support the project

If ogx-wireless360 brought your 360 controllers to your original Xbox, you can buy me a coffee:

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/viatech3d)
