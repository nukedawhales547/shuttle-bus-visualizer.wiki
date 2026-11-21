	 	  
	 	 	 	

# **Project Update Template — CSSD1161**

Instructions: Fill and complete one copy of this document (in GitHub /docs/updates and publish to wiki) each week or maintain a running copy and update the Week sections below. Keep links accessible to the TA (public or add as collaborator).

## **Cover Info**

• Team name: Devs-On-The-Go

• Project title: Shuttle Bus visualizer 

• Members (names & emails): 

- Ayaan Ahmed — [ayaan27@my.yorku.ca](mailto:ayaan27@my.yorku.ca)  
- Amaar Mingo — [amaarm13@my.yorku.ca](mailto:amaarm13@my.yorku.ca)  
- Ugo Unachukwu — [ugouna@my.yorku.ca](mailto:ugouna@my.yorku.ca)  
- Abonde Ndahayo — [abonde09@my.yorku.ca](mailto:abonde09@my.yorku.ca)  
- Muhammad Tahir — [shujah08@my.yorku.ca](mailto:shujah08@my.yorku.ca)

• Update \#: 9  \| Date: 2026-11-20 

## **Topic:** MVP Frontend Prototype Completion, Offline QR Caching and Usability Testing Prep

At‑a‑glance:

| Overall Status | % Complete This Week | Top Risk (one line) | Ask For Ta/Instructor |
| ----- | ----- | ----- | ----- |
| On Track | 85% | Ensuring seamless client-side QR rendering across different mobile browser caches during offline testing	 | n/a |

What we shipped/completed this week:

* Built and tested the interactive frontend prototype featuring the dark mode UI(\#121212 / \#2A1215 / \#E31837), live arrival countdown timers, and single-tap campus route filtering (Keele, Markham, Glendon, Residence 38).  
* Implemented one-tap seat reservation logic with dynamic capacity updates, booking confirmation models with pickup spot details, and reservation cancellation.  
* Engineered client-side localStorage persistence alongside an HTML5 QR code generator to support instant offline boarding pass access without WI-FI or cellular data.  
* Finalized the Team Design Document specifications, including UI style guides, keyboard/focus accessibility rules, and microcopy.

Evidence & Links (paste URLs):

* **GitHub Repository:** [https\://github.com/ugouna/shuttle-bus-visualizer](https://github.com/ugouna/shuttle-bus-visualizer)  
* **Project Wiki:** [https\://github.com/ugouna/shuttle-bus-visualizer/wiki](https://github.com/ugouna/shuttle-bus-visualizer/wiki)   
* **Design Documentation:** [https\://github.com/ugouna/shuttle-bus-visualizer/tree/main/docs/design](https://github.com/ugouna/shuttle-bus-visualizer/tree/main/docs/design)

![][image1]

![][image2]

Decisions made (owner, date):

* Adopted a client-side localStorage \+ \<canvas\> QR architecture so students can retrieve boarding passes completely offline without backend database latency (Ayaan Ahmed, 2026-11-18)  
* Standardized status badges across departure tiles (Arriving Now in green, Upcoming highlighted, Scheduled default) to match the finalized Figma wireframes (Muhammand Tahir / Ayaan Ahmed, 2026-11-17)  
* Confirmed serialized pull request reviews before merging frontend build files into main (Ugo Unachukwu / Abonde Ndahayo, 2026-11-19)

Challenges & risks (severity, mitigation):

* Browser Storage & Offline Cache Consistency (Low-Medium): Different mobile browsers handle local storage limits and page reloads differently when offline. Mitigation: Added a built in online/offline status toggle in the prototype header to stress test offline ticket retrieval and verified fallback rendering.  
* Simulated vs Live Shuttle Data (Low): Real time GPS feeds from York University shuttles are unavailable for the MVP. Mitigation: Structured modular schedule data arrays in Javascript so live API endpoints can easily replace mock schedules in future iterations. 

Plan for next week (task → owner → due date):

* Push finalized frontend prototype code to the main repository and deploy via Github Pages \- Ayaan Ahmed \- 2026-11-23  
* Conduct final 3 participant usability test script (end-to-end booking and offline QR check in under 60 seconds) and log results \- Ugo Unachukwu & Amaar Mingo \- 2026-11-25  
* Audit keyboard navigation, focus rings, and screen reader aria-label tags across all screens \- Muhammad Tahir \- 2026-11-26  
* Assemble final demo slide deck and presentation script ahead of the December 1 demo \- Abonde Ndahayo & Full team \- 2026 \-11-27
![Image 1](<Screenshot 2026-11-20 211815.png>)
![Image 2](<Screenshot 2026-11-20 211826.png>)