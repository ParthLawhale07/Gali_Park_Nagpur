
# 🅿️ GaliPark — Smart Side-Lane Parking

> Making Nagpur's hidden side-lane parking visible, trusted, and used.

![Status](https://img.shields.io/badge/Status-Prototype-orange)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## 📌 Project Overview

**GaliPark** is a low-cost, citizen-centric smart parking solution designed to reduce traffic congestion in Nagpur by making underutilized side-lane parking accessible, discoverable, and reliable.

Instead of building new parking infrastructure, GaliPark focuses on optimizing existing parking spaces through digital accessibility, community participation, and municipal collaboration.

## 🚧 Problem Statement

Busy commercial areas of Nagpur, such as:

- Sitabuldi
- Dharampeth
- Sadar

face significant traffic congestion due to vehicles parked along main streets.

Meanwhile, potentially usable parking spaces in nearby side lanes remain underutilized because:

- Drivers are unaware of available parking spaces.
- Real-time parking availability is unknown.
- Drivers lack confidence in parking legality and safety.
- Proper signage and guidance are missing.

## 💡 Our Solution

GaliPark operates through three interconnected layers.

| Layer | Function |
|---|---|
| Ground Layer | Surveyed and legally cleared side lanes with signage, QR codes, and directional boards. |
| Information Layer | Parking availability through WhatsApp, QR scanning, missed calls, and Google Maps. |
| Trust Layer | Local parking stewards who verify availability, supported by municipal authorities and traffic police. |

### 1. Ground Layer

- Identification of suitable side-lane parking spaces.
- Legal clearance from relevant authorities.
- Installation of parking signboards and QR codes.
- Directional boards on busy main streets.

### 2. Information Layer

- WhatsApp-based parking assistance.
- QR-based instant access.
- Missed-call and IVR support.
- Planned Google Maps integration.
- Multilingual support: English, Hindi, and Marathi.
- No additional mobile application required.

### 3. Trust Layer

- Community-based lane stewards.
- Verified parking availability updates.
- Planned collaboration with NMC and Nagpur Traffic Police.
- Automatic expiry of outdated availability information.
- Transparent parking status indicators.

## 🚦 Parking Status Indicators

| Status | Meaning |
|---|---|
| 🟢 Free | Parking spaces are available. |
| 🟡 Filling | Limited parking spaces are available. |
| 🔴 Full | No parking spaces are available. |
| ⚪ Not Confirmed | Parking information is outdated or unverified. |

## ⚙️ System Workflow

```mermaid
flowchart TD
    A[Driver Searches for Parking] --> B[WhatsApp or QR Code]
    B --> C[GaliPark System]
    D[Local Lane Steward] --> E[Updates Parking Status]
    E --> C
    C --> F{Availability Confirmed?}
    F -->|Yes| G[Display Nearby Parking]
    F -->|No| H[Show Not Confirmed]
    G --> I[Driver Parks in Side Lane]
    C --> J[City Analytics Dashboard]
```

## ✨ Prototype Features

### 📱 Driver Interface

- WhatsApp-style interactive chatbot.
- Nearby parking lane discovery.
- English and Marathi language support.
- Dynamic parking availability information.

### 👤 Steward Interface

- Update parking lane availability.
- Mark lanes as Free, Filling, or Full.
- Instant synchronization with the driver interface.

### 📊 City Dashboard

- Main-street kerb parking count.
- Average parking search time.
- Side-lane parking utilization.
- Simulated traffic improvement metrics.

## 🖥️ Live Demo

[Launch GaliPark Prototype](YOUR_LIVE_DEMO_URL)

> All data presented in the current prototype is simulated for demonstration purposes.

## 🛠️ Technology Stack

| Technology | Purpose | Status |
|---|---|---|
| HTML5 | Application structure | Implemented |
| CSS3 | User interface and styling | Implemented |
| JavaScript | Interactive functionality | Implemented |
| Supabase / Firebase | Backend and database | Planned |
| WhatsApp Business API | Driver communication | Planned |
| Google Maps | Location and navigation | Planned |
| IVR Service | Missed-call accessibility | Planned |

## 📂 Repository Structure

```text
GaliPark/
├── index.html      # Interactive prototype
└── README.md       # Project documentation
```

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/GaliPark.git
```

### Navigate to the Project

```bash
cd GaliPark
```

### Run the Prototype

Open `index.html` in any modern web browser.

No installation, external dependencies, or server configuration is required.

## 🗺️ Implementation Roadmap

| Phase | Implementation |
|---|---|
| Phase 0 | Survey side lanes, verify legality, and collect baseline traffic data. |
| Phase 1 | Pilot across 10–15 lanes using signage, stewards, and WhatsApp. |
| Phase 2 | Expand to 2–3 commercial markets and introduce sensors in high-demand lanes. |
| Phase 3 | City-wide deployment with NMC integration. |

## 📈 Success Metrics

The effectiveness of GaliPark will be evaluated using:

- Reduction in main-street kerb parking.
- Reduction in average parking search time.
- Increase in side-lane parking utilization.
- Parking availability information accuracy.
- Driver satisfaction and trust scores.

## 🌍 Expected Impact

- Reduced traffic congestion.
- Better utilization of existing urban infrastructure.
- Improved parking accessibility.
- Reduced unnecessary vehicle movement.
- Improved road accessibility for emergency vehicles.
- More organized and sustainable urban mobility.

## 🎯 What Makes GaliPark Different?

- No dedicated app download required.
- Low-cost and infrastructure-light implementation.
- Human-verified parking information.
- Accessible through multilingual communication.
- Community-driven parking management.
- Scalable without requiring expensive sensors everywhere.

## 🔮 Future Enhancements

- Real-time cloud database integration.
- WhatsApp Business API integration.
- GPS-based parking recommendations.
- IoT-based occupancy detection.
- Predictive parking availability.
- Municipal traffic analytics integration.

## 🤝 Proposed Stakeholders

- Nagpur Municipal Corporation (NMC)
- Nagpur Traffic Police
- Local market associations
- Community parking stewards
- Citizens and daily commuters

---

### Our Vision

**Smarter parking. Clearer roads. Better Nagpur.**

Built with ❤️ for smarter and more accessible urban mobility in Nagpur.

