# Stop Wi-Fi Lag Spikes While Streaming (Vibepollo / Sunshine + Moonlight)

Windows periodically scans for nearby Wi-Fi networks in the background. During a game stream this scan can cause short **lag spikes**. This guide shows how to turn the automatic Wi-Fi scanning (WLAN AutoConfig) **off only while you stream**, and turn it back on automatically afterwards.

---

## How it works

- `netsh wlan set autoconfig enabled=no` stops Windows from scanning and auto-managing Wi-Fi.
- `netsh wlan set autoconfig enabled=yes` turns it back on.
- Both commands need **administrator rights**. Playnite does not run as admin, so we create **Scheduled Tasks** with elevated rights that any normal program can trigger with `schtasks /run`.
- A **boot task** re-enables Wi-Fi on every startup, so you are never left without networks if the PC is shut down mid-stream.

> **Warning:** the setting is saved by Windows and survives reboots. If autoconfig stays disabled, you will see **"No Wi-Fi networks found"** after starting the PC. That is why the safety net in Step 3 is important.

---

## Requirements

- Windows 10/11
- Vibepollo (or Sunshine) and Playnite
- Your Wi-Fi interface name (default is `Wi-Fi`). Check it with:
  ```
  netsh interface show interface
  ```
  If yours is different, replace `Wi-Fi` everywhere below.

---

## Step 1: Create the scripts

Open **Command Prompt as Administrator** (Start → type `cmd` → right-click → *Run as administrator*).

Create a folder:

```
mkdir C:\Scripts
```

Create the **ON** script (re-enables Wi-Fi scanning):

```
notepad C:\Scripts\on.bat
```

Click *Yes* to create the file, paste this single line, save and close:

```
netsh wlan set autoconfig enabled=yes interface="Wi-Fi"
```

Create the **OFF** script (disables Wi-Fi scanning):

```
notepad C:\Scripts\off.bat
```

```
netsh wlan set autoconfig enabled=no interface="Wi-Fi"
```

> Make sure Notepad does not save them as `on.bat.txt` / `off.bat.txt`. In the save dialog choose **All files** if needed. You can check with `dir C:\Scripts`.

---

## Step 2: Create the Scheduled Tasks

Still in the **administrator** Command Prompt, run these **one at a time** (type them or paste them as a single line):

```
schtasks /create /tn WifiOn /tr C:\Scripts\on.bat /sc once /st 00:00 /rl HIGHEST /it /f
```

```
schtasks /create /tn WifiOff /tr C:\Scripts\off.bat /sc once /st 00:00 /rl HIGHEST /it /f
```

A warning that the start time is in the past is normal. The tasks are only meant to be run manually. What matters is the message `SUCCESS` / `OPERAZIONE RIUSCITA`.

### Test them from a NORMAL (non-admin) prompt

```
schtasks /run /tn WifiOff
netsh wlan show settings
```

You should see that AutoConfig is **disabled**. Then:

```
schtasks /run /tn WifiOn
netsh wlan show settings
```

It should now say **enabled**. Wait 2-3 seconds after each `run` before checking.

---

## Step 3: Safety net (runs on every boot)

From the **administrator** prompt:

```
schtasks /create /tn WifiBoot /tr C:\Scripts\on.bat /sc onstart /ru SYSTEM /delay 0000:30 /f
```

30 seconds after every startup, Wi-Fi scanning is switched back on, no matter how the previous session ended.

---

## Step 4: Vibepollo / Sunshine configuration

Open the web UI (usually `https://localhost:47990`) → **Configuration** → **Command Preparations** → **Add**.

### Option A (simple): direct commands with Elevated

| Field | Value |
|---|---|
| **Do Command** | `cmd /C netsh wlan set autoconfig enabled=no interface="Wi-Fi"` |
| **Undo Command** | `cmd /C netsh wlan set autoconfig enabled=yes interface="Wi-Fi"` |
| **Elevated** | ✅ checked |

### Option B: use the scheduled tasks

Use this if Option A fails because of permissions.

| Field | Value |
|---|---|
| **Do Command** | `schtasks /run /tn WifiOff` |
| **Undo Command** | `schtasks /run /tn WifiOn` |
| **Elevated** | not required |

Click **Save** and restart Vibepollo.

Putting it under **Command Preparations** in *Configuration* applies it to **every** application. If you want it only for specific apps, add it to that app's own *Command Preparations* in the **Applications** tab instead.

---

## Step 5: Playnite configuration (shutdown script)

If you shut the PC down from Playnite while a stream is running, Vibepollo may not get to run its Undo command. To be safe, re-enable Wi-Fi from Playnite as well:

1. In Playnite open **Settings** → **Scripts** → **Application scripts**.
2. In **Execute on application shutdown** put:

```
schtasks /run /tn WifiOn
```

3. Click **Test script** to check it works (turn autoconfig off first with `schtasks /run /tn WifiOff`, then test, then check with `netsh wlan show settings`).
4. Click **Save**.

> Do **not** put `netsh wlan set autoconfig ...` directly in the Playnite script. Playnite runs without admin rights and the command will fail with *"insufficient privileges"*. The scheduled task avoids this.

---

## Troubleshooting

**"No Wi-Fi networks found" after boot**
Autoconfig is still disabled. Run this from an admin prompt:
```
netsh wlan set autoconfig enabled=yes interface="Wi-Fi"
```
Then make sure the `WifiBoot` task exists: `schtasks /query /tn WifiBoot`.

**`Access denied` when running `schtasks /run`**
The task was probably created as SYSTEM. Delete it and recreate it with the commands from Step 2 (without `/ru SYSTEM`):
```
schtasks /delete /tn WifiOn /f
```

**`schtasks /create` fails with "Missing option -sc" or similar**
The command got split or truncated when pasting. Type it by hand, or paste it into Notepad first to check it is on one single line.

**Wi-Fi disconnects in the middle of a stream**
On some drivers, disabling autoconfig can drop an active connection. If that happens, this method is not for you. Use Ethernet, or connect to a fixed 5 GHz network and "forget" saved networks you do not need.

**`Restart-NetAdapter` is not recognized**
That is a PowerShell command, not a Command Prompt one. Open PowerShell instead.

---

## Undo everything

```
schtasks /delete /tn WifiOn /f
schtasks /delete /tn WifiOff /f
schtasks /delete /tn WifiBoot /f
netsh wlan set autoconfig enabled=yes interface="Wi-Fi"
```

Then remove the commands from Vibepollo and the Playnite script.
