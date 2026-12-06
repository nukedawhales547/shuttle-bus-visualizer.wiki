# Team Design Document

* **Course:** CSSD1161 — Communication & Teamwork in Software Development
* **Team:** Devs On-The-Go
* **Repo:** GitHub Shuttle Bus (`https://github.com/nukedawhales547/shuttle-bus-visualizer`)
* **Term:** Fall 2026
* **Version:** 1.0 (Draft)
* **Last Updated:** 2026-11-02

---

## 0. Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| 1.0 | 2026-11-02 | Ayaan Ahmed, Muhammad Tahir, Ugo Unachukwu, Abonde Ndahayo, Amaar Mingo | Initial Draft complete |

---

## 1. Project Overview

### 1.1 Problem Statement
A York University student struggles to quickly find, reserve, and present their confirmation QR codes for shuttle buses because the university’s current schedule timetables are confusing and require navigating through multiple menus, leading to wasted time and potentially missed shuttles.

### 1.2 Users & Context
* **Primary users:** York University student community between Keele, Markham, and Glendon campuses, as well as Markham student residence.
* **User needs:**
  * Instant visibility of upcoming shuttle departures, ETAs, and pickup locations.
  * Quick and seamless seat reservation system with flexible windows (from 1.5 hours up to 5 minutes before departure).
  * Offline accessible digital boarding passes/QR codes to prevent delays caused by spotty connectivity.
* **Context & constraints:** Short transitions between classes, high module usage on smartphones/computers, limited Wi-Fi/mobile data speeds near shuttle stops, and strict departure schedules.

### 1.3 Value Proposition
The Shuttle Bus Visualizer eliminates scheduling confusion by featuring a visible mobile app displaying the next 5 available departures as clear visual tiles, single-tap route switching, and auto-syncing offline QR code generation. This guarantees students can locate, claim, and present their shuttle reservation within a minute, even during peak rush hours.

### 1.4 Goals & Non-Goals

#### Goals (in-scope)
* One-tap shuttle route/campus selection (Keele, Markham, Glendon, Campus residency).
* Display of next 5 available departures with real-time ETAs and pickup locations.
* Seat reservation with confirmation and cancellation capabilities.
* Auto-generated boarding QR code saved client-side for offline use.

#### Non-Goals (out-of-scope)
* Live GPS bus tracking on map.
* Automated payment or fare processing.
* Multi-language real-time voice guidance.

---

## 2. Requirements

### 2.1 User Stories (MoSCoW)

| ID | As a… | I want… | So that… | Priority (M/S/C/W) |
| :--- | :--- | :--- | :--- | :--- |
| **US-1** | York Student | To view upcoming departures by campus (Glendon, Keele, Markham) in a single tap | I can instantly see the next available shuttle without searching through complex timetables | Must Have |
| **US-2** | Commuter | To reserve a seat way before departure | I am guaranteed a spot on the shuttle before peak rush hours | Must Have |
| **US-3** | York Student with poor internet/data connection | My digital boarding QR code to save locally on my phone | I can board the shuttle even if I do not have service or Wi-Fi at the shuttle | Must Have |
| **US-4** | York Student | To cancel my reservation with one tap | My seat opens up for another student if my schedule changes | Should Have |
| **US-5** | Regular Passenger | To save my primary route as my default preference | The app opens directly to my most frequently used schedule | Should Have |
| **US-6** | York Student | To receive push notifications 15 minutes before my reserved shuttle departs | I have enough time to get to the pickup spot | Could Have |

### 2.2 Acceptance Criteria (Given/When/Then)

#### User Story 1
* **Given:** The user opens the Shuttle Visualizer App.
* **When:** The user taps a specific campus tab.
* **Then:** The system displays the top 5 upcoming departures for that campus with real-time ETAs and pickup location details.

#### User Story 2
* **Given:** An open departure tile with available seats.
* **When:** The user taps the “Claim Seat” button within the valid reservation window.
* **Then:** The seat count decreases by 1, a reservation confirmation is generated, and a digital confirmation (QR code) is generated.

#### User Story 3
* **Given:** A confirmed reservation.
* **When:** The device loses network connection.
* **Then:** The app retrieves the stored QR code from the client’s storage and displays it for scanning.

### 2.3 Assumptions & Constraints
* **Technical limits:** The app saves QR codes directly on your phone so they work without a connection.
* **Scope limits:** GPS tracking, on-campus food orders, and payment features are left out to keep the project easy to build on time.
* **Target devices:** Built for students' smartphones.
* **Privacy:** Stores only basic reservation information on the phone, with no personal tracking.

---

## 3. Figma Design

Provide view-only Figma links and 2–3 exported screenshots per key screen.

### 3.1 Figma Links
* **Design file:** YorkU Shuttle - Prototypes
* **Prototype:** Design Prototype
* **Design System:** YorkU Shuttle - Prototypes

### 3.2 Screen Inventory

| Screen ID | Name | Purpose | Status | Link |
| :--- | :--- | :--- | :--- | :--- |
| **Scr-1** | Signup | Sign-up portal for users | Complete | YorkU Shuttle - Prototypes |
| **Scr-2** | Login | Login portal for users to re-access the YU shuttle dashboard | Complete | YorkU Shuttle - Prototypes |
| **Scr-3** | Home | Main dashboard showing all upcoming departures in real time. Two variations (subject to change): 1. Shuttle Bus Upcoming, 2. Shuttle Bus Arriving Now, 3. (potential) Shuttle Bus departed | In Review | Normal: YorkU Shuttle - Prototypes<br>Upcoming: YorkU Shuttle - Prototypes<br>Arriving Now: YorkU Shuttle - Prototypes |
| **Scr-4** | Home - Modal | Modal appearing after a user clicks on one of the departures. Displays a static map route, live capacity of the shuttle (reserved spots decrease capacity), and exact pickup and drop-off locations | Work In Progress | Work In Progress |

### 3.3 User Flows

#### User Signup
* **Purpose:** Allow new users to create an account and access the shuttle dashboard. They must enter a new username, email, and password to continue.

#### User Login
* **Purpose:** Allow users to log in again with their account information to re-access the YU shuttle dashboard.

#### Home Screen
* **Purpose:** Allow users to view upcoming shuttle departures and their statuses (Scheduled, Upcoming, Arriving Now).

### 3.4 Accessibility in Design

#### Coloured Cards Indicator
* **Use:** Regular coloured cards blend in together and show no sign of urgency. The upcoming card obtains an orangish stroke with a new label in orange to notify the user that a shuttle bus is arriving very soon. A green card shows the user the shuttle bus is just on its way and to prepare for boarding (Upcoming Card / Arriving Now Card).

#### Prominent Shuttle Bus Information & Real-Time ETA
* **Use:** The home screen highlights the next upcoming shuttle using a prominent red card at the top of the dashboard, highlighting key information about the upcoming bus and an ETA that updates in real time.

---

## 4. Information Architecture & Data

### 4.1 Sitemap / Navigation
* **Navigation diagram:** Diagram

### 4.2 Content / Data Model

| Entity | Field | Key | Notes |
| :--- | :--- | :--- | :--- |
| **Shuttle** | Shuttle ID, route, status | Shuttle ID | Identifies each shuttle |
| **Pickup Location** | Location ID, name, coordinates | Location ID | Stores scheduled departures |
| **Schedule** | Schedule ID, departure time, route | Schedule ID | Stores scheduled departures |
| **Route** | Route ID, Origin, destination | Route ID | Defines shuttle routes |

---

## 5. UI Specifications

### 5.1 Layouts Per Screen
* **Mobile-First Layout:** Single column layout optimized for portrait smartphones.
* **Header Bar:** Sticky top navigation containing active campus selector tabs.
* **Body:** Stacked departure cards displaying large departure times, capacity badges, and one-tap “Reserve” buttons.

### 5.2 Style Guide

#### Colors
* **Background:** Dark charcoal (`#1A0F0A`)
* **Primary:** Dark crimson (`#8B1515`)
* **Secondary:** Vibrant crimson (`#EE4242`)
* **Tertiary:** Blossom (`#D65E5A`)
* **Text:** Pinkish white *(note: draft lists `#1A0F0A` — verify hex contrast against background)*
* **Status Green:** Vivid green (`#06BC1B`)
* **Status Orange:** Sunset orange (`#FF8904`)

#### Typography
* Clean modern sans serif named **Glory**.
* Extr