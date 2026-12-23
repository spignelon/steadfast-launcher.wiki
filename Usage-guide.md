# Usage guide

Everything Steadfast does, in the order you will meet it. New here? Start with [Getting started](Getting-started). Menu names below are the ones in the app (Settings is opened by touching and holding an empty spot on the home screen, from the quick panel, or from the search results).

**Contents**
[The home screen](#the-home-screen) ·
[Opening apps](#opening-apps) ·
[Search](#search) ·
[Mindful pause](#mindful-pause) ·
[Focus mode](#focus-mode) ·
[Choosing and adding apps](#choosing-and-adding-apps-and-the-wait) ·
[Profiles](#profiles) ·
[Gestures and the quick panel](#gestures-and-the-quick-panel) ·
[Tasks, notes and timers](#tasks-notes-and-timers) ·
[Weather](#weather) ·
[Looks](#looks) ·
[Stay on track](#stay-on-track-optional-extras) ·
[Daily limits](#daily-limits) ·
[Backup and restore](#backup-and-restore) ·
[Troubleshooting](#troubleshooting)

---

## The home screen

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/home.png" width="240" align="right">

- **Clock and date** at the top. Tap the clock to open your alarms, tap the date to open your calendar. (Other apps can be chosen in Settings, after the wait; see below.)
- **Weather line** under the date, if you turned weather on.
- **Your apps** as a plain list of names. Only the apps you chose are here.
- **Cards** (tasks, notes, timer) below the apps, or on swipeable tabs if you prefer.
- **Bottom bar:** **Phone** on the left, a **moon** (focus mode) and a **magnifier** (search) in the middle, **Camera** on the right.
- **Profile chips** appear between the clock and your app list when you have more than one profile.
- **Touch and hold an empty spot** and Settings opens. This always works, whatever else you changed in Gestures.

The phone and camera buttons open the system apps on purpose, so they are always one tap away, even from bedtime and focus mode.

<br clear="right">

## Opening apps

- **Tap** an app to open it. If you gave it a [mindful pause](#mindful-pause), the pause opens first.
- **Touch and hold** an app for its menu:
  - **Rename** it (only on your home screen, the real app keeps its name).
  - **Mindful pause**: Off, 5 s, 10 s or 30 s.
  - **Hide in focus mode** / **Don't hide in focus mode**.
  - **Show a floating timer** / **Hide the floating timer** (appears when the floating timer is on).
  - **Remove from home**: instant, no wait.
  - **App info**: opens Android's page for the app.
- A web app or shortcut you added from your browser has **Delete shortcut** instead of Remove.

## Search

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/search.png" width="200" align="right">

Tap the magnifier in the bottom bar (or assign search to a gesture). Type a few letters; matches are fuzzy, so "cal" finds Calendar. Tap a result to open it, with its pause if it has one.

Search only finds **apps already on your home screen** (and Steadfast's own settings). It will not find apps you left out, on purpose: it can't be used to open something you decided to hide.

<br clear="right">

## Mindful pause

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/pause-sheet.png" width="200" align="right"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/pause-1.png" width="200" align="right">

A short breathing break in front of the apps that pull you in.

**Set it up**
- Touch and hold an app > **Mindful pause** > **5 s**, **10 s** or **30 s**. Or go to Settings > **Mindful pause** and set it for every app in one list.

**What you see when you open the app**
- The app's name with "Do you need to open ...?", a slow breathing circle ("Breathe in", "Breathe out") and a countdown on the button ("Open in 8").
- The app opens **only when the countdown ends**: the button becomes **Open <app>**. There is no skip.
- **Not now** is always there. Tap it and you go back home without opening anything.

Pick a longer pause for the apps that eat the most time. The pause is a moment to choose, not a block.

<br clear="right">

## Focus mode

One tap hides the apps you marked as distracting.

- **Turn it on or off:** tap the **moon** in the bottom bar, or tap the "Focus mode on · N hidden" line that shows under the clock while it is on.
- **Choose what it hides:** touch and hold an app > **Hide in focus mode**, or Settings > **Focus mode** to tick them all in one list. Each [profile](#profiles) keeps its own list.
- While it is on, the moon is lit, a "Focus mode on" line shows how many apps are hidden, the hidden apps vanish from your list, and with App guard on they are also closed if opened from elsewhere.

## Choosing and adding apps, and the wait

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/arrange.png" width="200" align="right"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/pending.png" width="200" align="right">

Settings > **Home apps** has two tabs:
- **Choose**: a filterable list of every installed app. Tick an app to request it, untick to remove it.
- **Arrange**: drag the handle on the right to put your apps in order.

**The rules, in short:** taking something away is instant; adding access is slow.

| You do this | What happens |
| --- | --- |
| Untick or **Remove from home** an app, or switch the clock/calendar/weather app back to the default | **Instant** |
| Tick a new app | It shows **"Ready in 2d 23h"** (the wait you chose) and is **not** on your home screen yet |
| The wait ends | You get a **notification** ("<app> is ready to add") with **Add** and **Decline**. The same two buttons are in Settings > **Waiting to be added**. The app is added only when you tap **Add** |
| **Decline**, or untick while waiting | The request is cancelled |
| Change the clock, calendar or weather app, or assign an app to a gesture | Same wait as a new app |
| Make the wait longer | Settings > **Wait for new apps** > **One more day** or **A week more** (up to 30 days). It can never be shortened |

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/ready.png" width="200" align="right"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/notify.png" width="200" align="right">

Things worth knowing:
- There is **no limit** on the number of apps.
- Nothing is ever added by itself. When the wait is over you still decide.
- Time is measured on a monotonic clock within one boot, and by the wall clock after a restart.
- Restoring a backup on a phone that already has Steadfast cannot add apps either: anything it would add becomes a normal waiting request.
- Allow **notifications** for Steadfast, or you will only see the "ready" apps when you open Settings.

<br clear="right">

## Profiles

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/profiles.png" width="200" align="right">

Separate sets of apps for different parts of your life: Work, Personal, Trading, Weekend. Up to six.

- Settings > **Profiles**: type a name and tap **Add**. A new profile starts **empty**; its first apps also wait the normal wait.
- Each profile has its own home apps, its own focus-mode list and its own arrangement.
- **Switch** with the chips above your app list, or in Settings > Profiles > **Switch to this profile**.
- **Switch automatically:** give a profile days and a time window, and Steadfast shows it then. When the window ends it returns to your first profile with no schedule. You can always switch by hand.
- Removing a profile removes only its app list; your installed apps are untouched.

<br clear="right">

## Gestures and the quick panel

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/quickpanel.png" width="200" align="right"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/gestures.png" width="200" align="right">

| Gesture | Default |
| --- | --- |
| **Swipe right** | **Quick panel** ("Quick open"): Steadfast settings, Contacts, Phone, Messages |
| **Swipe left** | **Camera** |
| **Double tap** an empty spot | Off |
| **Swipe down** | Off |
| **Swipe up** | Off |
| **Touch and hold** an empty spot | Settings, always |

In Settings > **Gestures** you can set double tap, swipe down and swipe up (and change the swipes) to: **Search**, **Notifications**, **Lock**, **Settings**, **Quick panel**, **Camera** or **App** (any app, after the usual wait). Swipe down and up work when the list is scrolled to the top or the end.

- **Lock** turns the screen off. It needs a one-time Android permission that lets Steadfast do that and nothing else; Settings > Gestures can remove it. Some phones ask for your PIN after a lock like this.
- With the **Swipe tabs** layout, sideways swipes switch tabs, so the left and right gestures are not available.
- The quick panel and the camera gesture, like the bottom-bar Phone and Camera, intentionally open system apps.

<br clear="right">

## Tasks, notes and timers

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/cards.png" width="200" align="right">

Three cards live on your home screen so you rarely have to open another app. Settings > **Cards & layout** controls them.

**Layout**
- **Single scroll:** everything on one screen, cards below your apps; each card can be collapsed.
- **Swipe tabs:** swipe sideways: Home, then Tasks and Notes, then Timer. (Gestures that use sideways swipes are off in this layout.)
- For each card: **Show**, **Start expanded**, and its **Order** (move up / down).

**Tasks**
- Type in "Add a task" and tap the **+**; optionally set a **due date** with the calendar button.
- **Swipe** a task to complete or delete it. **Undo** brings it back.
- Empty list: "Nothing to do. Enjoy the quiet."

**Notes**
- Open Notes and tap **+** to write a note ("No notes yet. Tap + to write one"). Pinned notes are listed first.
- **Share** a note, or export it as **Markdown (.md)** or **text (.txt)**.
- Settings > **All notes** lists every note.

**Timer (stopwatch, countdown, Pomodoro)**
- **Stopwatch** with **laps**.
- **Timer**: a countdown.
- **Pomodoro**: **25 / 5**, **50 / 10**, **90 / 20** or a custom focus/break length.
- They keep running and **alert you when Steadfast is closed**. Alerts can be a few minutes late on phones with aggressive battery saving; exempt Steadfast from battery optimisation if that happens.

<br clear="right">

## Weather

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/weatherapp.png" width="200" align="right">

Temperature and air quality under the clock, from [Open-Meteo](https://open-meteo.com/) (no account, no key).

- Setup offers it as an optional step, with a note that it uses an outside service. You can also turn it on later: Settings > **Weather**, **Search for a city**, or **From your location** (approximate, one-shot). If you skipped it, nothing is sent.
- Choose **°C or °F**, and the **US or EU** air-quality scale.
- Tap the line to open your weather app; **touch and hold** it to refresh.
- Settings > **Weather app** picks which app opens (default: auto-detect). Changing it from the default follows the usual wait.
- Your place is sent to Open-Meteo only when the weather refreshes: when you open the launcher and the reading is more than 30 minutes old, never more than once every 5 minutes. Air quality is a model estimate (about 11 km resolution in Europe, 45 km elsewhere), not a nearby sensor.

<br clear="right">

## Looks

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/appearance.png" width="200" align="right">

Settings > **Appearance**:

- **Theme:** twenty-two built in. **Ocean** is the default on a new install (from the 1.4.4 nightly it is **Material You**, which uses Ocean's colours below Android 12 and follows the phone's light or dark mode), with Indigo, Cyan Night, Aurora, Ember and Neon Rose (a deep coloured background and one bright accent). The minimal ones: Mono Black, Graphite, Ink & Sage, and the light Paper White, Fog and Bone. Then Midnight (AMOLED), Nord, Dracula, Gruvbox, Catppuccin, Rosé Pine, Paper, Sand, Glass and Material You (colours taken from your wallpaper by Android 12 or newer). If you used an older version your theme stays as it was.
- **Show app icons:** round icons next to the names on your home screen (the app pickers always show them). It is also a step in setup.
- **Background:** Solid, Gradient, Drifting (slowly moving), Wallpaper (your system wallpaper) or **Picture** (your own, with blur and dim).
- **Font:** System, Inter, Space Grotesk, JetBrains Mono, Fraunces, Caveat, or **Import a font file** (TTF/OTF).
- **Accent colour:** a palette of colours.
- **Clock:** Thin, Bold stack, Mono, Analog, Words (and styles from imported themes); System, 12 hour or 24 hour; show seconds; show date.
- **App list:** alignment (left, centre, right), text size, row spacing, weight, capitalisation, and **icon pack** support for the app icons (ADW/Nova style).
- **Import .zip:** load a custom theme. See the [Theme guide](Theme-guide).

<br clear="right">

## Stay on track (optional extras)

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/stayontrack.png" width="200" align="right">

Settings > **Stay on track** has five extras. All are **off until you choose them**. All but Safe web use Android's **Accessibility** permission, which you switch on yourself and can switch off any time; Steadfast only learns *which app is showing*. It cannot read your screen, messages or typing, and nothing leaves your phone. In the stable release they only act while Steadfast is your **home app**. **Nightly builds from 1.4.4-beta.2** keep App guard, Daily limits and Bedtime working in other launchers too: see *Keep these rules in other launchers* below.

**To turn on Accessibility:** tap the permission row in the page, open Accessibility settings, choose **Steadfast**, and switch it on. On Android 13+ you may first need App info > three dots > **Allow restricted settings**.

<br clear="right">

### App guard

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/guard.png" width="200" align="right">

**Close apps I didn't choose** closes any app that isn't yours the moment it opens, from anywhere: the Play Store's Open button, an assistant, a notification, recent apps.

- Always allowed: your home apps (without focus-hidden ones when focus mode is on), your clock, calendar, weather and gesture apps, and anything you open from Steadfast itself.
- Never closed: Steadfast, Settings, the phone and calls, your keyboard, file pickers.
- **Allow links and sign-ins:** when on, one of your apps may open a sign-in or payment page of another app. Off is stricter: that screen is closed too.
- A web app shortcut from a browser runs inside the browser, so it opens only from Steadfast; coming back to it from recents closes it.

<br clear="right">

### Floating timer

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/pill.png" width="200" align="right">

A small pill that floats over the apps you pick and counts **today's time** in them.

- Choose apps in the page, or per app with **Show a floating timer** in the long-press menu. It also works on apps that are never closed, such as Files, the phone and Settings.
- **Drag** the pill anywhere; it remembers its place. Change its **colour**.
- **A new day starts at**: set when the counter restarts (for example 4:00 am if you sleep at 3).
- It hides on the home screen and the lock screen.

<br clear="right">

### Daily limits

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/limits.png" width="200" align="right">

Give an app a number of minutes for the day, for example 20 minutes of a social app. Once you have used it that long, it **closes, and closes again every time you open it, until the next day starts**.

- Settings > Stay on track > **Daily limits**: pick an app and a time.
- A new or **stricter** limit is instant. A longer limit, or removing one, waits **1 to 7 days** (you choose once, and it can only be made longer afterwards), so a used-up limit can't be lifted the same afternoon.
- Time counts while the app is in front and the screen is on. The day starts at the time set under Floating timer > **A new day starts at**.
- A backup restore can only make limits stricter.
- Steadfast, Settings, the phone and calls, your keyboard and file pickers can't be limited.
- It uses the same Accessibility permission as App guard and only works while Steadfast is your home app.

<br clear="right">

### Keep these rules in other launchers (nightly)

On by default, shown on the App guard, Daily limits and Bedtime pages and during setup, and switched back on whenever you switch a rule on. With it on, making another launcher your home app doesn't lift your rules. Switching it off, or switching App guard off, takes the same wait as your daily limits (1 to 7 days, 1 by default); tap the countdown to cancel. Nothing gets looser from an hour before bedtime until it ends. Switching off the Accessibility permission or uninstalling Steadfast still ends the rules, because Android always allows that.

### Bedtime lock

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/bedtimescreen.png" width="200" align="right">

From a time you set until morning, only the **phone, messages, contacts and your clock** (so an alarm still rings) plus **up to two apps you choose** (a payment app, a cab) can be opened. Steadfast's home becomes one short list. Calls and emergency numbers always work.

- Choose **days**, **start** and **end** times.
- **There is no way to end it early,** not even from Steadfast, and Settings is closed during bedtime. From an hour before it starts, you can only make it **stricter** (more days, earlier start, later end, fewer extra apps).
- Turning it on within that last hour asks you to confirm first.

<br clear="right">

### Safe web

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/safeweb.png" width="200" align="right">

Hides adult websites on the whole phone, in every browser and app, and takes 7 days to turn off. Choose **Family-friendly** (also safe search and YouTube Restricted) or **Adult sites only**, and run it as a built-in filter, with Private DNS, or in Strict mode. You can also choose where the lookups go (your network, Cloudflare, Quad9, AdGuard or your own provider, over encrypted DNS). Full details, limits and the adb commands for Strict are on the [Safe web](Safe-web) page.

<br clear="right">

## Backup and restore

Settings > **Backup and restore**.

> What is described here is in **1.4.4, currently a nightly pre-release** (see [Nightly builds](#nightly-builds)). The stable 1.4.3 writes a `.json` file with settings, tasks and notes only, without your background picture, imported font or imported themes.

- **Back up to a file:** one `.zip` (`steadfast-backup-<date>.zip`), saved where you choose with the system file picker. It holds your settings and look, tasks, notes, timer, today's app time, your background picture, your imported font and every imported theme, including pictures you swapped. It is not encrypted, so keep it somewhere private.
- **Restore from a file:** pick a backup, confirm **Restore this backup?** Your settings are replaced; tasks and notes are **added** to the ones you have. Older `.json` backups still restore.
- After reinstalling, or on a **new phone**, tap **Restore from a backup** on the welcome screen.
- **Finish setup:** after a restore, this page lists what only you can switch back on (default home app, Accessibility, Safe web, notifications, location, exact alarms) and which of your apps or icon pack still need installing. You can open it again from the Backup page.
- **Not in a backup:** Android permissions, web app shortcuts (add them again from your browser), the phone's own wallpaper, and Safe web's Strict and Self-healing (run the adb commands again). The Safe web block list is downloaded again.
- **A restore never adds apps instantly.** Apps the backup has that this phone doesn't become normal waiting requests, so a backup can't be used to get around the wait. On a fresh install the backup is taken but every wait starts again.
- A restore never gives back time used under a daily limit today.
- A phone that already has Bedtime on keeps it as it is.

## Nightly builds

Nightly builds are pre-releases made from the `nightly` branch, for trying changes before they reach the stable release. Get one from [Releases](https://github.com/spignelon/steadfast-launcher/releases) (marked **Pre-release**). It installs over the stable app and keeps your data. Android does not let you go back to an older version without uninstalling, so make a backup first. Obtainium skips pre-releases unless you turn on "Include prereleases".

## Troubleshooting

**"App blocked to protect your device" or "App not installed" when installing or updating.** This is Google Play Protect. Don't uninstall the copy you have; see [Install](Getting-started#1-install) for installing over USB.

**The Home button opens my old launcher.** Settings > **Default launcher** > tap it and choose Steadfast, or Android Settings > Apps > Default apps > Home app.

**An app I want isn't on my home screen.** Tick it in Settings > Home apps; it waits first, then you tap **Add** when the notification (or Settings > Waiting to be added) shows it.

**I never got the "ready to add" notification.** Allow notifications for Steadfast in Android Settings. Ready apps also show under Settings > **Waiting to be added**.

**App guard isn't closing anything.** Check three things: the Accessibility switch is on for Steadfast, Steadfast is your default home app (or, on nightly builds, *Keep these rules in other launchers* is on), and **Close apps I didn't choose** is on. On Android 13+, allow restricted settings (above).

**The floating timer doesn't show.** The Accessibility permission must be on, the app must be in the timer list, and the pill hides on the home and lock screens.

**Timers or Pomodoro ring late.** Exempt Steadfast from battery optimisation in Android settings.

**Websites stopped loading after I turned on Safe web.** Android's **Private DNS** may be set to a provider hostname. Set it to **Automatic** or **Off** (the Safe web page shows a warning and a shortcut). Details on the [Safe web](Safe-web) page.

**I want to start over.** Android Settings > Apps > Steadfast > Storage > **Clear storage** restarts setup. (Safe web or Bedtime still apply if they were on and enforced by the system.)

**Something else.** Open an [issue](https://github.com/spignelon/steadfast-launcher/issues).
