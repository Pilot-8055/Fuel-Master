# Fuel-Master

**Fuel Master** is an advanced fuel management addon for GeoFS, designed to bring greater realism and control to your virtual flights.
It features real-time fuel monitoring, an advanced flight fuel planner, aircraft-specific fuel calculations, and a redesigned flight-computer interface.
Fuel Master is available in two versions: Bookmarklet and Tampermonkey. Choose whichever installation method suits your setup.


## What Is Fuel Master?

**Fuel Master** brings a more realistic fuel management experience to GeoFS.
From calculating the fuel required for an entire flight to monitoring live fuel consumption, it provides the tools needed to manage your aircraft's fuel throughout a journey.
Whether you're flying a short regional route or a long-haul international flight, Fuel Master helps you plan, monitor, and manage your fuel from a single cockpit panel.


### How to Install

Fuel Master supports two installation methods.

1. Copy the full [Bookmarklet.js](https://github.com/Pilot-8055/Fuel-Master/blob/main/bookmarklet.js) script.
2. Create a new bookmark in your browser.
3. Paste the script into the **URL** field of that bookmark.
4. Open [GeoFS](https://beta.geo-fs.com) in your browser.
5. After your aircraft and scenery are fully loaded, click the bookmark.
6. You'll see a button for **FUEL MASTER** appear inside the bottom toolbar. Click it. Then, you're ready to fly.



#### Method 1: Tampermonkey (Recommended)

The Tampermonkey version makes installation and access easier by managing Fuel Master as a userscript.

1. Install the Tampermonkey browser extension.
2. Open file [userscript.js](https://github.com/Pilot-8055/Fuel-Master/blob/main/userscript.js) Tampermonkey userscript.
3. Copy the Script.
4. Paste it into a new Tampermonkey userscript.
5. Save the Tampermonkey userscript.
6. Open GeoFS.
7. Fuel Master will load automatically.

#### Method 2: Bookmarklet

1. Copy the full [Bookmarklet.js](https://github.com/Pilot-8055/Fuel-Master/blob/main/bookmarklet.js) script.
2. Create a new bookmark in your browser.
3. Paste the script into the **URL** field of that bookmark.
4. Open [GeoFS](https://beta.geo-fs.com) in your browser.
5. After your aircraft and scenery are fully loaded, click the bookmark.
6. You'll see a button for **FUEL MASTER** appear inside the bottom toolbar. Click it. Then, you're ready to fly.

## How to Use It

1. Click the **FUEL MASTER** button to open the main control panel.
2. Head to the **Planner Tab** to enter your flight distance and cruise speed — Fuel Master will calculate how much fuel you need.
3. Use the **Refuel Tab** to top up your tanks while on the ground.
4. Keep an eye on the **HUD Bar**, which gives you a live readout of your fuel level mid-flight.
5. Explore tabs like **Details**, **Instructions**, and **More** for deeper control and features.
6. Want the HUD to stay up? Pin it, and it won’t disappear even if you toggle the main panel.
7. There is an Instructions Page in the Addon itself for further Guide.


## Key Features

- **Live Fuel Consumption:** Fuel burn dynamically responds to throttle, altitude, speed, outside temperature, and QNH. The addon also uses the game's own engine fuel-flow data when available.
- **Real-Time Fuel Tracking:** Fuel consumption is calculated using elapsed time, independently of frame rate.
- **Advanced Fuel Planner:** Calculates fuel requirements across different phases of flight, with a detailed breakdown and tank-capacity warnings.
- **Aircraft-Specific Calculations:** Fuel parameters are adapted to the selected aircraft.
- **Fly Time Estimation:** Displays estimated remaining flight time based on onboard fuel and current fuel consumption.
- **Automatic Engine Cut-Off:** Engines shut down when fuel reaches zero and can restart after refuelling.
- **Ground Refuelling:** Refuelling is permitted only while the aircraft is on the ground.
- **Compact HUD Bar:** Provides quick access to essential fuel information during flight.
- **Customisable Interface:** Features Light and Dark themes, refined panels, and a redesigned flight-computer-style interface.
- **Aircraft Information:** Displays aircraft-specific engine details, fuel capacities, and tank configurations.
