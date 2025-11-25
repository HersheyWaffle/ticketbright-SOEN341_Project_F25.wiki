## Welcome to TicketBright wiki!
Welcome to the official wiki for TicketBright, a ticketing system for discovering and purchasing event tickets.  
This project is developed by the SOEN341 TicketBright team for the Fall 2025 semester.

## Objective

The objective of the project is to:
- Gain hands-on experience with software development principles.
- Follow Agile Scrum methodology in a 10-week software development project.
- Completed four iterative sprints focused on incremental feature delivery.
- Team collaboration using Agile practices such as sprint planning, iteration reviews, and continuous improvement.
- Get familiar with GitHub for distributed version control, access control, issue tracking, feature requests, task management, CI, and wikis.


## Project Overview
TicketBright is a web application designed to simplify the event discovery and ticket purchasing process.  
It allows users to browse a wide variety of events, view detailed information, and securely purchase tickets.  
The application supports three main user roles (students, organizers, administrators) and provides specific features for each role. 

## Features
### For Students
- **Event Discovery**
  - Browse and search for events using filters such as date, category, and organization.
- **Event Management**
  - Save events to personal calendar.
  - Claim free or paid tickets seamlessly.
  - Receive a digital ticket with a unique QR code for check-in at the venue.

### For Organizers
- **Event Creation**
  - Enter detailed event information (title, description, date/time, location, ticket capacity, ticket type).
- **Event Analytics**
  - Access dashboards showing ticket sales, attendance rates, and remaining capacity.
- **Tools**
  - Export attendee lists as CSV files.
  - Validate tickets using an integrated QR scanner (QR code upload or simple file-based input).

### For Administrators
- **Platform Oversight**:
  - Approve or reject organizer accounts.
  - Moderate event listings to ensure compliance with university policies.
- **Analytics**:
  - View global platform statistics, including total events hosted, tickets issued, and attendance trends.
- **Management**:
  - Manage organizations, assign roles, and oversee platform usage.

### Additional Feature
  - A chat system is added to the event where students and organizers can discuss, network, and share interests to the event.

## Technology Stack
- Frontend: HTML, CSS and JavaScript 
- Backend: Node.js with Express
- Database: SQLite
- Version Control: GitHub
- Development Approach: Agile Scrum

## Architecture and UML Class Diagram
Overall Architecture:
![TicketBright Overall Architecture](https://github.com/HersheyWaffle/ticketbright-SOEN341_Project_F25/blob/6318933c20c780b7677597968ea79251f31deb8d/Diagrams/Block%20Diagram.png?raw=true)  

UML Class Diagram:
![UML Class Diagram](https://github.com/HersheyWaffle/ticketbright-SOEN341_Project_F25/blob/858ebf67f7736db2fe3d4c610cedb904c983be89/Diagrams/UML%20Class%20Diagram%20.png?raw=true)