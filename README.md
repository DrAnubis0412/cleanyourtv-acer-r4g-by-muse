# CleanYourTV on an Acer R4G (Google TV 14) — done remotely by an AI agent

I cleaned up my Acer R4G Google TV (MOKA, Android 14) using
[CleanYourTV](https://github.com/Gathin23/cleanyourtv), with my AI assistant
(Muse) doing the work remotely over a Tailscale subnet route through a laptop
on the home network. I only approved steps and pressed Allow on the TV.

## What was done
- Full backup first (package list, settings, home screenshot) + a restore script.
- 20 packages disabled (never uninstalled): vendor junk (e-sticker, TV manager,
  screen-cast/meeting services, TCL browser, HbbTV app...) plus MX Player, Nova,
  Amazon Music, YouTube Music and Netflix, at my request. Voice assistant kept.
- Stock launcher kept enabled, as the Acer R4G device note requires — the clean
  launcher takes Home via its accessibility redirect (`stock_home_redirect`).
  Verified after a reboot: Home opens the clean launcher.
- Nature rotating wallpaper theme, dock: Stremio, Prime Video, YouTube,
  JioHotstar, Airtel Xstream Play.
- Small launcher patch: the stats line now also shows live network speed
  (down/up) and local weather (Open-Meteo), next to CPU / memory / storage free.
- USB debugging turned off at the end; port verified closed.

## Notes for this firmware
- Some disabled vendor packages are re-enabled by the firmware at cold boot.
- Turning Developer options fully off / revoking debugging authorisations
  cleared the accessibility Home service once; re-enabling it fixed Home.
  Turning off only the USB debugging toggle did not.

Before: ad-filled Google TV home. After: a calm wallpaper, five apps in the
dock, and a live stats line. No ads, no recommendations row.
