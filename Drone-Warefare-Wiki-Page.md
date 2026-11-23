# SBW Drone Warfare Wiki

SBW: Drone Warfare adds remote aircraft, ground robots, surface and underwater vehicles, drone carriers, production equipment and drone defenses to Superb Warfare.

This guide describes version **1.0.14**, for **Minecraft 1.20.1 Forge** and **Minecraft 1.21.1 NeoForge**, using the matching **Superb Warfare 0.8.9 Final** dependency. Other downloads may target another SBW version. Match the download to your installation rather than mixing files with similar names.

## Wiki sections

- [Getting started and controls](Controls)
- [All 25 vehicles](Vehicles)
- [Launch platforms and carrier fleets](Launch-platforms-and-carriers)
- [Equipment, defenses and manufacturing](Systems)
- [Complete item reference](Items)
- [Configuration and troubleshooting](Troubleshooting)

## Installation

1. Install the correct Minecraft version and loader: Forge for 1.20.1 or NeoForge for 1.21.1.
2. Install the required Superb Warfare release and its required dependencies. Install any additional dependencies required by the selected Drone Warfare file.
3. Place one matching Drone Warfare JAR in the instance's `mods` directory. Remove the older addon JAR when updating; do not run two addon versions together.
4. For multiplayer, install matching versions on the server and on every participating client.
5. Start Minecraft and check **Options → Controls → SBW Drone Warfare**. Existing key choices can differ from the defaults in this guide.

Back up worlds before updating. Servers control gameplay settings; a client's local preference does not override a server rule.

## Your first FPV flight

1. Obtain an FPV Drone, an SBW Monitor, FPV Goggles and a charged compatible SBW battery.
2. Place the FPV in a clear area. Open its inventory and install the battery in an accepted slot.
3. Equip the goggles in the head slot.
4. Right-click the drone with the monitor to link it. Successful linking is acknowledged; opening a menu alone does not link the drone.
5. Use the linked monitor to connect. Follow the camera HUD and the configured SBW movement bindings.
6. Test a short takeoff, steering and landing before fitting payloads. Press **V** in a supported drone camera to toggle thermal vision.

A weapon is not required for scouting. Compatible modules and payloads belong in the drone's existing slots; an item that the slot rejects is not supported there.

## Shared operating rules

- **Energy and fuel:** electric and gasoline-powered vehicles have different requirements. Check the vehicle inventory and HUD before departure.
- **Ownership:** linking does not grant access to someone else's vehicle. Operators, teams and server permissions can affect access.
- **Connections:** distance, dimension, interference and the vehicle's condition can prevent control.
- **Pilot and observers:** a pilot operates the vehicle. Authorized DVT-01 observers watch a read-only feed.
- **Recovery:** supported vehicles can be packed with an SBW crowbar when stopped and unoccupied. Check the tooltip; not every vehicle uses the same recovery interaction.
- **Destruction:** losing a vehicle can lose its equipment or consume an armed payload. Packing, unloading and deliberate detonation are different actions.

## Feature availability

Use the changelog for your installed release. Promotional images marked as previews can show features that are not yet included in a public download. Server configuration also affects damage, range, production and other mechanics.


# Getting Started and Controls

Open **Options → Controls** to inspect the bindings in your installation. This page lists the current addon defaults where confirmed. Existing personal bindings and Superb Warfare controls take precedence.

## Monitor, camera and menus

| Action | Default / interaction | Context |
| --- | --- | --- |
| Link a vehicle | Right-click with an SBW Monitor | Accessible compatible vehicle or loaded platform |
| Connect to a standalone linked drone | Use the linked monitor | Meet goggles, ownership and connection requirements |
| Launch / Pilot linked platform drone | C | Hold the platform-linked monitor; close ordinary menus first |
| Carrier fleet / dock management | F7 | Hold the carrier monitor; available from a carrier or its launched drone |
| Toggle drone thermal vision | V | Compatible active drone camera; also supported in the detector's video context |
| Toggle MU-01 helmet terminal | V | Wear the helmet in the normal player view |
| FPV camera zoom | C | Supported active FPV-camera context; separate from platform launch |
| Deploy Delivery cargo | Y | While operating the compatible Delivery Drone |
| Pick up Delivery cargo | U | While operating the compatible Delivery Drone |
| Couple / uncouple Medical Trailer | H | Operate a stopped SR-01 near the aligned trailer |
| SD-01 sonar | K | Submarine control |
| SD-01 lights | L | Submarine control |
| SD-01 brake / hold depth | X | Submarine control |
| Water/submarine self-destruct | Hold J | Supported vehicle, configured arming conditions satisfied |

Several defaults are shared because their actions belong to different contexts. They are not a universal instruction to press that key in every vehicle. You can assign separate keys if another mod or personal setup conflicts.

## Movement and aiming

**Quadcopters:** use the existing SBW flight controls. Manage altitude separately from horizontal movement and use the mouse to orient the supported camera/control view.

**Fixed-wing aircraft:** keep moving forward. For HX-2, W/S adjust throttle, A/D and the mouse steer, Jump climbs and Sneak descends. It cannot hover. Other aircraft use their own existing fixed-wing controls and HUD prompts.

**Ground vehicles:** WASD drives the vehicle; use the existing brake and camera controls. A vehicle with an independent turret can aim separately from its chassis. Use the SBW fire/reload controls only when it has the correct supported ammunition.

**WD-01:** WASD controls sailing, the mouse aims the gimbal and Space brakes. The camera-switch action selects gimbal/bow views; the perspective action changes external views.

**SD-01:** WASD controls movement, Jump rises and Sneak dives. Releasing the controls brakes and holds depth; X is the explicit brake/hold-depth action. The mouse controls the nose view.

## Leaving a vehicle

Use the vehicle's exit action shown by its HUD. Several remote vehicle views support Use to exit. For carrier operations, use **Return to carrier** or the fleet's **Control** button when you intend to switch targets rather than end the whole session.

Stopping observation does not mean the vehicle is deleted. A departed aircraft follows its existing flight or mission behavior. In particular, leaving a fixed-wing aircraft does not give it unlimited hover capability.

## Thermal vision

1. Enter a supported drone camera.
2. Press the configured **Toggle Drone Thermal Vision** key, normally V.
3. Press it again to restore the normal view.

The HUD identifies normal and White Hot modes. Holding the key does not repeatedly switch modes. Typing in chat does not activate it. A server may disable thermal vision; a renderer-unavailable message indicates a graphics compatibility issue rather than a missing battery.

Version 1.0.14 restores an old saved Unbound drone-thermal binding to V once. Existing custom bindings are preserved. The MU-01 helmet action is a separate binding and uses the normal player context.

## Weapon and payload controls

Use the **SBW fire, reload and weapon-selection bindings** appropriate to the current vehicle. The Heavy Bomber releases one loaded payload at a time. GAD-01 deliberate detonation uses its own hold action. These actions are not interchangeable with the submarine's self-destruct binding.

Check the relevant slots and item tooltips before loading ammunition. A visible mount is not evidence that every SBW ammunition item fits it.


# Vehicle Guide

All 25 current vehicle types are grouped below. Fuel, ammunition, connection and ownership requirements still apply when a vehicle is launched from a carrier.

## Air vehicles

### FPV — Cubed Fpv Drone

**Role:** Reconnaissance and modular payload use.

**Operation:** Place the quadcopter in a clear area, open its inventory and install a charged battery. Equip FPV Goggles, link an SBW Monitor and connect. Use the existing flight controls and camera HUD.

**Remember:** Install supported payloads, Spotlight Module or Fiber Optic Spool Upgrade in the accepted slots. A fiber connection can break when its cable is severed; it is not an unlimited wireless link.

### LUCAS — Fixed-Wing Attack Drone

**Role:** Gasoline-powered fixed-wing attack aircraft.

**Operation:** Load LUCAS onto LP-01. Prepare the loaded aircraft through Drone Inventory and supply gasoline. Link the monitor to the loaded aircraft, equip goggles and press C for manual launch, or use the platform coordinate controls for a mission.

**Remember:** Maintain forward flight. Fuel limits powered operation; this aircraft does not become a hovering quadcopter when you stop pressing movement keys.

### DELIVERY — Aerial Cargo Drone

**Role:** Transport supplies in an Extraction Crate.

**Operation:** Fill an Extraction Crate, then attach it by right-clicking the Delivery Drone with the crate. Prepare energy, equip the required control equipment and link the monitor. Fly to the delivery location.

**Remember:** Use the configured deploy action, normally Y, to put down the cargo. Use pickup, normally U, to recover compatible cargo when correctly positioned. The crate stores the supplies; the drone is not an unrestricted inventory teleporter.

### HB-01 — Heavy Bomber Drone

**Role:** Carry and release supported explosive payloads.

**Operation:** Open the drone inventory, add its required energy and load accepted payloads. Equip goggles and pilot through the linked monitor. Approach the release area before using the existing fire/drop control.

**Remember:** Each deliberate release uses one loaded payload at a time. Supported slots determine the ammunition that can be loaded; a loaded explosive should be treated as live equipment.

### GERANIUM-2 — One-Way Attack Drone

**Role:** A gasoline-powered attack drone with a built-in explosive airframe.

**Operation:** Load it onto LP-02, prepare its inventory and refuel. Use a monitor link and C for manual operation, or the platform coordinate-mission controls.

**Remember:** It uses fixed-wing flight and cannot carry arbitrary extra payloads. Its own airframe is the explosive weapon.

### TB2 — Bayraktar Uav

**Role:** A gasoline-powered fixed-wing UAV with inventory missile capability.

**Operation:** Refuel the aircraft and load supported RPG TBG missiles in the accepted inventory. Link the monitor, meet the FPV equipment requirements and use the existing fixed-wing flight controls.

**Remember:** Use the supported weapon control to fire loaded missiles. Manage fuel and forward speed; the vehicle is not a hovering missile platform.

### GLIDE BOMB — Remote Glide Weapon

**Role:** A remotely controlled glide weapon that detonates on impact.

**Operation:** Load the Glide Bomb into LP-03 and inspect its existing inventory through the platform. Use the supported release controls, or link the loaded bomb for manual deployment with the required goggles.

**Remember:** Plan a clear descent and approach. Impact consumes the weapon. It is not a reusable cargo drone and does not need a separate explosive payload to act as a bomb.

### FL-01 — Fp-5 Flamingo

**Role:** A platform-launched jet aircraft for manual flight or coordinate missions.

**Operation:** Place FL-LP, load one FL-01 and refuel using a Gasoline Jerrycan. Prepare supported equipment in Drone Inventory. Link the loaded aircraft and press C for manual flight, or configure a coordinate mission.

**Remember:** The dark appearance is the default. The item supports an optional pink-nose cosmetic selection through its sneak-use interaction. Cosmetics do not replace the gasoline requirement.

### HX-2 — Fixed-Wing Attack Drone

**Role:** An electric fixed-wing attack drone with a built-in single-use warhead.

**Operation:** Place HX-LP with a clear launch path. Load HX-2, supply battery energy and prepare its inventory. Equip FPV Goggles and use the linked monitor/platform control to launch.

**Remember:** W/S control throttle; A/D and the mouse steer; Jump climbs and Sneak descends. HX-2 always moves forward during powered flight and cannot hover. Impact consumes the aircraft.

### ID-01 — Interceptor Drone

**Role:** An autonomous interceptor for hostile drones.

**Operation:** Supply energy, link the appropriate monitor and use its radar/target-selection interface. Select a valid hostile contact and confirm interception.

**Remember:** The monitor provides observation; this is not a manually piloted FPV aircraft. Target validity, available energy and return-reserve logic affect launch and mission availability.

### RD-01 — Rescue Drone

**Role:** Player extraction using a suspended harness and winch.

**Operation:** Prepare the drone and link a monitor for remote operation. Position it safely above the pickup area and use the configured lower-harness action. A player can board the harness with an empty hand.

**Remember:** Raise or lower the winch and transport the passenger. Use the release action at a safe destination. An occupied rescue drone cannot be packed for recovery.

## Ground vehicles

### GAD-01 — Ground Assault Drone

**Role:** A small four-wheel remote platform for supported mine payloads.

**Operation:** Use an empty hand to open the mine/battery inventory. Load a charged compatible battery and supported mines. Link an SBW Monitor and use WASD to drive; Space brakes.

**Remember:** The native holders accept their supported mine types, including TM-62 and BLU-43; LM-01 uses its supported deployment integration. Use the configured placement action or hold deliberate detonation. Jamming or missing payload can block detonation.

### V01 — Vatag Ugv

**Role:** An eight-wheel unmanned platform with remote turret operation.

**Operation:** Place the supported vehicle container, prepare energy and load accepted ammunition. Link the monitor, connect and use the driving and independent turret controls.

**Remember:** Use the native SBW weapon controls for its current weapon. The body, turret, ammunition and connection state are separate operating concerns.

### QD-01 — Quadruped Drone

**Role:** A four-legged remote robot with an independent 7.62 mm turret.

**Operation:** Load Rifle Ammo and a battery through the vehicle inventory. Link the monitor and connect. WASD moves the platform, the mouse aims and SBW fire/reload controls operate the weapon.

**Remember:** Use the camera action to switch between body and aiming views. Decorative equipment does not create extra inventory slots.

### MR-01 — Mine Rover

**Role:** Transport and deploy supported ground mines.

**Operation:** Load accepted LM-01, TM-62 or BLU-43 mines, provide energy and connect with the monitor. Drive to the intended area and stop before deployment.

**Remember:** Use the configured Place Mine action. Mine placement still requires suitable ground and a clear local deployment area. Check the rear ground area if deployment is rejected.

### SR-01 — Supply Rover

**Role:** Remote tracked cargo transport and towing.

**Operation:** Open the native cargo inventory and load supplies. Link the monitor and drive to the delivery area. Its native cargo inventory has 54 slots.

**Remember:** It couples to MT-01. Stop both units, align the trailer behind the rover and bring the hitches within 1.25 blocks. While controlling SR-01, use the Couple / Uncouple action, normally H.

### MT-01 — Medical Trailer

**Role:** Patient transport behind the Supply Rover.

**Operation:** Align the stopped trailer behind SR-01 and couple them using the remote hitch action or the crowbar interaction. A player uses the patient seat for transport.

**Remember:** Unload the patient before packing the trailer. The trailer is towed equipment, not a separately piloted airborne rescue drone.

### DC-01 — Drone Carrier

**Role:** A mobile ground base for compatible FPV and Heavy Bomber drones.

**Operation:** Prepare the carrier, link the monitor once and open F7. Use Loaded bays / inventories to select an available deck position and load a compatible drone. Prepare its battery and equipment before departure.

**Remember:** Select Launch & Fly for the intended drone. The carrier link stays available. F7 opens the fleet while flying, and Return to carrier switches control back. The menu enforces compatible drone sizes and deck layouts.

### HGD-01 — Heavy Ground Drone

**Role:** A tracked unmanned combat platform with drone-defense equipment.

**Operation:** Prepare vehicle energy and accepted equipment, link the monitor and use the remote driving and turret controls. Its laser emitters are intended to engage hostile drones.

**Remember:** Use the active weapon and defense controls appropriate to the installed equipment. Do not assume an empty or depleted platform can fire because a model part is visible.

### ADV-01 — Anti-Drone Vehicle

**Role:** Mobile radar-assisted drone defense.

**Operation:** Supply energy and supported ammunition, link the monitor and connect. Select automatic defense or use the manual turret controls and radar targets.

**Remember:** Dedicated actions control automatic mode, radar, target selection, cabin/optics views, zoom and lights. Another pilot cannot take over an occupied control session.

### MJ-03 — Mobile Jammer Truck

**Role:** Move a drone jammer to a deployment position.

**Operation:** Place the vehicle using its supported SBW container, drive to the location and deploy the jamming equipment through the control panel. Supply the vehicle energy required for active jamming.

**Remember:** Configure the jammer for the deployment area. Pack the equipment before recovering the stopped truck with a crowbar.

### MPL-01 — Mobile Patriot Launcher

**Role:** A mobile guided air-defense missile platform.

**Operation:** Move to a suitable deployment area, deploy the launcher and open its operator console. Load supported PM-01 missiles through the console and use the available radar/target controls.

**Remember:** It can link to DR-01. Keep the platform appropriately deployed and distinguish a valid hostile airborne drone from an unsupported target.

## Naval vehicles

### WD-01 — Water Drone

**Role:** Remote surface navigation and camera observation.

**Operation:** Deploy onto deep, open water, at least one block deep, and supply energy using compatible SBW batteries. Link the monitor and connect.

**Remember:** WASD sails, the mouse aims the gimbal and Space brakes. Use the camera action for gimbal/bow views. Stop and leave control before using the supported sneak-crowbar recovery interaction.

### SD-01 — Submarine Drone

**Role:** Underwater reconnaissance with sonar, lights and deliberate explosive detonation.

**Operation:** Place in deep, open water and link the monitor. WASD sails, Jump rises and Sneak dives. Release controls or use the brake action to hold depth.

**Remember:** Sonar pulses inspect nearby first surfaces; they do not reveal hidden inventories, ores or players. Use the separate configured hold-to-self-destruct action when intended. Underwater operation has its own configured connection limits.

### NDC-01 — Magura Mv11

**Role:** A naval mobile base with 18 independent drone bays.

**Operation:** Deploy the ship on suitable water, supply energy and link the monitor once. Open F7, select a numbered bay and load a compatible drone accepted by that bay. Open Drone Inventory to prepare its energy and equipment.

**Remember:** Use Launch & Fly for the selected bay. Return to ship control or the fleet menu restores carrier control without relinking. Compatible FPV and ID-01 operations follow their own piloting or autonomous-mission rules.



# Launch Platforms and Carrier Fleets

## Aircraft platforms

| Platform | Supported aircraft | Energy / fuel |
| --- | --- | --- |
| LP-01 | LUCAS | Gasoline |
| LP-02 | Geranium-2 | Gasoline |
| LP-03 | Glide Bomb | Use the bomb's actual supported inventory; not a gasoline-aircraft requirement |
| FL-LP | FP-5 Flamingo FL-01 | Gasoline |
| HX-LP | HX-2 | Battery energy |

### Prepare the loaded drone

1. Place the correct platform with a suitable foundation and a clear departure path.
2. Load the matching aircraft using the supported interaction.
3. Open the platform menu and select **Drone Inventory**.
4. Install or remove equipment using the real slots provided for that aircraft. Supply battery energy or gasoline as required.
5. Close the inventory or use its return action. Reopen it if you want to check the retained equipment before launch.

The inventory belongs to the loaded drone even when the platform stores the aircraft as data rather than an already flying entity. Preparing equipment is not a separate duplicate aircraft. An empty platform cannot open a loaded drone's inventory. Launch and retrieval are blocked while an authorized player is editing that inventory.

### Manual launch with a monitor

1. Hold the existing SBW Monitor and link it to the loaded aircraft through the platform's link interaction.
2. Equip FPV Goggles.
3. Close ordinary menus, hold that linked monitor and press **C**, or your configured Launch / Pilot key.
4. The server validates the load, ownership, available energy/fuel and departure conditions.
5. After a successful launch, the camera switches to the aircraft and its existing flight controls become available.

Linking alone does not launch the aircraft. A successful handoff does not require linking again after launch. If you unload or replace the stored aircraft, the old link no longer identifies a valid load and must be renewed. Pressing the pilot action for the same already flying eligible aircraft does not create another drone.

### Coordinate missions

For a platform that offers coordinate missions, enter the target X, Y and Z and any optional cruise altitude, then use its existing mission/launch controls. Keep the departure corridor clear and prepare the same required fuel or energy.

Monitor linking does not erase the entered coordinates. A coordinate mission and manual steering are different control states. If the interface says that coordinate autopilot is active, use its mission controls before attempting manual takeover. Do not assume every aircraft supports takeover in the same way.

### Launch rejected

Read the displayed reason. Common causes include an empty platform, wrong aircraft, expired link, inventory in use, inadequate fuel/energy, blocked departure space or missing access. Failed validation leaves the player in the normal camera.

## DC-01 ground carrier

DC-01 supports compatible FPV and Heavy Bomber configurations. The docking menu determines which deck positions are compatible. A large aircraft can conflict with positions that would otherwise be available to smaller drones; a visible empty position does not mean every drone fits there. A drone carrying incompatible attached cargo is not automatically dockable.

Use the menu's **Load**, **Unload**, **Drone Inventory** and **Launch & Fly** actions for the selected available position. Where supported, Load can use a suitable nearby placed drone or a matching drone item in the player's inventory. It is not a general-purpose search through every external storage system.

## NDC-01 naval carrier

NDC-01 provides 18 numbered bays. Select the actual bay you want to operate. The menu displays its state, selected drone, energy and any rejection reason. Compatible FPV and ID-01 loads have different operating requirements: an FPV is piloted, while an ID-01 needs an appropriate interception target.

**Link bay to monitor** selects a bay's aircraft while retaining the carrier relationship. **Launch & Fly** operates the selected bay, not all stored drones. **Drone Inventory** edits the selected compatible stored load. **Return to ship control** returns to the carrier.

## Switching between carrier and drones

1. Link a monitor to the carrier once.
2. Select and launch the first prepared drone using Launch & Fly.
3. While operating that drone, press **F7** with the carrier monitor to open the fleet.
4. Choose **Return to carrier** to drive the carrier, or **Loaded bays / inventories** to prepare another aircraft.
5. Launch another compatible loaded drone, or select **Control** beside a reachable previously launched drone.

The fleet lists the carrier and known launched drones with identifying numbers, names, connection states and available energy/fuel information. Only one vehicle is actively controlled by a pilot at a time. The carrier stops when control switches to an aircraft. The interface explains the departure behavior before leaving the active drone.

If a drone is destroyed, the session can return to an available carrier. Distance, jamming, another dimension, missing energy or another pilot can prevent a switch; the message explains why. A missing carrier does not by itself prove that a functioning launched drone must be deleted. Use the available fleet states rather than repeatedly relinking to guess what happened.


# Equipment, Defenses and Manufacturing

## Batteries and gasoline

Use compatible charged SBW batteries in the supported battery slots or charging interaction. Different vehicles have different capacities and energy costs; a battery's appearance is not a guarantee that it is charged.

The **Fuel Mixer** produces Gasoline Canisters from coal or charcoal, Blaze Powder and Redstone. Fill its three ingredient slots and leave room in the output. Combine a **Gasoline Canister** with an **Empty Jerrycan** to craft a **Gasoline Jerrycan**. Use the filled can on a supported aircraft or platform refueling interaction. The empty can is returned after fuel is used.

LUCAS, Geranium-2, TB2 and FL-01 use gasoline. HX-2 is electric. Do not substitute one energy system for another because two aircraft look similar.

## DWF-01 Fabricator

### Start production

1. Place the full machine using its placement preview on a suitable clear foundation. Rotate the preview with the item's sneak-use interaction where offered.
2. Open the machine's storage interfaces and deposit recipe ingredients.
3. Open the production interface and search for a supported product or category.
4. Select the product. Inspect the Materials panel: item icons and available/required quantities show what is missing.
5. Choose **Batch** for a specified quantity or **Continuous** for ongoing production.
6. Press **Start**. Use **Pause**, **Resume** or **Stop** to manage the job.

The conveyor and assembly arms visualize production. Output requires room and the relevant recipe inputs. A machine placed in the world is not automatically producing: select a product and start a job.

### Storage and creative production

Bulk storage groups identical item variants into counts. Search, sorting and pagination navigate the available stock; the GUI does not represent every stored item as a separate visible slot. Different item data can make two visually similar objects distinct variants.

Creative/infinite-material production is a supported creative workflow. Use the permitted creative player and the machine's production controls. It does not mean that survival players receive unlimited resources merely by opening a machine.

Existing production state and selected modes are saved. After a restart, read the machine's status and remaining quantity. A completed batch, a stopped job, missing ingredients or unavailable output space is different from a paused ongoing job.

### Refined Storage integration

Refined Storage is optional. Where the installed integration supports the machine/storage connection, it uses the actual stored stock rather than granting free items. Match RS and loader versions.

The older RS 1.12.4 API on Forge 1.20.1 uses 32-bit quantities. The integration can expose a bounded amount while the fabricator retains its larger stock. Stock not exposed through the legacy grid remains accessible through the machine storage GUI. A bounded RS display is not permission to discard or duplicate that stock.

## Portable FPV Detector

Right-click the **Portable FPV Drone Detector** to toggle scanning. When enabled, it continues operating from an unselected hotbar slot; it does not scan from arbitrary main-inventory slots. Sneak-right-click opens its display.

The detector searches compatible radio signals and can display supported intercepted drone video. It is not the handheld area jammer. Fiber-optic control links are not detectable by its RF scanning. Use the display's selection controls and supported thermal toggle when viewing a valid feed.

## DVT-01 Drone Video Terminal

Place DVT-01, open its lid and choose an owned or explicitly shared drone. Use its connection controls to start viewing. Authorized viewers receive read-only video: they cannot steer a vehicle merely by watching it.

Owners can grant or revoke viewing access using the terminal's player controls. The terminal supports a fullscreen viewing action. Disconnecting a viewer is different from destroying the drone or taking its pilot's control session.

PB-01 includes a mount for the existing DVT-01. Install the terminal using its item at the mount rather than expecting the bunker to create a free terminal.

## Spotlight and fiber link upgrades

The **Spotlight Module** installs into a compatible drone inventory. Use its configured light action; active lighting consumes additional energy.

The **Fiber Optic Spool Upgrade** gives a compatible drone a physical fiber control link. Install it before connecting. Cable length, routing and damage still matter. Nets can sever the cable on contact. A fiber upgrade does not make the aircraft indestructible or remove its battery/fuel requirements.

## Jamming equipment

- **Jammer:** stationary local interference with configurable radius and trusted-pilot settings.
- **Radar Jammer Tower:** energy-powered longer-range base jamming with a configurable radius.
- **Directional Jammer DJ-01:** hold Use to emit a directional RF-jamming cone. Walls block the beam. Sneak-use can charge it from a compatible SBW battery in the off hand.
- **MJ-03:** deployable jamming equipment on a drivable truck.

Configure trusted pilots where the device provides a whitelist. Applicable fiber immunity remains in effect; jammers do not universally cut every physical link.

## Nets and vehicle cages

The **Anti-Drone Net** intercepts colliding drones. **Net Carpet** covers low approach routes. **Net Panels** can mount to suitable floor, wall or ceiling faces and can sever fiber links on contact.

The **NT-01 Tunnel Builder** places a planned route of nets. Use the ground to add points; sneak-use or use in the air opens its settings, editing, build and management interface. Check the preview before constructing a route. Roof-only is its default layout.

**Vehicle Drone Cage VC-01** adds protection to supported SBW vehicles. Intact panels reduce shielded drone-blast damage; openings and broken panels leave exposed areas. Sneak-right-click with iron bars to inspect or repair a panel. A cage is not universal invulnerability.

## Warning sirens

Place a **Drone Detection Siren** or **DS-02 Warning Siren**, open its settings and configure detection and trusted pilots. The original detection siren supports redstone output. DS-02 has a rotating alarm reflector and plays its own positional alarm in the alarm state.

An alarm warns you; it does not by itself shoot down the detected drone.

## ADC-01 and Patriot defense

### ADC-01 Anti-Drone Cannon

Place ADC-01 using its preview. Open the side controls, load **SBW Small Caliber Anti Air Shells**, enable power and choose automatic mode when desired. The cannon uses its supported ammunition and heat rules; it does not require a separate power item. Friendly and unknown drones are ignored by its automatic targeting rules.

The Defense Link Tool connects compatible radar equipment. A stopped cannon can be packed using its supported sneak-crowbar interaction, retaining its remaining ammunition.

### DR-01, PL-01 and MPL-01

**DR-01** is the central drone-detection radar. **PL-01** is a four-canister Patriot launcher; **MPL-01** provides mobile launcher operation. Load compatible **PM-01** missiles through their operator controls.

Use the **Defense Link Tool** on DR-01 first, then on the compatible launcher. Owners, dimension and link range must allow it. Sneak-use on a launcher unlinks it. Automatic Defense starts off; enable it deliberately through the appropriate controls.

PM-01 targets hostile airborne drones. Do not assume it is a general-purpose missile for every entity on the ground.

### DIL-01 handheld launcher

**DIL-01** is a separate handheld lock-on launcher. It loads one supported SBW Javelin missile and uses the configured SBW aim, fire and reload controls. It is not the launch platform for the autonomous ID-01 drone.

## Shelters, bunkers and decoration

**PS-01 Protective Shelter** has an enterable concrete structure, steel door, six bench seats and switchable interior lights. **PB-01 Protective Bunker** has an enterable interior, rear door, four benches, lights and a DVT-01 mount.

Use placement previews and a suitable foundation. Interact with doors, benches and interior switches directly. Intact material between an explosion/projectile and a player provides cover; open or destroyed sections expose the interior. Server destruction and protection settings affect damage. Authorized stopped structures support the documented crowbar recovery interaction.

**SK-01 Soldier Skeleton (Decoration)** is a separate placeable building item. The automatic battlefield-remains system has its own configuration. Placing the decorative item does not create a controllable soldier.

The **NDZ-01 No Drone Zone Sign** is a physical warning sign. It does not substitute for a jammer or radar installation. **UF-01** is a decorative Ukrainian flagpole with weather-responsive cloth. Follow its preview and foundation requirements.

## Mines, grenades and rubble

**LM-01:** place on solid ground and allow the arming delay. Use RS-01 to disarm, then interact again to recover. Mining an armed mine can trigger it. Supported GAD-01/MR-01 integrations can carry or deploy it through their own controls.

**HG-01:** hold Use to aim and release to throw. The fuse starts on release. A stored grenade is inert. Its supported FPV/Heavy Bomber loading interaction allows deliberate release using the vehicle's existing fire/drop action. Smoke, fuse and damage depend on configuration.

**RS-01 Rubble Shovel:** hold Use on mod rubble to clear it, consuming durability and recovering limited materials. It can also clear SK-01 remains and handle LM-01 disarming. Ordinary building blocks are not rubble.

**RCT-01 Rubble Clearing Tool:** right-click to preview an area; click the same point again to start/pause. Sneak-use cancels. It clears supported mod rubble rather than deleting arbitrary buildings.

## Medical equipment and uniforms

**Field Bandage** stops bleeding in the injury system. **Trauma Medkit** treats severe injuries, stops bleeding and restores health. Hold Use for self-treatment or use on a nearby player to assist. An opened medkit is consumed after bleeding is stopped even if treatment is subsequently interrupted.

Equip the **MU-01** or **US-01** helmet, vest, trousers and boots in their corresponding armor slots. Ballistic protection decreases with durability. Visual pouches are not extra storage slots. The MU-01 helmet's V terminal action works in the normal player view; it should not prevent opening the ordinary inventory.

## Supply Rover and Medical Trailer coupling

Stop both vehicles and align the trailer behind SR-01, facing approximately the same direction. The hitches must be within 1.25 blocks. While remotely controlling SR-01, use **H** or the configured Couple / Uncouple Medical Trailer action.

The alternative crowbar workflow selects the first vehicle, then the second, and uses sneak-right-click to confirm. Follow the displayed steps. Ownership, an occupied hitch, movement or alignment can reject coupling. Unload the patient before packing a trailer.


# Item Reference

This table lists all 70 items registered by Drone Warfare in the current catalog. Additional vehicles delivered through native SBW containers are described in the Vehicle Guide. The Monitor, batteries and ammunition supplied by Superb Warfare retain their own item identities.

Use the vehicle or equipment's actual slot rules. A list of mod items does not mean every item can be installed in every drone.

| Item | What it does |
| --- | --- |
| Drone Interceptor Launcher DIL-01 | Handheld lock-on launcher for drone targets; Loads one Superb Warfare Javelin missile; Uses the SBW aim, fire and reload controls. |
| Water Drone WD-01 | Navigate on the water surface; Aim the onboard camera remotely; Uses native SBW ship propulsion. |
| NDC-01 Naval Drone Carrier | Store compatible drones in 18 bays; Select a bay and launch its drone; Switch between ship and launched drones. |
| Submarine Drone SD-01 | Pilot above or below the waterline; Use sonar to inspect nearby terrain; Remote explosive detonation. |
| Quadruped Drone QD-01 | Four-legged unmanned platform; Remote movement and weapon aiming; Control through the linked monitor. |
| Directional Drone Jammer DJ-01 | Hold Use to emit a directional RF-jamming cone; Walls obstruct the beam; fiber immunity applies; Sneak + Use with an off-hand SBW battery to charge. |
| NT-01 Tunnel Builder | Draw and build anti-drone net tunnels; Use the ground to set points along the route; Open settings to edit, build and manage the tunnel. |
| Interceptor Drone ID-01 | Select hostile drone radar contacts; Confirm an interception mission; Automatic return-reserve logic. |
| Rescue Drone RD-01 | Deploy the rescue harness; Raise or lower the winch cable; Carry a rescued player by air. |
| Drone Detection Siren | Detects nearby drones and sounds a local alarm; Configure detection and trusted pilots; Provides redstone output for connected equipment. |
| Anti-Drone Net | Intercepts drones that collide with the net; Contact jams controls and forces drones down; Place across a likely drone approach route. |
| Anti-Drone Net Carpet | Low-profile trap for low-flying drones; Place on the ground along an approach route; Works through physical contact with the net. |
| Anti-Drone Net Panel | Intercepts drones on physical contact; Contact can sever a drone fiber link; Mount on a suitable floor, wall or ceiling. |
| Extraction Crate | Stores supplies in its chest inventory; Receives supplies from landed drones; Can be attached to and carried by a Delivery Drone. |
| Jammer | Disrupts compatible drones in its configured area; Adjust the operating radius in its menu; Configure a whitelist of trusted pilots. |
| Radar Jammer Tower | Stationary long-range drone jammer; Connect energy to operate the tower; Set the jamming radius through its menu. |
| Fuel Mixer | Produces Gasoline Canisters for drone refueling; Uses coal or charcoal, Blaze Powder and Redstone; Stops when ingredients run out or output is full. |
| Portable FPV Drone Detector | Portable RF detector and drone-video interceptor; Right-click toggles scanning; sneak-use opens video; Enabled scanning continues from any hotbar slot. |
| Laser Tower Wrench | Configures an SBW Laser Defense Tower; Right-click the tower to edit its drone whitelist; Add trusted pilot gamertags to its settings. |
| FPV Goggles | Headset for compatible remote drone control; Equip in the head armor slot; Use together with a linked SBW Monitor. |
| Spotlight Module | Adds a spotlight to a compatible drone; Install in the existing drone inventory; Switch on with the spotlight control; uses energy. |
| Fiber Optic Spool Upgrade | Replaces wireless control with a physical fiber link; Install in a compatible drone before connecting; A broken cable ends the control link. |
| Vehicle Drone Cage VC-01 | Fits a protective cage to supported SBW vehicles; Intact panels reduce shielded drone blast damage; Inspect or repair panels with iron bars. |
| Anti-vehicle mortar | Explosive drone payload intended for vehicle attacks; Load into a compatible drone inventory; Deploy using the existing payload control. |
| Empty Jerrycan | Empty reusable fuel can; Combine with a Gasoline Canister; Crafts a filled Gasoline Jerrycan for refueling. |
| Gasoline Canister | Fuel ingredient produced by the Fuel Mixer; Combine with an Empty Jerrycan; Creates the usable drone-refueling container. |
| Gasoline Jerrycan | Refuels compatible gasoline-powered drones; Use on a supported drone or launch platform; Returns an Empty Jerrycan when consumed. |
| FPV Drone | Scout through a live drone camera; Fit supported payloads and modules; Fly with goggles and a linked monitor. |
| LUCAS Drone | Gasoline-powered fixed-wing flight; Launch from the LP-01 platform; Manual flight or coordinate missions. |
| Delivery Drone | Carry an attached Extraction Crate; Deliver the supplies stored inside; Deploy or recover the cargo crate. |
| Glide Bomb | Control the glide through a monitor; Detonates on impact; Deploy from the LP-03 platform. |
| Geranium-2 | Built-in explosive airframe; Gasoline-powered fixed-wing flight; Deploy from the LP-02 launch platform. |
| Heavy Bomber Drone | Load supported explosive payloads; Release one loaded payload at a time; Pilot remotely through the monitor. |
| Bayraktar TB2 | Fire supported inventory missiles; Refuel the gasoline-powered aircraft; Use linked-monitor flight controls. |
| LUCAS Launch Platform LP-01 | Loads one compatible LUCAS aircraft; Prepare its inventory and supply gasoline; Use its launch controls; keep the departure path clear. |
| Geranium-2 Launch Platform LP-02 | Loads one compatible Geranium-2 aircraft; Prepare its inventory and supply gasoline; Use its launch controls; keep the departure path clear. |
| FL-LP Flamingo Launch Platform | Loads one compatible FP-5 Flamingo aircraft; Prepare its inventory and supply gasoline; Use its launch controls; keep the departure path clear. |
| FP-5 Flamingo FL-01 | Launch from the FL-LP platform; Refuel with gasoline before launch; Manual flight or coordinate missions. |
| Glide Bomb Deployment Platform LP-03 | Suspends one compatible Glide Bomb before release; Access the loaded bomb inventory before deployment; Use platform controls with a clear departure path. |
| Drone Warning Siren DS-02 | Large warning siren with a rotating alarm reflector; Configure its drone-detection settings; Plays its positional alarm when a threat is detected. |
| Mobile Jammer Truck MJ-03 | Move the jammer to a deployment site; Deploy its drone-jamming equipment; Active jamming consumes vehicle energy. |
| HX-LP Launch Platform | Loads one compatible HX-2 aircraft; Prepare its inventory and supply battery energy; Use its launch controls; keep the departure path clear. |
| HX-2 Drone | Assisted takeoff from its platform; Remote fixed-wing flight controls; Explosive attack airframe. |
| No Drone Zone Sign NDZ-01 | Placeable No Drone Zone warning sign; Marks a restricted area for players; Physical sign for your base or checkpoint. |
| MU-01 Tactical Helmet | Tactical helmet with toggleable thermal display; Equip in the head armor slot; Ballistic protection decreases as durability is lost. |
| MU-01 Tactical Vest | Uniform and protective plate carrier; Equip in the chest armor slot; Ballistic protection decreases as durability is lost. |
| MU-01 Combat Trousers | Combat trousers with knee protection; Equip in the legs armor slot; Ballistic protection decreases as durability is lost. |
| MU-01 Combat Boots | Combat boots with reinforced soles; Equip in the feet armor slot; Ballistic protection decreases as durability is lost. |
| Ukrainian Flag UF-01 | Placeable Ukrainian flagpole; Decorative cloth moves with the weather; Use the preview on a firm, level foundation. |
| Drone Video Terminal DVT-01 | Placeable read-only drone camera terminal; Open the lid and select an authorized drone; Owners can explicitly share observation access. |
| Field Bandage | Stops bleeding in the injury system; Hold Use to treat yourself; Use on a nearby player to assist them. |
| Trauma Medkit | Treats severe injuries and restores health; Stops bleeding during treatment; Treat yourself or assist a nearby player. |
| Ground Assault Drone GAD-01 | Remote four-wheel ground movement; Carry supported mine payloads; Deploy mines or remotely detonate. |
| Hand Grenade HG-01 | Hold Use to aim; release to throw and start the fuse; Explodes with fragmentation effects and dense smoke; Also loads into compatible FPV and Heavy Bomber drones. |
| Rubble Shovel RS-01 | Hold Use to clear mod rubble and recover materials; Can clear SK-01 remains; Disarms LM-01 mines before recovery. |
| Rubble Clearing Tool RCT-01 | Previews a bounded area of mod rubble; Use the same point again to start or pause clearing; Sneak + Use cancels the clearing operation. |
| Patriot Missile PM-01 | Guided missile for supported Patriot launchers; Load through the launcher operator controls; Engages hostile airborne drone targets. |
| Protective Shelter PS-01 | Enterable concrete shelter with a steel door; Six bench seats and switchable interior lights; Intact walls provide cover from blasts and projectiles. |
| Patriot Launcher PL-01 | Four-canister air-defense missile launcher; Uses existing PM-01 Patriot missiles; Operate locally or link to a DR-01 radar. |
| Defense Radar DR-01 | Central drone-detection radar; Links with PL-01 and MPL-01 launchers; Automatic Defense is off until enabled. |
| Defense Link Tool | Links compatible defense equipment to DR-01; Use on the radar, then on the launcher; Sneak + Use on a launcher to unlink it. |
| LM-01 Landmine | Place on solid ground; arms after a short delay; Supported by GAD-01 and MR-01 mine carriers; Disarm and recover safely with the RS-01 tool. |
| Anti-Drone Cannon ADC-01 | Automatic defense against hostile small aircraft; Loads SBW Small Caliber Anti Air Shells; Configure targets locally or connect a DR-01 radar. |
| Protective Bunker PB-01 | Enterable concrete bunker with a rear steel door; Four benches and switchable interior lights; Includes a mount for the existing DVT-01 terminal. |
| US-01 Tactical Helmet | Tactical helmet and headset; Equip in the head armor slot; Ballistic protection decreases as durability is lost. |
| US-01 Tactical Vest | Uniform and protective plate carrier; Equip in the chest armor slot; Ballistic protection decreases as durability is lost. |
| US-01 Combat Trousers | Combat trousers with knee protection; Equip in the legs armor slot; Ballistic protection decreases as durability is lost. |
| US-01 Combat Boots | Combat boots with reinforced soles; Equip in the feet armor slot; Ballistic protection decreases as durability is lost. |
| Drone Warfare Fabricator DWF-01 REV02 | Manufactures supported equipment from recipes; Integrated bulk storage supplies production materials; Visible assembly arms and conveyor show production. |
| Soldier Skeleton SK-01 (Decoration) | Placeable soldier-skeleton decoration; Adds battlefield detail to builds and scenes; Separate building item from automatic death remains. |


# Configuration and Troubleshooting

## Connection lost at 100 blocks

The active world/server setting overrides a new JAR's default. Version 1.0.13 and later migrate the obsolete 100-block value to **10,000 blocks** once, write the updated active gameplay file and keep a backup. Other range values are preserved. After migration, an administrator can deliberately select 100 again without it being repeatedly reset.

On Forge, check `<world>/serverconfig/sbwdroneconfig-gameplay.toml`, setting `drone.droneMaxRange`. Use the server configuration interface when available. If editing a file manually, stop the world/server first. On NeoForge, use the active registered gameplay configuration shown by that installation; loader configuration storage can differ. A copied client or legacy config is not necessarily the active server file.

Specific devices can have additional limits. HX-2 still obeys its configured RF range; SD-01 has its own underwater/radio settings. A larger global setting does not disable jamming or ownership checks.

## V does nothing

1. Check **Toggle Drone Thermal Vision** in Controls. The MU-01 helmet terminal is a separate action.
2. Enter a supported drone camera before pressing the drone-thermal key.
3. Close chat and ordinary menus. Confirm the server has not disabled thermal vision.
4. Version 1.0.14 restores a legacy Unbound setting to V once. Custom key choices are retained.
5. If a renderer-unavailable message appears, inspect the game log and graphics-mod compatibility. Changing a key cannot repair an unavailable shader.

## Loaded platform will not launch

Check the selected platform and aircraft match. Verify fuel/energy, goggles, ownership, a valid monitor link and departure space. Close any open drone-inventory editing session. If the aircraft was unloaded or replaced, link the new load. A coordinate mission can prevent manual takeover until its appropriate mission controls are used.

## Carrier refuses a drone or bay

Select the intended deck position or numbered bay. Read its reason text. DC-01 accepts specific aircraft profiles and compatible deck layouts; it does not accept every vehicle. NDC-01 also validates its supported bay loads. An inventory item must be in the location the menu actually searches; having a drone somewhere in unrelated storage is not sufficient.

Use Drone Inventory to prepare the selected stored aircraft, then Launch & Fly. F7 and Return to carrier restore fleet access; repeatedly linking the monitor to unrelated entities is not the normal switching workflow.

## Mouse does not steer

Confirm you are piloting rather than watching a read-only terminal/intercepted feed. Confirm the vehicle supports manual operation: ID-01 interception is autonomous. Check focus, the current camera mode and the configured SBW control scheme. Fixed-wing steering is not quadcopter movement, and turret aim may be independent of the chassis.

## Fabricator is idle or stopped

Select a product and explicitly start Batch or Continuous production. Check required quantities, remaining batch count, output room and current pause state. Creative production requires its permitted creative context. Closing the GUI is not a command to start a new job.

For Refined Storage, confirm the integration and compatible versions are installed. A legacy RS quantity limit can affect what the Grid exposes; inspect the machine's storage GUI before concluding stock is lost.

## Placement is blocked

Use the preview and rotate the structure where needed. Check the full structure footprint, foundation and moving/departure space rather than only the block under the crosshair. Do not remove collision or ownership checks through unrelated config changes just to silence a message.

## Server settings and optional integrations

The pause-menu configuration entry opens the mod's configuration interface. Gameplay settings belong to the server; local display and key choices belong to the client. An operator may be required to edit server values.

Optional integration does not mean a dependency is required for normal startup. Use the specific release's compatibility information for Refined Storage, Xaero and protection mods. For supported Xaero clients, the server option `hideDronePilotsOnXaeroMaps` controls hiding active remote pilots; merely holding a monitor is not an active control session.

## Reporting a bug

Provide Minecraft version, Forge/NeoForge version, Superb Warfare version, Drone Warfare version, relevant optional mods and the exact steps that reproduce the issue. Include the relevant latest.log/crash report and a screenshot or short recording. State whether the problem happens in singleplayer or on a dedicated server, and whether the vehicle uses radio or fiber.

Do not treat a promotional image as proof of what an older release supports. Check its changelog and include the actual JAR filename in the report.
