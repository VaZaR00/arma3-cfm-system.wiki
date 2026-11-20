# CFM — Camera Feed for Monitors: User Guide

**CFM (Camera Feed for Monitors)** is an Arma 3 mod that lets you stream live video feeds from drones (UAVs), vehicles, soldier helmet cameras (GoPro), and static security cameras onto 3D monitors in the world, handheld tablets, and onboard vehicle screens.

This guide is written for **regular players and mission makers** using the Eden Editor (3DEN) and in-game menus — no scripting required.

---

## Table of Contents

1. [Before You Start (Requirements)](#1-before-you-start-requirements)
2. [Where to Find Modules in Eden Editor (and Zeus)](#2-where-to-find-modules-in-eden-editor-and-zeus)
3. [How to Connect & Set Up Modules](#3-how-to-connect--set-up-modules)
   - [Monitor Setups (3D Screens, Handheld Tablets, Vehicle Seats)](#monitor-setups)
   - [Camera Setups (UAVs, Vehicles, GoPros, Static CCTV)](#camera-setups)
4. [Module Attributes Explained](#4-module-attributes-explained)
   - [Monitor Module Attributes](#41-monitor-module-attributes)
   - [Camera Module Attributes](#42-camera-module-attributes)
5. [In-Game Scroll Menu Actions](#5-in-game-scroll-menu-actions)
   - [Opening & Switching Menus](#51-opening--switching-menus)
   - [Inside the Camera Connection Menu](#52-inside-the-camera-connection-menu)
   - [Password Protection](#53-password-protection)
   - [Active Feed Header & Disconnecting](#54-active-feed-header--disconnecting)
   - [Controlling the Camera Feed](#55-controlling-the-camera-feed)
   - [Display, Tablet & Local Feed Controls](#56-display-tablet--local-feed-controls)
6. [Default Keybinds & Key CBA Settings](#6-default-keybinds--key-cba-settings)
7. [Troubleshooting & Quick Tips](#7-troubleshooting--quick-tips)

---

## 1. Before You Start (Requirements)

- **Enable Picture-in-Picture (PiP) in Arma 3:** Go to **Options → Video → General → PiP** and set it to **Low** or higher. If PiP is set to *Disabled*, monitors will not render live video.
- **CBA_A3:** Required for settings and keybinds (found under **Options → Addon Options → CFM Camera System Settings** and **Options → Controls → Configure Addons → CFM Camera System Settings**).
- **UAV Terminal (for Handheld Tablets & UAV Control):** To use a personal **Handheld Tablet** or to use the **Take UAV control** action from any monitor, your soldier must have a **UAV Terminal** equipped in their GPS/Terminal slot.

---

## 2. Where to Find Modules in Eden Editor (and Zeus)

### Eden Editor (3DEN)

1. Open the **Assets** panel on the right side of the screen.
2. Select **Systems** (or press **`F5`**).
3. Click the **Modules** sub-tab (the gear icon).
4. Scroll down and expand the **`CFM Camera System`** category.

Inside **`CFM Camera System`**, you will find two modules:

| Module | Purpose |
| --- | --- |
| **Monitor** | Turns an object (TV, laptop, computer), a player (handheld tablet), or a vehicle (onboard seat screens) into a working camera monitor. |
| **Camera** | Turns a UAV, vehicle, soldier, or a 3D point in the world into a live camera source that monitors can connect to. |

### Built-In Eden Camera Placement Tool

CFM adds a handy helper tool to the Eden Editor top menu bar:

- **Tools → CFM Tools → Set Camera Module on view point** (Shortcut: **`Ctrl + J`**)

Fly your Eden Editor camera to the exact spot and angle where you want a camera to look, select your **Camera** module (or select nothing to spawn a new one), and press **`Ctrl + J`**. The module will snap directly to your camera's exact position and viewing direction.

### Zeus Support (Zeus Enhanced / ZEN)

If **Zeus Enhanced (ZEN)** is loaded, both **Camera** and **Monitor** modules are also available during live gameplay under the **CFM Camera System** category in Zeus:
- Placing a module directly on top of a prop, vehicle, or unit automatically targets that entity.
- Placing a **Camera** module on empty ground or in the air creates a static camera aimed along your current Zeus camera direction.

---

## 3. How to Connect & Set Up Modules

There are two ways to link a **Monitor** or **Camera** module to objects, vehicles, or soldiers:

1. **Sync (Recommended):** Right-click the module in Eden Editor → **Connect → Sync To** → click the target object, vehicle, or unit. You can sync **multiple objects** to the same module to give them all identical settings.
2. **Variable Name:** Give an object a Variable Name in its attributes (for example, `tv1`) and type that name into the module's **Monitor object** or **Camera Object** field.

> **Tip:** You do **not** need to sync a Monitor module directly to a Camera module. Instead, monitors automatically see all cameras whose **Camera Sides** match the monitor's **Monitor sides** (unless you restrict a monitor with **Allowed Operators** or **Allowed Operator Types**).

---

### Monitor Setups

#### A. 3D World Monitor (TV, Laptop, Rugged Computer)
1. Place any prop with a screen texture (e.g. *Flat TV*, *Laptop (Open)*, *Rugged Large Screen*, *Rugged Multi-Screen Computer*).
2. Place a **Monitor** module and **Sync** it to the prop.
3. Set **Monitor sides** to the side whose cameras it should access (default: `west`).
4. **Multi-screen props:** If the prop has more than one screen (for example, *Rugged Multi-Screen Computer*), enter the screen texture indices in **Texture Selections** (e.g., `1, 2, 3`). Each screen becomes an independent monitor that can show a different camera at the same time.

#### B. Handheld Tablet (Personal Player Monitor)
1. Place a playable soldier and make sure they have a **UAV Terminal** equipped in their terminal slot.
2. Place a **Monitor** module and **Sync** it to the soldier.
3. Set **Monitor sides** as desired.
4. In-game, the player can open the **Hand Tablet Camera System Menu** directly from their scroll menu anywhere, without standing near a physical TV.

#### C. Vehicle Onboard / Seat Monitors
1. Place any vehicle (car, APC, tank, helicopter, plane, boat).
2. Place a **Monitor** module and **Sync** it to the vehicle.
3. By default (**Is Vehicle Seat Tablet = Default**), CFM detects that it is a vehicle and automatically gives independent PiP monitors to the **Driver**, **Gunner**, and **Commander** seats.
4. Want monitors for passengers, all seats, shared screens, or actual 3D screens inside the cockpit? Customize the **Seat Keys** attribute (explained in detail below).
5. Want a vehicle to act only as an external 3D screen (not tied to seats)? Set **Is Vehicle Seat Tablet** to **No** and set **Texture Selections**.

---

### Camera Setups

#### D. UAV / Drone Camera
1. Place any UAV or drone.
2. Place a **Camera** module and **Sync** it to the drone.
3. Set **Camera Sides** to the side(s) allowed to watch it.
   - Multi-crew UAVs automatically provide both **Pilot** (`-1`) and **Gunner** (`0`) camera feeds.
   - Special drone HUDs and signal effects are supported automatically for compatible drones (Mavic-3T, FPV drones, Zala) unless disabled via CBA settings.
   - *Shortcut:* If you want **every** UAV in the mission to stream automatically without placing Camera modules, enable **All UAVs feed by default** in CBA Addon Options.

#### E. Vehicle-Mounted Camera (Single or Multi-Camera)
1. Place a vehicle.
2. Place a **Camera** module and **Sync** it to the vehicle.
3. To position the camera accurately on the vehicle:
   - Keep **3DEN show object** set to **Yes** so you can see the 3D camera model in Eden.
   - Move and rotate the **Camera** module onto the exact spot on the vehicle where the lens should sit (or press **`Ctrl + J`** to align it with your view).
   - Type **`this`** into **Turret Offset Custom**.
   - *(Optional)* To make the camera rotate with a turret or moving part, enter its memory point in **Memory Point** (for example, `mainTurret`).
4. **Adding extra cameras to the same vehicle:**
   - Place another **Camera** module and position it on the vehicle.
   - Set **Is Just Turret/Camera** to **Yes**.
   - **Sync** this secondary module to the **main Camera module** (not just the vehicle).
   - Give it a custom **Camera Name** (optional) and set **Turret Offset Custom** to `this` (or leave it empty — secondary turret modules automatically use `this` when empty). Players can then cycle between all cameras on the vehicle using **Switch Camera**.

#### F. Soldier Helmet / Bodycam (GoPro)
1. Place a soldier.
2. Place a **Camera** module and **Sync** it to the soldier.
3. Set **Camera Sides** to match the monitors that should view the soldier's live feed.
   - *Alternative (Helmet-based GoPro):* Instead of syncing individual soldiers, type a helmet classname in quotes inside **Camera Object** (e.g., `"H_HelmetB"`). Every soldier wearing that helmet will automatically act as a GoPro camera.

#### G. Static Security / CCTV Camera (and CCTV Networks)
1. Place a **Camera** module in the world **without syncing it to any vehicle or soldier**.
2. Move and rotate the module where the security camera should look (keep **3DEN show object = Yes**, or aim with your Eden camera and press **`Ctrl + J`**).
3. Give it a recognizable **Camera Name** (e.g., `Main Gate CCTV`) and set **Camera Sides**.
4. **Grouping multiple CCTV cameras into one feed:**
   - Place additional **Camera** modules at other camera locations.
   - Set **Is Just Turret/Camera** to **Yes** on each additional module.
   - **Sync** all additional modules to the **main** static Camera module.
   - Players connect to the main CCTV entry and use **Switch Camera** to cycle through every camera in the group.
5. **Making a static camera destructible (optional):**
   - Place a physical CCTV prop (or any destructible object), give it a Variable Name (e.g., `cam_prop_1`), and enter `cam_prop_1` in **Camera Object**. If that object is destroyed or deleted, the camera feed goes offline automatically.

---

## 4. Module Attributes Explained

### 4.1. Monitor Module Attributes

All attributes appear under **System Specific - Monitor** when you double-click a **Monitor** module in Eden Editor.

| Attribute | Default | Summary |
| --- | --- | --- |
| **Monitor object** | *(empty)* | Variable name(s) of monitor object(s) if not using Eden Sync. |
| **Monitor sides** | `west` | Which sides' cameras this monitor can connect to. |
| **Allowed Operators** | *(empty)* | Restrict this monitor to specific named camera objects only. |
| **Allowed Operator Types** | *(empty)* | Restrict this monitor to specific camera types or classnames only. |
| **Is Hand Monitor Fullscreen** | `No` | Always open a handheld/seat PiP tablet in a large fullscreen window. |
| **Texture Selections** | *(empty)* | Texture index(es) on a 3D object used as screens (e.g., `0` or `1, 2, 3`). |
| **Seat Keys** | *(empty)* | Which vehicle seats get monitors, how many, or which 3D textures/shared screens they use. |
| **Is Vehicle Seat Tablet** | `Default` | Enables or disables vehicle seat-bound monitor mode. |
| **Can Switch NVG** | `Yes` | Allow toggling Night Vision from this monitor. |
| **Can Switch TI** | `Yes` | Allow switching Thermal Imaging modes from this monitor. |
| **Can Switch Turret** | `Yes` | Allow cycling cameras/turrets on multi-camera operators. |
| **Can Zoom** | `Yes` | Allow zooming in/out from this monitor. |
| **Can Full Screen** | `Yes` | Allow entering fullscreen view from this monitor. |
| **Can Take UAV controls** | `Yes` | Allow taking direct UAV control (or hacking enemy UAVs) from this monitor. |
| **Can Fix/Reset Feed** | `Yes` | Show the local feed reset/fix action on this monitor. |
| **Can Turn Off/On Locally** | `Yes` | Allow pausing/resuming 3D screen rendering locally on each player's PC. |
| **Can Set Password** | `Yes` | Allow players to lock this monitor with a password. |
| **Screen Resolution** | *(empty)* | Custom aspect ratio, pixel resolution, or screen crop/offset. |

#### Detailed Attribute Notes (`Monitor`)

- **Monitor object**
  - Leave empty if you synced objects to the module in Eden Editor.
  - Otherwise, enter one or more object Variable Names separated by commas or spaces (e.g., `tv1, laptop1`). You can also combine synced objects and names.

- **Monitor sides**
  - Determines which cameras appear in this monitor's connection list based on their side.
  - Valid values: `west` (`blufor`), `east` (`opfor`), `independent` (`resistance`), `civilian`.
  - Multiple sides can be separated by commas or spaces (e.g., `west, independent`).
  - Defaults to `west` if left empty.

- **Allowed Operators**
  - Enter one or more Variable Names of specific vehicles, drones, or soldiers (e.g., `uav_1, striker_1`).
  - **Important:** Filling in **Allowed Operators** or **Allowed Operator Types** switches this monitor to **whitelist mode** — it ignores **Monitor sides** and will *only* display cameras that match your allowed list.

- **Allowed Operator Types**
  - Restrict the monitor to specific camera categories and/or exact Arma 3 classnames (separated by commas or spaces).
  - Built-in camera type keywords:
    - `droneTurret` — UAVs and drones
    - `veh` — Ground, air, and naval vehicles
    - `gopro` — Soldier body/helmet cameras (GoPro)
    - `static` — Static world / CCTV cameras
  - You can also enter exact vehicle/unit classnames (e.g., `B_UAV_01_F, B_UAV_02_dynamicLoadout_F`).
  - Example: `droneTurret, static` allows this monitor to view only drones and CCTV cameras.

- **Is Hand Monitor Fullscreen** (`Yes` / `No`, default `No`)
  - Applies to **handheld tablets** and **PiP vehicle seat tablets**.
  - When set to **Yes**, viewing the tablet always opens a large fullscreen overlay instead of a small corner PiP window.
  - *(Note: The CBA setting **All hand monitors are fullscreen displays** is enabled by default and can override this globally unless disabled in Addon Options.)*

- **Texture Selections**
  - Specifies which texture selection index (or indices) on a 3D object will display the camera feed.
  - Leave empty to automatically use selection `0` (standard for most single-screen TVs and laptops).
  - For multi-screen props, list multiple indices separated by commas or spaces — for example, `1, 2, 3` on a *Rugged Multi-Screen Computer* creates 3 separate, independently controllable monitors on that single object.
  - Supports layering modifiers when placing multiple Monitor modules on the same object: `+1` (add), `-1` (remove), `!1` (replace/override settings for selection `1`).

- **Seat Keys** *(for Vehicles)*
  - Controls which seats inside a vehicle receive monitors, how many monitors a seat gets, whether a seat uses a 3D cockpit screen, or whether seats share one monitor feed.
  - **Basic presets:**
    - *(Empty)* or `DEFAULT` — Gives 1 PiP monitor each to the **Driver**, **Gunner**, and **Commander** seats.
    - `ALL` — Gives 1 PiP monitor to **every seat** in the vehicle (crew + all passengers).
  - **Selecting specific seats:**
    - By role name: `driver`, `gunner`, `commander`, `cargo`
    - By exact seat key: `cargo_0`, `cargo_1`, `turret_[0]`, `turret_[0,1]`
    - By pattern match in parentheses: `(cargo)` matches all cargo seats; `(turret)` matches all turret seats.
    - Example: `driver, commander, (cargo)`
  - **Adding, removing, or overriding seats (Modifiers):**
    - `+[...]` — Adds seats on top of a preset or another Monitor module.
    - `-[...]` — Excludes seats. Example: `ALL -[driver]` gives every seat *except* the driver a monitor.
    - `![...]` — Replaces/overwrites an existing seat's monitor configuration (very useful when syncing two Monitor modules to the same vehicle — e.g. Module 1 gives `ALL` basic viewing, and Module 2 uses `![commander]` to give the commander extra permissions like UAV control or different allowed cameras).
  - **Multiple PiP monitors on one seat:**
    - Use `["seat", count]`, e.g. `["commander", 2]`, to give the commander **2 independent PiP monitors** (they can open both side-by-side or cycle between them with **Switch Monitor**).
  - **Binding a 3D vehicle interior screen to a specific seat:**
    - Use `["seat", "#textureIndex"]` — **the `#` symbol is required!**
    - Example: `["driver", "#0"]` binds texture selection `0` inside the vehicle to the driver's seat. *(Without `#`, a number means how many PiP windows to create, not a texture index.)*
  - **Shared PiP screens across multiple seats:**
    - `[["cargo_0", "cargo_1"], 1]` — Seats `cargo_0` and `cargo_1` share 1 synchronized PiP screen (everyone in the group sees the same camera feed and anyone in the group can control it).
    - **Controller-only shared screen:** `[["cargo_0", "cargo_1", "cargo_2"], 1, "cargo_0"]` — All listed seats watch the same live feed, but **only `cargo_0`** has menu actions and controls to change the camera, zoom, NVG/TI, etc. (You can also pass a list of controller seats as the 3rd element.)

- **Is Vehicle Seat Tablet** (`Default` / `Yes` / `No`, default `Default`)
  - **Default:** Automatically enables seat-bound mode if the synced object is a vehicle (`LandVehicle`, `Air`, or `Ship`), and uses standard 3D monitor mode for static props.
  - **Yes:** Forces seat-bound tablet mode.
  - **No:** Disables seat-bound mode (use this if you want a vehicle's exterior/interior texture to behave as a regular 3D screen accessible to anyone nearby).

- **Permission / Feature Toggles** (all default to **Yes**)
  - **Can Switch NVG:** Enables or hides the **Toggle NVG** action on this monitor.
  - **Can Switch TI:** Enables or hides the **Toggle TI** action on this monitor.
  - **Can Switch Turret:** Enables or hides the **Switch Camera** action when viewing multi-camera operators.
  - **Can Zoom:** Enables or hides zoom controls (`Zoom In`, `Zoom Out`, `Reset Zoom`, `Use operator zoom`).
  - **Can Full Screen:** Allows or blocks opening this monitor in fullscreen mode. *(For 3D monitors, the global CBA setting **Can fullscreen** must also be enabled.)*
  - **Can Take UAV controls:** Allows or blocks the **Take UAV control** action on this monitor.
  - **Can Fix/Reset Feed:** Enables or hides the **Reset/Fix feed (local)** troubleshooting action.
  - **Can Turn Off/On Locally:** Enables or hides **Turn off/on feed (local)** on 3D monitors.
  - **Can Set Password:** Allows players to lock/unlock this monitor with a password. *(Does not apply to personal handheld tablets.)*

- **Screen Resolution**
  - Leave empty to use the built-in preset (laptops automatically use `16:9 1024 {0.88, 1}`; other objects use standard `16:9` / `1024x576`).
  - **Supported formats:**
    - Aspect ratio only (default width 1024 px): `1:1`, `4:3`, `16:9`
    - Aspect ratio + custom width: `1:1 500`, `4:3 800`, `16:9 1024`
    - Exact width × height in pixels: `700x500` (or a single number like `512` for square `512x512`)
    - Optional viewport scale/offset in curly braces `{scaleX, scaleY}` or `{scaleX, scaleY, offsetX, offsetY}` — useful when a 3D prop's screen texture only occupies part of the UV map (e.g., `16:9 {0.8, 0.8}` or `16:9 {0.8, 0.8, 0.05, -0.05}`). Positive scale anchors from left/top; negative scale anchors from right/bottom.

---

### 4.2. Camera Module Attributes

All attributes appear under **System Specific - Camera** when you double-click a **Camera** module in Eden Editor.

| Attribute | Default | Summary |
| --- | --- | --- |
| **3DEN show object** | `Yes` | Shows a 3D camera helper model in Eden Editor so you can see position and direction. |
| **Is Just Turret/Camera** | `No` | Marks this module as an extra camera/turret synced to a main Camera module. |
| **Camera Name** | *(empty)* | Custom display name shown in monitor menus. |
| **Camera Sides** | `west` | Which sides' monitors can connect to this camera. |
| **Turret Offset Custom** | *(empty)* | Camera position/offset: leave empty for default, or type `this` to use module 3D placement. |
| **Memory Point** | *(empty)* | Vehicle model memory point / selection to attach the camera to (e.g., `mainTurret`). |
| **Camera Object** | *(empty)* | Target operator variable name, quoted `"ClassName"`, or destructible prop name for static cameras. |
| **Thermal Imaging (TI) settings** | *(empty)* | Configure allowed thermal modes (default, disabled, standard, or specific TI mode numbers). |
| **Night Vision (NVG) settings** | *(empty)* | Configure whether Night Vision is available on this camera. |
| **Can Move Camera** | *(empty)* | Allow rotating the camera manually (`true`, `false`, or angle limits `[up, down, left, right]`). |
| **Smooth Zoom** | `Yes` | Enables smooth zoom transitions instead of instant snapping. |
| **Turret Index** | *(empty)* | Numeric turret/camera slot ID (`-1` driver/pilot, `0` gunner, `1`, `2`, etc.). |
| **Zoom Params** | *(empty)* | Maximum zoom level (e.g. `5`) or custom `[[zoom, fov], ...]` zoom steps. |

#### Detailed Attribute Notes (`Camera`)

- **3DEN show object** (`Yes` / `No`, default `Yes`)
  - Displays a small 3D camera visual indicator in Eden Editor matching the module's exact position and orientation. It disappears automatically when the mission starts and has no performance impact in-game.

- **Is Just Turret/Camera** (`Yes` / `No`, default `No`)
  - Leave **No** for a standalone or main Camera module.
  - Set to **Yes** when adding **extra cameras** to an existing vehicle or static CCTV group, then **Sync** this secondary module to the **main** Camera module. All synced camera modules appear as one operator whose cameras can be cycled using **Switch Camera**.

- **Camera Name**
  - Custom name shown in the monitor's `[Connect]` menu and feed header (e.g., `Recon Drone Alpha`, `North Gate Cam`, `Hull Cam`).
  - If left empty, CFM generates a name automatically (e.g., `Group: Vehicle Name`, `Group: Player Name` for GoPros, or `Camera ID: ...` for static cameras).
  - On secondary **Is Just Turret/Camera** modules, this sets the specific name displayed when switched to that camera.

- **Camera Sides**
  - Defines which sides' monitors can see and connect to this camera.
  - Valid values: `west` (`blufor`), `east` (`opfor`), `independent` (`resistance`, `guer`), `civilian` (`civ`).
  - Multiple sides can be separated by commas or spaces (e.g., `west, independent`).
  - Defaults to the synced vehicle/unit's side (or `west` if empty on a static camera).

- **Turret Offset Custom**
  - Leave **empty** (or type `default`) for standard automatic camera placement on UAVs, GoPros, or vehicles with built-in defaults.
  - Type **`this`** on a vehicle camera to attach the camera at the **exact 3D position and angle** where you placed the Camera module relative to the vehicle in Eden Editor.
  - On **static cameras** (not synced to any vehicle/unit) and on secondary **Is Just Turret/Camera** modules, leaving it empty automatically behaves like `this` (using the module's 3D position and direction).
  - Advanced users can also enter a custom offset array here.

- **Memory Point**
  - Used with vehicle cameras to attach the camera to a specific moving part or selection on the vehicle's 3D model — for example, `mainTurret` (so the camera turns with the turret).
  - You can optionally specify a LOD after a comma or space (defaults to `memory`, e.g., `mainTurret` or `mainTurret, memory`).
  - Works great together with **Turret Offset Custom = `this`**: place the module on the turret in Eden, type `this` in **Turret Offset Custom**, and type `mainTurret` in **Memory Point** so CFM automatically locks that relative offset to the turret.

- **Camera Object**
  - Has three uses depending on how you set up the module:
    1. **Variable Name of a vehicle, UAV, or soldier** (alternative to syncing in Eden, e.g., `uav1, bmp2`).
    2. **Classname in quotes** (e.g., `"B_UAV_01_F"` or `"H_HelmetB"`): Automatically turns **every** spawned vehicle/UAV of that class — or every soldier wearing that helmet — into a camera operator!
    3. **Physical camera prop for destruction check:** On a static camera (or a custom vehicle turret camera), enter the Variable Name of a physical prop object (like a placed CCTV camera model). If that prop is destroyed or deleted during the mission, that camera goes offline.

- **Thermal Imaging (TI) settings**
  - Controls which Thermal Imaging modes are available on the camera:
    - *(Empty)*, `-1`, or `default` — Automatically reads thermal modes from the vehicle/UAV's config.
    - `false`, `-2`, or `[]` — Disables thermal imaging completely.
    - `true` or `1` — Enables standard thermal modes: **White-Hot** (`2`) and **Black-Hot** (`7`).
    - **Specific TI mode numbers** (Arma 3 PiP effect numbers):
      - `2` — White-Hot (standard TI)
      - `7` — Black-Hot (inverted TI)
      - `8` — Green-Hot (Alt. TI 2)
      - `12` — Red-Hot / Alt. TI
      - Example: `2, 7` or `[2, 7, 8]` (players cycle through them in order with **Toggle TI**).
    - **Per-turret settings** (for operators with multiple cameras/turrets):
      - List in order (e.g., `[2, 7], false`) or use `[turretIndex, value]` pairs, e.g., `[-1, false], [0, [2, 7]]` (no TI on Pilot camera `-1`, White-Hot & Black-Hot on Gunner camera `0`).

- **Night Vision (NVG) settings**
  - Controls whether Night Vision can be toggled on this camera:
    - *(Empty)*, `-1`, or `default` — Automatically reads NVG capability from the vehicle/UAV's config.
    - `true` or `1` — Enables NVG.
    - `false`, `0`, or `-2` — Disables NVG.
    - **Per-turret settings:** Supports ordered lists or `[turretIndex, value]` pairs, e.g., `[-1, true], [0, false]`.

- **Can Move Camera**
  - Controls whether viewers can remotely pan/tilt this camera using the camera movement keybinds (**`Alt + Numpad 8 / 2 / 4 / 6`** by default):
    - `true` — Camera can be rotated with default limits (85° up, 85° down, full 360° left/right).
    - `false` — Camera rotation is locked.
    - *(Empty)* — Uses the automatic default: **enabled** for static cameras and standard (non-FPV) UAVs; **disabled** for vehicles, GoPros, and FPV drones.
    - **Custom angle limits:** Enter 4 numbers in degrees: `[up, down, left, right]` (e.g., `[45, 60, 90, 90]`). Use `0` to lock a specific direction, or `180` for unrestricted rotation on that axis.

- **Smooth Zoom** (`Yes` / `No`, default `Yes`)
  - When **Yes**, zooming smoothly interpolates between zoom levels. When **No**, zoom snaps immediately. *(GoPro cameras do not use smooth zoom.)*

- **Turret Index**
  - Assigns the camera's slot index:
    - `-1` — Main / Driver / Pilot camera (default if left empty on the main module).
    - `0` — Gunner camera (auto-assigned on UAVs with a gunner turret, or first synced secondary module).
    - `1`, `2`, `3`, ... — Additional custom cameras (auto-numbered if left empty on synced **Is Just Turret/Camera** modules).

- **Zoom Params**
  - Leave **empty** to use defaults (`2x` max for GoPro; `1x–5x` for UAVs, vehicles, and static cameras).
  - **Single number** (e.g., `4` or `10`): Sets maximum zoom to that level with automatic zoom steps from `1x` to `Nx`.
  - **Custom zoom table:** List of `[zoomLevel, fov]` pairs (smaller FOV = more zoom, range `0.01` to `1.0`), for example:
    `[[1, 0.9], [2, 0.5], [3, 0.2], [4, 0.08]]`

---

## 5. In-Game Scroll Menu Actions

You control CFM monitors through Arma 3's standard **action (scroll-wheel) menu**:
- **3D Monitors:** Walk within **5 meters**, look at the monitor, and scroll your mouse wheel.
- **Handheld Tablets:** Scroll your mouse wheel anywhere (requires an equipped **UAV Terminal**, and not looking directly at another 3D monitor).
- **Vehicle Seat Tablets:** Sit in a seat that has a configured monitor and scroll your mouse wheel.

Only the actions relevant to your current situation appear in the menu at any given time.

---

### 5.1. Opening & Switching Menus

- **`Camera System Menu`** *(Green)*
  - Also appears as **`Hand Tablet Camera System Menu`** (for personal handheld tablets) or **`Vehicle Tablet Camera System Menu`** (for onboard vehicle seat PiP tablets).
  - On objects or seats with multiple monitors, a tag is appended to show which monitor is currently selected — for example, `[#1]`, `[Driver]`, `[Driver #0]`, or `[Driver (1)]`.
  - **What it does:** Opens the list of available cameras you can connect to. If the monitor is password-protected and you have not unlocked it yet, clicking this opens the **Enter Password** prompt instead.
  - **When shown:** When no camera is currently connected (or when the monitor is locked and you need to enter the password).

- **`Switch Monitor`** / **`Switch Monitor (1/3)`** *(Orange)*
  - **What it does:** Cycles to the next monitor screen on a multi-screen object (such as a triple-screen computer) or a vehicle seat with multiple monitors, updating your scroll menu actions to control that screen. On overlapping PiP tablets, it also brings the selected tablet window to the front.
  - **When shown:** Whenever more than one monitor instance is available on the object or seat you are using. *(Tip: You can also press **`Ctrl + M`** or enable the experimental CBA option **Detect monitor by aim** to automatically target whichever 3D screen your crosshair is pointing at.)*

- **`Switch menu (Hand Tablet)`** / **`Switch menu (Seat Tablet)`** *(Cyan)*
  - **What it does:** Switches your scroll menu between your personal **Handheld Tablet** and the **Vehicle Seat Tablet** (and brings the chosen tablet's PiP window on top if they overlap).
  - **When shown:** Only when you have a Handheld Tablet (with UAV Terminal equipped) **and** are sitting in a vehicle seat that also has a Vehicle Seat Tablet.

---

### 5.2. Inside the Camera Connection Menu

After selecting **`Camera System Menu`**, these temporary entries appear:

- **`[Close Menu]`** *(Orange)*
  - **What it does:** Closes the camera list. *(The menu also closes automatically if you walk more than 5 meters away, change seats, switch monitors, or connect to a camera.)*

- **`[Connect]: <Camera Name>`** *(Blue)*
  - One entry is listed for every active, accessible camera.
  - If enabled in CBA settings, the camera's **distance in meters** (`[350 m]`) and/or **map grid** (`[Grid: 147164]`) appear in green next to the name.
  - **What it does:** Connects the monitor to that camera and immediately starts the live video feed.

- **`Check for new operators`** *(Teal)*
  - **What it does:** Scans the mission for newly spawned UAVs and registers them so they appear in the connection menu.
  - **When shown:** Only inside the open menu when the CBA setting **All UAVs feed by default** is enabled.

---

### 5.3. Password Protection

Available on 3D monitors and vehicle seat monitors when **Can Set Password** is enabled on the module (not available on personal handheld tablets).

- **`Set Password`** *(Yellow)*
  - **What it does:** Opens a dialog to lock this monitor with a password. Once set, you keep access automatically, while other players must enter the password before they can open the menu or control the monitor.
  - **When shown:** When the monitor has no password yet and either the camera menu is open or a feed is active.

- **`Change Password`** *(Yellow)*
  - **What it does:** Opens a dialog to change the existing password (resetting access for other players). **To remove the password completely**, leave the input box empty and click **OK**.
  - **When shown:** When a password is already set on the monitor and you have access (while the menu is open or a feed is active).

*(Note: By default, server admins can bypass monitor passwords via the CBA setting **Admin has access to all monitors**.)*

---

### 5.4. Active Feed Header & Disconnecting

Shown whenever the selected monitor is actively connected to a camera:

- **`Camera: <Name>`** or **`Camera: <Name> Turret: <Turret>`** *(Blue)*
  - Shows which camera (and which turret/camera slot, such as `Pilot`, `Driver`, `Gunner`, or a camera index) is currently streaming.
  - **What it does when clicked:** Displays an **Operator Info** hint box with the operator's name, active turret index, and (if enabled in CBA settings) map grid coordinates and distance from the monitor.

- **`Disconnect Camera`** *(Red)*
  - **What it does:** Stops the video feed and disconnects the monitor from the current camera so it is free to connect to another one.

---

### 5.5. Controlling the Camera Feed

Shown while a feed is active, turned on locally, and you have control permission for that monitor/seat:

- **`Switch Camera`** *(Gold / Orange)*
  - **What it does:** Cycles to the next camera/turret on the connected operator (for example, switching between **Pilot** and **Gunner** on a UAV, between multiple mounted cameras on a vehicle, or between cameras in a linked static CCTV group).
  - **When shown:** When **Can Switch Turret** is enabled and the connected operator has 2 or more active cameras.

- **`Zoom In`** *(Light Blue)*
  - **What it does:** Increases camera zoom by one step.
  - **When shown:** When **Can Zoom** is enabled, the camera is not already at maximum zoom, and the current feed supports menu zoom. *(Hidden on static world cameras in the scroll menu; you can still zoom via keybinds.)*

- **`Zoom Out`** *(Light Blue)*
  - **What it does:** Decreases camera zoom by one step.
  - **When shown:** Same conditions as **Zoom In** (visible even when at max zoom).

- **`Reset Zoom`** *(Teal)*
  - **What it does:** Resets the camera zoom back to the default `1x` view.

- **`Use operator zoom`** *(Olive Green)*
  - **What it does:** Synchronizes the monitor's zoom level with whatever zoom the vehicle gunner or UAV operator is currently using.

- **`Toggle NVG`** *(Dark Green)*
  - **What it does:** Turns Night Vision (NVG) mode on or off on the monitor.
  - **When shown:** When **Can Switch NVG** is enabled on the monitor and the connected camera/turret supports NVG.

- **`Toggle TI`** *(Grey)*
  - **What it does:** Cycles through the connected camera's Thermal Imaging modes (for example: *White-Hot → Black-Hot → Normal Daylight*).
  - **When shown:** When **Can Switch TI** is enabled on the monitor and the connected camera/turret has TI modes configured.

- **`Take UAV control`** *(Dark Blue)*
  - **What it does:** Connects your UAV Terminal directly to the drone currently shown on the monitor and puts you straight into its **Pilot** or **Gunner** seat (matching the camera currently being watched).
  - **Hacking enemy UAVs:** If the UAV belongs to another side and CBA setting **Can hack UAV** is enabled, clicking this starts a **5-second hack** (stand still — moving cancels automatic connection once hacked).
  - **When shown:** When **Can Take UAV controls** is enabled, the current feed is a UAV, you are not already remote-controlling a unit, and you have a **UAV Terminal** equipped.

- **`Switch UAV`** *(Purple)*
  - **What it does:** Quickly swaps your remote control from the UAV you are currently piloting to the UAV shown on your tablet, and automatically puts the UAV you just left onto your tablet feed — great for managing two drones at once!
  - **When shown:** On handheld or seat PiP tablets while you are currently remote-controlling a UAV and watching another UAV's feed on the tablet.

---

### 5.6. Display, Tablet & Local Feed Controls

- **`Enter Fullscreen`** *(Sky Blue)*
  - **What it does:** Expands the active monitor feed into fullscreen mode.
  - **When shown:** When **Can Full Screen** is enabled on the monitor and you are not already in fullscreen (for 3D world monitors, CBA setting **Can fullscreen** must also be turned on; hidden on tablets already set to always open in fullscreen).

- **`Exit Fullscreen`** *(Sky Blue)*
  - **What it does:** Closes fullscreen mode and returns to your normal view. *(You can also exit fullscreen anytime by pressing **`Ctrl + E`** or your custom Exit Fullscreen keybind.)*
  - **When shown:** While you are currently in fullscreen mode.

- **`Turn off feed (local)`** *(Brown / Dark Orange)* — *3D Monitors only*
  - **What it does:** Pauses rendering of this 3D monitor **only on your computer** to save FPS, without disconnecting the camera for other players.
  - **When shown:** On active 3D monitors when **Can Turn Off/On Locally** is enabled and the screen is currently rendering for you.

- **`Turn on feed (local)`** *(Dark Green)* — *3D Monitors only*
  - **What it does:** Resumes local rendering on a 3D monitor that you previously turned off locally.

- **`Stop Watching tablet`** *(Crimson Red)* — *Handheld & Vehicle Seat PiP Tablets only*
  - **What it does:** Hides the PiP tablet window on your screen locally without disconnecting from the camera.

- **`Watch tablet`** *(Blue)* — *Handheld & Vehicle Seat PiP Tablets only*
  - **What it does:** Reopens your PiP tablet window for the currently connected camera after you hid it with **Stop Watching tablet**.

- **`Screen to Left`** / **`Screen to Right`** / **`Switch screen position`** *(Sea Green)* — *Handheld & Vehicle Seat PiP Tablets only*
  - **What it does:** Moves the corner PiP tablet window to the **Left** or **Right** side of your screen (or cycles through custom screen positions if more than 2 slots are configured in CBA **PIP Settings**).
  - **When shown:** While a corner PiP tablet window is actively displayed (not in fullscreen mode).

- **`Reset/Fix feed (local)`** *(Dark Red)*
  - **What it does:** Restarts the Render-to-Texture video stream locally on your PC if the monitor appears frozen, black, or bugged.
  - **When shown:** While a feed is active, turned on locally, and **Can Fix/Reset Feed** is enabled on the monitor.

---

## 6. Default Keybinds & Key CBA Settings

### Default Keybinds

All keybinds can be customized under **Options → Controls → Configure Addons → CFM Camera System Settings**. Keybinds act on the monitor you are currently looking at (within 5 m), your active vehicle seat tablet, or your active handheld tablet.

| Action | Default Key | What It Does |
| --- | --- | --- |
| **Switch Monitor** | `Ctrl + M` | Cycles active monitor on multi-screen objects/seats |
| **Enter Fullscreen Mode** | `Shift + F` | Opens active/looked-at monitor in fullscreen |
| **Exit Fullscreen Mode** | `Ctrl + E` | Exits fullscreen mode |
| **Zoom In** | `Ctrl + .` | Zooms camera in (hold for continuous zoom) |
| **Zoom Out** | `Ctrl + ,` | Zooms camera out (hold for continuous zoom) |
| **Reset Zoom** | `Ctrl + Right Shift` | Resets camera zoom to `1x` |
| **Use operator zoom** | `Ctrl + /` | Syncs zoom to the operator/gunner's live zoom |
| **Take UAV control** | `Alt + /` | Takes direct control of the UAV shown on the monitor |
| **Switch Turrets** | `Alt + Numpad .` | Cycles cameras/turrets on the current operator |
| **Switch TI modes** | `Ctrl + N` | Cycles Thermal Imaging modes |
| **Toggle NVG mode** | `N` | Toggles Night Vision mode on the monitor |
| **Disconnect Operator** | `Ctrl + B` | Disconnects the current camera |
| **Fix/reset feed** | `Ctrl + F` | Resets local feed on the active/looked-at monitor |
| **Fix/reset feed of All monitors** | `Alt + F` | Resets local feed on all active monitors at once |
| **Toggle on/off Monitor (Local)** | `Ctrl + T` | Locally pauses/resumes the monitor or tablet |
| **Turn Camera Up** | `Alt + Numpad 8` | Tilts movable camera upward |
| **Turn Camera Down** | `Alt + Numpad 2` | Tilts movable camera downward |
| **Turn Camera Left** | `Alt + Numpad 4` | Rotates movable camera left |
| **Turn Camera Right** | `Alt + Numpad 6` | Rotates movable camera right |

> **Important:** Rotating movable cameras (static CCTV cameras, movable UAV/vehicle cameras) is done using the **Turn Camera Up / Down / Left / Right** keybinds (`Alt + Numpad 8/2/4/6` by default).

### Most Useful CBA Settings

Found under **Options → Addon Options → CFM Camera System Settings**:

- **All UAVs feed by default** *(Default: Off)* — Automatically registers every UAV in the mission as a camera operator without needing Camera modules.
- **PIP Settings** *(Default: `[[0.3, 1, 0.8], [0.3, 0, 0.8]]`)* — Controls the size and screen position (`[size, posX, posY]`) of corner PiP tablet windows (Slot 0: Right, Slot 1: Left). You can also add a 3rd+ slot if desired.
- **Can fullscreen** *(Default: Off)* — Master toggle allowing players to open 3D world monitors in fullscreen mode.
- **Optimize by Distance** *(Default: `20`)* — Maximum distance in meters at which 3D monitors render live PiP feeds (saves FPS when walking away; set `-1` to disable distance culling).
- **All hand monitors are fullscreen displays** *(Default: On)* — Forces all handheld/PiP tablets to open as a large fullscreen overlay instead of a corner PiP window. Uncheck this if you prefer small corner PiP tablets!
- **Fullscreen is PIP** *(Default: On)* — Renders fullscreen as a large PiP overlay without switching your player camera.
- **Block movement in fullscreen** *(Default: Off)* — Locks player movement while viewing fullscreen.
- **Show operator map grid position / distance** *(Default: Off)* — Displays grid coordinates and/or distance in the camera list and Operator Info hint.
- **Camera Move Sensitivity / Continuous Camera Movement & Zoom** — Adjusts how fast and smoothly cameras rotate and zoom when holding keybinds.
- **Can intercept UAV control / Can move UAV cameras / Can hack UAV / Can change zoom on UAV** — Server/mission rules controlling how monitors interact with friendly and enemy drones.
- **Use R2T system** *(Default: Off)* — Disables custom drone HUD overlays (Mavic, FPV, Zala) and signal interference effects, showing a pure camera feed instead.
- **Detect monitor by aim (Experimental)** *(Default: Off)* — Automatically selects whichever individual screen on a multi-screen object your crosshair is aiming at, reducing the need to press **Switch Monitor**.
- **Render seat 3D screens when out of seat** *(Default: On)* — Keeps seat-bound 3D screens inside a vehicle rendering locally even when you are not sitting in that exact seat.

---

## 7. Troubleshooting & Quick Tips

- **Monitor is black or shows no live image:**
  1. Check **Options → Video → General → PiP** and confirm it is **not Disabled**.
  2. Click **`Reset/Fix feed (local)`** (or press **`Ctrl + F`** / **`Alt + F`**).
  3. If it still doesn't render, change your Arma 3 **PiP** video quality to another level and back — this resets Arma 3's internal render-to-texture engine.
- **Handheld tablet menu doesn't appear in my scroll menu:**
  - Make sure you have a **UAV Terminal** equipped in your terminal slot.
  - Make sure you are **not looking directly at a 3D monitor** (looking at a 3D monitor switches the scroll menu to that 3D monitor instead).
  - If you are inside a vehicle that also has a Vehicle Seat Tablet, use **`Switch menu (Hand Tablet)`**.
- **"No active cameras!" when opening the menu:**
  - Verify that the monitor's **Monitor sides** matches the camera's **Camera Sides**.
  - Check whether **Allowed Operators** or **Allowed Operator Types** is filled in on the Monitor module (remember, those act as an exclusive whitelist!).
  - If using UAVs without Camera modules, verify **All UAVs feed by default** is enabled in CBA settings and click **`Check for new operators`**.
- **My handheld tablet opens in fullscreen instead of a small corner window:**
  - Go to **Addon Options → CFM Camera System Settings** and uncheck **All hand monitors are fullscreen displays** (and ensure **Is Hand Monitor Fullscreen** is set to **No** on the Monitor module).
- **Performance / FPS tips:**
  - Each active live screen renders an extra camera view in Arma 3. Lower **Optimize by Distance** in CBA settings or use **`Turn off feed (local)`** (`Ctrl + T`) on monitors you aren't currently watching.
