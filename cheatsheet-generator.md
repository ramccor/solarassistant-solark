# Runbook — Generator: starting it, charging the batteries, and when it won't run

**Use this page when** the batteries are getting low and you need the generator to run,
when the generator should have started on its own but didn't, when it is running but the
batteries are not filling, or when you need to plug in a portable generator because the
big one is out of action. It also tells you how to stop the generator safely and what to
check on it through the year. You do not need any electrical training to follow the
procedures. The inverters are the two grey Sol-Ark boxes with touch screens; the
generator is the towable diesel set outside.

> **⚠ STOP — read before touching anything**
>
> - **Never touch the rotary Voltage Selector Switch inside the generator enclosure.** This
>   set (model PA0040D4KSXM) has a multi-voltage selector; it is set to **120/240 V
>   single-phase** for this site and must stay there. Moving it while running stops the
>   engine; moving it when stopped would feed the wrong voltage to the inverters. Only the
>   installer or generator dealer changes it, with the battery isolator switched off.
> - **Carbon monoxide kills.** The generator only ever runs outdoors, exhaust pointing away from doors, windows and air intakes. Never run a portable generator in the garage, shop or under a porch — not even with the door open.
> - **Never put the generator's controller in Manual and walk away.** In Manual it will not stop itself. Put it back in **Auto** before you leave.
> - **Never stop the generator while the inverters are still pulling power from it.** Turn charging off on the inverter screen first, wait for "Gen Signal" to go out, then stop the generator.
> - **Do not open the generator enclosure while it could start.** It can start by itself at any moment on a remote signal. Before working inside, press Stop, and have someone unclip the battery cable marked **NEG** or **−** (the one that goes to the engine block or frame; it is usually black) — clips of the Battery Tender off first, then the battery cable.
> - **Only a 240 V generator works on the portable-generator socket, 12 kW or smaller.** A 120 V camping generator does nothing and may be damaged.
> - Do not change any setting not named on this page. If a screen looks different from the picture, stop and call.

## What you see → what to do

| What you see | Go to |
|---|---|
| Batteries are low (under about 35 %) and the generator has not started | **Procedure 1** — make it run now |
| You want to top up the batteries before a storm or a cloudy spell | **Procedure 1** |
| "Gen Signal" shows on the inverter screen but the generator is silent | **Procedure 2** — the generator itself |
| Generator starts, runs a minute or two, then dies or trips its breaker | **Procedure 3** — it is overloaded |
| Generator is running but the battery % is not going up (or only crawling) | **Procedure 3** |
| Generator is running and batteries show 93–95 % — "why hasn't it stopped / why won't it go to 100 %?" | **That is normal.** It stops itself at about 95 %. To stop it sooner, use Procedure 4. |
| You want to stop the generator | **Procedure 4** — stopping safely |
| The big generator is broken and you have a portable 240 V generator | **Procedure 5** — portable generator |
| It is autumn or the first cold night is coming | **Procedure 6** — cold-weather checks |
| Monday morning the generator ran for 20 minutes on its own | **Normal.** That is its weekly self-test. |
| Generator has stopped and its screen says **"CANOPY EMG STOP"** | **Procedure 2, Step 3** — almost always the **power-panel door** (lower rear door) is not fully shut; otherwise the red stop button on the outside of the housing |
| Generator has stopped and its screen says **"Emergency Stop"** | **Procedure 2, Step 3** — the red emergency-stop button on the control panel |
| Generator has stopped and its screen says **"Bund Switch"** (or "Fuel Tank Bund Level High") | **Procedure 7** — liquid in the base |
| Any other message on the generator screen: **Fuel Level Low**, **DC Battery Low Voltage**, **Charge Alt Failure**, **Water in Fuel**, **ECU Amber**, **ECU Red**, **ECU Data Fail** | **Procedure 8** — fault messages |
| Generator stopped by itself with **no message** on the screen | **Procedure 8**, last two rows |
| The tank ran dry and the generator cranks but will not start after refuelling | **Procedure 9** — prime the fuel system |

## Procedure 1 — Make the generator run and charge the batteries now

Do this on the **master** inverter's touch screen (the left-hand Sol-Ark, or whichever
one is marked MASTER). The MySolArk phone app has the same screens.

![Force-charge steps on the Sol-Ark screen — Battery Setup → Charge tab, Gen Charge + Gen Force](images/cheat-solark-force-charge-steps.png)
*Left: the Charge tab — the two boxes you tick are "Gen Charge" and "Gen Force". Right: the home screen — the words "Gen Signal" appear near the generator symbol once the inverter has called the generator.*

- [ ] **Step 1.** Tap the ⚙ gear icon at the top right of the home screen. You see a menu of big buttons.
- [ ] **Step 2.** Tap **Battery Setup**. Then tap the **Charge** tab across the top. You see a list of boxes with check marks.
- [ ] **Step 3.** Tick **Gen Charge** and tick **Gen Force**. Tap **OK**.
  **If** the screen shows "Grid Charge" ticked as well, leave it ticked — that is normal for the big generator.
- [ ] **Step 4.** Go back to the home screen (tap the back arrow twice). **Within 2 minutes** the words **"Gen Signal"** appear and you hear the generator crank and start.
  **If not within 3 minutes →** go to **Procedure 2**.
- [ ] **Step 5.** Wait **1 to 3 more minutes**. The inverter is checking that the generator's power is steady before it uses it. Then the generator symbol on the screen shows power flowing in, and the battery symbol shows it charging (a negative battery number on SolarAssistant means it is filling).
  **If the generator runs but nothing flows after 5 minutes →** go to **Procedure 3**.
- [ ] **Step 6.** Leave it running. **It stops itself at about 95 %** — it will never show 100 % on generator power, and the last few percent are slow. That is by design.
- [ ] **Step 7. Important:** "Gen Force" keeps the generator running **until you untick it**. When the batteries are where you want them, do **Procedure 4** to stop it properly.

> **⚠ WARNING:** Do not go into the Discharge tab or any other tab to "make it charge more". The only two boxes you need are Gen Charge and Gen Force.

## Procedure 2 — Gen Signal is on but the generator is silent

The inverter has asked; the generator did not answer. The cause is almost always on the
generator, and you can check it yourself.

![DSE 7320 MKII front panel — Stop/Reset, Manual, Test, Auto, Alarm Mute/Lamp Test, Start; Transfer to Mains and Transfer to Generator keys; four status LEDs](images/cheat-gen-dse7320-controller.png)
*The generator's control box (behind the controller door at the rear of the enclosure) is a **DSE 7320 MKII** — this unit's build sheet confirms it, even though the generic Wildcat manual shows a different model. Bottom row of six buttons, left to right: **Stop/Reset** (far left, the O symbol), **Manual** (second, the hand symbol), **Test** (third), **Auto** (fourth, printed AUTO), **Alarm mute / lamp test** (fifth, the bell symbol), **Start** (far right, the | symbol). A small lamp above each mode button lights to show which mode is selected. The two keys on the line above, at the far left and far right, are **Transfer to Mains** and **Transfer to Generator** — never press them. Faults show as text on the screen and on the four small lamps at the right of the screen.*

- [ ] **Step 1.** Go outside to the generator. Open the **controller door** at the **rear** of the enclosure (not the power-panel door below it, where the power cables connect). Look at the control box. Read any message on its little screen and write it down (for example "Start Failure", "Low Oil Pressure", "Emergency Stop").
- [ ] **Step 2.** Check the **Auto** light is on. **If it is not →** press the **Auto** button once. Its light comes on. Within a couple of minutes the generator cranks and starts. **Done — go back to Procedure 1, Step 5.**
- [ ] **Step 3.** Two different things can stop the generator as an emergency stop. The screen tells you which:
  - [ ] **"CANOPY EMG STOP"** (in capitals, as the alarm) → the **power-panel door** is not fully shut. That is the lower door at the rear, directly under the controller door. A safety switch inside it stops the engine whenever the door opens, even a little. **Push that door firmly shut and latch it.** It should not move when you push on it. **Do not open it to look inside**: it is live even with the generator stopped.
    **If the door was already latched →** check the **outside emergency-stop button**: a red button on the **left side wall** of the housing as you face the rear doors, about **8 in from the rear corner** and **about 6 ft above the ground** (the generator sits on a trailer). You can reach it without opening any door, so a passer-by, an animal or a branch can push it in. **If it is pushed in →** twist it and pull it out.
  - [ ] **"Emergency Stop"** → the large round red **EMERGENCY STOP** mushroom button on the control panel (the only big push-button on the panel) has been pushed in. **Twist it and pull it out.**

  Then press **Stop/Reset** once (its lamp lights and the fault message clears), then press **Auto**.
  **If the message comes back, or will not clear with the power-panel door latched and both buttons pulled out →** do not keep resetting it, and do not open the power-panel door. The door switch may be wet, bent or out of line with the door. **Call** (see "Who to call").
- [ ] **Step 4.** If the screen says **"Start Failure"**: the engine tried several times and gave up, and it will **not try again until you reset it**. Before resetting, look for the reason:
  - [ ] Fuel gauge — is there diesel?
  - [ ] Is it below freezing and the fuel might have gelled? (see Procedure 6)
  - [ ] The **Battery Tender** clipped to the generator's starting battery — is its lamp **steady**? Compare the lamp against the printed legend on the tender: the tender only distinguishes states by colour (red vs green), so if you cannot tell them apart, treat **any flashing** as "not yet floated" and **no light at all** as a problem. A fast-flashing lamp or no lamp means the starting battery is probably flat or the clips are off.
- [ ] **Step 5.** Once you have fixed what you can (added fuel, etc.): **press the Stop/Reset button once** (far left of the bottom row, the O symbol). Its lamp lights and the fault message clears — on this controller, going into Stop/Reset is what resets a fault. Then press **Auto**. Within 2 minutes the generator starts.
  **Note:** while the Stop/Reset lamp is lit the generator ignores every start request, including the inverter's. Pressing **Auto** afterwards is not optional.
  **If it cranks but still will not start, or you could not find a reason →** stop here and call (see below). Do not keep resetting it.
- [ ] **Step 6.** If the screen shows a different fault — **Low Oil Pressure**, **High Coolant Temperature**, **Over Speed**, **Under Speed** or anything about the alternator voltage or frequency — **do not reset it**. These mean the engine protected itself. Call for help.

> **⚠ WARNING:** Pressing **Manual** then **Start** will run the generator by hand, but in Manual it will **never stop or start by itself**, and the inverters will not get its power until the generator is put on load with **Transfer to Generator**. Only use Manual if the installer tells you to, and **always press Auto before you leave**. Never press **Test** — it starts the generator and puts it on load immediately. If the screen has gone dark, the controller is in power-save: press any button to wake it, then check which mode lamp is lit.

## Procedure 3 — Generator runs but dies, trips, or the batteries don't fill

This means you are asking the generator for more than it can give: charging current plus
whatever the house is using.

- [ ] **Step 1.** Turn off big loads for now: water heater, electric heat or air conditioning, well pump if you can, clothes dryer, car charger, welder, shop tools.
- [ ] **Step 2.** If the generator has stopped, go to it. If the screen shows a fault, press **Stop/Reset** once (the fault clears), then press **Auto**. **If the fault is "Bund Switch" →** go to Procedure 7 instead. If its main breaker has tripped, switch it fully off and then back on. It is the **big black switch behind the controller door, to the right of the control box**. **Never open the power-panel door** (the lower rear door, where the power cables connect). It is live even with the generator stopped, and you have no reason to go in there.
- [ ] **Step 3.** On the master inverter: ⚙ Settings → **Battery Setup** → **Charge** tab. Find the number next to **Gen** in the **A** (amps) column. Write down what it is now.
- [ ] **Step 4.** Lower that number by about a quarter (for example 100 → 75). Tap **OK**. Both inverters use this number, so the real charge rate is double what you type.
- [ ] **Step 5.** Go back to the home screen. Within 1–3 minutes the generator power starts flowing again.
  **If it trips again →** lower the number once more. **If it trips a third time →** untick Gen Force (Procedure 4) and call for help.
- [ ] **Step 6.** If the generator has been running for hours and the battery % barely moved, something is using the power as fast as it comes in. Look at the **Load** figure on the home screen. If it is high, find what is on and turn it off. If Load is low and the battery still isn't rising, call for help.
- [ ] **Step 7.** When things are back to normal, you can put the **Gen A** number back to what you wrote down in Step 3.

> **⚠ WARNING:** Do not raise the Gen A number above what you wrote down in Step 3 to "charge faster". A higher number can overload the generator and trip its breaker under a sudden load.

## Procedure 4 — Stopping the generator safely

Do it in this order. Stopping the generator while the inverters are still drawing from it
can damage the generator's voltage regulator.

- [ ] **Step 1.** On the master inverter: ⚙ Settings → **Battery Setup** → **Charge** tab.
- [ ] **Step 2.** Untick **Gen Force**. (Leave **Gen Charge** and **Grid Charge** ticked — they are what let it auto-start next time.) Tap **OK**.
- [ ] **Step 3.** Go to the home screen. **Wait until "Gen Signal" disappears.** This can take a couple of minutes.
- [ ] **Step 4.** The generator keeps running a few minutes more by itself to cool down, then stops. You do not need to touch it.
  **If it is still running 10 minutes after Gen Signal went out →** go to the generator; check its controller is in **Auto**, not Manual. If it is in Manual, press **Stop**, wait for it to stop, then press **Auto**.

## Procedure 5 — Using a portable 240 V generator instead

For when the big generator is out of action. The outdoor **50 A round socket** on the
wall feeds the inverters through a **different input** from the big generator, so you
have to change two settings on the inverter and change them back afterwards.

> **⚠ WARNING:** **240 V generators only, 12 kW or smaller.** Run it **outdoors**, well away from the house, exhaust pointing away. Never refuel while it is running or hot.

- [ ] **Step 1.** Put the generator outside. Plug the heavy 240 V cord into the **wall socket first**, then into the generator.
- [ ] **Step 2.** Start the generator. Let it warm up for **2–5 minutes** with nothing happening on the inverter yet.
- [ ] **Step 3.** On the master inverter: ⚙ Settings → **Battery Setup** → **Charge** tab.
- [ ] **Step 4.** **Untick Grid Charge.** **Tick Gen Charge.** (The big generator uses the "Grid" setting; the portable uses "Gen".)
- [ ] **Step 5.** Set the **Gen A** number to about **half of what the portable generator can give, split between the two inverters**. Use this table, and write down the old number first:

  | Portable generator size | Type this in Gen A |
  |---|---|
  | 5 kW | 25 |
  | 7–8 kW | 35 |
  | 10 kW | 50 |
  | 12 kW | 60 |

  (Each inverter charges at this many amps, so the real total is double. 20 A on one inverter is about 1 kW.)

- [ ] **Step 6.** Tick **Gen Force**. Tap **OK**. Go to the home screen. "Gen Signal" appears within 2 minutes; power flows after 1–3 minutes more.
- [ ] **Step 7.** Keep house loads to a minimum while it charges. **If the portable generator bogs down or trips →** lower Gen A further.
- [ ] **Step 8. When finished:** untick **Gen Force** and **Gen Charge** → **OK** → wait for "Gen Signal" to go out → stop the portable generator → unplug at the generator, then at the wall.
- [ ] **Step 9. Put it back:** ⚙ Settings → **Battery Setup** → **Charge** tab → **tick Grid Charge** again and type the old Gen A number back in → **OK**. If you skip this, the big generator will not auto-start next time.

## Procedure 6 — Cold-weather and regular checks (you can do these)

The generator is the one part of the system that needs looking after. Do these checks
and it will start when you need it.

**You will need (walk-around and cold-weather checks):** flashlight; clean rags; a small
container (about 1 quart) for the water-separator drain; anti-gel additive for diesel
(any major brand, dose per the bottle); nitrile gloves; the generator's fuel log.

**Every time you are near it (and always before winter):**

- [ ] **The 120 V cord plugged into the generator** (the ordinary household plug on the power-panel door) is **plugged in and live**. It runs the engine heater that keeps the oil warm below freezing, and the built-in battery charger. Without it the generator may not start on a cold morning.
- [ ] **Battery Tender lamp** on the starting battery is **steady** (= battery full and maintained; the legend printed on the tender calls this the float state, shown in green). **Flashing** = still charging — wait and check again later; the tender only tells the states apart by colour (red = charging, green = nearly full), so if you cannot see the difference treat any flashing as "not yet floated". **No light at all = problem** — check the clips and the plug.
- [ ] Fuel level. Enough for a few days of running (it burns about 2–3.6 gallons an hour).
- [ ] Controller in **Auto**, no fault message, **both** emergency-stop buttons pulled out: the one on the control panel, and the one outside on the **left side wall** of the housing as you face the rear doors, about **8 in from the rear corner** and **about 6 ft above the ground** (the generator sits on a trailer).
- [ ] **Every enclosure door shut and latched, the controller door most of all.** Push on each door: it should not move. A door left open lets rain into the base, and that stops the generator with a **"Bund Switch"** fault (Procedure 7). The **power-panel door** (lower rear) matters too: if it springs open even slightly, its safety switch stops the generator with **"CANOPY EMG STOP"** (Procedure 2, Step 3). **If a door will not stay latched →** wedge it shut for now and get the latch fixed.

**Before each fill from October to March (or any fill that might still be in the tank by October):**

> **⚠ WARNING:** Diesel gels in freezing weather and the generator will not start. **Add anti-gel treatment to every fill** heading into winter. Damage from gelled fuel is **not covered by warranty**.

- [ ] Add the anti-gel at the dose on the bottle.
- [ ] Open the drain on the fuel/water separator bowl (under the fuel filter) until clean fuel runs, then close it. Do this more often in winter.

**Each time you walk round it (any day it is going to run):**

- [ ] Look under and around it for fuel, oil or coolant drips.
- [ ] Oil dipstick between the marks; coolant between the marks in the overflow bottle.
- [ ] Air filter's restriction indicator (the small clear window on the air-cleaner housing) has not popped to show its **warning band** (press the button on top to reset it after a filter change).
- [ ] Hoses and belts look intact.

**Once a year, and every second year:** it needs a proper service (oil, filters, belt).
Book the installer or a diesel mechanic — see the Technician appendix (section B) and the
[maintenance calendar](cheatsheet-maintenance-calendar.md). If you are doing it
yourself, the parts and fluids list is in the Technician appendix (section B); buy them before
you start so the generator is never left half-serviced.

## Procedure 7 — "Bund Switch": the generator stopped because there is liquid in its base

The **bund** is the sealed tray built into the generator's base, there to catch anything
that leaks. The generator has two float switches (a float that lifts when liquid collects
under it): one in the space around the diesel tank and one in the base under the
engine. When either one lifts, the generator shuts down and shows **"Bund Switch"**.
It cannot tell a leak from rainwater. The usual cause is **rain getting in through a door
left open**, most often the controller door, after a storm.

The generator stays stopped and **will not restart, even when the inverter asks**, until
you clear the liquid and reset it. Meanwhile the batteries are running down, so check them
first.

**You will need:** flashlight; old towels or a sponge and a bucket (a small hand pump or
wet-dry vacuum is quicker); a clean white rag; nitrile gloves; a bag for oily rags.

- [ ] **Step 1. Batteries first.** Look at the battery % on SolarAssistant or the master inverter. **If under about 20 % →** turn off big loads now (water heater, heat, air conditioning, well pump if you can, dryer, shop tools). **If the battery packs have shut themselves off →** they must be charged **within 12 hours** or the battery warranty is void: call the installer now and keep working through this page.
- [ ] **Step 2.** At the generator, read the screen and write the message down. Leave the controller alone for now. **If the message is not "Bund Switch" or "Fuel Tank Bund Level High" →** use Procedure 2 instead.

> **⚠ WARNING:** Do not reset or start the generator while anything inside the controller box is wet. Water on the controller or its wiring can short it out.

- [ ] **Step 3.** Open the controller door. With the flashlight, look at the control box, its wiring and the terminal strips around it. **You should see** dry surfaces. **If anything is wet →** leave the door open to air it out on a dry day. Do not run the generator until everything is dry, then carry on from Step 4. Leave the 120 V cord plugged in.

> **⚠ WARNING:** Before you reach into the enclosure, make sure the generator cannot start. Press **Stop/Reset** once (its lamp lights), and have someone unclip the battery cable marked **NEG** or **−** as described at the top of this page. Engine parts may still be hot if it stopped recently.

- [ ] **Step 4.** Open the side doors and look into the base under the engine. **You should see** standing liquid. Dip the white rag in it.
  - **Clear water, no smell, no rainbow sheen on the surface** → it is rain. Go to Step 5.
  - **Smells of diesel, has an oily rainbow sheen, or is green, orange or pink (coolant) or brown/black (oil)** → it is a leak, not rain. **Stop here and call.** Do not reset the generator. Soak up what you can with rags into the bag, but do not run it.
- [ ] **Step 5.** Soak, sponge or pump out the water until the base is dry. Also check around the diesel tank and make sure the **fuel filler cap** is closed and locked.
- [ ] **Step 6.** Find out how the water got in. **You should see** a door that was open or not latched, usually the controller door. Shut and latch every door. Note in the fuel log which door it was.
- [ ] **Step 7.** Reconnect the battery cable (then the Battery Tender clips). **Press Stop/Reset once.** **You should see** the "Bund Switch" message clear.
  **If it will not clear →** the float is still lifted. Look again for water you missed, especially in corners. **If the base is dry and it still will not clear →** the switch is stuck or its wiring is wet. Call for help.
- [ ] **Step 8.** Press **Auto**. Its lamp lights. **Do not skip this:** in Stop/Reset the generator ignores the inverter.
- [ ] **Step 9.** Run the generator to prove it: do **Procedure 1**. Let it run **at least 15 minutes**. **If "Bund Switch" comes back →** stop it (Procedure 4) and call. Liquid is still getting in, or the switch is faulty.
- [ ] **Step 10.** Before you leave, check once more that **every door is shut and latched**. Lock them if you have the key.

## Procedure 8 — Other messages on the generator screen

Read the message on the generator's control box (behind the controller door at the rear)
and find it in the table. **"Safe to reset?"** tells you whether you may press **Stop/Reset**
once and then **Auto** after doing what the table says. **No** means leave it as it is and call.

| Message on screen | What it means | What you do | Safe to reset? |
|---|---|---|---|
| **Fuel Level Low** | The diesel tank is nearly empty. Next comes "Start Failure", and an empty tank lets air into the fuel lines. | Refuel now (off-road farm diesel; add anti-gel from October to March). **If it ran dry →** also do **Procedure 9** before it will start. | **Yes**, after refuelling |
| **DC Battery Low Voltage** | The generator's own 12 V starting battery is low. Soon it will not crank. | Check the **120 V cord** on the power-panel door is plugged in and the outlet is live. Check the **Battery Tender** clips are on and its lamp is lit (Procedure 6). Leave it on charge a few hours. | **Yes**, once the charger is back on. **If it comes back within a day →** call: the battery is probably worn out. |
| **Charge Alt Failure** | The engine's own small alternator (which charges its starting battery while running) has stopped charging. Usually the **V-belt** (the rubber drive belt at the front of the engine) is loose or broken. The same belt can drive the cooling, so the engine may soon overheat. | Stop the generator (**Procedure 4**). When it is cool and you have unclipped the battery **NEG** cable (top of this page), open the **left front door** and look at the belt. **If it is loose, cracked or missing →** call. Do not run it. | **No.** Call. |
| **Water in Fuel** (or the fuel-filter warning lamp) | Water has collected in the bowl under the fuel filter. Left there, it reaches the engine and stops it. | Drain the **fuel/water separator** bowl as in Procedure 6 (right front door) until clean diesel runs, then close the drain. Catch it in your container. | **Yes**, after draining. **If it comes back within a week →** water is in the tank. Call the fuel supplier and the dealer. |
| **ECU Amber** | The engine's own computer has found a problem that is not yet dangerous. | Write down the message and any code number shown on the screen. The generator may keep running. Call the dealer within a day or two. | **Yes**, once, if it stopped. If it comes back, leave it and call. |
| **ECU Red** | The engine's computer has found a serious problem and has stopped, or will stop, the engine. | Write down the message and any code number. | **No.** Call. |
| **ECU Data Fail** | The control box has lost contact with the engine's computer. Often a loose plug or wet wiring, especially after rain. | Check the controller door was shut. If anything inside is wet, let it dry first (as in Procedure 7, Step 3). | **Yes**, once, when dry. If it comes back, call. |
| **No message.** Engine stopped while someone had the **power-panel door** (lower rear door) open | Normal. A safety switch inside that door stops the engine whenever the door is opened while running. | Shut the power-panel door. Do not go into that panel. | Press **Auto**. Start it again from the inverter (Procedure 1). |
| **No message.** Engine stopped after someone touched the **Voltage Selector Switch** (right rear door) | The switch stops the engine if it is moved while running, and the wrong position feeds the wrong voltage to the inverters. | **Do not try to put it back yourself** and do not restart. | **No.** Call the installer. |

## Procedure 9 — Refuelled after it ran dry: prime the fuel system

When the tank runs empty, air gets into the fuel lines. The engine cranks but will not fire
until you push the air out. This is called **priming**. Takes about 10 minutes.

**You will need:** an open container or tray to catch fuel; clean rags; nitrile gloves; a
screwdriver or spanner to fit the bleed screw on the fuel filter; a flashlight.

> **⚠ WARNING:** Diesel is a fire risk. No smoking, no flames, no sparks near the generator while you prime it. Wipe up every spill.

- [ ] **Step 1.** Fill the tank with diesel. Check the controller is in **Stop/Reset** (its lamp lit), so it cannot start on its own while you work.
- [ ] **Step 2.** Open the **right front door**. Find the **fuel filter** (a canister with a small hand pump built into it). Put the container under it.
- [ ] **Step 3.** **Loosen** the small **bleed screw** on the side of the fuel filter, a turn or two. Do not take it all the way out.
- [ ] **Step 4.** Turn on the **control-panel DC supply switch** (behind the controller door) if it is off. The electric fuel feed pump runs, and you hear it hum. **If there is no electric pump, or you cannot hear it →** push the **hand pump** on the filter up and down, again and again.
- [ ] **Step 5.** Watch the bleed screw. **You should see** foamy diesel with air bubbles come out first, then a steady stream of clear diesel with **no bubbles**.
- [ ] **Step 6.** As soon as the stream has no bubbles, **tighten the bleed screw** and wipe the filter dry.
- [ ] **Step 7.** Press **Auto**. Start it from the inverter (Procedure 1). It should fire and run easily. **If it cranks but still will not start after two tries →** stop and call. Do not keep cranking: that flattens the starting battery.
- [ ] **Step 8.** While it runs, look at the filter and its lines for drips. Wipe up any spilled fuel. Put the oily rags in a sealed bag.

## Stop and call for help when…

- The generator shows **Low Oil Pressure**, **High Coolant Temperature**, **Over/Under Speed** or any alternator voltage/frequency fault.
- "Start Failure" comes back after you have reset it once and fixed the obvious things.
- **"CANOPY EMG STOP"** will not clear, or keeps coming back, with the power-panel door shut and latched and the outside stop button pulled out; or **"Emergency Stop"** will not clear with the panel button pulled out (Procedure 2, Step 3).
- You smell fuel, see smoke from anywhere but the exhaust, or see a leak.
- **Charge Alt Failure**, **ECU Red**, or an **ECU Amber** or **ECU Data Fail** that comes back after one reset (Procedure 8).
- Someone moved the **Voltage Selector Switch**.
- The generator will not start after priming (Procedure 9).
- **"Bund Switch"** and the liquid in the base is diesel, oil or coolant, or the fault will not clear with the base dry, or it comes back after a reset (Procedure 7).
- The generator trips its breaker three times even after lowering Gen A.
- The batteries are below **15 %** and you cannot get the generator to run — the inverters will shut the house down at about 15 %. Turn everything off that you can and call now, not later.
- Any inverter has its indicator labelled **Alarm** lit and the screen shows a code you do not understand.

## Who to call

| Who | For | Contact |
|---|---|---|
| **Installer — Mainstream Green Solutions**, Lexington TN | First call for anything on this page | **(731) 697-1665** · www.mainstreamgreensolutions.com |
| **Sol-Ark Technical Support** | Inverter screens, codes, settings | 7 days a week (not 24 h) — support@sol-ark.com |
| **Pytes** | Battery packs | ess_support@pytesgroup.com |
| **Generator** — Wildcat / Patriot dealer | Engine, controller, service | Number on the generator's nameplate |

---

## Technical detail

The tables, specifications, manual quotations and technician-only procedures that back
this page are in the **Technician appendix, section B** (`cheatsheet-99-technician-appendix`).
You do not need it to follow the steps above.
