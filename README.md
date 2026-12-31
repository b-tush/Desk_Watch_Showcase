# Desk Watch

**A Raspberry Pi touchscreen desk clock with a local AI assistant, Bluetooth speaker, smart light control, photos, reminders and markets.**

![An AI desk clock in a white case](images/cover.png)

> **Want the source code?** This page shows the project; the code is kept private.
> [Contact me to ask for it](https://github.com/b-tush/Desk_Watch_Showcase/issues/new?title=Source%20code%20request).

## Description

Desk Watch turns a Raspberry Pi and a touchscreen into a desk clock you can talk to. Tap the microphone and ask a
question: speech recognition and the AI model both run on the Pi, so no cloud AI is used. It is also a Bluetooth speaker
for your phone, a photo frame, a calendar with spoken reminders, and a control panel for WiZ and Wipro smart lights.

It started as a hobby project to find out how useful a small local language model can be on a Raspberry Pi 4.

## Screens

| | |
|---|---|
| ![Clock](images/clock.jpg) **Clock**: weather, reminders, voice | ![Light photo](images/clock-light-photo.jpg) **Text colour** follows the photo behind it |
| ![Flip clock, light](images/flip.jpg) **Flip clock**: light theme | ![Flip clock, dark](images/flip-dark.jpg) **Flip clock**: dark theme |
| ![Lights](images/lights.jpg) **Lights**: a knob for each light | ![Music](images/music.jpg) **Music**: from your phone |
| ![Calendar](images/calendar.jpg) **Calendar**: reminders by day | ![Markets](images/markets.jpg) **Markets**: India and US indexes |
| ![Overview](images/overview.jpg) **Overview**: jump to any screen | ![Settings](images/settings.jpg) **Settings**: everything on the touchscreen |

The pictures use sample data.

## Features

- **Clock:** digital, analog and words designs, eight fonts, a flip clock, and widgets you can drag anywhere.
- **Local AI and voice:** ask a question out loud and read the answer. Commands such as "next song", "volume fifty" and
  "remind me tomorrow to call the dentist" also work.
- **Bluetooth speaker:** play music from a phone, with controls and volume on the clock.
- **Smart lights:** WiZ and Wipro lights over your own Wi-Fi, with brightness, white, colour and scenes.
- **Photos:** a slideshow from a folder on the Pi or from Nextcloud.
- **Phone and Mac app:** see and control the clock live from another device.
- **Low power mode:** only the time, dim on black, by hand or on a night schedule.
- **Any orientation:** landscape or portrait.

## From your voice to an answer

<img src="images/voice-map.png" alt="You speak, speech becomes text, fixed rules handle commands, and the AI answers everything else" width="480">

## The case

![The parts of the case](images/parts.png)

## Built with

| Part | Used |
|---|---|
| Hardware | Raspberry Pi 4 (4 GB), touchscreen, microphone, 3D-printed case |
| Interface | HTML, CSS and JavaScript, shown full screen in Chromium |
| Server | Python |
| AI and speech | Ollama with Qwen2.5 0.5B, and Vosk |
| Bluetooth and sound | BlueZ and PipeWire |
| Smart lights | pywizlight (WiZ) and tinytuya (Wipro) |
| Weather | [Open-Meteo](https://open-meteo.com) |

## Get the source code

The source code is available on request.

1. Open a [source code request](https://github.com/b-tush/Desk_Watch_Showcase/issues/new?title=Source%20code%20request). You need a free GitHub account.
2. Say who you are and what you would like to use it for.
3. I will reply there.

Requests are public, so please don't include your email address, phone number or other private details.

---

WiZ, Wipro, Raspberry Pi and other names belong to their owners; this project is not connected with them.
