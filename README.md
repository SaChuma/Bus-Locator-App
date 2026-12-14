<p align="center">
  <img src="Bus%20app%20Images/buslocaator.jpg" alt="Bus Locator screenshot" width="400">
</p>

# 🚌 Bus Locator App

> An Android app built in Java that helps commuters track buses in real time and reduce uncertainty at bus stops.

## System Diagram

```mermaid
flowchart TD
    A[Bus GPS device /<br/>Driver app] --> B[Backend API /<br/>Firebase]
    B --> C[Android Bus Locator App]
    C --> D[Passenger map view<br/>live position and ETA]
```

*Conceptual architecture. Live tracking and the backend are planned, see [Key Findings](#key-findings).*

The Bus Locator App was created to solve unpredictable waiting times and the lack of real-time public transport information, which often lead to frustration and poor trip planning.

---

## 📑 Table of Contents

| Section | What you'll find |
|---|---|
| [The Problem](#-the-problem) | Why commuters need real-time bus information |
| [What I Built](#-what-i-built) | The app, its features and how it works |
| [Tools & Skills Used](#-tools--skills-used) | Tech stack and skills demonstrated |
| [The Dataset](#-the-dataset) | The data the app works with |
| [Data Quality Issues](#-data-quality-issues) | Data challenges the design must handle |
| [Project Structure](#-project-structure) | Repository layout and how to run it |
| [Data Model](#-data-model) | Conceptual data exchanged between bus, backend and app |
| [Dashboard](#-dashboard) | App screenshots and interface |
| [Key Findings](#-key-findings) | Current status and roadmap |
| [What I Learned](#-what-i-learned) | Takeaways |
| [References](#-references) | Sources and resources |
| [About Me](#-about-me) | Who I am and how to reach me |

---

## ❓ The Problem

Many passengers rely on buses without knowing:

- Where the bus currently is
- When it will arrive
- Whether it is delayed or on route

This results in:

- Long idle waiting times
- Missed appointments
- Low trust in public transport systems

## 🛠️ What I Built

The **Bus Locator App** is an Android mobile application written in **Java**, with a map-based interface designed to show buses, nearby stops and estimated arrival times.

**Core features**
- 📍 Real-time bus location tracking
- 🗺️ Map-based interface
- ⏱️ Estimated Time of Arrival (ETA)
- 🚏 View nearby bus stops
- 📱 Simple and intuitive UI

**How it works**
1. Bus location is captured via GPS.
2. Data is sent to a backend service or Firebase.
3. The Android app fetches updates in real time.
4. Users see live positions and ETAs on the map.

This is the same principle used by Google Maps, Uber / Bolt and public transport tracking systems.

## 🧰 Tools & Skills Used

**Tools**
- Android SDK
- Java
- Gradle
- Android Studio
- Git & GitHub

**Planned integrations**
- Google Maps API / OpenStreetMap for routes and live positions
- Android Location Services (GPS) for location capture
- Firebase / REST API backend to sync live bus data
- JSON for bus location and ETA data

**Skills**
- Mobile app development (Android + Java)
- Real-time systems thinking
- Use of location services
- UI/UX for practical problems
- Understanding of client-server architecture

## 🗂️ The Dataset

This app doesn't use a static dataset. It is designed around live data streams:

| Data | Source | Used for |
|---|---|---|
| Bus location | GPS device or driver app | Live position on the map |
| Bus stops | Backend / map provider | Nearby stops view |
| Estimated arrival time | Calculated by the backend | ETA display |

## 🧹 Data Quality Issues

Real-time location data is unreliable by nature, so these are the cases the app is designed to handle and test:

| Issue | Scenario | Planned handling |
|---|---|---|
| No signal | Bus or phone loses connectivity | Show the last known position and a clear status message |
| Delayed buses | Bus runs behind schedule | Update the ETA and flag the delay |
| Empty routes | No active buses on a route | Show a friendly "no buses running" state |
| Inaccurate GPS | Jumpy or stale location points | Mock and test with simulated data |

**Testing ideas**
- Simulate GPS movement using the Android Emulator
- Mock API responses for ETA testing
- Test edge cases: no signal, delayed buses, empty routes

## 📁 Project Structure

```
Bus-Locator-App/
│
├── app/
│   ├── java/             # Java source code
│   ├── res/              # UI layouts and resources
│
├── Bus app Images/       # Screenshots
├── gradle/               # Build configuration
├── build.gradle
├── settings.gradle
└── README.md
```

**How to run**

Requirements: Android Studio, Java JDK, and an Android emulator or device.

```bash
git clone https://github.com/SaChuma/Bus-Locator-App.git
```

Open the project in Android Studio, sync Gradle, and run.

## 🧱 Data Model

*Conceptual model, to be finalised when the backend is built.*

| Entity | Example fields |
|---|---|
| **Bus** | bus ID, route ID, latitude, longitude, last updated |
| **Stop** | stop ID, name, latitude, longitude |
| **Route** | route ID, name, ordered list of stops |
| **ETA** | bus ID, stop ID, estimated arrival time, delay status |

Data would be exchanged between the backend and the app as **JSON**.

## 📈 Dashboard

![App Screenshot](Bus%20app%20Images/buslocaator.jpg)

- Map view showing bus positions and nearby stops
- ETA display for upcoming buses
- *(Add more screenshots of each screen as you build them.)*

## 🔍 Key Findings

The project shows how modern mobile technology can improve daily life through real-time data, mapping and user-centred design.

**Current status**

| Feature | Status |
|---|---|
| Live GPS Tracking | Planned |
| Map Integration | Planned |
| Notifications | Planned |
| Driver App | Future |
| Analytics Dashboard | Future |

**Future enhancements**
- Push notifications when the bus is near
- Driver mode for updating location
- Route history and analytics
- Ticketing integration
- Offline route maps

## 🎓 What I Learned

- How to structure an Android project in Java with Gradle
- How real-time tracking systems work: GPS capture, backend sync and a live map view
- Client-server architecture for mobile apps
- Designing for edge cases such as no signal, delays and empty routes
- Designing a simple UI around a real commuter problem

## 📚 References

- [Android Developers documentation](https://developer.android.com/)
- [Google Maps Platform](https://developers.google.com/maps)
- [Firebase documentation](https://firebase.google.com/docs)
- [Android Location Services guide](https://developer.android.com/develop/sensors-and-location/location)

## 👤 About Me

Hi, I'm **Sandiso Maqhajana**, a [your role, e.g. aspiring software developer] passionate about using technology to solve everyday problems.

- 💼 LinkedIn: [sandiso-qhajie](https://linkedin.com/in/sandisomaqhajana)
- 🐙 GitHub: [SaChuma](https://github.com/SaChuma)
- 📧 Email: sandisomaqhajana@gmail.com
