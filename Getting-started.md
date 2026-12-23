# Getting started

How to install Steadfast, set it up in a few minutes, and go back to your old launcher if you ever want to. For everything the app can do afterwards, see the [Usage guide](Usage-guide).

## 1. Install

You need **Android 8.0 or newer**. The app is about 2 MB, needs no Google Play Services and has no account.

**Option A: download the APK**
1. Open the [latest release](https://github.com/spignelon/steadfast-launcher/releases/latest) on your phone and download `steadfast-launcher-X.Y.Z.apk`.
2. Open the file. Android asks you to allow installs from your browser or file manager once; allow it.
3. Tap **Install**.

**Option B: Obtainium (updates automatically)**
1. Install [Obtainium](https://github.com/ImranR98/Obtainium).
2. In Obtainium choose **Add App** and paste `https://github.com/spignelon/steadfast-launcher`, or use the "Add to Obtainium" badge in the README.
3. Obtainium installs Steadfast and tells you when a new release is out.

Every release has exactly one APK, signed with the same key, so updates install over the old version and keep your settings.

**If you see "App blocked to protect your device"**

In some countries, including India, Google Play Protect stops an app that is installed from a browser, messaging app or file manager when it can ask for Accessibility access. You may then also see **App not installed**. Steadfast uses that access for its optional guard features (app guard, bedtime, daily limits, floating timer), so the block can apply even if you never switch them on.

You can install it from a computer over USB instead:

1. Install [Android platform tools](https://developer.android.com/tools/releases/platform-tools) on the computer, and download the APK there from [Releases](https://github.com/spignelon/steadfast-launcher/releases).
2. On the phone, open Settings > About phone and tap **Build number** seven times, then turn on **USB debugging** under Developer options.
3. Connect the phone with a cable and tap **Allow** on the phone.
4. Run `adb install -r steadfast-launcher-X.Y.Z.apk`. The `-r` keeps your data if Steadfast is already installed.
5. Turn **USB debugging** off again.

If Steadfast is already on your phone and an update is blocked, **don't uninstall it**: you would lose your setup, and installing it again the same way may be blocked too. Use the steps above, which update it in place.

## 2. First run: the setup steps

<img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/ob1.png" width="160"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/look.png" width="160"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/waitsetup.png" width="160"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/picker.png" width="160"> <img src="https://raw.githubusercontent.com/wiki/spignelon/steadfast-launcher/images/weatherstep.png" width="160">

Open Steadfast. It walks you through eight short steps. You can change everything later in Settings.

1. **Welcome.** Tap **Get started**. On a new phone you can also tap **Restore from a backup** to load a file you saved earlier (see [Backup and restore](Usage-guide#backup-and-restore)).
2. **Choose a look.** Swipe through the twenty-two themes; each one previews live and applies as you swipe. Steadfast starts in **Ocean** (a deep blue with a sky-blue accent); from the 1.4.4 nightly it starts in **Material You** (colours from your phone's wallpaper). A **Show app icons** switch adds round icons next to the app names, and **Import a theme (.zip)** loads one of your own (see the [Theme guide](Theme-guide)). Everything here can be changed later in Settings > Appearance.
3. **Make it your home.** Tap **Set as default** and choose Steadfast as your home app, so the Home button brings you here. You can skip this, but the Home button then keeps opening your old launcher, and the optional guard features only work when Steadfast is the home app.
4. **How long should a new app wait?** Pick the wait before a new app can be added to your home screen: 2 days at least, then longer with the **+** button. It can be made longer later but never shorter. Removing an app is always instant. This is a safeguard against adding a distraction on an impulse; if you don't want it, leave it at the minimum.
5. **Choose your apps.** Tick the apps you want on your home screen, as many or as few as you like (at least one). Everything else disappears from view. Setup apps are added right away; the wait applies to apps you add afterwards.
6. **Weather and air quality (optional).** Show the temperature and air quality under the clock. A short note explains that this uses an outside service, [Open-Meteo](https://open-meteo.com/) (no account, no key): it receives the place you pick and nothing else. **Search for a city** or **Use my location** (approximate, once), or tap **Skip** and nothing is ever sent. Air quality is a model estimate, not a reading from a nearby sensor.
7. **Stay on track (optional).** Three switches that use Android's Accessibility permission: **Close apps I didn't choose**, **Show a usage timer** and **Bedtime lock**. They are all off by default. Tap **Skip** if you don't want them now. See [Stay on track](Usage-guide#stay-on-track-optional-extras). Per-app [daily limits](Usage-guide#daily-limits) are set later in Settings.
8. **Block adult sites? (optional).** Set up [Safe web](Safe-web), or tap **Not now**.

Then you land on your home screen.

## 3. Things Android may ask for

| Permission | When | Why |
| --- | --- | --- |
| Default home app | Setup step 3 | So the Home button opens Steadfast. |
| Notifications | After you request a new app, and for timers | To tell you when a requested app is ready to add (Add / Decline), and to ring a countdown or Pomodoro when the app is closed. Allow it, or those alerts won't appear. |
| Accessibility | Only if you switch on App guard, the floating timer or Bedtime | So Steadfast knows which app is in front. It cannot read the screen, your messages or what you type. |
| Location (approximate) | Only if you tap "Use my location" for weather | One-shot, to find your city. You can type a city instead and grant nothing. |
| VPN | Only if you set up the built-in Safe web filter | Safe web uses Android's VPN slot as a DNS-only filter. It is not a real VPN. |
| Device admin (lock only) | Only if you assign the "Lock" gesture | So a gesture can turn the screen off. It can do nothing else, and you can remove it any time. |

On Android 13 and later, an app installed from a file is a "restricted" app: the Accessibility switch is greyed out until you open Steadfast's **App info**, tap the three dots and choose **Allow restricted settings**. Steadfast explains this when you turn the feature on.

## 4. Going back

- **Switch to another launcher:** Android Settings > Apps > Default apps > Home app, and pick your old launcher. (Steadfast also lists "Default launcher" in its Settings.)
- **Uninstall:** a normal uninstall works unless you turned on Safe web's Strict mode, which blocks it on purpose.
- **Bedtime and Safe web** are designed to be hard to switch off quickly: Bedtime cannot be ended early and Safe web waits 7 days. Read those sections before you turn them on.

Next: the [Usage guide](Usage-guide).
