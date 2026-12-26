<p align="center"><img src="icon.svg" width="96" alt="Stormkeep icon"></p>
<h1 align="center">Stormkeep</h1>
<p align="center"><b>Severe weather and emergency alerts for your home: tornadoes, hurricanes, floods, winter storms and more, with sirens, voice, radar and phone alerts.</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/version-3.3.0-8A2BE2" alt="version 3.3.0">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT">
</p>

## What it does

| Area | Items |
|---|---|
| 🌪️ **Warnings** | Every National Weather Service warning and watch for your home: tornado, severe thunderstorm, extreme and high wind, hurricane, tropical storm, storm surge, flash flood, flood, coastal flood, winter storm, blizzard, ice storm, snow squall, extreme cold, extreme heat, dust storm, fire, earthquake, tsunami, and emergency orders such as evacuation, shelter in place and hazardous materials |
| 🚨 **Alarms** | 12 alarm sounds, natural Microsoft voice with offline backup, a loud repeating alarm for act-now alerts (tornado, extreme wind, tsunami, evacuation, shelter in place), safety advice spoken for every alert, all-clear announcements |
| 🗺️ **Map** | Live radar or a smooth past-hour loop (one click to switch), warning outlines, storm paths with arrival and clear times, timeline you can scrub |
| 🔮 **Next hour** | Estimated storm movement for the next 30–60 minutes, with a heads-up when a storm may reach your area |
| 🔍 **Look up** | Any address, city or ZIP: alerts there, nearby warnings and storms, distance from home, one click to add it to your places |
| 🌀 **Early heads-up** | Radar-detected tornado rotation (TVS) and strong mesocyclones near your places, often before a warning |
| 🌊 **Hurricanes** | National Hurricane Center forecast cones, tracks and forecast points |
| 📱 **Phones** | Telegram alerts per place (Home, Work, School…) with all-clear messages |
| ✅ **Health** | Daily self-check and a local status address for monitoring apps such as Heartbeat |

## Features

- **Runs in the tray** and starts with Windows. Closing the window keeps it watching.
- **Never slowed down** in the background, unlike a browser tab.
- **Windows notifications** for every alert, and the window jumps to the front for act-now alerts and nearby tornadoes.
- **Kiosk mode** for a dedicated screen or wall display.
- **Auto-zoom** flies to each important new alert, then back to your view.
- **Keyboard shortcuts**: H home, L loop or live radar, F look up a place, K kiosk mode.

## Download

**[⬇ Download the latest version](../../releases/latest)**: click the **Stormkeep Setup** .exe file under *Assets*.

Needs Windows 10 or 11 (64-bit). Nothing else to install.

## Install

1. Double-click **Stormkeep Setup.exe**.
2. If Windows shows *"Windows protected your PC"*, click **More info**, then **Run anyway**. This appears because Stormkeep is new and not yet signed by a big publisher.
3. Click **OK** on *"Install Stormkeep on this computer?"*.
4. Stormkeep opens. Click the **cog** (bottom-right of the map) and set your home on the **Home** tab.

It is now in the Start menu and on the desktop, starts with Windows, and watches from the tray (bottom-right, near the clock).

- **Update:** click **Update now** on the green banner, or open the **Updates** tab in Stormkeep's menu, or download and run the newer *Stormkeep Setup.exe*. Your settings are kept. (Versions before 2.9.0 need the download once.)
- **Uninstall:** Windows **Settings → Apps → Installed apps → Stormkeep → Uninstall**.

## Optional connections

### Heartbeat or other monitors

Add this address to your monitor. It answers **200** when everything works and **503** when something is wrong (no weather data, a failed self-check, or the page not responding):

```
http://localhost:8765/health
```

`http://localhost:8765/status` returns all the details as JSON.

### Phone alerts (Telegram)

1. Use your existing HouseCall Telegram bot, or create one with **@BotFather** and copy its token.
2. Cog → **Places** tab: paste the token, then have everyone send the bot a message and click **Find IDs**.
3. Put the IDs in **Home chat IDs** and on each place. Click **Send test message**.

## What's new

See the [changelog](CHANGELOG.md).

## Privacy


Everything runs on your computer. Stormkeep downloads public weather data (National Weather Service, Iowa Environmental Mesonet, National Hurricane Center) plus maps and address lookups (Esri, with USGS and U.S. Census Bureau as free options and backup). Your settings stay on this PC. Phone alerts go only to the Telegram chats you enter. The status address only answers on this computer.

## Safety notice

Stormkeep is not an official warning service and is not affiliated with or endorsed by the National Weather Service. Alerts can be late or missed if the internet, a data source, your computer or its sound fails, and storm paths and forecasts are estimates. Always have a second way to receive warnings, such as a NOAA Weather Radio or Wireless Emergency Alerts on your phone, and follow your local officials.

## License

Freeware by Jay Appell (Degederon). Free to use, copy, change and share under the [MIT license](LICENSE). Stormkeep includes other people's free software (the Piper speech engine, espeak-ng, Leaflet and voice models), each under its own license; see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Stormkeep is provided as is, without warranty. It is not an official warning service; always keep a second way to get warnings.
