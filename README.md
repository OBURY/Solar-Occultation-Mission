# Solar Occultation Mission Analysis Visualizer

## Title and Author

**Project:** Solar Occultation Mission Analysis Visualizer  
**Author:** Ossyris Bury  
**Course:** AOE 5984 — Computer-Aided Space Mission Analysis, Virginia Tech  
**Course Framework / Starter-Code Contributor:** Tejas Vinod  
**Platform:** CesiumJS 1.133  

## Project Summary

Solar occultation measurements depend on a very specific geometry between a spacecraft, Earth, Earth's atmosphere, and the Sun. A spacecraft must pass into a position where its line of sight to the Sun approaches Earth's limb, allowing sunlight to pass through the atmosphere before reaching the instrument. Mission planners therefore need to understand not only where the spacecraft is in orbit, but also when useful occultation geometry occurs, how low the line of sight reaches into the atmosphere, whether the Sun is partially or completely blocked, and whether the spacecraft has a usable ground-station link. This application combines those questions in one interactive CesiumJS environment. It propagates a user-configurable spacecraft orbit, evaluates solar occultation geometry, calculates tangent altitude and solar visibility, tracks occultation events, and evaluates ground-station access, slant range, elevation angle, and an estimated maximum communication bitrate.

NASA's SAGE III instrument on the International Space Station demonstrates the real mission relevance of this type of geometry. SAGE III uses solar and lunar occultation by observing light that passes through Earth's atmosphere during rise and set events to measure gases and aerosols. This project does not model SAGE III directly; it uses the same general occultation geometry as a mission-analysis demonstration.

## Demonstration

![Solar Occultation Mission Analysis Demo](assets/SolarOccultationDemo.gif)

The animation demonstrates the time-dependent spacecraft orbit, changing solar-occultation geometry, mission-status updates, and the available camera perspectives.

## Project Narrative

### Overview

The application models a spacecraft in a circular Earth orbit and continuously evaluates the line of sight from the spacecraft to the Sun. The point along that forward line of sight that comes closest to Earth's center is treated as the tangent point. Its altitude above the Earth reference radius is the tangent altitude.

The application classifies the geometry into three states:

- **CLEAR** — the tangent altitude is above the user-selected occultation analysis region.
- **ATMOSPHERIC OCCULTATION** — the tangent altitude is between 0 km and the user-selected upper analysis altitude.
- **EARTH BLOCKED** — the spacecraft-to-Sun line of sight intersects the solid Earth.

The default occultation-region upper altitude is **200 km**. This value is a selectable analysis boundary and is not intended to represent a physical edge of Earth's atmosphere.

The application also evaluates communications with a single user-configurable ground station. The spacecraft has access when its elevation angle is at least **10 degrees** above the station's local horizon. When access exists, a green link arrow appears between the station and spacecraft and the application calculates slant range and an estimated maximum bitrate.

### Project Goal

The goal of this project is to provide a compact mission-analysis tool that connects **science observation geometry** with **spacecraft operations**.

A standard orbit display can show where a spacecraft is located, but spacecraft position alone does not indicate whether a solar occultation measurement is possible. Mission planners also need to know whether the line of sight reaches the desired atmospheric altitude, whether Earth blocks the Sun, and how long the useful geometry lasts. In addition, a science opportunity may occur at a time when the spacecraft does not have a ground-station connection.

This application addresses that gap by placing the observation geometry and communication geometry in the same time-dependent CesiumJS scene. The user can change important early-design parameters — spacecraft altitude, orbital inclination, occultation-region altitude, and ground-station coordinates — and immediately evaluate how those changes affect the mission geometry.

### Development

The project began as a solar-occultation geometry visualizer for the AOE 5984 CesiumJS midterm and was expanded for the Cesium Certified Developer project submission.

The final application incorporates concepts developed throughout the course:

- **Assignment 4 concepts:** Keplerian spacecraft propagation, Sun-position geometry, ECI-to-ECEF transformations, and Sun-aligned camera framing.
- **Assignment 5 concept:** apparent solar-disk visibility during Earth occultation.
- **Assignment 8 concepts:** ground-station elevation, slant range, access logic, and communication link-budget calculations.

The application uses a fixed default simulation epoch so the standard scenario can be reproduced. User-selected mission parameters are passed through URL query parameters when **Apply Mission Inputs** is selected, which cleanly rebuilds the scenario without stacking duplicate Cesium entities or callbacks.

The following mission inputs are user adjustable:

| Input | Default | Allowed Range |
|---|---:|---:|
| Orbital inclination | 51.6 deg | 0–180 deg |
| Spacecraft altitude | 500 km | 100–2000 km |
| Occultation-region upper altitude | 200 km | 1–1000 km |
| Ground-station latitude | Auto-generated | -90 to +90 deg |
| Ground-station longitude | Auto-generated | -180 to +180 deg |

On the default run, the ground station is automatically placed beneath a point one-quarter of an orbit after the start epoch so that the demonstration includes a useful communication pass. The user can overwrite those coordinates and rerun the scenario.

The application reports:

- occultation status,
- percentage of the Sun visible,
- tangent altitude,
- spacecraft altitude,
- orbital period,
- occultation entry and exit times,
- minimum tangent altitude during the atmospheric portion of the event,
- occultation duration,
- ground-station access,
- spacecraft elevation from the station,
- slant range, and
- estimated maximum bitrate.

#### CesiumJS Certification Features

The project demonstrates several advanced CesiumJS capabilities requested for the Certified Developer project.

**Time-Dynamic Data and Animation**  
Spacecraft position, orbit geometry, tangent point, Sun line of sight, solar visibility, occultation status, ground-station geometry, and communications values all update with the Cesium simulation clock.

**Geospatial Analysis**  
The application evaluates Earth-centered spacecraft geometry, tangent altitude, apparent solar-disk overlap, ground-station local-horizon elevation, and spacecraft-to-station slant range.

**Advanced Camera Control**  
Three mission-specific camera perspectives are implemented:

1. **Earth / Occultation View** — continuously maintains a face-on view perpendicular to the orbital plane using the same approach developed for the midterm.
2. **Spacecraft View** — places the camera near the spacecraft and points it toward the Sun.
3. **Sun-Aligned View** — uses a time-dependent Sun-relative reference frame so the perspective shifts with the Sun geometry.

**Interactive User Interface**  
Mission inputs can be modified directly from the application, and live numerical outputs are displayed alongside the 3D visualization.

**Modern JavaScript and Error Handling**  
The application uses callback properties, asynchronous Cesium setup, URL parameter handling, dynamic entities, event listeners, validation, error reporting, and fallback handling for Earth-orientation transformations.

### Result

The completed application successfully connects solar-occultation science geometry with communication-access analysis in one CesiumJS scene.

The default reproducible scenario uses:

| Parameter | Default Scenario |
|---|---:|
| Simulation epoch | 2026-12-08 20:00:00 UTC |
| Orbit type | Circular |
| Spacecraft altitude | 500 km |
| Inclination | 51.6 deg |
| RAAN | 0 deg |
| Argument of periapsis | 0 deg |
| Initial mean anomaly | 0 deg |
| Occultation-region upper altitude | 200 km |
| Ground-station elevation mask | 10 deg |
| Transmit power | 50 W |
| Transmit gain | 10 dB |
| Receive gain | 15 dB |
| Frequency | 2.4 GHz |
| Bandwidth | 1 MHz |
| Noise spectral density | 1.0e-20 J |

Representative results for this default case are:

| Result | Approximate Value |
|---|---:|
| Orbital period | 94.62 min |
| Atmospheric-region crossing duration | 90.3 s per limb crossing |
| Sun visibility | 100% in clear geometry to 0% when Earth-blocked |
| Maximum ground-station elevation | approximately 90 deg |
| Minimum station-to-spacecraft slant range | approximately 513 km |
| Maximum estimated bitrate near closest approach | approximately 8.9 Mbps |
| Ground-station access duration above 10 deg | approximately 7.8 min |

The occultation-event entry/exit values shown in the user interface are sampled using the running Cesium clock, so displayed transition times can differ slightly with animation tick resolution. The overall geometry and event durations remain consistent for the fixed default scenario.

The application also demonstrates useful design sensitivity. Increasing spacecraft altitude changes the orbital period and viewing geometry, changing inclination changes the orbital plane and possible ground-station passes, modifying the occultation-region altitude changes the interval classified as atmospheric occultation, and moving the ground station changes access duration, elevation, range, and bitrate.

### Next Steps

The current application is intended for preliminary mission analysis rather than high-fidelity flight prediction. Several extensions would improve its realism:

- Replace the simple circular Keplerian orbit with TLE/SGP4 or higher-fidelity numerical propagation.
- Replace the spherical tangent-altitude approximation with full ellipsoidal ray-intersection geometry.
- Add wavelength-dependent atmospheric transmission so tangent altitude can be related directly to expected occultation measurements.
- Add realistic instrument field of view, pointing constraints, slew limits, and acquisition requirements.
- Expand the communications model to include multiple ground stations, antenna patterns, link margins, modulation/coding, atmospheric losses, onboard storage, and scheduled downlinks.
- Add mission-event export so occultation and communication windows can be saved for later analysis.
- Add more detailed Cesium ion content, terrain, or 3D Tiles when surface context is important.
- Incorporate feedback received from the Cesium Certified Developer Program during Final Part 2.

## Architecture

### Mission Geometry

```mermaid
flowchart LR
    SUN["Sun"] -->|Spacecraft-to-Sun line of sight| TP["Tangent Point"]
    SC["Spacecraft"] -->|Observes Sun| TP
    TP --> ATM["Selected Atmospheric Region"]
    ATM --> EARTH["Earth"]
    SC -->|Communication link when elevation >= 10 deg| GS["Ground Station"]
```

The occultation analysis finds the point along the **forward spacecraft-to-Sun line of sight** that comes closest to Earth's center. The altitude of this point determines the current observation state. The communications geometry is evaluated separately using the spacecraft's Earth-fixed position and the ground station's local surface normal.

### Software / Data Flow

```mermaid
flowchart TD
    UI["Mission Inputs"] --> ORBIT["Keplerian Orbit Propagation"]
    CLOCK["Cesium Simulation Clock"] --> ORBIT
    CLOCK --> SUNPOS["Sun Position"]

    ORBIT --> SAT["Spacecraft Position"]
    SUNPOS --> OCC["Occultation Geometry"]
    SAT --> OCC

    OCC --> TANGENT["Tangent Point / Altitude"]
    OCC --> VIS["Sun Visible Fraction"]
    TANGENT --> STATE["CLEAR / ATMOSPHERIC / BLOCKED"]

    SAT --> COMMS["Ground-Station Geometry"]
    GSINPUT["Ground Station Lat/Lon"] --> COMMS
    COMMS --> ELEV["Elevation + Slant Range"]
    ELEV --> ACCESS["10 deg Access Test"]
    ACCESS --> LINK["Link Budget / Max Bitrate"]

    STATE --> DISPLAY["Mission Status Display"]
    VIS --> DISPLAY
    LINK --> DISPLAY

    SAT --> CAMERA["Camera Controller"]
    SUNPOS --> CAMERA
    CAMERA --> VIEW1["Earth / Occultation"]
    CAMERA --> VIEW2["Spacecraft"]
    CAMERA --> VIEW3["Sun-Aligned"]
```

### Main Code Components

**Cesium Setup**  
Initializes the Cesium Viewer using Cesium World Imagery and configures the globe, animation clock, timeline, and navigation.

**Mission Input Handling**  
Reads inclination, spacecraft altitude, occultation-region altitude, and ground-station coordinates. Valid input is encoded into URL parameters and the scenario is rebuilt.

**Orbit Propagation**  
Uses a circular Keplerian model to calculate spacecraft ECI positions across one orbital period.

**Sun Geometry**  
Calculates a geocentric ECI Sun vector and transforms it into the Earth-fixed frame for visualization and occultation analysis.

**Occultation Geometry**  
Calculates the forward line-of-sight tangent point, tangent altitude, solar visibility, and observation status.

**Ground-Station Analysis**  
Calculates elevation angle, slant range, access above a 10-degree elevation mask, and estimated maximum bitrate.

**Dynamic Cesium Entities**  
Uses `CallbackProperty` objects to update the orbit, Sun vector, tangent point, ground link, colors, labels, and mission-state values.

**Camera Controller**  
Maintains three analysis perspectives: orbit-plane, spacecraft-to-Sun, and Sun-aligned views.

**Error Handling**  
Validates mission inputs, handles transform fallbacks, guards invalid geometry, reports render/runtime errors, and prevents repeated error messages from flooding the interface.

## Supporting Documents

### Project Files

The final submission should include:

- `index.html` — the completed CesiumJS application and GitHub Pages entry file.
- `README.md` — this project documentation.
- `assets/SolarOccultationDemo.gif` — animated project demonstration.
- `assets/Occultation View.png` — Earth / occultation camera view.
- `assets/Spacecraft View.png` — spacecraft camera view.
- `assets/Sun Tangent.png` — Sun/tangent geometry view.

### Running the Application Locally

A local HTTP server is required.

From the project folder in VS Code PowerShell:

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

Press `Ctrl + C` in the terminal to stop the server.

A valid Cesium ion access token must be entered in `index.html` before running the application.

### Controls

1. Enter the desired mission inputs.
2. Select **Apply Mission Inputs** to rebuild the scenario.
3. Use Cesium's animation controls to pause, play, or scrub through the orbit.
4. Monitor the **Observation** section for occultation state, tangent altitude, solar visibility, and event timing.
5. Monitor the **Communications** section for ground-station access, elevation, range, and bitrate.
6. Switch between **Earth / Occultation View**, **Spacecraft View**, and **Sun-Aligned View** to inspect the geometry from different perspectives.

### Public Demonstration

For the certification submission, the project should be published in a public GitHub repository and hosted with GitHub Pages.

**Repository:** https://github.com/OBURY/Solar-Occultation-Mission  
**Live Demo:** https://obury.github.io/Solar-Occultation-Mission/

### Credits and Attribution

**Ossyris Bury** — project author; solar-occultation mission-analysis integration, mission-input interface, analysis integration, results display, project refinement, and final application organization.

**Tejas Vinod** — AOE 5984 course framework / starter-code contributor. Portions of the project adapt concepts introduced through class assignments, including spacecraft propagation and Sun geometry, apparent solar visibility, camera framing, and ground-station communication analysis.

**Spacecraft Model** — `satellite.glb` from the public `Jerome-V13/Spacecraft_Dynamics_Capstone_Project_Simulation` GitHub repository.

**Ground-Station Model** — satellite-dish model from Kenney's Space Kit. Kenney Space Kit assets are released under Creative Commons CC0.

**Earth Imagery** — Cesium World Imagery through Cesium ion.

### References

1. NASA, **SAGE III on the International Space Station**  
   https://science.nasa.gov/mission/sage/sage-iii-iss/

2. NASA Langley Research Center, **About SAGE III on ISS**  
   https://sage.nasa.gov/missions/about-sage-iii-on-iss/

3. Cesium, **Control the Camera — CesiumJS**  
   https://cesium.com/learn/cesiumjs-learn/cesiumjs-camera/

4. Cesium, **CesiumJS Reference Documentation**  
   https://cesium.com/learn/cesiumjs/ref-doc/

5. Cesium, **Becoming a Cesium Certified Developer**  
   https://cesium.com/blog/2024/08/01/becoming-a-cesium-certified-developer/

6. Jerome-V13, **Spacecraft Dynamics Capstone Project Simulation**  
   https://github.com/Jerome-V13/Spacecraft_Dynamics_Capstone_Project_Simulation

7. Kenney, **Space Kit**  
   https://kenney.nl/assets/space-kit
