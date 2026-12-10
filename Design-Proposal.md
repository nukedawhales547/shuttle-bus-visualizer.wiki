# YorkU Shuttle Bus Visualizer - Design Proposal

> **Course:** CSSD1161  Communication & Teamwork in Software Development  
> **Team:** Devs On-The-Go  
> **Repository:** [shuttle-bus-visualizer](https://github.com/nukedawhales547/shuttle-bus-visualizer)  
> **Term:** Fall 2026  
> **Version:** 2  
> **Last updated:** 2026-12-09

---

## Table of Contents

- [Revision History](#revision-history)
- [1. Project Overview](#1-project-overview)
  - [1.1 Problem Statement](#11-problem-statement)
  - [1.2 Users and Context](#12-users-and-context)
  - [1.3 Value Proposition](#13-value-proposition)
  - [1.4 Goals and Non-Goals](#14-goals-and-non-goals)
- [2. Requirements](#2-requirements)
  - [2.1 User Stories](#21-user-stories-moscow)
  - [2.2 Acceptance Criteria](#22-acceptance-criteria)
  - [2.3 Assumptions and Constraints](#23-assumptions-and-constraints)
- [3. Figma Design](#3-figma-design)
  - [3.1 Figma Links](#31-figma-links)
  - [3.2 Screen Inventory](#32-screen-inventory)
  - [3.3 User Flows](#33-user-flows)
  - [3.4 Accessibility in Design](#34-accessibility-in-design)
- [4. Information Architecture and Data](#4-information-architecture-and-data)
- [5. UI Specifications](#5-ui-specifications)
- [6. Interaction Design](#6-interaction-design)
- [7. System Overview](#7-system-overview)
- [8. GitHub Workflow](#8-github-workflow)
- [9. Testing Plan](#9-testing-plan)
- [10. Accessibility and Inclusion](#10-accessibility-and-inclusion)
- [11. Risks and Mitigations](#11-risks-and-mitigations)
- [12. Milestones and Schedule](#12-milestones-and-schedule)

---

## Revision History

| Version | Date | Authors | Summary |
|---|---|---|---|
| 1.0 | 2026-11-02 | Ayaan Ahmed, Muhammad Tahir, Ugo Unachukwu, Abonde Ndahayo, Amaar Mingo | Initial draft complete |
| 2.0 | 2026-12-09 | Ayaan Ahmed, Muhammad Tahir, Ugo Unachukwu, Abonde Ndahayo, Amaar Mingo | Final draft complete |

---

## 1. Project Overview

### 1.1 Problem Statement

A York University student struggles to quickly find, reserve, and present their confirmation QR codes for shuttle buses because the university’s current schedule timetables are confusing and require navigating through multiple menus. This leads to wasted time and potentially missed shuttles.

### 1.2 Users and Context

**Primary users:** York University students travelling between the Keele, Markham, and Glendon campuses, as well as Markham student residence.

**User needs:**

- Instant visibility of upcoming shuttle departures, ETAs, and pickup locations.
- A quick and seamless seat reservation system with flexible reservation windows, from 1.5 hours up to 5 minutes before departure.
- Offline-accessible digital boarding passes/QR codes to prevent delays caused by spotty connectivity.

**Context and constraints:**

- Short transitions between classes.
- Frequent use on smartphones and computers.
- Limited Wi-Fi/mobile data speeds near shuttle stops.
- Strict departure schedules.

### 1.3 Value Proposition

The Shuttle Bus Visualizer reduces scheduling confusion with a mobile app that provides:

- The next five available departures as clear visual tiles.
- Single-tap route switching.
- Automatically generated and locally stored QR codes for offline access.

The goal is to let students locate, claim, and present a shuttle reservation within a minute, even during peak rush hours.

### 1.4 Goals and Non-Goals

**Goals (in scope):**

- One-tap shuttle route/campus selection (Keele, Markham, Glendon, and campus residence).
- Display the next five available departures with real-time ETAs and pickup locations.
- Seat reservation with confirmation and cancellation capabilities.
- Automatically generated boarding QR code saved client-side for offline use.

**Non-goals (out of scope):**

- Live GPS bus tracking on a map.
- Automated payment or fare processing.
- Multi-language real-time voice guidance.

---

## 2. Requirements

### 2.1 User Stories (MoSCoW)

| ID | User | Story | Priority |
|---|---|---|---|
| US-1 | York student | As a York student, I want to view upcoming departures by campus (Glendon, Keele, Markham) in a single tap so that I can instantly see the next available shuttle without searching through complex timetables. | Must Have |
| US-2 | Commuter | As a commuter, I want to reserve a seat before departure so that I am guaranteed a spot on the shuttle before peak rush hours. | Must Have |
| US-3 | York student with poor internet/data connection | As a student with a poor connection, I want my digital boarding QR code saved locally on my phone so that I can board even without service or Wi-Fi at the shuttle stop. | Must Have |
| US-4 | York student | As a York student, I want to cancel my reservation with one tap so that my seat opens up for another student if my schedule changes. | Should Have |
| US-5 | Regular passenger | As a regular passenger, I want to save my primary route as my default preference so that the app opens directly to my most frequently used schedule. | Should Have |
| US-6 | York student | As a York student, I want to receive a push notification 15 minutes before my reserved shuttle departs so that I have enough time to get to the pickup spot. | Could Have |

### 2.2 Acceptance Criteria (Given/When/Then)

#### User Story 1 — View Upcoming Departures

- **Given:** The user opens the Shuttle Visualizer app.
- **When:** The user taps a specific campus tab.
- **Then:** The system displays the top five upcoming departures for that campus, with real-time ETAs and pickup-location details.

#### User Story 2 — Reserve a Seat

- **Given:** A departure tile has available seats.
- **When:** The user taps **Claim Seat** within the valid reservation window.
- **Then:** The available seat count decreases by one, a reservation confirmation is generated, and a digital confirmation QR code is created.

#### User Story 3 — Use an Offline Boarding Pass

- **Given:** The user has a confirmed reservation.
- **When:** The device loses its network connection.
- **Then:** The app retrieves the stored QR code from client-side storage and displays it for scanning.

### 2.3 Assumptions and Constraints

- **Technical limits:** QR codes are saved directly on the user's phone so they remain available without a network connection.
- **Scope limits:** GPS tracking, on-campus food orders, and payment features are excluded to keep the project manageable within the available development time.
- **Target devices:** The app is designed for students' smartphones.
- **Privacy:** The app stores only basic reservation information on the phone and does not perform personal tracking.

---

## 3. Figma Design

### 3.1 Figma Links

| Resource | Figma file or page |
|---|---|
| Design file | [YorkU Shuttle - Prototypes](https://www.figma.com/design/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=0-1&t=2gZLna0IiZdCCV0w-1) |
| Prototype | [Design Prototype](https://www.figma.com/proto/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=18-214&p=f&t=pzOnf2XcSeJabycG-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1) |
| Design system | [YorkU Shuttle - Design System](https://www.figma.com/design/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=42-7&t=5tXWgRNuusKOm3pq-4) |

### 3.2 Screen Inventory

| Screen ID | Name | Purpose | Status | Design reference |
|---|---|---|---|---|
| Scr-1 | Signup | Sign-up portal for users. | Complete | [YorkU Shuttle - Signup](https://www.figma.com/design/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=18-266&t=5tXWgRNuusKOm3pq-4) |
| Scr-2 | Login | Login portal for users. | Complete | [YorkU Shuttle - Login](https://www.figma.com/design/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=1-3&t=5tXWgRNuusKOm3pq-4) |
| Scr-3 | Home | Main dashboard showing upcoming departures in real time. Includes two variations: **Upcoming** and **Arriving Now**. A **Departed** variation is a potential future state. | Complete | [YorkU Shuttle - Home](https://www.figma.com/design/K4nTmDKymt72NIrNXOavhQ/YorkU-Shuttle---Prototypes?node-id=18-214&t=5tXWgRNuusKOm3pq-4) |

### 3.3 User Flows

#### 1. User Signup

**Purpose:** Allow new users to create an account and access the shuttle dashboard.

Users must enter a new username, email address, and password to continue.

<img width="533" height="381" alt="image" src="https://github.com/user-attachments/assets/f0209376-d038-44b9-b690-0059e873e280" />

#### 2. User Login

**Purpose:** Allow returning users to log in with their account information and access the YorkU Shuttle dashboard.

<img width="534" height="374" alt="image" src="https://github.com/user-attachments/assets/dcf9fefb-3656-4e0b-811a-781e91d893ef" />

#### 3. Home Screen

**Purpose:** Allow users to view upcoming shuttle departures and their statuses.

The home screen includes the following departure states:

- **Scheduled:** A regular upcoming departure.

<img width="535" height="378" alt="image" src="https://github.com/user-attachments/assets/d7fb1a19-d04f-4846-b0c9-d93dc290a21b" />

- **Upcoming:** A departure approaching soon, highlighted with an orange indicator.

<img width="528" height="374" alt="image" src="https://github.com/user-attachments/assets/187f2250-a476-4739-904d-bf65a66bdba9" />

- **Arriving Now:** A shuttle that is ready for immediate boarding, highlighted with a green indicator.

<img width="534" height="375" alt="image" src="https://github.com/user-attachments/assets/8c9c0d95-8a38-404d-a6d7-6dc59b6f3cab" />

### 3.4 Accessibility in Design

#### 1. Coloured Card Indicators

Regular departure cards can blend together and may not communicate urgency clearly. The design uses distinct visual states:

- **Upcoming:** An orange outline and an **Upcoming** label notify users that a shuttle is arriving soon.

<img width="600" height="128" alt="image" src="https://github.com/user-attachments/assets/93e5ee58-e6d4-48c0-890e-a7d16565b7a5" />

- **Arriving Now:** A green outline and an **Arriving Now** label indicate that the shuttle is on its way and users should prepare to board.

<img width="599" height="131" alt="image" src="https://github.com/user-attachments/assets/83acc277-5995-4a3a-aaf7-3291d075cab5" />

#### 2. Prominent Shuttle Information and Real-Time ETA

The home screen highlights the next upcoming shuttle in a prominent red card at the top of the dashboard. The card displays key bus information and an ETA that updates in real time.

<img width="598" height="204" alt="image" src="https://github.com/user-attachments/assets/55b34d91-4fe5-4fd1-8232-233e61d0f424" />

---

## 4. Information Architecture and Data

### 4.1 Sitemap and Navigation

- **Navigation diagram: [Diagram](https://www.figma.com/design/DXJHd1lB2iGAyYmPhQbMHD/Navigation-Diagram?node-id=0-1&p=f&t=tJvWR53qKXzniSut-0)**

### 4.2 Content / Data Model

| Entity | Fields | Key | Notes |
|---|---|---|---|
| Shuttle | Shuttle ID, route, status | Shuttle ID | Identifies each shuttle. |
| Pickup Location | Location ID, name, coordinates | Location ID | Stores scheduled departures. |
| Schedule | Schedule ID, departure time, route | Schedule ID | Stores scheduled departures. |
| Route | Route ID, origin, destination | Route ID | Defines shuttle routes. |

---

## 5. UI Specifications

### 5.1 Layouts Per Screen

- **Mobile-first layout:** Single-column layout optimized for portrait smartphones.
- **Header bar:** Sticky top navigation containing active campus selector tabs.
- **Body:** Stacked departure cards displaying large departure times, capacity badges, and one-tap **Reserve** buttons.

### 5.2 Style Guide

#### Colours

| Role | Colour | Hex |
|---|---|---|
| Background | Dark charcoal | `#1A0F0A` |
| Primary | Dark crimson | `#8B1515` |
| Secondary | Vibrant crimson | `#EE4242` |
| Tertiary | Blossom | `#D65E5A` |
| Text | Pinkish white | `#FDD3D3` |
| Status - Green | Vivid green | `#06BC1B` |
| Status - Orange | Sunset orange | `#FF8904` |

#### Typography

- Use the **Glory** typeface, a clean modern sans serif.
- Use extra-bold weights for large, prominent text.
- Use regular/light weights for smaller headings and body text.

#### Iconography

- Use minimalist system icons.
- Include profile/user-avatar indicators in the top header.

#### Components and States

- **Scheduled:** Standard dark tile container displaying the departure time.
- **Upcoming shuttle:** Highlighted card with a distinct outline and an **Upcoming** status tag.
- **Arriving Now:** Active card with a green border and a green **Arriving Now** status badge for immediate boarding queues.

---

## 6. Interaction Design

### States and Behaviours

- **Loading states:** Show skeleton screens while fetching departure data.
- **Empty states:** Display a clear graphic and the message: “No upcoming shuttles found for this route.”
- **Error states:** Show notifications for connection drops or failed bookings, with an immediate retry option.
- **Microcopy:** Use action-oriented labels such as “Reserve Seat”, “Save Offline Seat Pass”, and “Show QR code reservation”.

### Keyboard Interactions and Focus Management

- Use highly visible red focus rings.
- Maintain a logical tab order.
- Use **Enter** or **Space** to activate controls.
- Use **Esc** to close pop-ups.

### Microcopy

**Buttons:**

- `Claim Seat`
- `Cancel Reservation`
- `Save offline Pass`

**Errors:**

- “Unable to connect live schedules. Showing the last cached timetable.”

**Tooltips:**

- “Tap generates a QR code that works offline without wifi.”

---

## 7. System Overview

### Architecture

A static single-page application (SPA) built with:

- React
- JavaScript
- Tailwind CSS
- Vite

### Client-Side Storage

Use browser `localStorage` / Cache API to store generated QR codes for offline rendering.

### External Services

| Service | Purpose | Integration type |
|---|---|---|
| GitHub Pages | Hosting the client web app and wiki documentation. | Web hosting |
| Figma API | Interface prototyping and design asset sync. | Design tool |
| Google Maps API | Static pickup-location visualization for different routes. | Visual embed |

---

## 8. GitHub Workflow

**Repository:** [nukedawhales547/shuttle-bus-visualizer](https://github.com/nukedawhales547/shuttle-bus-visualizer)  
**Default branch:** `main`

### Branching Strategy

All team members may create separate branches to work on the project. Merging is allowed only after another team member has reviewed and approved the pull request.

### Issues and Milestones

All issues, milestones, and deadlines are managed through GitHub.

- [GitHub Issues](https://github.com/nukedawhales547/shuttle-bus-visualizer/issues)
- [GitHub Milestones](https://github.com/nukedawhales547/shuttle-bus-visualizer/milestones)

### Pull Request Checklist

Before merging a pull request, confirm:

- [ ] The code works as intended.
- [ ] All tests have been completed.
- [ ] Another team member has reviewed the changes.
- [ ] There are no merge conflicts.
- [ ] The pull request is linked to the corresponding issue.

---

## 9. Testing Plan

### Usability Testing

Three participants will test the application by:

- Locating pickup points.
- Checking departure times.
- Navigating the map.

**Success measures:**

- Task completion without assistance.
- Ease of navigation.
- Participant feedback.

### Functional Testing

- **Happy-path tests:** Verify that pickup locations, departure information, and navigation work correctly.
- **Edge-path tests:** Evaluate how the application handles missing data, invalid inputs, and map errors.

### Traceability

Each test will be linked to a corresponding user story. Test results will be documented to identify and resolve issues.

---

## 10. Accessibility and Inclusion

- Support full keyboard navigation, with tab order following the visual hierarchy.
- Ensure compatibility with high-contrast mode.
- Add screen-reader `aria-label` attributes to all interactive departure tiles.
- Use plain-language microcopy and avoid confusing jargon.

---

## 11. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| No Wi-Fi/mobile data at bus stops | High | High | Automatically save the boarding QR code directly to the phone. |
| School schedule server breaks | Medium | Medium | Use a backup copy of the school schedule saved inside the app. |
| Teammate access issues on GitHub | Medium | Low | Ensure the repository owner grants all team members the required permissions. |

---

## 12. Milestones and Schedule

| Milestone | Target date | Deliverable |
|---|---|---|
| Design Freeze | Next week | Finished Figma screens and team design document. |
| MVP Build | End of November | Working web app with route switching and seat booking. |
| Final Demo | End of term | Live presentation and final code submission. |