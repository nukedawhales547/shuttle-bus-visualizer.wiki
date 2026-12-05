
# Final Documentation

## 1. Introduction
### 1.1 Project Overview
The Shuttle Bus Visualizer is a mobile-friendly web application designed to improve the experience of York University students who rely on campus shuttle bus services. The application provides a centralized platform where students can view shuttle schedules, check departure information, reserve seats, and access their boarding confirmations through QR codes.

The project focuses on making shuttle transportation more convenient and accessible by providing a simple interface for viewing available routes, managing reservations, and retrieving previously saved boarding passes, including when an internet connection is unavailable.

### 1.2 Project Objectives
The main objective of the Shuttle Bus Visualizer is to improve how students access and use York University's shuttle bus services.

The project's specific objectives are to:
- Provide a clear and organized display of shuttle schedules and departure information.
- Allow students to select campus routes and view relevant shuttle options.
- Provide an easy-to-use seat reservation and cancellation system.
- Display booking confirmations with pickup location details.
- Generate QR codes for confirmed reservations.
- Support offline access to previously saved boarding passes.
- Create a responsive and accessible interface that works across different devices.

### 1.3 Team Members

| Name | Role | Responsibility |
|---|---|---|
| Ayaan Ahmed | Developer | Developed the application |
| Amaar Mingo | - | - |
| Ugo Unachukwu | - | - |
| Abonde Ndahayo | - | - |
| Muhammad Tahir | Designer | Focused on interface design, visual consistency, and accessibility improvements. |

## 2. Technologies & Development Tools

| Technology/Tool | Purpose |
|---|---|
| React | - |
| - | - |
| Figma | Used for interface planning, wireframes, and visual design |
| Visual Studio Code | Used as the primary code editor |
| GitHub | Used for source code management, version control, collaboration, and project documentation |


## 3. System Architecture

### 3.1 Application Overview
The Shuttle Bus Visualizer is structured as a frontend web application using ReactJS, Tailwind, and other technologies.

The application is divided into several main components:
1. User Interface: Displays shuttle routes, departure information, available seats, and booking options.
2. Schedule Management: Organizes shuttle departure times and route information.
3. Reservation Management: Handles seat reservations, cancellations, and capacity updates.
4. QR Code Generation: Generates QR codes associated with confirmed reservations.
5. Local Storage: Saves relevant booking information so users can retrieve their boarding passes offline.

### 3.2 User Interface
The frontend provides a mobile-friendly interface designed to make shuttle information easy to access.

- The interface includes:
- Campus and route selection.
- Shuttle departure listings.
- Arrival countdown timers.
- Seat availability information.
- Reservation and cancellation controls.
- Booking confirmation displays.
- QR code boarding passes.

The visual design uses a dark theme with the following primary colours:
- Background: dark charcoal (#1A0F0A)
- Primary: dark crimson (#8B1515)
- Secondary: vibrant crimson (#EE4242)
- Tertiary: blossom (#D65E5A)
- Text: pinkish white (#1A0F0A)
- Status Green: vivid green (#06BC1B)
- Status Orange: sunset orange (#FF8904)

### 3.3 Schedule and Route Management

The application organizes shuttle information by campus and destination.

Students can select from the supported campus routes:
- Keele Campus
- Markham Campus
- Glendon Campus
- Residence

Shuttle departure information is displayed in an organized format to help students identify suitable departure times.

3.4 Reservation Management

The reservation component allows users to reserve available shuttle seats.

Its main functionality includes:
- Selecting an available shuttle.
- Reserving a seat.
- Updating available seat capacity.
- Displaying booking confirmation information.
- Providing pickup location details.
- Cancelling an existing reservation.

The reservation interface is designed to make the booking process simple and straightforward.

3.5 QR Code Generation

After a reservation is confirmed, the application generates a QR code associated with the booking.
The QR code acts as a digital boarding pass that users can retrieve through the application.
The QR functionality is designed to support convenient boarding pass access without requiring users to repeatedly complete the reservation process.

3.6 Local Data Storage
The application uses browser LocalStorage to retain relevant reservation and QR code information.
This allows previously saved boarding passes to remain accessible when the device temporarily loses internet connectivity.
LocalStorage provides client-side persistence, meaning the information is stored within the user's browser rather than a centralized backend database.

## 4. Developer Documentation
- Project structure
- Installation and setup
- Dependencies
- How to run the application

## 5. Maintenance Documentation
- Troubleshooting
- Known issues
- Future improvements

## 6. Methodology & Outcomes
- Development methodology
- Final outcomes
- Project results

## 7. Reflection
- Team reflection
- Individual reflections
- Challenges and lessons learned

## 8. References
- APA or IEEE citations
