# Stormkeep changelog

## 3.3.9 (January 2027)
- **Fixed "Radar rotation data: Failed to fetch" and "storm motion data failed".** The Iowa Environmental Mesonet now passes some data requests on to its second address, iem.weather.im, and browsers refuse that hand-off for data downloads. Stormkeep now tries the usual address and then the second one directly, and remembers which one works. This also covers the nearest-radar picture list and the self-check.

## 3.3.8 (December 2026)
- **Fixed: county-wide alerts could be missed after starting without internet.** If Wi-Fi was down when Stormkeep started, it never looked up your county again, so alerts issued for a whole county or zone (rather than a drawn area) could be missed. Stormkeep now keeps the last good county lookup and uses it right away, retries a failed lookup every minute and as soon as the connection comes back, and does the same for saved places.

## 3.3.7 (December 2026)
- **No more false tornado scares from the radar.** The radar's automatic tornado check often fires in weak winter rain. Stormkeep now says "possible tornado" only when the storm itself is strong (heavy rain or stronger) and heading toward one of your places. A tornado signature in weak rain shows as a **yellow triangle** on the map ("likely a radar false alarm") with no banner and no voice.
- **Storms moving away stay quiet.** The text says "moving away", and there is no banner or voice.
- **Plain rain stays quiet.** Only heavy rain, very heavy rain, hail, rotating storms and possible tornadoes are spoken.
- A real possible-tornado notice now ends calmly: "No warning has been issued. Stormkeep will sound the full alarm if one is."
- **No false "lost connection" warning** when the internet blips for a moment (for example when the PC wakes up). It must be down for a minute first.
- If a sentence of a spoken message fails to start, it is tried again instead of being left out.
- Two chimes asked for at the same moment now play once.
- The debug log no longer shows every voice helper line twice.

## 3.3.6 (December 2026)
- **Click a banner to go there.** Clicking the banner for one of your saved places flies the map to that warning and the place. Clicking a radar notice banner flies to the storm, the place it is near and where it is heading. Home alert banners work as before.

## 3.3.5 (December 2026)
- **Radar notices say what the storm actually is.** The words "rotation" and "tornado" are now used only for tornado-type activity: a **possible tornado** (tornado signature) or a **rotating storm** (strength 10 or more). Weaker storms the radar flags are named by what it sees in them, **heavy rain**, **very heavy rain**, **snow or ice** or **storm with hail**, shown with a smaller yellow banner and a yellow circle on the map, and spoken as a calm "Weather notice" (for example: "Weather notice for Work. Heavy rain is 43 miles east-southeast, moving west-northwest at 52 miles per hour, toward the flood warning area. It could come within 30 miles around 3:17.").
- "Reaches the area" now reads **"could come within 30 mi"**, which is what it always meant.
- **Warnings for your saved places are announced.** When a warning (flood, winter storm, tornado and so on) starts or ends for one of your places, Stormkeep chimes, says it ("Flood warning for Work, until 9 PM. Your home is not affected.") and shows a banner in the warning's color. Watches and advisories stay quiet. Turn it off on the **Places** tab. Auto-zoom has a new choice, **Other warnings for my saved places**.
- Radar notices disappear once their radar scan is 20 minutes old, even if the radar service stops answering. Before, a failed update could leave old ones on screen.
- Storm motion and radar notices now share one download from the radar service, retried once, which fixes the frequent "storm motion data failed" messages.
- New tests on the **Checks** tab: **Heavy rain on radar** and **Flood warning at a place**.

## 3.3.4 (December 2026)
- **The center button (◎) and Home always take you home**, wherever you are looking on the map. Pressing them during an auto-zoom now stops it for good; before, the auto-zoom could pull the map back to the storm a few seconds later.
- Home is centered correctly in the part of the map you can see, including when the alert list is slid away.

## 3.3.3 (December 2026)
- The all-clear now says **"The warning for your area has ended."** (or "watch" or "alert"), on screen, out loud and in phone messages.

## 3.3.2 (December 2026)
- **The alert list slides out of the way.** It shows when Stormkeep opens, then slides off to the right after 30 seconds, leaving a small **Alerts** tab with the count. Move the mouse to the right edge of the screen, or click the tab, and it slides back. It stays open while the mouse is over it, and comes back by itself when a new alert arrives for your home or nearby. Turn it off or change the time (10 seconds to 2 minutes) in **Display**.

## 3.3.1 (December 2026)
- **Removed the "Nearest radar: wind velocity" view.** The radar service no longer publishes it, so it showed an empty map. If you were using it, Stormkeep switches you to **Nearest radar: storm rotation**, the velocity view that still works.

## 3.3.0 (December 2026)
- **Every kind of warning, not just storms.** Stormkeep now watches 37 kinds of National Weather Service alerts: tornado, severe thunderstorm, extreme and high wind, dust storm, hurricane, tropical storm, storm surge, flash flood, flood, coastal flood, winter storm, blizzard, ice storm, snow squall, extreme cold, wind chill, extreme heat, fire, earthquake, tsunami, volcano, and emergency orders from local officials (evacuation, shelter in place, hazardous materials, civil danger, law enforcement, nuclear and radiological). All are on; turn any off on the **Alerts** tab, now grouped by kind.
- **Act-now alarm:** tsunami warnings, evacuation orders, shelter-in-place and earthquake warnings for your home now get the same loud repeating alarm as tornado and extreme wind warnings, with the right words on the banner ("LEAVE NOW", "MOVE TO HIGH GROUND NOW", "GO INDOORS NOW").
- **Spoken safety advice for every alert**, and the Weather Service's official color for each on the map.
- **New setup screens:** choose what to be warned about, pick and preview the alarm sounds, voice and volume, choose the map, and turn on the bullseye, auto-zoom and screen flash. **About → Run setup again** brings them back any time.
- **New tests** on the Checks tab: flood warning, evacuation order and winter storm warning.
- Clearer wording throughout: Stormkeep is a severe weather and emergency alarm, not just a tornado alarm.
- Checking all these alert types takes only 5 requests a minute.

## 3.2.4 (December 2026)
- **Satellite + names (Esri) is the new default map.** If you were on the old default (Dark gray), you're moved over once; any other map you picked is kept.
- **Choose your map during setup:** the last welcome screen has a map picker. You can still change it any time in **Display → Map style**.

## 3.2.3 (December 2026)
- The download page moved to **github.com/Degederon/Stormkeep-Win**. Updates, the privacy policy and the About links now point there. Old links still work.

## 3.2.2 (December 2026)
- **Stormkeep is now freeware under the MIT license:** free to use, copy, change and share. The About screen shows it.

## 3.2.1 (December 2026)
- **Removed the Windows app connections section** (Weather Wire, weather radio receiver and the status address) from the **Checks** tab. Warnings keep coming from the National Weather Service every minute as before. The status address for Heartbeat and other monitors still works; it's listed in the README.

## 3.2.0 (December 2026)
- **Pulsing bullseye on new warnings and watches** for your home, near your home and for your saved places, in the alert's own color. On a moving storm it sits right on the storm. Choose how long it stays (1, 5, 15 or 30 minutes, or as long as the alert lasts) in **Display**.
- **Arrow showing which way warned storms are moving.**
- **Choose what auto-zoom flies to:** warnings for your home, watches, warnings near your home (with your own distance), your saved places, radar rotation and hurricane cones, each on or off in **Display**.
- Both are explained in the **Map key**.

## 3.1.0 (December 2026)
- **Seven Esri map styles** in **Display → Map style**: Dark gray (the default, best for weather), Light gray, Satellite with names, Streets, Topographic, Terrain, and National Geographic style. The three USGS and Census maps are still there too.

## 3.0.9 (December 2026)
- **Esri's map is now the default for everyone.** It switches over once. If you pick a different map style afterwards, Stormkeep keeps your choice.
- **Esri address search is back.** Suggestions while you type and address lookups use Esri first, with results near your home at the top. If Esri can't be reached or can't find the address, the free Census lookup takes over.

## 3.0.8 (December 2026)
- **Esri's dark gray map is back** and is the default map style again. The free USGS and Census maps are still in the list under **Settings → Map style**, and if you picked one of them before, Stormkeep keeps your choice.

## 3.0.4 (December 2026)
- Maps and address lookups now use only free U.S. government services: maps from the USGS (The National Map) and place names and addresses from the Census Bureau. Esri is no longer used.
- New **Map style** setting (Display tab): Dark topographic (default), Dark terrain with town names, and Satellite with town names.
- New **Map key** button (or press M) explaining every line, color and symbol on the map.
- State lines and coastlines are shown only when zoomed out, where they line up with the map.
- Address search: type a street address, a town ("Tampa, FL") or a ZIP code. Towns near you are suggested first.
- A home set with "Use my location" now shows the nearest town instead of a street address.

## 3.0.0 (December 2026)
- New welcome screen: what Stormkeep does, the safety notice, setting your home and a test of the alarm.
- Radar rotation heads-ups are calmer: only for rotation that is close, heading your way or a possible tornado, at most once every 15 minutes per place, with nearby areas combined into one message. Still storms are called "nearly stationary".
- Warnings and heads-ups already announced are no longer repeated after a restart or update.
- New **Flash the screen for warnings** (on by default) and **Larger text** options on the Display tab.
- Fixed a slow memory build-up when running for days.
- Errors are logged automatically, and Stormkeep restarts itself in the tray after a crash.
- The offline speech engine is now built in. Offline voices are limited to those licensed for commercial use; if you used one that was removed, Stormkeep switches you to a similar voice.
- Privacy: Telegram details are stored encrypted, **About > Delete my data** removes your information from this PC, and About links to the [privacy policy](PRIVACY.md) and [licenses](THIRD-PARTY-NOTICES.txt).
- Address lookups no longer use OpenStreetMap.

## 2.9.3 (December 2026)
- Announcements are checked word by word: if the voice stops before the end of a sentence, Stormkeep says that sentence again so official warnings are heard in full.
- The debug log now records the last word spoken in every sentence, plus every alarm sound and volume change, to make any problem easy to trace.

## 2.9.2 (December 2026)
- Updates have their own **Updates** tab in the menu, and a green banner at the top of the menu when a new version is ready.
- The quick-bar data button is now called **Refresh**, so it isn't confused with app updates.
- The version list button always matches the version selected.

## 2.9.0 (December 2026)
- Built-in updates: open **About** to see your version and the newest one, then click **Update now**. A green dot on the cog and About buttons means an update is waiting.
- Pick any published version from **All versions** to reinstall it or go back to it. Your settings are kept.
- Checks for updates automatically twice a day (can be turned off), with an option to include test versions.
- Each download is checked against its fingerprint on GitHub before it runs.

## 2.8.0 (December 2026)
- First public release of Stormkeep (formerly Storm Sentinel).
- Past-hour radar loop with an estimated next-hour storm forecast and a heads-up when a storm may reach your area.
- One-click switch between the radar loop and the latest radar picture: click the time at the top of the map, or press **L**.
- Look up any address, city or ZIP to see alerts there, nearby warnings and storms, and add it to your places: magnifying glass button, or press **F**.
- Address suggestions as you type in the Home and Places tabs.
- Smoother radar animation; the time display stays steady while the loop plays.
- About screen with version and safety notice.
- Safer installer that keeps your previous version if an update cannot finish.
