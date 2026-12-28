![MAX Remote: your coder reaches your BMW from anywhere, you press Allow](images/banner.png)

# MAX Remote: remote BMW coding over an ENET cable

A small free Windows app for the PC at the car. It lets your coder reach the BMW on your ENET cable from anywhere, with their own E-Sys.

**[Download MAX-Remote.exe](https://github.com/kdrcoding/max-remote/releases/latest/download/MAX-Remote.exe)** (version 1.2.0, about 0.6 MB, Windows 11, nothing to install)

| | | |
|---|---|---|
| ![1. Send the address](images/step-1.png) | ![2. Press Allow](images/step-2.png) | ![3. Your coder works](images/step-3.png) |

> **This is a beta.** It passed our own tests with a simulated car, but it has not been used on a real car yet. Start with reading the car, and make a full backup before you code. Tell us how it went: [@EsysMaxbot](https://t.me/EsysMaxbot).

## Why MAX Remote

![0.6 MB, 0.05 ms added per question, built in Rust, no ads, accounts or tracking](images/why.png)

- **Light.** The whole app is one file of about 0.6 MB. Our older tool, KDR ENET, was 59 MB. There is nothing to install.
- **Fast.** It adds about 0.05 milliseconds to each question E-Sys asks the car. Your internet connection is hundreds of times slower than that, so you never feel the app.
- **Written in Rust.** Rust makes small programs that start right away, and it rules out whole groups of memory bugs that crash other apps. There is no heavy framework underneath, only Windows itself.
- **You stay in charge.** A new coder can't reach the car until you press **Allow**, and **Stop** ends it. While your coder is working, Stop asks once first.
- **It tells you what is wrong.** No cable, no ignition, no VPN, a blocked firewall, a weak battery or a poor link: the window says so in plain words.
- **It asks for little.** It needs administrator rights only if you let it open the firewall, and only for this one connection.

## At the car

1. Plug the ENET cable into the car and the PC. Connect a battery charger and switch the ignition on.
2. Start the VPN you share with your coder: Radmin VPN, Tailscale, ZeroTier or Hamachi. Is your coder in the same house? Then press **At home** in the app instead.
3. Open `MAX-Remote.exe`. If it says the firewall blocks your coder, press **Open the firewall** and answer **Yes**.
4. Press **Copy** and send the address to your coder.
5. When the app asks, check the address with your coder and press **Allow**.
6. Press **Stop** when the work is done.

Same coder every time? After Allow, press **Always allow**. That coder then connects without a question while the app is open and not stopped. **Ask next time** takes it back. Press it only for somebody you know, on a VPN network with a password: the app knows your coder by the VPN address.

## For the coder

1. In E-Sys, open the connection window and choose **Connection via gateway URL**.
2. Paste the address, for example `tcp://26.1.2.3:6801`.
3. Pick the target that fits the car and connect.

Your tool has no box for an address and only searches for the car? Search once, wait until your customer presses **Allow**, then search again. This is new, works for F-series and most G-series cars, and needs a VPN that passes the search on. Some tools also talk to the head unit directly: MAX Remote does not pass that on.

## Good to know

- **Nobody reaches the car until you press Allow**, except a coder you chose to always allow. Only one coder at a time.
- If the car's network restarts during coding, your coder can go on when the same car is back within 5 minutes.
- Used an older version? Save the new file over the old one and open that.
- The app shows the VIN, how good the internet link is and, on most cars, the battery voltage.
- **For reading and coding, not for flashing.** If the internet drops during a flash, a module can be left dead.
- Keep the car on a charger and use a network cable instead of Wi-Fi if you can.
- **Plug the laptop in and set Windows not to sleep.** On its own battery it can fall asleep and cut your coder off.
- **A port opened in your router without a VPN does not work,** and that is on purpose: it would show your car to the whole internet.
- It sends nothing to us. The log stays on your PC: `%LOCALAPPDATA%\MAX Remote\log.txt`.
- E-Sys, PSdZData and the VPN are not included.

## Help

Something doesn't work? Send a screenshot and the log file to [@EsysMaxbot](https://t.me/EsysMaxbot) on Telegram. General questions: ask other users in our [Telegram group](https://t.me/Esysmaxchat).

## Do you code BMWs yourself?

[E-Sys MAX](https://esysmax.com) shows E-Sys coding settings in plain English, makes backups and explains faults.

---

Use it at your own risk, and only on a car you are allowed to work on. MAX Remote is not made by or connected with BMW AG. The car and addresses in the pictures are made up.

Free to use. The source code is not included. Parts by others: [THIRD-PARTY.txt](THIRD-PARTY.txt). © 2026 KDR Coding.
