# YorkU Shuttle Bus Visualizer - Final Documentation

## 1. Introduction
### 1.1 Project Overview
The Shuttle Bus Visualizer is a mobile-friendly web application designed to improve the experience of York University students who rely on campus shuttle bus services. The application provides a centralized platform where students can view shuttle schedules, check departure information, reserve seats, and access their boarding confirmations through QR codes.

The project focuses on making shuttle transportation more convenient and accessible by providing a simple interface for viewing available routes, managing reservations, and retrieving previously saved boarding passes, including when an internet connection is unavailable.

<img width="417" height="494" alt="image" src="https://github.com/user-attachments/assets/8332357b-24ca-4784-9d9c-b2b44dd677fe" />

Fig1: Schedule page illustrating the operational complexity of York University’s current shuttle management system.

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
| Amaar Mingo | Scribe | Maintained project documentation, meeting notes, user stories, and written specifications. |
| Ugo Unachukwu | Reviewer | Reviewed pull requests, verified functionality against requirements, and conducted quality assurance testing. |
| Abonde Ndahayo | Coordinator | Facilitated team meetings, coordinated schedules and milestones, and kept tasks on track. |
| Muhammad Tahir | Designer | Focused on interface design, visual consistency, and accessibility improvements. |

Table 1: Team members and roles

## 2. Technologies & Development Tools

| Technology/Tool | Purpose |
|---|---|
| React | Used to build the component based frontend user interface and manage interactive application state. |
| JavaScript | Used to implement route filtering, seat reservation logic, capacity updates, and offline storage handling. |
| Tailwind CSS | Used for responsive mobile first styling, layout structure, and theme implementation. |
| Localstorage | Used for client side persistence so saved reservations and QR boarding passes remain accessible offline. |
| NodeJS & npm | Used to manage project dependencies and run the local development server |
| Figma | Used for interface planning, wireframes, and visual design |
| Visual Studio Code | Used as the primary code editor |
| GitHub | Used for source code management, version control, collaboration, and project documentation |

Table 2: technologies and development tools used in this project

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


<img width="536" height="450" alt="image" src="https://github.com/user-attachments/assets/182b4856-16dd-492e-b8c8-30cd0c688e90" />

Fig 2: Login page for secure login

### 3.3 Schedule and Route Management

The application organizes shuttle information by campus and destination.

Students can select from the supported campus routes:
- Keele Campus
- Markham Campus
- Glendon Campus
- Residence

Shuttle departure information is displayed in an organized format to help students identify suitable departure times.

<img width="601" height="92" alt="image" src="https://github.com/user-attachments/assets/21a2f764-230a-46e8-a789-32cac5063df4" />

Fig 3: Filters for quick route selection

### 3.4 Reservation Management
The reservation component allows users to reserve available shuttle seats.

Its main functionality includes:
- Selecting an available shuttle.
- Reserving a seat.
- Updating available seat capacity.
- Displaying booking confirmation information.
- Providing pickup location details.
- Cancelling an existing reservation.

<img width="425" height="358" alt="image" src="https://github.com/user-attachments/assets/e796ed49-1a3a-455b-bf7e-27c988328190" />

Fig 4: Reservation page providing one click reservation

### 3.5 QR Code Generation
After a reservation is confirmed, the application generates a QR code associated with the booking.
The QR code acts as a digital boarding pass that users can retrieve through the application.
The QR functionality is designed to support convenient boarding pass access without requiring users to repeatedly complete the reservation process.

<img width="601" height="632" alt="image" src="https://github.com/user-attachments/assets/7d25a44e-f87a-4ffc-b614-6282e2de7c90" />

Fig 5: Offline boarding pass accessible even without Internet connectivity

### 3.6 Local Data Storage
The application uses browser LocalStorage to retain relevant reservation and QR code information.

This allows previously saved boarding passes to remain accessible when the device temporarily loses internet connectivity. LocalStorage provides client-side persistence, meaning the information is stored within the user's browser rather than a centralized database.

The stored information may include:
- Reservation details
- Selected shuttle route
- Departure information
- Generated QR code data
When a user returns to the application, previously saved reservation information can be retrieved from LocalStorage and displayed again.

This approach provides a convenient offline experience without requiring a separate database server. However, because the information is stored locally, it is specific to the browser and device being used.

## 4. Developer Documentation
### 4.1 Project Structure
The Shuttle Bus Visualizer is developed as a React web application. Its code is organized into components and supporting files to make the application easier to maintain and expand.

The project structure separates the user interface, application logic, styling, and supporting resources.

The main parts of the project include:
- Components: Reusable React components responsible for displaying individual interface elements.
- Pages: Main application screens, including the home dashboard and reservation-related interfaces.
- Assets: Images, icons, and other visual resources used throughout the application.
- Styles: CSS and Tailwind CSS styling used to maintain a consistent visual appearance.
- Application Logic: Handles route selection, shuttle information, reservation functionality, and QR code generation.
- Local Storage: Manages locally saved reservation and boarding pass information.

### 4.2 Installation and Setup
To run the Shuttle Bus Visualizer locally, developers need to have Node.js and npm installed on their computers.

The following steps describe the general setup process:
1. Clone the project repository from GitHub.
2. Open the downloaded project folder in Visual Studio Code.
3. Open the integrated terminal.
4. Install the required project dependencies.
5. Start the development server.

## 5. Known Issues & Future Improvements
### 5.1 Known Issues and Limitations
The Shuttle Bus Visualizer is designed as a lightweight application. As a result, certain limitations exist within its current architecture.

These include:
- Local Data Persistence: Reservation information is stored in browser LocalStorage rather than a centralized database. Information may not transfer between devices or browsers.
- Internet Dependency: Although previously saved QR boarding passes can be accessed offline, retrieving updated shuttle schedules and other external information may require an internet connection.
- No Live GPS Tracking: The application focuses on displaying scheduled departure information and does not provide live geographical tracking of shuttle buses.
- Limited Backend Functionality: The current architecture focuses on client-side functionality rather than a centralized reservation management system.
- Browser Compatibility: Application behaviour may vary depending on the browser and device being used.

### 5.2 Future Improvements
Several improvements could be introduced in future versions of the Shuttle Bus Visualizer.

Potential improvements include:
- Backend Integration: Introduce a centralized database to manage reservations, shuttle capacity, and user information.
- Real-Time Shuttle Tracking: Integrate live GPS information to allow students to monitor shuttle locations.
- Push Notifications: Notify users approximately 15 minutes before their reserved shuttle departure.
- User Preferences: Allow students to save their preferred campus routes and automatically display them when opening the application.
- Improved Offline Support: Expand offline functionality to include cached schedule information and other frequently accessed application content.
- Enhanced Accessibility: Continue improving keyboard navigation, screen reader compatibility, and visual accessibility.
- Authentication Improvements: Introduce a more complete user authentication system.

These improvements would help expand the application beyond its initial scope and provide a more comprehensive shuttle transportation experience.

## 6. Methodology & Outcomes
### 6.1 Development Methodology
The development of the Shuttle Bus Visualizer followed an iterative approach. The team began by identifying the problems students experience when accessing existing shuttle schedules and developed a proposed solution focused on simplicity, accessibility, and convenience.

The development process was divided into several stages.

**1. Requirements Analysis**

The team identified the primary users of the application and established their main requirements. These included viewing upcoming shuttle departures, checking pickup locations, reserving seats, cancelling reservations, and accessing boarding passes offline.

User stories and acceptance criteria were created to help define the expected application behaviour and prioritize important features.

**2. Interface Design and Prototyping**

Figma was used to plan the application's interface and establish a consistent visual design.

Wireframes and prototypes were created for the main application screens, including the signup page, login page, and shuttle dashboard.

The design emphasized a mobile-first layout, clear departure information, and visually distinct shuttle status indicators.

**3. Application Development**

The frontend was developed using React, JavaScript, CSS, and Tailwind CSS.

The application was organized into reusable components to make the interface easier to manage and maintain.

Development focused on implementing the main user interactions, including campus selection, shuttle departure displays, reservation functionality, and QR code boarding passes.

**4. Testing and Refinement**

The application was intended to undergo functional and usability testing to identify issues and improve the overall user experience.

Testing considerations included checking departure information, reservation interactions, QR code generation, offline boarding pass access, and responsive layouts.

Feedback and identified issues could then be used to refine the application.

### 6.2 Final Outcomes
The Shuttle Bus Visualizer was developed to provide York University students with a more convenient way to access shuttle transportation information.
The project focused on creating a centralized interface that reduces the need to navigate through complicated shuttle timetables.

The intended application outcomes include:
- A mobile-friendly interface for viewing shuttle information.
- Campus and route selection for supported York University locations.
- An organized display of upcoming shuttle departures.
- Clear departure status indicators and estimated arrival information.
- Seat reservation and cancellation functionality.
- Booking confirmations with pickup location details.
- QR code generation for digital boarding passes.
- LocalStorage support for retrieving previously saved boarding passes offline.

The project also established a foundation for future development through its component-based React architecture and proposed improvements.

### 6.3 Project Results
The project addresses the initial problem identified in the design proposal: students may have difficulty quickly locating shuttle departure information and accessing their boarding confirmations.
By bringing important shuttle information and reservation functionality into one interface, the application aims to make the process more straightforward.
The project also demonstrates how frontend technologies can be used to develop a practical solution to a transportation-related problem within a university environment.
The final implementation should be evaluated against the original user stories and acceptance criteria to determine which requirements have been fully completed and which require further development.

## 7. Reflection
### 7.1 Team Reflection
Throughout the development of the Shuttle Bus Visualizer, the team gained experience working collaboratively on a software development project.
The project required the team to coordinate different responsibilities, discuss design decisions, and work toward a shared application goal.
One important aspect of the project was translating the initial design proposal into a functional web application. This required consideration of both the application's visual appearance and its underlying functionality.
The team also gained experience using development tools such as GitHub, Visual Studio Code, and Figma. These tools helped organize the project, manage design decisions, and support collaboration.
Some of the main challenges involved coordinating development tasks, maintaining consistency between the design and implementation, and considering how the application should handle situations such as limited internet connectivity and changing shuttle availability.
Overall, the project provided valuable experience in teamwork, communication, problem-solving, and the software development process.

### 7.2 Individual Reflections
Each team member contributed to the project through different responsibilities and areas of development.

**Ayaan Ahmed – Developer**

Ayaan contributed to the development of the application and gained experience implementing the project using React and supporting frontend technologies. He also participated in project documentation.

**Muhammad Tahir – Designer**

Muhammad focused on interface design, visual consistency, and accessibility improvements. This included contributing to the application's layout, colour scheme, and overall user experience.

**Amaar Mingo – Scribe**

Amaar contributed by organising project documentation, recording meeting notes, and keeping user stories and specifications aligned throughout development, gaining experience in translating team discussion into clear technical documentation.

**Ugo Unachukwu – Reviewer**

Ugo contributed through pull request, functional verification, and edge-case testing, gaining experience in identifying usability and state-management issues early to maintain application reliability.

**Abonde Ndahayo – Coordinator**

Abonde's role was to facilitate team meetings, coordinate schedules and milestones, and help keep project tasks on track. This responsibility supported communication and organization throughout the project. Through this role, Abonde gained experience coordinating team activities, tracking progress, and helping members work toward shared deadlines.

### 7.3 Challenges and Lessons Learned
The project presented several learning opportunities related to frontend development and teamwork.

Some of the important lessons included:
- Component-Based Development: Using React components helps organize application functionality and makes interface elements easier to reuse.
- Responsive Design: Designing for mobile devices requires careful consideration of screen sizes, layouts, and accessibility.
- State Management: Interactive features such as seat reservations require application data to update consistently when users perform actions.
- Data Persistence: LocalStorage provides a practical way to retain information between sessions, although it has limitations compared to centralized databases.
- Version Control: GitHub helps team members collaborate, organize changes, and manage different versions of the project.
- Communication: Clear communication and task coordination are important for ensuring that team members understand their responsibilities and project requirements.

Overall, the project helped the team develop a better understanding of how software requirements, interface design, programming, and collaboration come together during application development.

## 8. References

Figma. (n.d.). _Figma_. Help.Figma.Com. Retrieved October 5, 2026, from 
https://help.figma.com/hc/en-us

GitHub. (2024). _GitHub.Com help documentation_. Docs.Github.Com. 
https://docs.github.com/en

MDN Contributors. (2023, September 25). _Javascript_. MDN Web Docs. 
https://developer.mozilla.org/en-US/docs/Web/javascript

Microsoft. (n.d.). _Getting started with visual studio code._ Code.Visualstudio.Com. Retrieved November 10, 2026, from https://code.visualstudio.com/docs/introvideos/basics

npm. (n.d.). NPM documentation. Docs.Npmjs.Com. Retrieved November 12, 2026, from https://docs.npmjs.com/

React. (2024). _Quick start._ React.Dev. https://react.dev/learn

Tailwind. (2025). _Installing with vite - installation_. Tailwind CSS. Tailwindcss.Com. 
https://tailwindcss.com/docs/installation/using-vite
