Welcome to the shuttle-bus-visualizer wiki!
# Design

## User Stories & Acceptance
## Overview

User stories provide an example of the demographic our service will benefit aswell as explaining the details as to which upgrades and new features certain people would benefit from on the shuttle bus visualizer app.

## User stories 

**Alex:** A new student at York who lives on Markham campuses residency and uses the shuttle bus app to schedule when to leave his residence to make it to his classes at Markham campus. Due to the shuttle bus apps unclear and sometimes inaccurate shuttle schedule Alex has been late to class twice and missed an entire lecture once this week. When asked how we could improve the Yorku shuttle app, Alex replied "Instead of showing the times the shuttle arrive approximately throughout the entire day it would be beneficial if we could see a estimated time of arrive for the current shuttles operating incase of a unpredicted time fluctuation".

**Seth:** A student who resides at the Markham campus residence and studies at Markham campus but regularly uses the shuttle bus to attend club meetings and events at Keele campus. He states the shuttle bus is normally delayed but since all he can do is follow the schedule times he sometimes misses the bus and has to wait for the next one or the bus is delayed and he cant tell if he has missed it or if it's running late. When asked about what he would benefit from if the app were to be modified he replied " It would be helpful if I could see on the app if the bus is missed or arriving so I know whether I have to wait an hour for the next shuttle or only a couple minutes for it to arrive. This would help very much during the winter seasons, aswell as a destination location since as of right now the shuttle bus shows up at one of two locations, either directly outside the residence building or on the side of the building giving users a 50% chance of missing it that way aswell".

## Requirements

Based on these two user stories there are 2-3 requirements and feature nesseccary to add to our new and improved shuttle bus app.

**Requirement 1:** Alex's requested estimated time of arrival for the shuttle buses. This will benefit all shuttle bus users.

**Requirement 2:** Seth's requested shuttle status indicator for whether or not its en route or missed. This will benefit most frequent commuters.

**Requirement 3:** Seth's requested pick up location pin to identify where exactly he'll be getting picked up from. This will benefit all residence students.

## Next steps
-[] Design an eta system that tracks the shuttles where abouts and estimates how long it'll take to arrive

-[] Implement a system in the shuttle buses that allows the drivers to notify the app when they've passed a location or are arriving aswell as giving a pin of where the next pick up will be.


## Architecture & Components
## Context

This document outlines the architecture of Shuttle Bus Visualizer that is a mobile-optimized application designed to help York University students travel between the Keele, Markham, and Glendon campuses. The application addresses difficulties with understanding shuttle schedules, reserving seats, locating departure information, and accessing boarding QR codes when internet connectivity is unreliable.

The system will prioritize a simple, accessible, and user-friendly interface that allows students to find upcoming departures and manage their reservations quickly. The initial version will focus on the core features required for the minimum viable product (MVP).

The primary users are York University students, while shuttle bus drivers and university administrators are secondary stakeholders. The application will be developed using an Agile Scrum approach, with iterative prototyping and feedback throughout development.

## Content

The proposed architecture consists of the following components:

### 1. User Interface (Frontend)
- Built using HTML, CSS, and JavaScript.
- Displays upcoming shuttle departures, destinations, and departure times.
- Provides campus selection for Keele, Markham, and Glendon.
- Includes buttons for booking and cancelling reservations.
- Displays booking confirmations and QR codes in an accessible interface.


<img src="https://github.com/ugouna/shuttle-bus-visualizer/blob/main/docs/design/assets/campus-selection.png" width="25%">


### 2. Shuttle Schedule and Availability
- Displays shuttle routes, departure times, and available seats.
- Organizes departures chronologically so students can quickly find suitable buses.
- Uses shuttle schedule and seating-capacity information provided by university administrators.
- Prevents reservations when a shuttle is full.

<img src="https://github.com/ugouna/shuttle-bus-visualizer/blob/main/docs/design/assets/bus-scheduler.png" width="25%">


### 3. Reservation Management

- Allows students to reserve a seat and receive a booking confirmation.
- Allows students to cancel existing reservations.
- Updates seat availability when a reservation is created or cancelled.
- Requires a reliable mechanism to prevent multiple students from reserving the same remaining seat.

### 4. QR Code Generation and Offline Access
- Generates a QR code associated with a confirmed reservation.
- Saves or caches the QR code on the student's device for offline access.
- Allows students to retrieve their boarding confirmation without requiring an active internet connection.
- Requires an appropriate verification mechanism to confirm that QR codes correspond to valid reservations.

<img src="https://github.com/ugouna/shuttle-bus-visualizer/blob/main/docs/design/assets/QR-code-generation.png" width="25%">

### 5. Data Storage and Connectivity

- Stores shuttle schedule information and reservation records.
- Uses an internet connection for booking and cancellation operations.
- Supports offline access to previously saved QR codes.
- Protects student information and limits the collection of personal data.

### 6. Development Tools

- **HTML, CSS, and JavaScript:** Frontend development and prototyping.
- **Figma:** Interface design and wireframes.
- **GitHub:** Version control and collaboration.
- **Visual Studio Code:** Code editing and implementation.
- **Discord and Instagram:** Team communication and coordination.

## Decisions (if any)

- **Development methodology:** Agile Scrum will be used to develop and refine the application through iterative feedback.
- **MVP priorities:** The initial version will focus on shuttle discovery, seat reservations, booking confirmations, and offline QR code access.
- **Interface design:** The application will use a mobile-first layout, clear buttons, readable text, and a chronological display of upcoming departures.
- **Campus selection:** Students will be able to switch between Keele, Markham, and Glendon campuses.
- **Data privacy:** Fictional or sample data will be used during development and testing whenever possible.
- **Offline support:** QR codes will be saved locally so students can access them without a reliable internet connection.
- **Technology choices:** HTML, CSS, JavaScript, Figma, GitHub, and Visual Studio Code will be used for the initial development process.


## Next Steps

- [ ] Create the initial design: Develop Figma wireframes for the homepage, campus selector, shuttle timetable, reservation confirmation, and QR code screen.

- [ ] Build the frontend prototype: Implement the main screens and navigation using HTML, CSS, and JavaScript.

- [ ] Define the data structure: Identify the information needed for shuttle routes, departure times, seating capacity, reservations, and QR codes.

- [ ] Resolve storage and privacy requirements: Decide whether the MVP will use a backend database or a local demonstration using sample data. Document the limitations of the chosen approach.

- [ ] Implement core functionality: Develop shuttle discovery, seat booking, booking cancellation, and QR code generation.

- [ ] Test acceptance criteria: Verify that full buses cannot be overbooked, cancellations release seats, and saved QR codes remain accessible offline.

- [ ] Conduct usability testing: Gather feedback from representative York University students and refine the interface based on their experience.

- [ ] Track progress: Use GitHub to manage code changes and coordinate work through regular team meetings and agreed task assignments.

## Data & Content
This section outlines the shuttle schedule attributes, route labeling rules, and offline QR pass storage for the YorkU Shuttle Bus Visualizer.

## Content

### 1. Key Data Attributes
- **Schedule Info:** Origin, destination, departure time, live ETA, and available seat count.
- **Boarding Pass:** Reservation ID, booking status, and boarding QR payload.

### 2. Route & Storage Rules
- **Dynamic Labels:** Routes update labels (e.g., `Shuttle K` for Keele, `Shuttle MK` for Markham) to avoid confusion
- **Capacity Control:** Prevents bookings when full and restores seats upon cancellation.
- **Offline Storage:** Boarding QR passes are saved directly to device local storage (`localStorage`) for offline scanning.

## Risks & Constraints
## Context

This section identifies the potential risks and limitations associated with developing and operating the Shuttle Bus Visualizer and Booking App. The application will allow users to view shuttle bus locations, check routes and schedules, and book available seats. Understanding these risks and constraints will help the development team create a reliable, secure, and user-friendly application.

## Content

### 1. Risks

- **GPS Inaccuracy:** Shuttle bus locations may not always be accurate due to weak GPS signals or connectivity problems.

- **Server Downtime:** Server failures could temporarily prevent users from tracking shuttles or making reservations.

- **Data Security:** Personal information such as names, email addresses, and booking details could be exposed if proper security measures are not implemented.

- **Network Connectivity:** Poor internet connections may cause delays in shuttle location updates and booking confirmations.

### 2. Constraints

- **Development Time:** The project must be completed within the available development period, limiting the number of features that can be implemented.

- **Budget:** Limited financial resources may restrict access to paid mapping services, hosting platforms, and development tools.

- **Technical Resources:** Real-time shuttle tracking depends on access to GPS data and reliable internet connectivity.

- **Shuttle Capacity:** The booking system must ensure reservations do not exceed the number of available seats on each shuttle.

- **Device Compatibility:** The application should work properly on smartphones, tablets, and computers.

## Decisions (if any)

- **Prioritize Core Features:** Focus on shuttle tracking, route information, and seat booking before adding optional features. — Development Team, Date: TBD

- **Prevent Overbooking:** Verify seat availability before confirming reservations. — Development Team, Date: TBD

- **Use Cost-Effective Tools:** Prioritize free or affordable development tools and services. — Development Team, Date: TBD

## Next Steps

- [ ] Research suitable GPS tracking and mapping technologies. (Owner: Development Team, Due Date: TBD)
- [ ] Design a booking system that prevents duplicate reservations. (Owner: Backend Developer, Due Date: TBD)
- [ ] Identify appropriate measures to protect user information. (Owner: Development Team, Due Date: TBD)
- [ ] Test application functionality under poor network conditions. (Owner: Testing Team, Due Date: TBD)
- [ ] Review project limitations and prioritize essential features. (Owner: Project Team, Due Date: TBD)

## UI/UX Design & Prototypes
### Context
This section covers the UI design outline of the project.

### Content
- image files
- doc files ideas of what the UI includes

### Decisions
- null

### Next Steps
- [ ] Fill out UI/UX document with ideas and layout
- [ ] Design prototypes of UI on Figma
- [ ] Upload Different Designs to GitHub on this* branch

---
_*Source: shuttle-bus-visualizer Repository (`/docs/design/`)*_