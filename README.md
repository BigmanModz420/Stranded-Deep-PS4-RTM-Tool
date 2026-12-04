<p align="center">
  <img src="icon.png" width="190" alt="Stranded Deep PS4 RTM Tool">
</p>

<h1 align="center">Stranded Deep PS4/PS5 — RTM Tool</h1>
<p align="center"><b>with in-game Mod Menu</b></p>

<p align="center">
  v1.0 &nbsp;·&nbsp; by <b>BigmanModz420</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PS4-tested-2e687c">
  <img src="https://img.shields.io/badge/PS5-works%20in%20BC-4b7bbd">
  <img src="https://img.shields.io/badge/title%20id-CUSA18449-2e687c">
  <img src="https://img.shields.io/badge/game%20version-1.14%20only-e3b873">
  <img src="https://img.shields.io/badge/offline%20play-only-7cfc00">
  <img src="https://img.shields.io/badge/one%20file-nothing%20to%20install-8fd9cf">
</p>

<p align="center">
Real-time modding for <b>Stranded Deep</b> on a jailbroken PS4/PS5 — with a mod menu that draws
<b>inside the game</b>, so you can use it from the controller.
</p>

<p align="center">
The debugger payloads are built into the exe. Nothing to download, nothing to put in a folder.
</p>

<br>

<p align="center">
  <a href="https://youtu.be/BhygExX7-cw">
    <img src="https://img.shields.io/badge/▶%20Watch%20the%20full%20setup%20guide-YouTube-ff0000?style=for-the-badge" alt="Watch the setup guide on YouTube">
  </a>
</p>

<p align="center">
  <sub>Download, send the payload, connect and use it — start to finish.</sub>
</p>

<br>

| | |
|:--|:--|
| **Watch** | [Video guide](#video-guide) |
| **Set it up** | [What you need](#what-you-need) · [Six steps](#setting-it-up) |
| **Use it** | [Options](#the-options) · [Spawning](#spawning) · [In-game menu](#the-in-game-menu) · [Notifications](#ps4-notifications) |
| **Help** | [Troubleshooting](#if-something-does-not-work) · [Fixing the spawn list](#helping-fix-the-spawn-list) · [Honest notes](#honest-notes) |
| **Curious** | [How it works underneath](#how-it-works-underneath) · [Credits](#credits) |

<br>

# Video guide

If you would rather watch than read, the whole thing is on video — downloading, sending the
payload, connecting, and every feature in use.

<p align="center">
  <a href="https://youtu.be/BhygExX7-cw">
    <img src="https://img.youtube.com/vi/BhygExX7-cw/maxresdefault.jpg" width="640" alt="Setup guide video">
  </a>
</p>

<br>

# Download

Grab the exe from the [Releases](../../releases) page. There is nothing to extract and nothing
to install — it is one file, put it wherever you like and run it.

> **Windows will warn you about it.** It is an unsigned exe downloaded from the internet, so you
> get *"Windows protected your PC"* — click **More info → Run anyway**. Your browser may flag the
> download too. That happens to every unsigned tool; nothing can be done about it short of paying
> for a code-signing certificate.

<br>

# What you need

**On PS4**
- A jailbroken PS4 with **GoldHEN**, or any payload loader

**On PS5**
- A jailbroken PS5 running the **PS4 version** of the game, and **ps5debug-ng** loaded on the
  console yourself. You do not send a payload from this tool — see below

**Either way**
- **Stranded Deep version 1.14**
- A Windows PC on the **same network** as the console
- .NET Framework 4.8 — already on Windows 10 and 11

That is the lot. Everything else is inside the exe.

<br>

# Setting it up

> ### On a PS5, skip steps 3 and 4
> Load **ps5debug-ng** on the console yourself first. Then it is just: type the IP, start the
> game, press **Connect**. The payloads built into this tool are **PS4 ones** — sending one to a
> PS5 will not work. Connect finds ps5debug on its own, because it answers on the same port as
> ps4debug.

### 1 · Find your console's IP

**Settings → Network → View Connection Status**

It looks like `192.168.0.5`.

### 2 · Type it into the Console IP box

### 3 · Check the port

| Port | For |
|:--|:--|
| **9090** | GoldHEN's loader — the default |
| **9021** | a plain `.bin` loader |

### 4 · Pick a payload, press **Send Payload**

| Payload | |
|:--|:--|
| **ps4debug-ng v1.3.4** — Pharaoh2k | the newest, start here |
| **ps4debug v1.1.19** — Ctn & SiSTRo | the original, if NG will not load for you |
| **Frame4 v0.4.6** — DeathRGH | a different debugger, Connect finds it on its own |

Wait for the console to say it has loaded.

> **Once per console boot**, not every time you open the tool.

### 5 · Start Stranded Deep

Get **all the way into the world**, past the loading screens, where you can walk about. On the
title screen there is no player for the tool to find.

### 6 · Press **Connect**

```
Attached to eboot.bin (pid 832) [CUSA18449]  -  Stranded Deep
```

The **Live** panel starts showing your health, food and water as you play.

**That is it. You are in.**

> Your IP, port, payload and ticked options are remembered in `last-used.txt` beside the exe.

<br>

# The options

| Option | What it actually does |
|:--|:--|
| **God Mode** | holds your health full — everything else still drains |
| **Invincible** | nothing hurts you and nothing drains |
| **Keep food, water and energy full** | tops those three up as they fall |
| **Infinite oxygen and stamina** | never out of breath, never out of sprint |
| **Free Crafting** | every recipe buildable with no materials |

Leave them ticked — they keep working while you play, and come back on by themselves next time
you connect.

> **God Mode and Invincible are not the same.** God Mode only holds your health up, so you still
> get hungry and thirsty — some people want the survival part to stay. Invincible switches the
> whole survival system off in one go.

<br>

# Spawning

**Category** on the left → **item** on the right → **Spawn At My Feet**.

The little **x1** box does **x5**, **x10** or **x25** in one press.

It lands where you are standing, so leave yourself room — do not spawn a shipwreck indoors.

<br>

# The in-game menu

Press **In-Game Menu (L2 + R3)** in the tool **once**. Then on the controller:

| | |
|:--|:--|
| **L2 + R3** together | open and close |
| **D-pad up / down** | move |
| **X** | pick |

It gets out of the way by itself for the **item wheel (L1)**, the **crafter (R1)** and the
**pause screen (OPTIONS)** — and also if the game stops running frames. **L2 + R3** brings it back.

Inside: a **Player** page with your live stats and every switch, and a **Spawn** page with every
item by name. The spawn page has its own **How many** row at the top.

> ### Keep the tool open
> The PS4 is **not** running the menu on its own — the tool is driving it, so the menu stops the
> moment you close the tool. A standalone `.prx` is planned.
>
> Wired or decent WiFi makes it feel sharper. On a weak signal the d-pad feels slow — that is the
> network, not the menu.

<br>

# PS4 notifications

Tick **Notify on the PS4** and the console tells you what happened, so you can watch the telly
instead of the PC.

| Event | Icon |
|:--|:--|
| Connected | PlayStation buttons |
| Menu loaded | bullhorn |
| Any option on or off | trophy |
| Spawned something | info bubble |
| Spawn made nothing | circle with a slash |

The icons are the console's **own** — no image file is copied to your PS4, and it is not tied to
a firmware.

> **On PS5 the messages still appear, but with the system's default icon.** The custom-icon route
> is PS4-specific, so the tool quietly falls back to the debugger's own notification instead.

<br>

# If something does not work

| It says | What to do |
|:--|:--|
| **No answer from 192.168.0.5** | Console asleep, IP wrong, or no payload sent. Do step 4 again — try another payload if the first will not load. **On PS5**, check ps5debug-ng is actually running |
| **Connected, but no game is running** | Start Stranded Deep, then Connect again |
| **No player yet — load into the world first** | You are on the menu or a loading screen |
| **this is NOT CUSA18449** | Different game. This tool is Stranded Deep only |
| **It worked, then stopped** | The PS4 restarted or the game crashed. Step 4, then step 6 |
| **An option does nothing** | Check your game version — this is built for 1.14 |
| **The menu stopped** | The tool was closed, or the PC lost the network |

<br>

# Helping fix the spawn list

Some entries in the game's own table make nothing when spawned. They are **not broken by this
tool** — the game lists them but has no object behind them.

When you find one:

1. With it still picked, press **Did Not Spawn**
2. It leaves the list and goes into `spawns-not-working.txt` beside the exe

**Send that file to BigmanModz420** and those entries get cleaned out for everybody. It is read
back every time the tool opens, so your own marks stay — delete a line to put an item back.

> Only the **Crafting** category has been checked, out of **369 items in 20 categories**. Every
> file sent in makes the list better for the next person.

<br>

# Honest notes

- **Game version 1.14 only.** Other versions have different addresses.
- **PS5 works, but has had far less testing than PS4.** It runs the same PS4 build of the game, so
  everything lines up — cheats, spawning and the in-game menu have all been confirmed working.
  Notifications arrive without the custom icons.
- **Offline and private play.** Do not take this online.
- Payload goes once per console boot, not once per session.
- The in-game menu needs the tool open and connected.
- **Nothing is installed on the console and nothing is written to its storage.** Close the tool
  and the game is as it was.
- Your save is a normal save. Nothing here marks it or breaks it.
- Spawning puts the object where you stand. Big objects need room.

<br>

# How it works underneath

Not needed to use the tool — but if you are building something similar, this is what the work
actually was.

### The game's code is not in eboot.bin

Stranded Deep is Unity with **IL2CPP**, so the game's own code lives in the
`Il2CppUserAssemblies` module, not the executable. Everything is an offset from *that* module's
base, which moves — so the tool finds it on every connect instead of assuming it.

The offsets came from pairing the game's `global-metadata.dat` with a live dump of all twelve
module mappings taken off the console, then walking the chain:

```
PlayerRegistry (static)  →  Player  →  Beam.Statistics
```

Every stat in the game lives in that one class. Health is `+0x4C`, food `+0x50`, water `+0x54`,
and so on. The chain is re-walked on **every action** rather than cached, because the objects
move when a save loads — which is why the tool works on a loaded save, not just a new game.

### Spawning without freezing the game

The obvious way — call the game's spawn function over the debugger — **hard crashed the console,
twice**. Creating a Unity object has to happen on the game's own thread, and a debugger call
runs on a fresh thread the garbage collector has never seen.

The second attempt borrowed the game's thread with a breakpoint. That worked, but stopped the
game for a moment each time.

What ships is a **frame hook**. A small piece of hand-written machine code is placed in the
game, and the start of a method the game runs every frame is pointed at it. Every frame the game
checks a flag; when the tool sets that flag, the game does the spawn itself, on its own thread,
in its own time.

Spawning is then **one memory write**, and the game never pauses.

### Drawing a menu with no menu

There is no overlay and no new Unity object. The menu is drawn by **borrowing the game's own
HUD** — the little label that names whatever you are looking at, and a button prompt taken from
the HUD's own pool, with the game's message panel behind it.

Some of what that cost:

- The string has to be made by the **game's own** string allocator, on the game's own thread. A
  string built by the tool is invisible to the garbage collector — that is what crashed the
  console early on.
- The text must be set **every frame**, because the HUD rewrites that label whenever you look at
  something.
- Controller ids are not in the metadata — this build has them obfuscated — so every button was
  found by polling ids on the console and watching which one ticked.
- The menu closes on L1, R1 and OPTIONS, plus a **heartbeat**: the frame hook counts up once a
  frame, and if that number stops moving for 240 ms the menu gets out of the way. The game has no
  readable "a screen is open" flag — both candidates turned out to be dead code with zero callers
  anywhere in the 47 MB of game code.

### Notifications with real icons

The debugger's own notify call cannot choose an icon. To choose one you have to write the
notification request yourself — which means calling a firmware function, which means finding it,
and the PS4 **hashes every function name and throws the names away at load**. Neither the name
nor its hash is anywhere in the process.

So it was found by **what it does** instead of what it is called:

1. Searched the 576 KB of libkernel actually mapped in the game → found `/dev/notification%d`
2. That means a notification is just a **file write** — open the device, write a 0xC30 block
3. Which only needs `open` and `write`, and syscall wrappers have a fixed shape
   (`mov rax, n` / `mov r10, rcx` / `syscall`), so they can be found by pattern on **any firmware**
4. The icon is a path to a texture the console already has, so **nothing is copied to the PS4**

Four probes to get there. It works on ps4debug and Frame4 alike, and falls back to the plain
system notification if it cannot set itself up.

<br>

# Credits

| | |
|:--|:--|
| **BigmanModz420** | the tool, the in-game menu, the research |
| **Claude (Anthropic)** | for the difficult code, and for teaching me how the game works underneath it |
| **Pharaoh2k** | ps4debug-ng v1.3.4 |
| **Ctn & SiSTRo** | ps4debug v1.1.19 |
| **DeathRGH** | Frame4 v0.4.6 |
| **ps4debug** / **libdebug** | the debugger this is built on |
Big up my ps5 tester he tested ps5 and works all thanks to him for trying the ps5.

<p align="center"><sub>Stranded Deep is a trademark of Beam Team Games. This tool is not
affiliated with or endorsed by them.</sub></p>
