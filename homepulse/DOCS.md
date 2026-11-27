# HomePulse

HomePulse is the app your family uses to see and control this home. On this box it runs next to
Home Assistant and talks to it directly, so it keeps working on the home Wi-Fi without internet.

## First start

1. Start the app and open **http://homeassistant.local** (or the box's name, for example
   **http://ourbox.local**) from a phone or laptop on the same Wi-Fi.
2. The first person to open it sees **Set up this box**: enter the home name, the owner's name and email,
   and choose a 4–8 digit PIN. That person becomes the home owner.
3. Everyone else signs in by picking their name and typing their PIN. The owner adds people in
   **Members & access** and sets their PIN there.

Leave the app **not set up** on a box you are preparing as a golden image: the customer (or the installer
at the customer's home) does the first start.

## Linking to your subscription and remote access

1. On this app's **Configuration** tab, set `cloud_url` to the HomePulse cloud address (for example
   `https://homepulse.example.com`) and restart the app — or enter it in HomePulse → Home settings →
   **Subscription & remote access**.
2. In that card, tap **Link this box**. The box shows a code and a link. Open the link on your phone (or
   enter the code on the HomePulse website → My homes → **Link a box**) and sign in with the Google account
   you subscribed with. Within a few seconds the box switches to your plan.
3. Away from home, open HomePulse on the website and tap **Open remotely** on your home. Family members sign
   in with their own Google account (the email the owner entered for them in Members & access).

A new box works fully for 14 days before it is linked. Without a valid licence (not linked, subscription
lapsed, or no internet for over 30 days) it runs in **basic mode**: lights, fans, pump, geyser and locks
keep working; cameras, schedules, energy, guest passes and reports are off until the licence is back.

## Updates

New versions appear by themselves (Home Assistant checks every few hours). The owner sees **HomePulse x.y
is available** on the Home page and in Home settings → **App updates**, and can install it with one tap.
Turn on **Update automatically** there (or on this app's Info tab) to install new versions without asking.
Updates keep the home, members, PINs and settings.

## Network port

The app listens on port **80** of the box, so the address needs no port number. If another app already
uses port 80, change it under this app's **Configuration → Network** and add `:<port>` to the address.

## Good to know

- Home Assistant is connected automatically through the Supervisor — there is no address or token to enter.
- Too many wrong PINs lock that person (and that device) out for a few minutes.
- The app's data (homes, members, PINs, settings) is stored in the app's own folder and is included in
  Home Assistant backups.
- Plan & billing, more homes and the HomePulse console are cloud features and are hidden on a box.
