# Online Meeting Platform

A web-based Online Meeting Platform designed to facilitate virtual communication and collaboration. This project focuses on **system analysis, design, and interface prototyping**, demonstrating how hosts and participants interact throughout the online meeting process.

The platform provides a structured meeting experience, covering user authentication, meeting creation, participant admission, real-time communication, and meeting management.

## 📌 Project Overview

The system allows registered users to create and manage online meetings while enabling participants to join through unique meeting invitations.

Hosts have control over meeting access and participant management, while participants can interact through the meeting interface.

The project demonstrates the system's functionality through UML diagrams and an interactive web-based interface prototype.

## ✨ Key Features

### User Management
- User login using registered email and password.
- Separate Host and Participant roles.
- Access to the platform based on user permissions.
<img width="2558" height="1599" alt="Screenshot 2026-12-01 145500" src="https://github.com/user-attachments/assets/df155bf2-83b2-4f85-aa6b-c4e667bed6b2" />


### Meeting Management
- Create meetings with a title, date, time, and duration.
- Generate a unique Meeting ID.
- Generate shareable meeting invitation links.
- Join meetings using an invitation link.
<img width="2558" height="1599" alt="Screenshot 2026-12-01 145510" src="https://github.com/user-attachments/assets/097dde9c-6f5c-4b56-8759-f198029172ae" />



### Participant Management
- Waiting room for incoming participants.
- Host approval before participants enter the meeting.
- Ability to mute participants.
- Ability to remove participants.
- Control participant access.
<img width="2558" height="1356" alt="Screenshot 2026-12-01 150032" src="https://github.com/user-attachments/assets/6e760b12-44af-434a-86f9-3752be21c2dd" />

### Meeting Room
- Audio and video communication interface.
- Real-time text chat interface.
- Screen-sharing interface.
- Microphone and camera controls.
<img width="2558" height="1599" alt="Screenshot 2026-12-01 145516" src="https://github.com/user-attachments/assets/358373ce-bf0c-46da-932f-ba0341df5fd0" />
<img width="2558" height="1599" alt="Screenshot 2026-12-01 145539" src="https://github.com/user-attachments/assets/023834ed-a37e-466b-82c8-442c5ec6c2ea" />


### Meeting Records
- End meetings for all participants.
- Record meeting start and end times.
- Maintain participant information.
<img width="579" height="1247" alt="Screenshot 2026-12-01 150050" src="https://github.com/user-attachments/assets/aa62a032-478e-4e51-aa5d-7c7e45e1e818" /> <img width="2544" height="1354" alt="Screenshot 2026-12-01 150109" src="https://github.com/user-attachments/assets/1904bbf0-83c2-4e2c-9885-2270eb46d9ad" />



## 🔄 System Workflow

The platform follows a structured workflow:

1. **Authentication:** A registered user logs into the platform.
2. **Meeting Creation:** The host creates a meeting by entering its details.
3. **Invitation:** The system generates a unique Meeting ID and invitation link.
4. **Joining:** Participants access the meeting through the invitation link.
5. **Waiting Room:** Participants wait for host approval.
6. **Meeting Session:** Approved participants enter the meeting room and access its communication features.
7. **Participant Control:** The host manages participants and their permissions.
8. **Meeting Termination:** The host ends the meeting for everyone, and the system saves the meeting details.

## 📐 System Design & UML Diagrams

The project uses UML diagrams to describe the system's structure, behavior, and interactions.

### Use Case Diagram

Illustrates the interactions between the Host, Participant, and Online Meeting Platform.

![Use Case Diagram](Diagrams/Use%20Case%20Diagram.drawio.png)

### Misuse Case Diagram

Identifies potential misuse scenarios and security-related threats associated with the platform.

![Misuse Case Diagram](Diagrams/Misuse%20Case%20Diagram.png)

### Sequence Diagram

Illustrates the sequence of interactions between users and the system throughout the meeting lifecycle.

[View Sequence Diagram (PDF)](Diagrams/sequence_diagram_final-2cc56dc1-2cc56dc1-9b5d-4a70-9a8e-2cc56dc1.pdf)

## 🖥️ Interface Prototype

The project includes an interactive web-based interface prototype designed to demonstrate the main user journeys and meeting interactions.

**Technology Stack:**
- HTML5
- CSS3
- JavaScript
- 
## 📁 Repository Structure

```text
Online-Meeting-Platform-/
│
├── Diagrams/
│   ├── Use Case Diagram.drawio.png
│   ├── Misuse Case Diagram.png
│   └── sequence_diagram_final-2cc56dc1.pdf
│
├── Documentation/
│
├── Interface/
│   └── online_meeting_platform.html
│
└── README.md
```

## 🎯 Project Objectives

- Analyze and design an online meeting management system.
- Identify the interactions between hosts, participants, and the platform.
- Model system functionality using UML diagrams.
- Design an intuitive interface for online meeting interactions.
- Demonstrate the proposed system workflow through an interactive prototype.

## ⚠️ Project Scope

This repository represents a system analysis and design project supported by a frontend interface prototype. The interface demonstrates the intended user experience and system workflows; it should not be considered a production-ready conferencing service with a complete backend infrastructure.

## 👥 Contributors

Add the project team members here.

---

**Project:** Online Meeting Platform  
**Repository:** [GitHub](https://github.com/ahmed17107/Online-Meeting-Platform-)
