
## What Is the PWA?
Chisme is a web app you open in a browser — but most modern browsers let you install it on your device so it behaves more like a native app. This is called a **Progressive Web App (PWA)**. Installing it gives you:

- A dedicated window with no browser chrome
- An icon in your taskbar, Start menu, or home screen
- Push notifications that work even when the browser isn't open
- Faster load times on repeat visits (assets are cached locally)
- You don't have to install it — Chisme works fine in a regular browser tab — but most people find the installed version more comfortable for regular use.

## Installing on Windows (Chrome or Edge)
### Chrome and Edge are both supported and behave identically.

1. Navigate to your Chisme URL in Chrome or Edge.
2. Log in if you haven't already.
3. Look for the install icon in the address bar — it looks like a small monitor with a down-arrow (⊕). Click it.
4. A prompt will appear asking "Install Chisme?" — click Install.
5. Chisme will open in its own window immediately. You'll also find it in your Start menu and taskbar going forward.

_Alternative method: Click the three-dot menu (⋮) in the top-right of the browser, then choose Apps → Install this site as an app._

## Installing on macOS (Chrome)
### Safari does not support the full PWA install flow on macOS. Use Chrome.

1. Navigate to your Chisme URL in Chrome.
2. Log in.
3. Click the install icon in the address bar, or go to Chrome menu (⋮) → Cast, Save and Share → Install page as app.
4. Click Install in the dialog.
5. Chisme opens in a standalone window. You'll find it in your Applications folder and Dock.

## Installing on iPhone / iPad (Safari)
### On iOS, PWA install is done through Safari's Share menu. Chrome on iOS does not support installation.

1. Open your Chisme URL in Safari.
2. Log in.
3. Tap the Share button (the box with an arrow pointing up) at the bottom of the screen.
4. Scroll down in the share sheet and tap Add to Home Screen.
5. Give it a name (or leave it as "Chisme") and tap Add in the top-right corner.
6. Chisme will appear on your home screen like any other app. Tap it to open in a full-screen experience.

_Push notification note: iOS push notifications for PWAs require iOS 16.4 or later. If you're on an older version, you won't receive push notifications but everything else works normally._

## Installing on Android (Chrome)
### Open your Chisme URL in Chrome.

1. Log in.
2. Chrome will show a banner at the bottom of the screen: "Add Chisme to home screen" — tap Add. If the banner doesn't appear, tap the three-dot menu (⋮) and choose Add to Home screen.
3. Tap Add in the confirmation dialog.
4. Chisme appears on your home screen and in your app drawer.

## Enabling Push Notifications
After installing, Chisme will ask for permission to send push notifications. This lets you receive alerts for mentions, DMs, and other activity even when the app isn't open.

**Desktop:** A browser permission dialog will appear the first time you open notifications settings inside Chisme. Click Allow.
**Mobile:** Same — a system permission prompt will appear. Tap Allow.

## If you accidentally denied notifications and want to turn them back on:

**Chrome (desktop):** Click the lock icon in the address bar → Notifications → change to Allow.
**Edge:** Same as Chrome.
**iOS:** Go to Settings → Chisme → Notifications and enable them.
**Android:** Go to Settings → Apps → Chrome → Notifications or long-press the Chisme icon → App info → Notifications.

## Updating the App
The PWA updates itself in the background. When a new version of Chisme is deployed, your installed app will download the update automatically the next time you open it.

If Chisme tells you an update is ready (via a banner), click Reload to apply it immediately. Otherwise it will apply on the next launch.

## Uninstalling
**Windows (Chrome/Edge):** Right-click the Chisme icon in the taskbar or Start menu → Uninstall. Or go to chrome://apps, right-click Chisme → Remove from Chrome.

**macOS:** Drag Chisme from Applications to the Trash, or go to chrome://apps → right-click → Remove from Chrome.

**iOS:** Long-press the Chisme icon on your home screen → Remove App → Delete App.

**Android:** Long-press the Chisme icon → Uninstall.

_Uninstalling the PWA does not delete your account or messages. Everything is stored on the server._

## Troubleshooting

### The install icon doesn't appear
The browser will only show the install prompt if you're on HTTPS and the app passes PWA requirements. Make sure you're accessing Chisme via https:// and not http://. If you're running a local development build, PWA install is typically disabled.

### Notifications aren't showing up. 
Check that you've allowed notifications (see the section above). Also confirm your device is not in Do Not Disturb or Focus mode.

### The app looks outdated. 
Try force-refreshing: in the standalone window, right-click and choose Reload, or use the keyboard shortcut **Ctrl+Shift+R** (Windows) / **Cmd+Shift+R** (Mac).

### I can't find Chisme after installing on Windows. 
Search "Chisme" in the Start menu. It should appear under Apps.