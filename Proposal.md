# Team Project Proposal — Shuttle Bus Visualizer

**Course:** CSSD1161 Communication & Teamwork in Software Development  
**Team Name:** Devs On-The-Go

## Team Members

| Name | Student ID | Role |
| :--- | :--- | :--- |
| Ugo | 223453376 | QA/Reviewer |
| Amaar | 223133606 | Scribe/Documentator |
| Ayaan | 22237841 | Dev/Prototype Lead |
| Abonde | 222792378 | Coordinator/Facilitator |
| Muhammad | 222952311 | Designer |

---

## 1) Executive Summary

This project is about developing the Shuttle Bus Visualizer, a mobile-optimized application designed for York University students commuting between the Keele, Markham, and Glendon campuses. Currently, students face significant friction when attempting to decipher complex schedules, locate precise pickup areas, and manage digital boarding passes without reliable internet access. This project resolves these pain points by offering an intuitive interface that immediately displays upcoming departures, accurate ETAs, and precise pickup locations. The minimum viable product delivered by the end of the course will feature a one-tap booking system, a chronological timetable, and an auto-syncing offline QR code to ensure seamless boarding.

## 2) Problem Space & Proto-Persona

### 2.1 Proto-Persona

* **Name:** Bob
* **Age:** 19
* **Role/Context:** York University Student

**Goals (3–5):**
* Wishes to travel to the Markham campus and back to his dorm easily using the shuttle bus.
* Wishes to receive timely notifications or reminders for his shuttle so he does not miss his bus.
* Wishes to instantly access his QR code whether online or offline when he reaches the shuttle.

**Frustrations/Pain Points (3–5):**
* Dislikes how long and complex the scheduling process is.
* Dislikes the confusing timetable structure on the current shuttle app.
* Dislikes how hard it is to find the QR code when entering the bus.

**Environment/Constraints (devices, time, access):**
* The time between classes is very short.
* Wi-Fi/mobile data speed can be very slow due to a weak signal or just a bad connection.

### 2.2 Problem Statement

> "A York University student struggles to quickly find, reserve, and present their confirmation QR codes for shuttle buses because the university’s current schedule timetables are confusing and require navigating through multiple menus, leading to wasted time and potentially missed shuttles."

### 2.3 Creative Problem Solving (CPS)

**Key facts/assumptions:**
* Schedule timetables are hard to understand on mobile devices.
* Students often lack stable mobile data/Wi-Fi when stepping onto the shuttle.
* Confirmation QR codes are not readily available when boarding the shuttle.

**Candidate approaches:**
* An interactive visual display of upcoming departures using large and clear tiles.
* Confirmation QR codes that are instantly accessible and visible for booked rides.
* Automatic offline saving of the boarding QR code image on the phone.
* A single-tap campus selector between the campuses (Markham, Keele, Glendon).
* Automated notification pushes for 30 mins, 10 mins, and 5 mins bus arrival reminders.

**Converge — selection rationale (feasibility, desirability, viability):**
We decided on a combined visual shuttle interface that displays the next 5 available departures with single-tap switching between campuses and a button to generate and save offline QR codes. This makes it easier for students on tight schedules and remains very feasible to test and build.

## 3) Validation with Mini-Personas

* **Mini-Persona A: Alex** (New Student at York who lives in Markham campus residence)
  * **Matches:** Both go to York and use the shuttle as their main source of transportation.
  * **Contrast:** This is a first-year student while the proto-persona is a 2nd-year student, making the shuttle more new to this persona.
  * **Evidence:** This persona validates the proto-persona since they both struggle navigating the York U Mobile Order app.
* **Mini-Persona B: Seth** (York student who commutes to school but often travels from Markham to Keele for clubs)
  * **Matches:** Both are York students who use the shuttle bus to travel.
  * **Contrasts:** Different use of the shuttle bus. The proto-persona uses it to get back home, while this mini-persona uses it to travel to Keele for clubs and events.
  * **Evidence:** This persona adjusts the proto-persona by adding a new demographic of people who would benefit from a more efficient shuttle app.

## 4) Users, Requirements & Acceptance Criteria

* **Primary User:** York University Students
* **Secondary Stakeholders:** Shuttle bus drivers and campus administrators

### 4.1 User Stories

**EPIC:** Shuttle bus discovery, seat reservation, and offline QR codes.
* **Story 1:** As a student, I want to see available shuttle buses, their destinations, and departure times so that I can choose the correct bus.
* **Story 2:** As a student, I want to reserve a seat on a shuttle bus so that I can secure a spot before boarding.
* **Story 3:** As a student, I want to receive an offline QR code after booking so that I can verify my reservation without internet access.
* **Story 4:** As a student, I want to cancel my reservation so that another student can take my seat.

### 4.2 Acceptance Criteria

* **Story 1: Shuttle Discovery**
  * When I open the app and view the homepage, then I can see available buses, destinations, and departure times.
* **Story 2: Seat Reservation**
  * Given seats are available, when I reserve a seat, then I receive a booking confirmation.
  * Given a bus is full, when I try to book, then the system prevents the reservation.
* **Story 3: Offline QR Code**
  * Given I complete a booking, when my reservation is confirmed, then I receive a QR code that I can access offline.
* **Story 4: Cancellation**
  * Given I have a reservation, when I cancel it, then my seat becomes available to other students.

### 4.3 Non-Functional Requirements

* **Accessibility:** Simple interface with readable text and clear buttons.
* **Performance:** Pages and bookings should load within a few seconds.
* **Privacy/Security:** Student personal data must be private and securely transmitted and stored.
* **Reliability:** The system should prevent overbooking and allow offline QR code access.

### 4.4 Assumptions & Dependencies

**Assumptions:**
* Students have access to smartphones or computers.
* Shuttle schedules and seating capacities are available.
* Students have internet access when booking.

**Dependencies:**
* A database to store bookings and shuttle information.
* Internet access for making reservations.
* QR code generation for booking verification.
* Accurate shuttle schedules from university administrators.

## 5) Software Development Approach

* **Approach:** Agile Scrum
* **Why:** Utilizing Agile Scrum allows our team to employ iterative prototyping and incorporate direct peer feedback rapidly. By organizing features into a prioritized backlog (Now/Next/Later), the team can deliver a stable core booking experience before expanding into complex external integrations like calendar syncing.
* **Preferred technologies/tools:**
  * HTML, CSS, JavaScript for frontend prototyping.
  * Figma for user interface design.
  * GitHub for version control.
  * VSCode for implementation.
  * Instagram / Discord for communication.

## 6) Communication Plan

* Weekly meetings (every few days), in person or online, to see where we each are in our tasks.
* In-person meetings will take place in York University study rooms.
* Online meetings will take place on Discord at a time everyone agrees upon.
* Communication through Instagram group chat and Discord.
* If a conflict happens, then all of us make sure to handle this within ourselves and use a voting system to decide things.

## 7) Ethics, Privacy & AI Use

* **AI:** We may use AI tools for brainstorming ideas and assisting us with the design of our project. Any AI usage will be properly documented.
* **Ethics:** We will use fictional/sample data instead of real personal information when possible. Data will be processed client-side only, and no unnecessary or sensitive information will be collected or distributed.
* **Privacy:** Every user will stay anonymous. No information will be stored outside of their device.