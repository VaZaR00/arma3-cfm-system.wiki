# CFM — Camera Feed for Monitors: Advanced User & Developer Guide

This document is the technical reference for **advanced mission makers, SQF scripters, and addon developers** working with or extending **CFM (Camera Feed for Monitors)**.

It covers:
- The internal architecture (addon stack, custom OOP classes, runtime loops, and multiplayer locality model).
- Complete API reference for the core entry points and every function in `CFM\functions\framework`.
- The UI-to-Texture (`r2t` / `ui`) rendering pipeline, display layer stack (`Render`, `Effects`, `Interface`), and dynamic screen-resolution formula engine.
- Step-by-step guides for adding new drone interfaces, custom HUD/signal/effect callbacks, vehicle camera alignments, screen presets, and third-party mod integrations.

---

## Table of Contents

1. [Project Architecture](#1-project-architecture)
   - [1.1. Addon & Dependency Stack](#11-addon--dependency-stack)
   - [1.2. Custom OOP System & Locality Annotations](#12-custom-oop-system--locality-annotations)
   - [1.3. Core OOP Class Hierarchy](#13-core-oop-class-hierarchy)
   - [1.4. Runtime Lifecycle, Update Loops & Multiplayer Model](#14-runtime-lifecycle-update-loops--multiplayer-model)
2. [Framework API Reference](#2-framework-api-reference)
   - [2.1. Common Conventions & Parameter Types](#21-common-conventions--parameter-types)
   - [2.2. Core Registration Entry Points](#22-core-registration-entry-points)
   - [2.3. Monitor Framework Functions (`framework\monitor`)](#23-monitor-framework-functions-frameworkmonitor)
   - [2.4. Operator Framework Functions (`framework\operator`)](#24-operator-framework-functions-frameworkoperator)
   - [2.5. PointParams Alignment API (`framework\operator\pointParams`)](#25-pointparams-alignment-api-frameworkoperatorpointparams)
   - [2.6. Turret Framework Functions (`framework\turret`)](#26-turret-framework-functions-frameworkturret)
3. [R2T UI Display Pipeline & Layer Architecture](#3-r2t-ui-display-pipeline--layer-architecture)
   - [3.1. Dual Rendering Modes: UI-to-Texture vs Pure R2T](#31-dual-rendering-modes-ui-to-texture-vs-pure-r2t)
   - [3.2. Display Layer Stack (Render, Effects, Interface)](#32-display-layer-stack-render-effects-interface)
   - [3.3. Per-Frame Execution Pipeline (`CFM_fnc_updateMonitor`)](#33-per-frame-execution-pipeline-cfm_fnc_updatemonitor)
   - [3.4. Dynamic Resolution Grid & Formula Repositioning (`uiDefines.hpp`)](#34-dynamic-resolution-grid--formula-repositioning-uidefineshpp)
4. [Modifying & Extending CFM](#4-modifying--extending-cfm)
   - [4.1. Adding a New Drone Interface (Complete Walkthrough)](#41-adding-a-new-drone-interface-complete-walkthrough)
   - [4.2. Callback Contracts & Multi-Monitor Isolation Rules](#42-callback-contracts--multi-monitor-isolation-rules)
   - [4.3. Built-In Signal & Effects Helpers (Noise & REB/EW Jamming)](#43-built-in-signal--effects-helpers-noise--rebew-jamming)
   - [4.4. Adding Vehicle Camera Presets & Monitor Resolution Presets](#44-adding-vehicle-camera-presets--monitor-resolution-presets)
   - [4.5. Extension Variables, Hooks & CBA Events](#45-extension-variables-hooks--cba-events)

---

## 1. Project Architecture

### 1.1. Addon & Dependency Stack

CFM is split into four modular components built on top of `CBA_A3`:

```text
+-------------------------------------------------------------------+
|  CFM_MODULES  (3DEN Editor Modules, 3DEN Tool, ZEN Zeus Dialogs)  |
|   └─ Thin wrapper around CFM_fnc_setMonitor / setOperator /       |
|      setStaticCamera + 3DEN camera visualizer                     |
+-------------------------------------------------------------------+
                                  │
                                  ▼
+-------------------------------------------------------------------+
|  CFM          (Core Camera Feed Framework & Runtime)              |
|   ├─ Classes: DbHandler, CameraManager, MonitorHost, Monitor,     |
|   │           DisplayHandler, Operator, Turret                    |
|   ├─ framework/  (Public SQF API wrappers for mission/mod devs)   |
|   ├─ UITexture/ & includes/interfaces/ (UI2T HUDs & FX pipeline)  |
|   └─ updates/, actions/, keybinds/, camera/, cameraMove/          |
+-------------------------------------------------------------------+
                   │                               │
                   ▼                               ▼
+----------------------------------+  +-----------------------------+
|  CFM_OOP  (OOP_proj, standalone) |  |  CFM_EFL  (EFL_proj)        |
|   ├─ Precompiled classes & cache |  |   ├─ Utility & type macros  |
|   ├─ Singleton & multi-instance  |  |   ├─ CBA remoteEvent bridge |
|   ├─ Minimal MP markers & RPC    |  |   └─ Net array/HashMap sync |
|   └─ DELETE_* & OOP_DEV devMode  |  |      (used by CFM directly) |
+----------------------------------+  +-----------------------------+
```

> **Macro note:** Inside CFM/EFL/OOP macros, the token `I` expands to a literal comma (`,`) so commas inside expressions are not split as macro arguments — e.g. `MON_GVAR(_mon, _id, "var", [0 I 0])`. `CFM_OOP` has **no dependency on `CFM_EFL`** (requires only `CBA_A3` and `A3_Functions_F`) and ships self-contained fallback macros in `classDefines.hpp`.

---

### 1.2. Custom OOP System & Locality Annotations

All core runtime logic lives in `CFM\functions\Classes\*.sqf` and is compiled via `OOP_proj` (`CFM_OOP`). Classes declare semantic access and locality tags (defined in `OOP\includes\classDefines.hpp`) that indicate how methods and fields must be used in multiplayer:

| Tag | Meaning |
| --- | --- |
| `CLASS(Name)` | Multi-instance class. Multiple instances can live on the same target object, each identified by a 1-based numeric `_instanceIndex`. |
| `SINGLETON_CLASS(Name)` | Singleton class (at most one instance globally in `missionNamespace` or one instance per host object). |
| `PUBLIC` / `PRIVATE` | Public API surface (exposed via `CFM\functions\framework\`) vs internal-only member. |
| `GLOBAL` / `LOCAL` | On a **field**: synced across machines (`GLOBAL`) vs machine-local (`LOCAL`). On a **method**: expected to run on all machines (`GLOBAL`) vs locally (`LOCAL`). |
| `SE` / `SERVER` | Server Execution only — must execute exclusively on the server (`isServer`). |
| `LE` / `GE` | Local Effect vs Global Effect (mirrors Arma 3 wiki locality conventions). |
| `LA` / `GA` | Local Argument vs Global Argument. |

**Important OOP runtime & variable naming notes:**
- **Local compilation & precompiled runtime:** Every machine compiles all classes locally into `missionNamespace` (`CFM_fnc_compileClasses`). `CFM_OOP` uses exact SQF identifier-token analysis, precompiles per-method field loaders/savers (zero runtime `call compile` and native `isEqualType` / `isEqualTypeAny` validation), and caches compiled classes in `parsingNamespace` across mission restarts in `FINAL` builds.
- **Minimal multiplayer footprint:** Global instances (`Operator`, `Turret`, etc.) replicate only a compact metadata marker (`[_className, _instanceIndex, _prefix]`, plus `_InstanceIds` for multi-instance classes) and explicitly synced fields — no class code is transmitted over the network.
- **Lifecycle & `OOP_DEV` debug mode:** Instances can be torn down cleanly via `DELETE_OBJCLASS` / `DELETE_OBJINSTANCE` / `DELETE_INSTANCE` (automatically invoking `"Deinit"` if defined). Placing an empty file named **`OOP_DEV`** in the mission root folder (or setting `CFM_OOP_devMode = true;` in `missionNamespace` before compiling classes) automatically enables DEV mode on `XEH_preInit` — bypassing class caching and adding local debug inspection variables/registries without extra network traffic.
- Multi-instance **Monitor** state variables stored on `_monitor` follow `MON_VAR_NAME(var, instId)` → `"CFM_<name>_<instId>"` (accessed via `MON_GVAR` / `MON_SVAR` / `MON_SVARG`).
- Multi-instance **Turret** state variables follow `TURR_VAR_NAME(var, instId)` → `"CFM_turret_<name>_<instId>"` (accessed via `TURR_GVAR` / `TURR_SVAR` / `TURR_SVARG`).
- **DisplayHandler** fields use `SET_VARS_PREFIX("_dh")` so they do not collide with `Monitor` fields hosted on the same object.
- For full documentation on building your own classes with the standalone OOP system, see [OOP_Developer_Guide_EN.md](OOP_Developer_Guide_EN.md).

---

### 1.3. Core OOP Class Hierarchy

```text
  missionNamespace Singletons
  ├── DbHandler       (global registries, ID generators, zoom/TI lookup tables)
  └── CameraManager   (local PiP camera entity pool)

  Monitor Object (Prop / Player / Vehicle)
  └── MonitorHost [1]             (singleton on object; addAction host, seat events, instance maps)
        ├── Monitor [instId 1..N] (per screen / seat / hand tablet config & live feed state)
        └── DisplayHandler [1:1]  (local rendering: UI2T display OR raw r2t texture, layers, effects)

  Operator Object (UAV / Vehicle / Unit / Static Dummy)
  └── Operator [1]                (singleton on object; sides, active/disabled turrets, proxy cam EHs)
        └── Turret [turretIdx]    (per camera/turret: PointParams, zoom, NVG/TI, movement, UI/FX hooks)
```

#### Class Responsibilities

1. **`DbHandler`** *(PRIVATE GLOBAL SINGLETON)*
   - Initializes default zoom tables (`CFM_goPro_zoomTable`, `CFM_drone_zoomTable`) and TI mode mappings (`CFM_tiModesTable`: config TI `0→2`, `1→7`, `6→12`).
   - Maintains global/local registries: `CFM_Monitors`, `CFM_Operators`, `CFM_ActiveMonitors`, `CFM_ActiveOperators`, `CFM_ActiveMonitorViewers`, `CFM_OperatorsIds`, `CFM_OperatorClasses`, `CFM_goProHelmets`, `CFM_CameraPool`.
   - Generates unique render target names (`cfmrendertarget<N>`) and UI display IDs (`cfmrenderuiid<N>`).
   - Creates server-side invisible dummy objects (`Land_HelipadEmpty_F`) for static world cameras without a physical host object.

2. **`CameraManager`** *(PRIVATE LOCAL SINGLETON)*
   - Client-only helper that creates (`camCreate`) and terminates (`camDestroy`) Arma 3 `camera` objects attached to `cameraEffect ["internal", "back", _renderTarget]`.

3. **`MonitorHost`** *(PRIVATE GLOBAL SINGLETON per monitor object)*
   - Manages all `Monitor` instances attached to a single physical object via:
     - `CFM_monitorInstanceKeysMap`: `HashMap<instId, [texSel, seatKey, isVehSeat, isHand, seatKeys, controlSeatKeys]>`
     - `CFM_monitorInstancesMap`: maps `"hand"`, numeric `texSel`, or seat key string (`"driver"`, `"cargo_0"`, `"turret_[0]"`) → `instId` (or array of `instId`s for seats with multiple monitors).
   - Hosts a **single unified set of `addAction` entries** on the object, dynamically switching targets via `_selectedMonitorInstance`, `Switch Monitor`, or ray-intersection aim detection (`CFM_detectMonitorByIntersect`).
   - Handles `addInstances` with modifier resolution (`BASE_EMPTY`, `BASE`, `ADD`, `REWRITE`, `REMOVE`) and `onSeatChanged` transitions when a player enters, exits, or swaps seats in a vehicle.

4. **`Monitor`** *(PUBLIC GLOBAL multi-instance class)*
   - Represents one logical screen or tablet on a `MonitorHost`, uniquely addressed as `[_monitorObj, _instanceId]`.
   - Holds configuration (`_monitorSides`, `_allowedOperators`, `_allowedOperatorsTypes`, `_textureSelection`, `_seatKeys`, `_controlSeatKeys`, `_screenResolution`, feature flags, password state) and active feed state (`_connectedOperator`, `_currentTurret`, `_feedActive`, `_zoom`, `_zoomFov`, `_currentPiPEffect`, `_isInNvg`, `_turnedOffLocal`).
   - Implements `connect`, `disconnect`, `startFeed`, `stopFeed`, `zoom`, `nextTurret`, `setTurret`, `switchNvg`, `switchTi`, `switchUAV`, `monitorEnterFullScreen`, `monitorExitFullScreen`, and `loadMenuScrollMenu`.

5. **`DisplayHandler`** *(PRIVATE LOCAL multi-instance class)*
   - Paired 1:1 with each `Monitor` instance (`CFM_displayHandlerId`).
   - Bridges a `Monitor`'s live `camera` + `_monitorR2Tid` to either:
     - **UI-to-Texture display** (`startRenderingUI`) for drone HUDs / custom interfaces, or
     - **Raw R2T texture** (`startRenderingR2T`) on a 3D object selection or PiP tablet window (`CFM_fnc_createPIPwindow`).

6. **`Operator`** *(PUBLIC GLOBAL SINGLETON per camera source)*
   - Initialized **server-side only** (`isServer`) on any UAV, vehicle, soldier (GoPro), or static dummy object, and synced globally.
   - Auto-detects camera type (`CFM_fnc_cameraType`: `"droneTurret"`, `"veh"`, `"gopro"`, `"static"`) and special drone flags (`_isFPV`, `_isMavic`).
   - Manages turret lifecycle (`DefineTurretsParams`, `setTurretParams`, `disableTurret`, `enableTurret`, `NextTurret`, `feedTurretToMonitor`) and proxy camera object destruction (`CFM_cameraObjects` + `Deleted`/`Killed` event handlers).

7. **`Turret`** *(PUBLIC GLOBAL multi-instance class)*
   - Represents one camera/turret index (`-1` driver/pilot, `0` gunner, `1+` custom cameras) belonging to an `Operator`.
   - Resolves camera positioning function (`CFM_fnc_camPosPilotTurret`, `camPosVehTurret`, `camPosVehStatic`, `camPosGoPro`, `camPosStatic`), `pointParams`, zoom table, NVG/TI modes, rotation restrictions, and the 5 UI/signal/effects hooks (`_interfaceClass`, `_initInterfaceFunc`, `_interfaceFunc`, `_signalFunc`, `_effectFunc`).

---

### 1.4. Runtime Lifecycle, Update Loops & Multiplayer Model

#### Initialization Sequence
1. **`XEH_preStart`**: Prepares functions (`XEH_prep`) and runs `CFM_fnc_parseAllDisplaysConfigs` to pre-compile and cache all built-in display layout formulas into `parsingNamespace` (in `FINAL` builds).
2. **`XEH_preInit`**: Registers CBA events (`CFM_fnc_initCBAEvents`) and runs `CFM_fnc_init` (compiles OOP classes, instantiates `DbHandler` & `CameraManager`, registers `Draw3D` client loop, starts `CFM_fnc_serverLoop` on server or requests JIP sync on JIP clients, sets `CFM_inited = true`).
3. **`XEH_postInit`**: Registers CBA settings and keybinds (`CFM_fnc_initSettings`).

#### Client Per-Frame Loop (`Draw3D` → `CFM_fnc_onEachFrameClient`)
Every frame on clients with an interface (`hasInterface`):
1. **Vehicle Seat Tablet Tracking:** Detects entering/leaving vehicles or switching seats; invokes `MonitorHost::onSeatChanged` to activate/deactivate seat monitors (`activateSeat` / `deactivateSeat`).
2. **Active Viewer Registration:** Adds/removes the local client from `CFM_ActiveMonitorViewers` on the server based on whether `CFM_ActiveMonitors` is non-empty.
3. **Continuous Input Processing:** Updates held camera movement (`CFM_fnc_updateContinuousCameraMove`) and continuous zoom (`CFM_fnc_updateContinuousZoom`).
4. **Active Monitor Processing:** For each `[_monitor, _instId]` in `CFM_ActiveMonitors`:
   - Validates `CFM_fnc_monitorFeedActive`; stops the feed cleanly if the operator died, lost signal, or was destroyed.
   - Applies distance culling (`CFM_optimizeByDistance`) for non-handheld 3D screens — stops the local camera when out of range and spawns a lightweight `CFM_fnc_syncState` watcher that automatically resumes when the player walks back in range.
   - Dispatches to **`CFM_fnc_updateMonitor`** (UI-to-Texture path) or **`CFM_fnc_updateMonitorCamera`** (raw R2T path).

#### Server Loop (`CFM_fnc_serverLoop`)
- Attaches an `EntityCreated` mission EH: whenever any `AllVehicles` entity spawns, `CFM_fnc_checkIfNewOperator` checks if its classname is in `CFM_OperatorClasses` or if `CFM_allUavsAreFeedingByDefault` is enabled, automatically registering it as an `Operator`.
- Periodically (every `CFM_CHECK_OP_COND_FREQ`, default `2s`) runs `CFM_fnc_checkupAllActiveOperators` to detect destroyed vehicles/camera proxies and disable dead turrets or disconnect feeds.

#### Multiplayer & Locality Rules
- **Operators:** Always initialized on the **server** (`CFM_fnc_setOperator` / `CFM_fnc_setStaticCamera` exit early if `!isServer`). Turret creation (`CFM_fnc_setTurretParams`) automatically forwards to the server if called from a client.
- **Monitors:**
  - **3D Monitors & Shared Vehicle Monitors:** Broadcast via JIP-enabled `CFM_newMonitorInstance`; state changes sync via `CFM_syncMonitorState` (keyed JIP event `cfm_mon_<netId>_<instId>`) and targeted viewer lists (`MONITOR_VIEWERS_AND_SELF`).
  - **Handheld Player Tablets (`_isHandTablet`):** Strictly **local** to the owning player (`_isLocal = true`). Never broadcast over the network.
  - **Single-Seat Vehicle PiP Tablets (`_isVehSeatTablet && _textureSelection < 0 && count _seatKeys <= 1`):** Optimized to run feeds **locally** for the seated player while still syncing operator ownership notifications (`CFM_operatorMonitorConnected` / `CFM_operatorMonitorDisconnected`) to the operator's machine so turret orientation updates stay live.

---

## 2. Framework API Reference

All public SQF wrappers live in `CFM\functions\framework\` (plus the three top-level registration functions in `CFM\functions\`). Always prefer these functions over calling internal OOP methods directly — they validate arguments, resolve monitor/turret instances, respect local-only monitor constraints, and handle multiplayer distribution cleanly.

### 2.1. Common Conventions & Parameter Types

- **`_monArg` (`OBJECT` or `ARRAY`)**:
  - Pass an `OBJECT` (e.g. `tv1`) to automatically resolve to the currently selected or first monitor instance on that host (`RESOLVE_MON`).
  - Pass a **`[_monitorObj, _instanceId]`** pair (e.g. `[multiScreenObj, 2]`) to target a specific screen or seat instance on a multi-monitor object.
  - To inspect available instances on a monitor object:
    ```sqf
    private _keysMap = _monitorObj getVariable ["CFM_monitorInstanceKeysMap", createHashMap];
    // Keys are 1-based instanceIds; values are [texSel, seatKey, isVehSeat, isHand, seatKeys, controlSeatKeys]
    ```
- **`_operator` & `_turret`**:
  - Turret API functions accept `_operator` as `OBJECT` or `[_operatorObj, _turretIdx]`.
  - `_turret` accepts either a `NUMBER` (`-1` driver/pilot, `0` gunner, `1+` custom) or a turret path `ARRAY` (`[-1]`, `[0]`).
- **`_target` (Multiplayer Execution Target, default `true`)**:
  - `true` — execute globally across all machines (via CFM remoteEvent).
  - `false` — execute on the local machine only.
  - `Number` / `Object` / `Array` — standard remoteExec target(s) (e.g. `2` for server, `clientOwner`, unit object, or array of targets).
  - For local-only monitors (`CFM_isLocal == true`, e.g. handheld tablets), monitor setters automatically clamp `_target` to `false`.

---

### 2.2. Core Registration Entry Points

#### `CFM_fnc_setMonitor`
Registers one or more objects, players, or vehicles as CFM monitors. Can be called or spawned (auto-spawns and waits for `CFM_inited`). On servers with `SET_MON_OP_REMOTE_EXEC` (default), call on the **server** for 3D/vehicle monitors; for **handheld tablets**, execute on the **target player's client** (or globally — it exits on machines where `_monitor != player`).

```sqf
[
    _monitor,               // 0: Object | Array of Objects (or nested arg arrays)
    _sides,                 // 1: Side | Array<Side> (default [])
    _allowedOperators,      // 2: Object | Array<Object> (default [])
    _allowedOperatorsTypes, // 3: String | Array<String> (default []) — "droneTurret", "veh", "gopro", "static", or classnames
    _isHandMonitorDisplay,  // 4: Boolean (default false) — force fullscreen overlay for hand/PiP tablet
    _seatKeys,              // 5: String | Array (default "") — seatKeys syntax (see User Guide)
    _isVehSeatTabletSet,    // 6: Boolean | Number (default -1 = auto-detect vehicles)
    _canSwitchNvg,          // 7: Boolean (default true)
    _canSwitchTi,           // 8: Boolean (default true)
    _canSwitchTurret,       // 9: Boolean (default true)
    _canZoom,               // 10: Boolean (default true)
    _canFullScreen,         // 11: Boolean (default true)
    _canConnectDrone,       // 12: Boolean (default true)
    _canFix,                // 13: Boolean (default true)
    _canTurnOffLocal,       // 14: Boolean (default true)
    _canSetPassword,        // 15: Boolean (default true)
    _screenResolution,      // 16: String | Array (default "") — e.g. "16:9", "16:9 1024 {0.88,1}"
    _textureSelections      // 17: String | Number | Array<Number> (default "") — e.g. "1, 2, 3"
] call CFM_fnc_setMonitor;
```

#### `CFM_fnc_setOperator`
Registers an object, an array of objects, or a **classname string** (class-wide auto-registration for all spawned vehicles/UAVs or GoPro helmets) as a camera operator. **Server-only** (`isServer`).

```sqf
[
    _operator,  // 0: Object | String (classname/helmet) | Array (objects/strings or nested arg arrays)
    _sides,     // 1: Side | Array<Side> (default [] -> uses entity config side)
    _turrets,   // 2: Array of turret definitions (default [] -> auto-detect driver/pilot & UAV gunner)
    _hasTInNvg, // 3: Array [nvg, ti] legacy fallback (default [0, 0]; prefer per-turret _setNvgAndTi)
    _name,      // 4: String — custom operator display name (default "" -> auto-generated)
    _params     // 5: Array [_canMoveCameraByDefault, _cameraZoomSmoothDefault] (default [])
] call CFM_fnc_setOperator;
```

**Turret definition format inside `_turrets`:**
Each entry is `[_turretIndex, _turretInitParams]`:
```sqf
[
    _turretIndex, // Number: -1 (driver/pilot), 0 (gunner), 1, 2, ...
    [
        _turretObject,       // 0: Object (proxy object for destruction check, or objNull)
        _canMoveCamera,      // 1: -1 (default) | Boolean | [up, down, left, right]
        _setZoomTable,       // 2: [] (default) | Number (max zoom) | [[zoom, fov], ...]
        _setNvgAndTi,        // 3: [-1, -1] (default) | [nvgParam, tiParam]
        _pointParams,        // 4: -1 (default) | pointParams array (see Section 2.5)
        _doInterpolation,    // 5: -1 (default) | Boolean
        _turretName,         // 6: String (custom name for this turret/camera)
        _smoothZoom,         // 7: -1 (default) | Boolean
        _interfaceClass,     // 8: -1 (default) | String (UI display config class)
        _interfaceFunc,      // 9: -1 (default) | Code (per-frame HUD update)
        _initInterfaceFunc,  // 10: -1 (default) | Code (display init returning [r2tCtrl, fxCtrls])
        _signalFunc,         // 11: -1 (default) (note: prefer CFM_fnc_setTurretSignalFunc for custom code)
        _effectFunc          // 12: -1 (default) | Code (per-frame effects update)
    ]
]
```

#### `CFM_fnc_setStaticCamera`
Creates a standalone static world camera (or multi-camera CCTV group) at world ASL position(s). **Server-only** (`isServer`).

```sqf
[
    _name,                // 0: String — display name in monitor menus (default "Camera")
    _posAndOffsetsTurrets,// 1: Array of turret specs: [ [ [posASL, [vDir, vUp]], proxyObj, canMove, turretIdx, zoomTable, [nvg, ti], turretName, smoothZoom ], ... ]
    _sides,               // 2: Side | Array<Side> (default [civilian])
    _dummyObj,            // 3: Object — optional host/proxy object; if objNull, spawns Land_HelipadEmpty_F
    _hasTInNvg,           // 4: Array [nvg, ti] (default [0, 0])
    _params               // 5: Array [_canMoveCameraByDefault, _smoothZoomDefault]
] call CFM_fnc_setStaticCamera;
```

**Example — Static 2-camera CCTV group with angle limits and destructible prop:**
```sqf
if (isServer) then {
    [
        "Base Perimeter CCTV",
        [
            [[getPosASL cam1Pos, [vectorDir cam1Pos, vectorUp cam1Pos]], cam1Prop, [45, 60, 90, 90], -1, 4, [true, [2, 7]], "North Gate", true],
            [[getPosASL cam2Pos, [vectorDir cam2Pos, vectorUp cam2Pos]], cam2Prop, true, 0, 4, [true, []], "Helipad", true]
        ],
        [west]
    ] call CFM_fnc_setStaticCamera;
};
```

---

### 2.3. Monitor Framework Functions (`framework\monitor`)

#### Feed, Connection & Fullscreen Control

| Function | Signature | Locality / Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_connectMonitorToOperator` | `[_monArg, _operator, _caller]` | Connects monitor to `_operator`, resets zoom/NVG/TI, syncs feed according to monitor locality (`Monitor::connect`). | `Boolean` |
| `CFM_fnc_disconnectMonitorFromOperator` | `[_monArg, _caller]` | Disconnects monitor from active operator and tears down feed (`Monitor::disconnect`). | `Boolean` / `Nil` |
| `CFM_fnc_startOperatorFeed` | `[_monArg, _operator, _turret, _reset, _target]` | Lower-level feed start on target machine(s) (`Monitor::startFeed`). Default `_turret = [-1]`, `_reset = false`, `_target = true`. | `Boolean` / `Array` / `String` |
| `CFM_fnc_stopOperatorFeed` | `[_monArg, _reset, _isOptimize, _target]` | Lower-level feed stop, destroys local PiP camera & DisplayHandler (`Monitor::stopFeed`). `_isOptimize = true` pauses without disconnecting operator. | `Boolean` / `Any` |
| `CFM_fnc_enterMonitorFullScreen` | `[_monArg]` | Local only. Enters fullscreen mode for the monitor (`Monitor::monitorEnterFullScreen`). | `Boolean` |
| `CFM_fnc_exitMonitorFullScreen` | `[_monArg]` | Local only. Exits fullscreen mode and restores monitor texture/PiP (`Monitor::monitorExitFullScreen`). | `Boolean` |
| `CFM_fnc_switchUAV` | `[_monArg]` | Local only (spawned). Swaps local player's remote-controlled UAV with the UAV shown on `_monArg` (`Monitor::switchUAV`). | `Script` / `Boolean` |

#### Live Camera Controls on Monitor

| Function | Signature | Locality / Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_zoom` | `[_monArg, _zoomAdd, _zoomSet, _isContinuous]` | Adjusts zoom (`_zoomAdd`: `+1`, `-1`, `"reset"`, `"op"`; or explicit `_zoomSet >= 1`). Syncs globally except local/single-seat PiP (`Monitor::zoom`). | `Number` / `String` / `Boolean` |
| `CFM_fnc_monitorNextTurretCamera` | `[_monArg]` | Cycles connected operator to the next active turret and resets PiP/NVG effects (`Monitor::nextTurret`). | `Number` / `Boolean` |
| `CFM_fnc_monitorSetTurretCamera` | `[_monArg, _turretIndex]` | Switches monitor directly to `_turretIndex` (default `-1`) (`Monitor::setTurret`). | `Boolean` |
| `CFM_fnc_monitorToggleNVG` | `[_monArg]` | Toggles NVG (`PiP effect 1` vs `0`) on the monitor (`Monitor::switchNvg`). | `Boolean` / `Nil` |
| `CFM_fnc_monitorSwitchTi` | `[_monArg]` | Cycles through `CFM_currentTiTable` TI modes and back to `0` (`Monitor::switchTi`). | `Boolean` / `Nil` |
| `CFM_fnc_setMonitorPiPEffect` | `[_monArg, _pipEffect, _target]` | Sets raw PiP effect index directly (`0` Normal, `1` NVG, `2+` TI) (`Monitor::setPiPEffect`). | `Boolean` / `String` |

#### Access, Sides, Whitelists & Passwords

| Function | Signature | Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_setMonitorSides` | `[_monArg, _sides, _target]` | Updates `Monitor::_monitorSides` (`Side` or `Array<Side>`); disconnects current operator if no longer permitted. | `Boolean` / `String` |
| `CFM_fnc_setMonitorAllowedOperators` | `[_monArg, _allowedOperators, _target]` | Sets specific operator object whitelist (`Object` or `Array<Object>`); validates active connection. | `Boolean` / `String` |
| `CFM_fnc_setMonitorAllowedOperatorsTypes` | `[_monArg, _allowedTypes, _target]` | Sets camera type/classname whitelist (`"droneTurret"`, `"veh"`, `"gopro"`, `"static"`, classnames); validates active connection. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCanSetPassword` | `[_monArg, _canSetPassword, _target]` | Enables/disables password protection (ignored for personal handheld tablets). | `Boolean` / `String` |
| `CFM_fnc_monitorGrantAccess` | `[_monArg, _plrId]` | Adds a player UID (`getPlayerUID player`) to `CFM_passwordAccess` so they bypass the password prompt. | `Boolean` / `Nil` |

#### Capabilities & Active Camera Runtime Overrides

| Function | Signature | Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_setMonitorCanFullScreen` | `[_monArg, _canFullScreen, _target]` | Toggles fullscreen permission; ensures host actions or exits active fullscreen immediately. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCanSwitchNvg` | `[_monArg, _canSwitchNvg, _target]` | Toggles NVG permission on the monitor; reverts active NVG effect if disabled. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCanSwitchTi` | `[_monArg, _canSwitchTi, _target]` | Toggles TI permission on the monitor; reverts active TI effect if disabled. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCurrentCameraCanMove` | `[_monArg, _canMove, _target]` | Overrides camera movement permission for the current feed on this monitor. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCurrentCameraMoveRestrictions` | `[_monArg, _restrictions, _target]` | Overrides `[upDeg, downDeg, leftDeg, rightDeg]` movement limits for the current feed on this monitor. | `Boolean` / `String` |
| `CFM_fnc_setMonitorCurrentCameraSmoothZoom` | `[_monArg, _smoothZoom, _target]` | Toggles smooth zoom interpolation for the current feed on this monitor. | `Boolean` / `String` |

#### Screen Hardware, Seat Binding, Resolution & Info Labels

| Function | Signature | Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_setMonitorTextureSelection` | `[_monArg, _textureSelection, _target]` | Changes 3D texture selection index (`-1` for PiP, `>= 0` for 3D surface); restores previous texture, updates DisplayHandler, selection bounds, and active feed. | `Boolean` / `String` |
| `CFM_fnc_setMonitorOriginalTexture` | `[_monArg, _originalTexture, _target]` | Sets fallback texture applied when feed is off (`""` or `.paa` / `#(rgb,...)`). | `Boolean` / `String` |
| `CFM_fnc_setMonitorIsHandTablet` | `[_monArg, _isHandTablet, _target]` | Updates `_isHandTablet` flag, DisplayHandler, and action labels. | `Boolean` / `String` |
| `CFM_fnc_setMonitorIsVehSeatTablet` | `[_monArg, _isVehSeatTablet, _target]` | Updates `_isVehSeatTablet` flag, DisplayHandler, and action labels. | `Boolean` / `String` |
| `CFM_fnc_setMonitorSeatKey` | `[_monArg, _seatKey, _target]` | Sets primary seat key string (e.g. `"driver"`, `"cargo_0"`, `"turret_[0]"`). | `Boolean` / `String` |
| `CFM_fnc_setMonitorSeatKeys` | `[_monArg, _seatKeys, _target]` | Sets array of seat keys bound to this instance (for shared vehicle monitors). | `Boolean` / `String` |
| `CFM_fnc_setMonitorControlSeatKeys` | `[_monArg, _controlSeatKeys, _target]` | Sets which seat keys inside a shared group can control the monitor (`[]` = all seats in group). | `Boolean` / `String` |
| `CFM_fnc_setMonitorSeatDisplayName` | `[_monArg, _seatDisplayName, _target]` | Overrides the human-readable seat label shown in menu tags (e.g. `"[Commander]"`). | `Boolean` / `String` |
| `CFM_fnc_setScreenResolution` | `[_monArg, _resolution, _target]` | Sets screen resolution string (e.g. `"16:9 {0.88, 1}"`) or parsed array on one instance (if `[mon, instId]`) or **all** instances on `_monArg` (if `Object`), restarting active feeds. | `Array` / `Boolean` / `String` |
| `CFM_fnc_getMonitorScreenResolution` | `[_context]` | Resolves `[width, height, [scaleX, scaleY, offsetX, offsetY]]` from a monitor object, `[mon, instId]` pair, `Display`, `Control`, or raw resolution array. | `Array` |
| `CFM_fnc_getOperatorInfo` | `[_monArg]` | Local only. Displays the Operator Info hint for the monitor's connected operator. | `Nil` |
| `CFM_fnc_setOperatorInfo` | `[_monArg, _set, _operator, _target]` | Updates the formatted `Camera: <Name> Turret: <Turret>` action text on the monitor host. | `String` / `Boolean` |

---

### 2.4. Operator Framework Functions (`framework\operator`)

| Function | Signature | Behavior | Returns |
| --- | --- | --- | --- |
| `CFM_fnc_setOperatorName` | `[_operator, _operatorName, _target]` | Updates `Operator::_operatorName` and refreshes info headers on all connected monitors. | `Boolean` / `String` |
| `CFM_fnc_getOperatorName` | `[_operator, _turret]` | Returns custom turret name for `_turret` if set, otherwise falls back to `Operator::_operatorName`. | `String` |
| `CFM_fnc_setOperatorSides` | `[_operator, _sides, _target]` | Updates `Operator::_opSides` (`Side` or `Array<Side>`). | `Boolean` / `String` |
| `CFM_fnc_setOperatorCanFeed` | `[_operator, _canFeed, _target]` | Enables/suspends streaming for this operator. When set to `false`, stops all active feeds viewing it. | `Boolean` / `String` |
| `CFM_fnc_setOperatorCanSwitchNvg` | `[_operator, _canSwitchNvg, _target]` | Sets operator-level NVG switching capability and syncs all connected monitors. | `Boolean` / `String` |
| `CFM_fnc_setOperatorCanSwitchTi` | `[_operator, _canSwitchTi, _target]` | Sets operator-level TI switching capability and syncs all connected monitors. | `Boolean` / `String` |
| `CFM_fnc_setTurretParams` | `[_operator, _turretIndex, ...turretInitArgs]` | **Server-executed** (auto-forwards to server if called on a client). Creates or re-initializes a `Turret` instance on `_operator`. | `Boolean` / `Any` |
| `CFM_fnc_checkIfOperatorFeedsToAnyMonitor` | `[_operator]` | Returns `true` if any turret on `_operator` currently has at least one connected monitor. | `Boolean` |
| `CFM_fnc_isOperatorTurretDisabled` | `[_operator, _turretIndex]` | Returns `true` if `_turretIndex` is in `_operator`'s `CFM_disabledTurrets` list. | `Boolean` |

---

### 2.5. PointParams Alignment API (`framework\operator\pointParams`)

Every `Turret` stores camera positioning geometry as a validated **`pointParams`** structure whose shape depends on `_ppType`:

| `_ppType` Constant | Value | Used By | Compiled `_pointParams` Shape |
| --- | --- | --- | --- |
| `PP_STATIC` | `0` | Static world cameras (`camPosStatic`) | `[_posASL, _dirVec, _upVec]` |
| `PP_VEH_STATIC` | `1` | Fixed vehicle/FPV cameras (`camPosVehStatic`) | `[_modelOffsetPos, [_dirVec, _upVec]]` |
| `PP_VEH_TURRET` | `2` | Memory-point / turret-attached cameras (`camPosVehTurret`) | `[_memPointName, [_addOffset, [_dirVec, _upVec], _setOverride], _lod]` |
| `PP_PILOT` | `3` | Pilot gimbal UAVs (`camPosPilotTurret`, e.g. Mavic, Darter) | Uses native `PilotCamera` direction/target |

**Point Parameter Field Constants** (string keys used by `getPPTurret` / `setPPTurret`):
- `"PP_POS"` — static world ASL position or vehicle model-space offset `[x, y, z]`
- `"PP_DIR"` — camera forward vector `[x, y, z]` (default `[0, 1, 0]`)
- `"PP_UP"` — camera up vector `[x, y, z]` (default `[0, 0, 1]`)
- `"PP_MEMPOINT"` — model selection / memory point name (e.g. `"mainTurret"`)
- `"PP_ADDARR"` — additive local offset `[x, y, z]` from the memory point (default `[0, 0, 0]`)
- `"PP_SETARR"` — coordinate override vector `[x, y, z]` (`-1` leaves axis untouched; default `[-1, -1, -1]`)
- `"PP_LOD"` — model LOD string (default `"Memory"`)

#### Getters (Local Read via `Operator::getPPTurret`)

| Function | Signature | Default Fallback |
| --- | --- | --- |
| `CFM_fnc_getPPTurret` | `[_operator, _turretIndex, _ppParam, _def]` | `nil` |
| `CFM_fnc_getPPPos` | `[_operator, _turretIndex, _def]` | `[]` |
| `CFM_fnc_getPPDir` | `[_operator, _turretIndex, _def]` | `[0, 1, 0]` |
| `CFM_fnc_getPPUp` | `[_operator, _turretIndex, _def]` | `[0, 0, 1]` |
| `CFM_fnc_getPPMemPoint` | `[_operator, _turretIndex, _def]` | `""` |
| `CFM_fnc_getPPAddOffset` | `[_operator, _turretIndex, _def]` | `[0, 0, 0]` |
| `CFM_fnc_getPPSetOffset` | `[_operator, _turretIndex, _def]` | `[-1, -1, -1]` |
| `CFM_fnc_getPPLod` | `[_operator, _turretIndex, _def]` | `"Memory"` |

#### Setters (Syncs Live to Connected Monitors via `REMOTE_EXEC_OBJCLASS`)

| Function | Signature | Behavior |
| --- | --- | --- |
| `CFM_fnc_setPointAlignment` | `[_operator, _turretIndex, _params, _target]` | Replaces full `pointParams` on `_turretIndex` (`-1` resets to class preset) and syncs monitors. |
| `CFM_fnc_setDefaultPointAlignment` | `[_operator, _target]` | Resets **all** turrets on `_operator` back to default class presets. |
| `CFM_fnc_setPPTurret` | `[_operator, _turretIndex, _ppParam, _value, _target]` | Updates a single `PP_*` field on `_turretIndex`. |
| `CFM_fnc_setPPPos` | `[_operator, _turretIndex, _pos, _target]` | Sets `"PP_POS"`. |
| `CFM_fnc_setPPDir` | `[_operator, _turretIndex, _dir, _target]` | Sets `"PP_DIR"`. |
| `CFM_fnc_setPPUp` | `[_operator, _turretIndex, _up, _target]` | Sets `"PP_UP"`. |
| `CFM_fnc_setPPMemPoint` | `[_operator, _turretIndex, _memPoint, _target]` | Sets `"PP_MEMPOINT"`. |
| `CFM_fnc_setPPAddOffset` | `[_operator, _turretIndex, _addArr, _target]` | Sets `"PP_ADDARR"`. |
| `CFM_fnc_setPPSetOffset` | `[_operator, _turretIndex, _setArr, _target]` | Sets `"PP_SETARR"`. |
| `CFM_fnc_setPPLod` | `[_operator, _turretIndex, _lod, _target]` | Sets `"PP_LOD"`. |

---

### 2.6. Turret Framework Functions (`framework\turret`)

These functions operate directly on a resolved `Turret` OOP instance (`RESOLVE_TURRET(_operator, _turret)`) and immediately propagate changes to all monitors currently watching that turret.

#### State & Alignment

| Function | Signature | Behavior |
| --- | --- | --- |
| `CFM_fnc_isTurretDisabled` | `[_operator, _turret]` | Local read. Returns `true` if the `Turret` instance is marked disabled. |
| `CFM_fnc_setTurretDisabled` | `[_operator, _turret, _state, _target]` | Sets `_disabled` on the `Turret` instance. *(Note: to also update `Operator::_disabledTurrets` and auto-switch/disconnect viewers, broadcast CBA event `"CFM_disableTurret"` / `"CFM_enableTurret"` with `[_operator, _turretIndex]`.)* |
| `CFM_fnc_setTurretPointParams` | `[_operator, _turret, _params, _target]` | Sets and validates `pointParams` directly on the `Turret` instance and syncs active monitors. |
| `CFM_fnc_setTurretPPParam` | `[_operator, _turret, _ppParam, _value, _target]` | Sets one `PP_*` field directly on the `Turret` instance. |
| `CFM_fnc_getTurretPPParam` | `[_operator, _turret, _ppParam, _def]` | Reads one `PP_*` field directly from the `Turret` instance. |
| `CFM_fnc_setTurretDefaultPointAlignment` | `[_operator, _turret, _target]` | Resets this specific turret's alignment to its class default preset. |

#### Optics, Zoom & Camera Movement

| Function | Signature | Behavior |
| --- | --- | --- |
| `CFM_fnc_setTurretNvgParam` | `[_operator, _turret, _nvgParam, _target]` | Enables/disables NVG (`Boolean`) on this turret and updates connected monitors. |
| `CFM_fnc_setTurretTiParams` | `[_operator, _turret, _tiParams, _target]` | Sets supported TI PiP mode array (e.g. `[2, 7]`, or `[]` to disable) and updates connected monitors. |
| `CFM_fnc_setTurretZoomTable` | `[_operator, _turret, _zoomTable, _target]` | Sets zoom-to-FOV `HashMap` (e.g. `createHashMapFromArray [[1, 0.9], [2, 0.45], [4, 0.15]]`). Recomputes `"max"` and clamps active monitor zoom automatically. |
| `CFM_fnc_setTurretSmoothZoom` | `[_operator, _turret, _smoothZoom, _target]` | Toggles smooth zoom interpolation (`Boolean`) and updates connected monitors. |
| `CFM_fnc_setTurretCanMoveCamera` | `[_operator, _turret, _canMoveCamera, _target]` | Enables/locks remote camera rotation (`Boolean`) and stops continuous rotation if disabled. |
| `CFM_fnc_setTurretCameraMoveRestrictions` | `[_operator, _turret, _restrictions, _target]` | Sets `[upDeg, downDeg, leftDeg, rightDeg]` limits and updates connected monitors. |

#### UI Display & Signal/Effects Hooks (Live Hot-Swappable!)

| Function | Signature | Behavior |
| --- | --- | --- |
| `CFM_fnc_setTurretInterfaceClass` | `[_operator, _turret, _interfaceClass, _target]` | Sets UI display config classname (`String`, or `""` for raw R2T) and **automatically restarts DisplayHandler rendering** on all active connected monitors! |
| `CFM_fnc_setTurretInitInterfaceFunc` | `[_operator, _turret, _initInterfaceFunc, _target]` | Sets display initialization `Code` block and **automatically restarts DisplayHandler rendering** on active monitors! |
| `CFM_fnc_setTurretInterfaceFunc` | `[_operator, _turret, _interfaceFunc, _target]` | Sets per-frame HUD update `Code` block and hot-swaps it on connected monitors & DisplayHandlers (no display restart required). |
| `CFM_fnc_setTurretSignalFunc` | `[_operator, _turret, _signalFunc, _target]` | Sets per-frame signal evaluation `Code` block (must return `Number` in `[0..1]`) and hot-swaps it on connected monitors. |
| `CFM_fnc_setTurretEffectFunc` | `[_operator, _turret, _effectFunc, _target]` | Sets per-frame visual effects `Code` block and hot-swaps it on connected monitors. |

---

## 3. R2T UI Display Pipeline & Layer Architecture

### 3.1. Dual Rendering Modes: UI-to-Texture vs Pure R2T

When `DisplayHandler::startRendering` begins rendering an operator turret, it evaluates:

```sqf
private _doUiParams = !(missionNamespace getVariable ["CFM_useR2Tsystem", false])
    && {!(_uiParams isEqualTo []) && {_uiParams isEqualType []}};
```

where `_uiParams` comes from `Turret`:
```sqf
[_interfaceClass, _interfaceFunc, _initInterfaceFunc, _effectFunc, _signalFunc]
```

| Mode | Condition | Texture Applied | Per-Frame Updater |
| --- | --- | --- | --- |
| **UI-to-Texture Mode** | `_doUiParams == true` (e.g. UAVs, Mavic, FPV, Zala, or any custom interface) | `#(argb,<CFM_displaySize>,<CFM_displaySize>,1)ui(<DisplayClass>,<UniqueName>)` (default `1024×1024`) | `CFM_fnc_updateMonitor` (signal → interface → effects → camera → `displayUpdate`) |
| **Pure R2T Mode** | `CFM_useR2Tsystem == true` OR `_uiParams == []` (e.g. vehicles, GoPros, static cams without HUD) | `#(argb,<CFM_r2tSize>,<CFM_r2tSize>,1)r2t(<monitorR2Tid>,1.0)` (default `512×512`) | `CFM_fnc_updateMonitorCamera` (camera position/FOV + PiP effect only) |

**Unified 3D & PiP Tablet Support:**
The exact same UI display class works automatically on **both** 3D monitors and PiP tablets:
- On **3D monitors**, `DisplayHandler::startRenderingUI` calls `_monitor setObjectTexture [_textureSelection, "#(argb,...)ui(...)"]`.
- On **handheld / vehicle seat PiP tablets**, `CFM_fnc_createPIPwindow` spawns `["startRenderingUI", [true, _pictureCtrl]]` on the monitor's `DisplayHandler`, which calls `_ctrl ctrlSetText "#(argb,...)ui(...)"` on the PiP overlay's `RscPicture` control!

---

### 3.2. Display Layer Stack (Render, Effects, Interface)

Every CFM UI display (in `CFM\includes\interfaces\*.hpp` or a mission's `description.ext`) uses Arma 3's display rendering order to form **three distinct visual layers** from bottom to top:

```text
  ┌───────────────────────────────────────────────────────────┐
  │  LAYER 3 (TOP):    INTERFACE / HUD LAYER                  │
  │  Config section:   class controls { ... }                 │
  │  Contents:         Reticles, battery, altitude, compass,  │
  │                    telemetry text, controlsGroups         │
  │  Updated by:       _interfaceFunc (every frame)           │
  ├───────────────────────────────────────────────────────────┤
  │  LAYER 2 (MIDDLE): EFFECTS LAYER(S)                       │
  │  Config section:   class controlsBackground { ... }       │
  │  Convention IDCs:  1489, 1490, ... (EffectPicture1/2/etc) │
  │  Contents:         Perlin radio noise, REB/EW jamming,    │
  │                    analog scanlines, color tint/gradient  │
  │  Updated by:       _effectFunc (every frame)              │
  ├───────────────────────────────────────────────────────────┤
  │  LAYER 1 (BOTTOM): RENDER LAYER (Live Camera Feed)        │
  │  Config section:   class controlsBackground { ... }       │
  │  Convention IDC:   1488 (class R2TPicture: RscPicture)    │
  │  Contents:         "#(argb,512,512,1)r2t(<r2tId>,1.0)"    │
  │  Bound by:         DisplayHandler::startRenderingUI       │
  └───────────────────────────────────────────────────────────┘
```

#### How `DisplayHandler::startRenderingUI` Wires the Layers
1. Acquires `CFM_creatingUiDisplayLock` in `uiNamespace` and sets `CFM_creatingUiMonitor = [_monitor, _instId]` so `onLoad` repositioning immediately knows which monitor's `ScreenResolution` to apply.
2. Generates a unique display name `_uiDisplayUniqueName = _monitorUid + str _uiIndex` (e.g. `"cfmrenderuiid00"`) and registers it in `CFM_uiDisplayMonitorsMap`.
3. Applies `#(argb,1024,1024,1)ui(<_displayClass>,<_uiDisplayUniqueName>)` to the 3D texture selection or PiP picture control, and waits until `findDisplay _uiDisplayUniqueName` is non-null.
4. Calls `[_monitor, _mainDisplay, _uiDisplayUniqueName] call _interfaceInitFunc`, which **must return**:
   ```sqf
   [_r2tDisplayCtrl, _effectsLayersControls]
   // Example: [_display displayCtrl 1488, [_display displayCtrl 1489, _display displayCtrl 1490]]
   ```
5. Binds the live PiP render target onto `_r2tDisplayCtrl` (`#(argb,512,512,1)r2t(<_monitorR2Tid>,1.0)`), commits it, and applies the current NVG/TI PiP effect.

> **Why `RscDisplayR2TDisplayCFM` exists:** For generic UAVs without a custom drone HUD (such as vanilla AR-2 Darter or Greyhawk), `CFM_fnc_defineInterfaceData` assigns `RscDisplayR2TDisplayCFM` (`CFM\includes\interfaces\displayCfg.hpp`) — a minimal display containing only the **Render Layer** (`idc = 1488`) and one **Effects Layer** (`idc = 1489`) so EW/REB jamming effects still render cleanly even without a drone HUD.

---

### 3.3. Per-Frame Execution Pipeline (`CFM_fnc_updateMonitor`)

On every `Draw3D` frame for an active UI-mode monitor, `CFM_fnc_updateMonitor` executes in this strict order:

1. **Signal Evaluation:**
   ```sqf
   private _signal = [_monitor, _operator, _signalFunc] call CFM_fnc_signalFunc;
   if (_signal isEqualTo SIGNAL_LOST) exitWith {false}; // SIGNAL_LOST == 0
   ```
   If `_signal` is `nil` or non-numeric, it safely defaults to `1`. If it returns `0`, HUD/effects/camera updates halt for that frame.
2. **Interface / HUD Update:**
   ```sqf
   [_monitor, _operator, _signal, _mainDisplay, _uiDisplayUniqueName, _interfaceFunc] call CFM_fnc_interfaceFunc;
   ```
3. **Effects Update:**
   ```sqf
   [_operator, _signal, _effectsLayersControls, _effectsFunc] call CFM_fnc_effectsFunc;
   ```
4. **Camera & PiP Effect Sync:**
   ```sqf
   [_monitor, _instId] call CFM_fnc_updateMonitorCamera;
   ```
   Updates the 3D camera transform (`pos`, `dir`, `up`), FOV/smooth zoom interpolation, and pending NVG/TI `setPiPEffect` changes.
5. **Display Flush:**
   ```sqf
   displayUpdate _mainDisplay;
   ```
   **Mandatory for Arma 3 UI-to-Texture:** without `displayUpdate`, procedural `ui(...)` textures stay frozen until manually refreshed. CFM handles this automatically for you — your callbacks do **not** need to call `displayUpdate`.

---

### 3.4. Dynamic Resolution Grid & Formula Repositioning (`uiDefines.hpp`)

In Arma 3, UI-to-Texture displays render into a normalized `[0..1] × [0..1]` UV texture space, **not** the player's screen `safeZone`. Standard `safeZoneX`/`pixelGrid` formulas distort wildly across different monitor aspect ratios (`1:1`, `4:3`, `16:9`) or 3D props whose screen only occupies a sub-region of the texture (e.g. laptops using `16:9 1024 {0.88, 1}`).

CFM solves this with a compile-time macro + runtime formula evaluator (`CFM\includes\interfaces\uiDefines.hpp`, `CFM_fnc_parseDisplayConfig`, `CFM_fnc_parseControlFormula`, and `CFM_fnc_repositionControls`):

#### Macros Available in `uiDefines.hpp`

| Macro | Expands To / Runtime Evaluation | Purpose |
| --- | --- | --- |
| `EVAL_UI(EXPR)` | `#EXPR` (stringified expression) | Required wrapper around any formula in `x`, `y`, `w`, `h`, `size`, `sizeEx`. |
| `STATIC_SZ_X` / `STATIC_SZ_Y` | `0` / `0` | Top-left origin of the normalized `[0..1]` canvas. |
| `STATIC_SZ_W` / `STATIC_SZ_H` | `1` / `1` | Full width / height of the normalized `[0..1]` canvas. |
| `fnc_width(VAL)` | `VAL * (7 * (1 / resW) * 2)` via `CFM_fnc_width` | Grid-scaled width relative to the monitor's `ScreenResolution` width. |
| `fnc_height(VAL)` | `VAL * (7 * (1 / resH) * 2)` via `CFM_fnc_height` | Grid-scaled height / font size relative to the monitor's `ScreenResolution` height. |
| `fnc_posX(VAL)` / `fnc_posY(VAL)` | `CFM_fnc_posX` / `CFM_fnc_posY` | Grid-scaled X/Y coordinate from origin. |
| `fnc_pixelW` (`STATIC_PIXEL_W`) | `1 / resW` via `CFM_fnc_pixelW` | Exact 1-pixel width in `[0..1]` UV space. |
| `fnc_pixelH` (`STATIC_PIXEL_H`) | `1 / resH` via `CFM_fnc_pixelH` | Exact 1-pixel height in `[0..1]` UV space. |

#### How It Works Under the Hood
1. In the `.hpp` config, macros like `fnc_width(6)` expand to `(call {comment "W"; 6})`. When wrapped in `EVAL_UI(...)`, Arma stores a valid mathematical string in the config property.
2. When `CFM_fnc_parseDisplayConfig` parses a display class (checking **`missionConfigFile` first**, then **`configFile`**!):
   - It recursively walks `controlsBackground` and `controls` (including nested `controls` inside `ctrlControlsGroup*`).
   - Every control with **`idc >= 0`** has its `x`, `y`, `w`, `h`, `size`, and `sizeEx` formulas rewritten by `CFM_fnc_parseControlFormula` — replacing `(call {comment "W"; 6})` with `([6, _res] call CFM_fnc_width)` — and compiled once into fast SQF `CODE` blocks cached in `CFM_displaysControlsCache`.
3. When the display opens, its `onLoad` calls:
   ```sqf
   [_this select 0, 'MyCustom_Drone_Interface'] call (missionNamespace getVariable ['CFM_fnc_repositionControls', {}]);
   ```
4. `CFM_fnc_repositionControls` fetches the monitor's `[resW, resH, [scaleX, scaleY, offsetX, offsetY]]`, evaluates each cached formula, applies viewport scaling and corner/edge offsets (Pass 1 for top-level controls & groups, Pass 2 for child controls inside groups), and updates positions and font heights (`ctrlSetFontHeight`).

> **Critical Rule for Custom Interfaces:** Every control (including background `R2TPicture`, `EffectPicture`, static decorations, and child controls inside groups) **must have a unique non-negative `idc`** (e.g. `idc = 1001;`), otherwise `CFM_fnc_parseDisplayConfig` will skip it and it will not scale to the monitor's `ScreenResolution`!

---

## 4. Modifying & Extending CFM

### 4.1. Adding a New Drone Interface (Complete Walkthrough)

You can add a new drone interface **either inside a mission (`description.ext`) with zero addon edits**, or **directly inside an addon / CFM source**. Both use the exact same config and callback structure.

#### Step 1 — Define the UI Display Config

Save this as `myDroneInterface.hpp` and `#include` it in your mission's `description.ext` (or in `CFM\includes\configIncludes.hpp` if modifying the addon directly):

```cpp
// Required base control declarations (if defining inside description.ext or an external addon)
class RscDisplayEmpty;
class RscPicture;
class RscText;
class ctrlStaticPicture;
class ctrlStructuredText;
class ctrlControlsGroupNoScrollBars;

// Dynamic UI Grid macros (identical to CFM\includes\interfaces\uiDefines.hpp)
#define EVAL_UI(EXPR) #EXPR
#define STATIC_SZ_X 0
#define STATIC_SZ_Y 0
#define STATIC_SZ_W 1
#define STATIC_SZ_H 1
#define fnc_pixelW (call {comment ""PW""; 1})
#define fnc_pixelH (call {comment ""PH""; 1})
#define fnc_width(VAL) (call {comment ""W""; VAL})
#define fnc_height(VAL) (call {comment ""H""; VAL})
#define fnc_posX(VAL) (call {comment ""X""; VAL})
#define fnc_posY(VAL) (call {comment ""Y""; VAL})

class RscCFM_CustomRecon_Interface: RscDisplayEmpty
{
    idd = 2901;
    duration = 1e+010;
    onLoad = "[_this select 0, 'RscCFM_CustomRecon_Interface'] call (missionNamespace getVariable ['CFM_fnc_repositionControls', {}]);";

    // LAYER 1 (Render) + LAYER 2 (Effects)
    class controlsBackground
    {
        class R2TPicture: RscPicture
        {
            idc = 1488; // Live camera feed target
            text = "";
            x = EVAL_UI(STATIC_SZ_X);
            y = EVAL_UI(STATIC_SZ_Y);
            w = EVAL_UI(STATIC_SZ_W);
            h = EVAL_UI(STATIC_SZ_H);
            show = 1;
        };
        class EffectPicture: R2TPicture
        {
            idc = 1489; // Noise / REB jamming overlay
            show = 1;
        };
    };

    // LAYER 3 (Interface / HUD)
    class controls
    {
        class TelemetryText: ctrlStructuredText
        {
            idc = 2001;
            text = "ALT: 0m | SPD: 0 km/h | SIG: 100%";
            x = EVAL_UI(STATIC_SZ_X + fnc_width(1));
            y = EVAL_UI(STATIC_SZ_Y + fnc_height(1));
            w = EVAL_UI(fnc_width(24));
            h = EVAL_UI(fnc_height(2));
            size = EVAL_UI(fnc_height(1.2));
            class Attributes
            {
                font = "PuristaMedium";
                color = "#00FF66";
                align = "left";
                shadow = 1;
            };
        };

        class CenterCrosshair: ctrlStructuredText
        {
            idc = 2002;
            text = "+";
            x = EVAL_UI(0.5 - fnc_width(2) / 2);
            y = EVAL_UI(0.5 - fnc_height(2) / 2);
            w = EVAL_UI(fnc_width(2));
            h = EVAL_UI(fnc_height(2));
            size = EVAL_UI(fnc_height(1.8));
            class Attributes
            {
                font = "PuristaBold";
                color = "#FFFFFF";
                align = "center";
                shadow = 1;
            };
        };
    };
};
```

#### Step 2 — Implement the Four Callback Functions

Define these functions on every client (e.g. `init.sqf`, `CfgFunctions`, or inside `CFM\functions\UITexture\`):

```sqf
// 1. INIT CALLBACK — Runs once when the display is created
//    MUST return [r2tControl, [effectCtrl1, ...]]
MY_fnc_initReconInterface = {
    params [["_monitor", objNull], ["_display", displayNull], ["_uiDisplayUniqueName", ""]];

    // Scope cached controls by _uiDisplayUniqueName so multiple monitors never collide!
    uiNamespace setVariable ["MY_recon_telemetry" + _uiDisplayUniqueName, _display displayCtrl 2001];

    [_display displayCtrl 1488, [_display displayCtrl 1489]]
};

// 2. SIGNAL CALLBACK — Runs every frame; MUST return a Number in [0..1]
MY_fnc_reconGetSignal = {
    params [["_monitor", objNull], ["_operator", objNull]];
    if (isNull _monitor || {isNull _operator}) exitWith {1};

    private _maxRange = 3000;
    private _dist = _monitor distance _operator;
    (1 - (_dist / _maxRange)) max 0.05 min 1
};

// 3. INTERFACE CALLBACK — Runs every frame to update HUD controls
MY_fnc_updateReconInterface = {
    params [
        ["_monitor", objNull],
        ["_operator", objNull],
        ["_signal", 1],
        ["_mainDisplay", displayNull],
        ["_uiDisplayUniqueName", ""]
    ];

    private _ctrl = uiNamespace getVariable ["MY_recon_telemetry" + _uiDisplayUniqueName, controlNull];
    if (isNull _ctrl) exitWith {};

    private _alt = round ((getPosATL _operator) select 2);
    private _spd = round (speed _operator);
    private _sigPct = round (_signal * 100);
    private _grid = mapGridPosition _operator;

    _ctrl ctrlSetStructuredText parseText format [
        "<t color='#00FF66'>ALT: %1m | SPD: %2 km/h | GRID: %3 | SIG: %4%%</t>",
        _alt, _spd, _grid, _sigPct
    ];
};

// 4. EFFECTS CALLBACK — Runs every frame to update effects layer controls
MY_fnc_reconEffects = {
    params [["_operator", objNull], ["_signal", 1], ["_ctrlsLayers", []]];

    // Check REB/EW jamming first (if REB mod is present)
    if (_this call CFM_fnc_drone_checkRebEffect) exitWith {};

    // Apply proportional Perlin radio noise when signal drops below 60%
    private _noiseCtrl = _ctrlsLayers param [0, controlNull];
    if (_signal < 0.6) then {
        [_signal, _noiseCtrl, 0.8] call CFM_fnc_radioNoiseEffect;
    } else {
        _noiseCtrl ctrlSetText "";
    };
};
```

#### Step 3 — Attach the Interface to a Drone / Turret

##### Approach A: Runtime / Mission / External Addon (No Changes to CFM Required)

Register the operator as usual, then attach your display class and callbacks using the Turret Framework API (call on server or any machine with `_target = true`):

```sqf
// Server-side setup (e.g. initServer.sqf)
if (isServer) then {
    [myReconUav, [west], [], [0, 0], "Recon UAV 1"] call CFM_fnc_setOperator;

    // Wait briefly for Turret instance creation, then bind the custom UI pipeline
    [myReconUav] spawn {
        params ["_uav"];
        waitUntil {sleep 0.1; _uav getVariable ["CFM_operatorSet", false]};

        // Attach to Pilot turret (-1) — repeat with 0 for Gunner turret if desired
        [_uav, -1, "RscCFM_CustomRecon_Interface", true] call CFM_fnc_setTurretInterfaceClass;
        [_uav, -1, MY_fnc_initReconInterface, true] call CFM_fnc_setTurretInitInterfaceFunc;
        [_uav, -1, MY_fnc_updateReconInterface, true] call CFM_fnc_setTurretInterfaceFunc;
        [_uav, -1, MY_fnc_reconGetSignal, true] call CFM_fnc_setTurretSignalFunc;
        [_uav, -1, MY_fnc_reconEffects, true] call CFM_fnc_setTurretEffectFunc;
    };
};
```

##### Approach B: Integrating Directly Into CFM Addon Source (Auto-Detection for a Drone Class)

If you are building a fork or contributing native support for a new drone mod inside `CFM_proj\CFM\`:

1. **Add the display config** under `CFM\includes\interfaces\cfgMyDroneInterface.hpp` and include it in `CFM\includes\configIncludes.hpp`.
2. **Pre-cache the display formulas at `preStart`** by adding `"RscCFM_CustomRecon_Interface"` to `_displayClasses` in `CFM\functions\UITexture\fn_parseAllDisplaysConfigs.sqf`.
3. **Add your UI functions** under `CFM\functions\UITexture\myDroneUI\` and register them in `CFM\functions\PREP.hpp` / `CfgFunctions`.
4. **Register auto-detection for the interface** in `CFM\functions\UITexture\fn_defineInterfaceData.sqf`:
   ```sqf
   if ("my_drone_substring" in _opClass) exitWith {
       ["RscCFM_CustomRecon_Interface", MGVAR ["CFM_fnc_updateReconInterface", {}], MGVAR ["CFM_fnc_initReconInterface", {}]]
   };
   ```
   *(You can also branch on `_turret`, just like `zala` does for `DRIVER_TURRET_IDX` vs `GUNNER_TURRET_IDX`!)*
5. **Register auto-detection for signal & effects** in `CFM\functions\UITexture\fn_defineSignalEffectFunc.sqf`:
   ```sqf
   if ("my_drone_substring" in _opClass) exitWith {
       [MGVAR ["CFM_fnc_reconGetSignal", {1}], MGVAR ["CFM_fnc_reconEffects", {}]]
   };
   ```

---

### 4.2. Callback Contracts & Multi-Monitor Isolation Rules

Keep these four contracts in mind to avoid bugs in multiplayer and multi-screen setups:

| Callback | Exact Parameters Received (`_this`) | Expected Return | Key Pitfalls to Avoid |
| --- | --- | --- | --- |
| **`_initInterfaceFunc`** | `[_monitor, _mainDisplay, _uiDisplayUniqueName]` | **`[_r2tCtrl, _effectsCtrlsArray]`** | Never store controls under a static `uiNamespace` key like `"MY_ctrl"`! Always suffix with `+ _uiDisplayUniqueName` (or use `_mainDisplay displayCtrl <idc>`). Otherwise, two monitors watching two drones of the same type will fight over the same control reference. |
| **`_signalFunc`** | `[_monitor, _operator, _signalFunc]` | **`Number`** in `[0..1]` | Returning `0` (`SIGNAL_LOST`) halts frame updates. Returning non-numeric or `nil` falls back to `1`. Keep it fast — it runs every frame per active monitor! |
| **`_interfaceFunc`** | `[_monitor, _operator, _signal, _mainDisplay, _uiDisplayUniqueName, _interfaceFunc]` | *ignored* | Runs every `Draw3D` frame. Avoid heavy config lookups or `allUnits` scans per frame; cache lookups or throttle updates with `diag_tickTime`. Do **not** call `displayUpdate` manually. |
| **`_effectFunc`** | `[_operator, _signal, _effectsLayersControls, _effectsFunc]` | *ignored* | Note parameter `0` is `_operator` (not `_monitor`!). Always guard `_ctrlsLayers param [N, controlNull]` before calling `ctrlSetText`. |

---

### 4.3. Built-In Signal & Effects Helpers (Noise & REB/EW Jamming)

CFM ships with reusable visual FX helpers in `CFM\functions\UITexture\`:

- **`[_signal, _effectLayerCtrl, _effectAdjust] call CFM_fnc_radioNoiseEffect`**
  - Generates animated procedural Perlin radio static on `_effectLayerCtrl` using `#(ai,128,128,1)perlinNoise(...)`.
  - Noise strength scales with `(((1 - _signal) max 0) * 2) * _effectAdjust`. Passing `_signal = 1` or `_effectAdjust = 0` clears noise to zero opacity.
- **`[_operator, _signal, _ctrlsLayers] call CFM_fnc_drone_checkRebEffect`**
  - Integrates with EW / REB mods (`REB_uavIsSuppressed`, `REB_uavActiveRebStrength`, `REB_fnc_currentJammingRebStrength`).
  - Throttles jamming strength queries to once per second per UAV, applies proportional Perlin static to `_ctrlsLayers # 0`, and returns `true` while jammed (or clears the static and returns `false` when clear).
- **Hard Deadzone Cutoff (in `CFM_fnc_operatorCondition`)**:
  - If an operator has `_op getVariable ["REB_uavLostSignal", false]` set to `true` OR `REB_fnc_isInDeadzone` returns `true` for a drone, CFM treats the operator as disconnected/unavailable and drops active feeds automatically.

---

### 4.4. Adding Vehicle Camera Presets & Monitor Resolution Presets

#### Default Vehicle Camera Point Alignments
Default vehicle camera alignments are built in `CFM\functions\operator\pointParams\fn_initDefaultPointsAlignment.sqf` (loaded from `CFM\functions\other\defaultAlignmentsPresetVTG.sqf` + substring rules in `_defaults`, cached in `CFM_classesPointAlignmentSet`).

- **Format in `_defaults`:**
  ```sqf
  // [classnameOrSubstringArray, [ [turretIdx, pointParams], ... ]]
  [["bmp2"],       [[-1, ["-def-", [[-0.8, 0.3, 0.2]]]]]], // "-def-" resolves default memory point + custom addOffset
  [["fpv","crocus"], [[-1, [[0.0, 0.2, 0.1]]]]]            // PP_VEH_STATIC model-space offset
  ```
- **Runtime override for an already-created vehicle operator:**
  ```sqf
  [myBmp, -1, ["mainTurret", [[0.1, 0.4, 0.25], [[0,1,0], [0,0,1]], [-1,-1,-1]], "Memory"]] call CFM_fnc_setPointAlignment;
  ```

#### Default Monitor Screen Resolution Presets
Built-in monitor presets live in `CFM\functions\monitor\fn_initDefaultScreenResolutions.sqf` (e.g. `[["laptop"], "16:9 1024 {0.88,1}"]`).

- **Register a new class or substring preset at runtime** (from mission `init.sqf` or an external addon):
  ```sqf
  // Applies to any object whose classname contains "my_custom_screen"
  [["my_custom_screen"], "4:3 800 {0.9, 0.85, 0.05, 0.05}"] call CFM_fnc_setDefaultScreenResolution;

  // Or target an exact CfgVehicles classname
  ["Land_MyCustomDisplay_F", "16:9 1024"] call CFM_fnc_setDefaultScreenResolution;
  ```
- **Supported `{scaleX, scaleY, offsetX, offsetY}` semantics:**
  - `scaleX` / `scaleY` (0..1 magnitude): scales the UI viewport inside `[0..1]` UV space. Positive values anchor left/top; negative values anchor right/bottom.
  - `offsetX` / `offsetY` (optional, overrides anchor on that axis when non-zero): positive offsets push inward from left/top edge; negative offsets push inward from right/bottom edge.

---

### 4.5. Extension Variables, Hooks & CBA Events

#### Mission / Object Extension Variables

| Variable | Namespace / Target | Default | Purpose |
| --- | --- | --- | --- |
| `CFM_handMonitorItem` | `missionNamespace` | `nil` (UAV Terminal) | Set to an Arma item classname (e.g. `"ItemAndroid"`) to replace the default UAV Terminal requirement in `CFM_fnc_handMonitorCondition`. |
| `CFM_actions_additionalCondition` | Monitor object (`setVariable`) | `{true}` | Custom `CODE` evaluated as `_target call _code` before showing the `Camera System Menu` action (e.g. `{side player == west && alive generator1}`). |
| `CFM_actionsRadius` | Monitor object (`setVariable`) | `5` (meters) | Overrides scroll-menu interaction radius for a specific 3D monitor. |
| `CFM_displaySize` | `missionNamespace` | `1024` | Procedural texture size (width & height in px) for UI-to-Texture `ui(...)` displays. |
| `CFM_r2tSize` | `missionNamespace` | `512` | Procedural texture size (width & height in px) for `r2t(...)` camera surfaces. |
| `CFM_goProCanFeedIfDead` | `missionNamespace` | `true` | If `false`, GoPro feeds terminate when the soldier dies. |
| `CFM_sidesCanUseCiv` | `missionNamespace` | `[]` | Array of sides (e.g. `[west, east]`) whose monitors are also allowed to view `civilian` cameras. |
| `CFM_hackDroneTime` | `missionNamespace` | `5` (seconds) | Duration of enemy UAV hacking in `CFM_fnc_hackDrone`. |
| `CFM_devShowSeatKeys` | `missionNamespace` | `false` | Shows raw internal seat keys (e.g. `[turret_[0]]`, `[cargo_0]`) instead of localized seat display names in menu labels — very helpful when authoring `Seat Keys`. |
| `CFM_debug` | `missionNamespace` | `false` | Bypasses monitor password checks locally for testing. |
| `CFM_OOP_devMode` | `missionNamespace` | `false` *(or `true` if `OOP_DEV` file exists in mission root)* | Enables OOP DEV mode: bypasses `parsingNamespace` class caching, populates local instance debug variables/registries, and enables strict `EXCEPTION_NON_NAMESPACE` logging. Auto-enabled on `XEH_preInit` when an empty file named `OOP_DEV` is placed in the mission folder. |

#### Key CBA Events (`CFM\functions\fn_initCBAEvents.sqf`)

| Event Name | Payload | Purpose |
| --- | --- | --- |
| `"CFM_disableTurret"` | `[_operator, _turretIndex]` | Disables a turret globally across clients and auto-switches or disconnects viewing monitors. |
| `"CFM_enableTurret"` | `[_operator, _turretIndex]` | Re-enables a previously disabled turret globally. |
| `"CFM_operatorMonitorConnected"` | `[_operator, _monPair, _turretPath]` | Fired on the operator's machine when a monitor connects (triggers operator locality turret tracking). |
| `"CFM_operatorMonitorDisconnected"` | `[_operator, _monPair, _turretPath]` | Fired on the operator's machine when a monitor disconnects. |
| `"CFM_syncMonitorState"` | `[[netId _mon, _instId], netId _op, _start, _turretIdx, _isOptimize]` | Synchronizes feed start/stop state across clients (JIP-aware). |
| `"CFM_newMonitorInstance"` | `[_monitor, _instanceSpecs, _commonArgs]` | Broadcasts newly registered monitor instances to all clients + JIP. |
| `"CFM_mavicDroppedGren"` | `[_drone]` | Triggers the grenade-drop HUD animation on every active monitor watching `_drone`. |
