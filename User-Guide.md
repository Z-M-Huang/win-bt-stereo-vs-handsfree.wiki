# User Guide

Welcome to the Bluetooth Audio Mode Manager User Guide. This guide will help you download, install, and use the application.

**Other Languages:** [简体中文](User-Guide-zh-CN) | [繁體中文](User-Guide-zh-TW) | [Español](User-Guide-es) | [Deutsch](User-Guide-de) | [Français](User-Guide-fr) | [日本語](User-Guide-ja)

---

## Table of Contents

1. [What is This App?](#what-is-this-app)
2. [Download and Installation](#download-and-installation)
3. [First Launch](#first-launch)
4. [Keep the Icon Visible](#keep-the-icon-visible)
5. [Understanding the Icons](#understanding-the-icons)
6. [Using the Menu](#using-the-menu)
7. [Settings](#settings)
8. [Frequently Asked Questions](#frequently-asked-questions)
9. [Troubleshooting](#troubleshooting)

---

## What is This App?

### The Problem

When you use Bluetooth headphones with Windows, you might notice that your audio quality suddenly becomes much worse when you:
- Join a video call (Zoom, Teams, Discord, etc.)
- Use voice chat in games
- Record audio with any application
- Use any app that activates your microphone

This happens because Bluetooth headphones have two modes:
- **Stereo Mode (A2DP)**: High-quality audio for listening to music and videos
- **Hands-Free Mode (HFP)**: Lower-quality audio that allows microphone use

Windows automatically switches to Hands-Free mode whenever any app tries to use your microphone, even if you don't want it to.

### The Solution

This app helps you:
- **See** which mode your headphones are currently in
- **Know** when the mode changes
- **Identify** which app caused the change
- **Force** your headphones to stay in high-quality Stereo mode

---

## Download and Installation

### Step 1: Download

1. Go to the [**Releases Page**](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/releases)
2. Find the latest version (at the top)
3. Click on the `.zip` file to download it (e.g., `win-bt-stereo-vs-handsfree-v0.3.0-windows-x64.zip`)

### Step 2: Extract

1. Find the downloaded `.zip` file (usually in your Downloads folder)
2. Right-click the file and select **"Extract All..."**
3. Choose where you want to put the app (e.g., `C:\Programs\BluetoothAudioManager`)
4. Click **"Extract"**

### Step 3: Verify Files

After extracting, you should have:
```
win_bt_stereo_vs_handsfree.exe    (the main application)
resources/                         (folder with icons)
  ├── app.ico
  ├── tray_stereo.ico
  ├── tray_handsfree.ico
  └── tray_unknown.ico
```

**Important:** Keep the `resources` folder in the same location as the `.exe` file.

---

## First Launch

### Starting the App

1. Double-click `win_bt_stereo_vs_handsfree.exe`
2. The app will start and appear in your **system tray** (the area with small icons near the clock, bottom-right corner of your screen)

### Finding the App

The app runs in the **system tray** (also called the notification area). Look for the small icon near your clock:

- If you don't see the icon, click the **^** (up arrow) in the system tray to show hidden icons
- The icon will look different depending on your current audio mode

---

## Keep the Icon Visible

By default, Windows hides most tray icons. We recommend making this app's icon always visible so you can quickly see your audio mode.

### Windows 11

1. **Right-click** on an empty area of your taskbar
2. Click **"Taskbar settings"**
3. Scroll down and click **"Other system tray icons"** to expand it
4. Find **"Bluetooth Audio Mode Manager"** in the list
5. Turn the switch **ON**

### Windows 10

1. **Right-click** on an empty area of your taskbar
2. Click **"Taskbar settings"**
3. Scroll down and click **"Select which icons appear on the taskbar"**
4. Find **"Bluetooth Audio Mode Manager"** in the list
5. Turn the switch **ON**

Now the icon will always be visible in your taskbar!

---

## Understanding the Icons

The tray icon changes based on your Bluetooth audio mode:

| Icon | Mode | Meaning |
|------|------|---------|
| 🎵 (Music note) | **Stereo** | High-quality audio mode. Best for music, videos, and games. |
| 🎤 (Headset) | **Hands-Free** | Lower-quality audio mode. Microphone is active. |
| ❓ (Question mark) | **Unknown** | No Bluetooth audio device detected or the app can't determine the mode. |

---

## Using the Menu

Right-click the tray icon to open the menu.

### Menu Options

#### Mode Display
At the top, you'll see the current mode: **"Mode: Stereo"** or **"Mode: Hands-Free"**

#### Device Options
For each Bluetooth audio device, you'll see a submenu with:

- **Force Stereo**: Disables the hands-free service on this device. Your headphones will stay in stereo mode, but you won't be able to use the microphone.
- **Allow Hands Free**: Re-enables the hands-free service. Your headphones can switch to hands-free mode again.
- **Reconnect**: Disconnects and reconnects the Bluetooth device. Useful if the audio is glitchy.

#### Apps Using HFP
When in Hands-Free mode, this shows which apps are using the microphone and causing the mode switch.

#### Other Options
- **Settings**: Open the settings window
- **Check for Updates**: Check if a new version is available
- **About**: Show app information and credits
- **Exit**: Close the application

---

## Settings

Click **"Settings"** in the menu to open the settings window.

### Language
Choose your preferred language for the app interface. Select **"System Default"** to automatically use your Windows language.

### Launch at Windows startup
When enabled, the app will start automatically when you log in to Windows.

### Show notifications for:
- **Audio mode changes**: Get a notification when your headphones switch between Stereo and Hands-Free mode
- **Microphone usage**: Get a notification when an app starts or stops using the microphone
- **Errors and warnings**: Get notifications about problems or important messages

### Check for updates automatically
When enabled, the app will periodically check for new versions and notify you when an update is available.

---

## Frequently Asked Questions

### Q: Do I need administrator privileges?
**A:** No. The app works without administrator rights for normal operation.

### Q: Will this app use a lot of battery?
**A:** No. The app is very lightweight and uses minimal system resources.

### Q: Can I use my microphone with Force Stereo enabled?
**A:** No. When you "Force Stereo," the hands-free service is disabled, which means the Bluetooth microphone won't work. If you need to use the microphone, click "Allow Hands Free" first.

### Q: Why does my audio quality drop during calls?
**A:** This is normal Bluetooth behavior. When any app uses the microphone, Windows switches to Hands-Free mode which has lower audio quality. This is a limitation of Bluetooth technology, not a bug.

### Q: The app doesn't detect my Bluetooth headphones
**A:** Make sure:
1. Your headphones are connected via Bluetooth (not USB)
2. Audio is playing through the Bluetooth device
3. The device appears in Windows Sound Settings

### Q: Can this app improve my Bluetooth audio quality?
**A:** The app cannot improve the audio quality beyond what the Stereo (A2DP) mode provides. It helps you stay in Stereo mode and avoid the lower-quality Hands-Free mode when you don't need the microphone.

---

## Troubleshooting

### The icon doesn't appear in the system tray
1. Check if the app is running (look in Task Manager)
2. Click the **^** arrow in the system tray to see hidden icons
3. Follow the steps in [Keep the Icon Visible](#keep-the-icon-visible) to make it always visible

### The app shows "Unknown" mode
- Make sure your Bluetooth audio device is connected
- Play some audio through the device
- Wait a few seconds for the app to detect the mode

### Force Stereo doesn't work
- The device might need to be reconnected after changing this setting
- Try using the "Reconnect" option in the device menu
- Some devices may not support disabling HFP

### Notifications don't appear
1. Check Windows notification settings
2. Make sure "Focus Assist" / "Do Not Disturb" is turned off
3. Verify notification settings are enabled in the app's Settings

### The app crashes or won't start
1. Make sure the `resources` folder is in the same location as the `.exe` file
2. Try running the app as Administrator (right-click → Run as administrator)
3. Check if your antivirus is blocking the app

---

## Need More Help?

If you have questions or issues not covered here:

1. Check the [GitHub Issues](https://github.com/Z-M-Huang/win-bt-stereo-vs-handsfree/issues) page for similar problems
2. Create a new issue if your problem isn't already reported

---

*This documentation is for Bluetooth Audio Mode Manager v0.3.0 and later.*
