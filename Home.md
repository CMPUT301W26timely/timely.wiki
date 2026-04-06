# ## 🎯 Event Lottery System
<p align="center">
  <img width="250" alt="image -1" src="https://github.com/user-attachments/assets/0d0d4f3d-6477-4887-9845-9e7864fdb950" />
</p>
# 🎯 Event Lottery System Application

## 📖 Description
The Event Lottery System Application is a mobile application designed to allow users to sign up for events at community centres that are popular and tend to fill up quickly. The goal of this system is to ensure fairness and accessibility for all users, including those who may have limitations such as work schedules or disabilities, by removing the need to constantly refresh a webpage to secure a spot.

The system uses a lottery-based approach. For example, if an organizer is hosting swimming lessons for 20 participants, they can open registration for a fixed period, such as one week. During this time, users can join a waiting list. Once the registration period ends, the system randomly selects participants and notifies them. If selected users decline, replacement participants are drawn from the remaining pool. Organizers can monitor progress and manage the final list of attendees.

This approach ensures that all interested users have an equal opportunity to participate, without time pressure, thereby improving accessibility and fairness.

---

## ⚙️ Features

### Pooling System
The application provides a pooling system that allows organizers to select participants randomly from a waiting list of interested entrants.

### QR Code Scanning
Entrants can scan a QR code to view event details and join the waiting list directly through the application.

### Firebase Integration
The system uses Firebase to store event details, manage attendee lists, and provide real-time updates on event participation and check-in status.

### Multi-User Interaction
The application supports multiple user roles, including entrants, organizers, and administrators, each with specific permissions and functionalities.

### Image Upload
Organizers are able to upload event poster images to provide visual information and improve user engagement.

### Geolocation Verification
The system can optionally verify the location of users when they join a waiting list, ensuring that they meet location-based requirements.

---

## 🎭 Scenario

### Scenario 1
A user wants to sign their partner up for swimming lessons. They visit a local recreation centre and find beginner swimming lessons available. They scan the QR code and see that registration is open for two more days. They join the waiting list. After registration closes, the system performs the lottery, but the user is not selected. They are notified that they were not chosen initially but may still have a chance if someone declines. However, no spots become available.

### Scenario 2
An organizer creates an interpretive dance class focused on teaching safety basics. The organizer sets the class schedule, registration period, price, and capacity. After publishing the event, it becomes visible to users, and a QR code is generated. Users can then join the waiting list and view event details.

### Scenario 3
A user wants to sign their partner up for piano lessons. They browse events, scan a QR code, and join the waiting list. After the registration period ends, the system selects participants, and the user is notified that they have been chosen.

---

## 👥 Actors

### Entrant
An entrant is a user who expresses interest in an event by joining its waiting list.

### Organizer
An organizer is responsible for creating and managing events, including selecting participants and communicating with entrants.

### Administrator
An administrator manages the overall system, including removing inappropriate content and overseeing platform activity.

---

## 📚 Glossary

- **QR Code**: A scannable code used to access event details through the application.  
- **Entrant**: A user who joins a waiting list to express interest in an event.  
- **Waiting List**: A collection of entrants interested in a specific event.  
- **Signing Up**: Accepting an invitation to participate in an event after being selected.  
- **Profile**: A screen that contains a user’s personal information.  
- **Choosing**: The process of randomly selecting entrants from the waiting list.  
- **Event**: Includes details such as name, description, time, location, registration period, and participants.

---

## 🧑‍💻 User Stories

### Entrant
- As an entrant, I want to join the waiting list for a specific event.  
- As an entrant, I want to leave the waiting list for a specific event.  
- As an entrant, I want to view a list of available events.  
- As an entrant, I want to filter events based on availability and capacity.  
- As an entrant, I want to search for events using keywords.  
- As an entrant, I want to combine search and filtering to refine results.  
- As an entrant, I want to provide and update my personal information.  
- As an entrant, I want to view my event history.  
- As an entrant, I want to delete my profile if I no longer wish to use the app.  
- As an entrant, I want to receive notifications when I am selected or not selected.  
- As an entrant, I want to opt out of notifications.  
- As an entrant, I want another chance if a selected user declines.  
- As an entrant, I want to accept or decline invitations.  
- As an entrant, I want to view the number of people on the waiting list.  
- As an entrant, I want to understand the lottery selection process.  
- As an entrant, I want to interact with private event invitations.  
- As an entrant, I want to view event details using QR codes.  
- As an entrant, I want to sign up directly from event details.  
- As an entrant, I want to be identified using my device instead of login credentials.  
- As an entrant, I want to comment on events and view other comments.  
- As an entrant, I want to receive co-organizer invitations.  

---

### Organizer
- As an organizer, I want to create public and private events.  
- As an organizer, I want to generate QR codes for events.  
- As an organizer, I want to invite specific users to private events.  
- As an organizer, I want to set registration periods.  
- As an organizer, I want to view and manage waiting lists.  
- As an organizer, I want to view entrant locations on a map.  
- As an organizer, I want to enable or disable geolocation requirements.  
- As an organizer, I want to limit the number of entrants.  
- As an organizer, I want to upload and update event posters.  
- As an organizer, I want to notify selected entrants.  
- As an organizer, I want to control the lottery selection size.  
- As an organizer, I want to draw replacement entrants when needed.  
- As an organizer, I want to manage selected, cancelled, and final participant lists.  
- As an organizer, I want to export participant data.  
- As an organizer, I want to send notifications to different groups.  
- As an organizer, I want to manage comments.  
- As an organizer, I want to assign co-organizers.  

---

### Administrator
- As an administrator, I want to remove events, profiles, and images.  
- As an administrator, I want to browse events, profiles, and uploaded images.  
- As an administrator, I want to remove organizers who violate policies.  
- As an administrator, I want to review notification logs.  
- As an administrator, I want to act as an organizer or entrant if needed.  
- As an administrator, I want to remove inappropriate comments.  

---

## 🌟 WOW Factor
The application may include additional features such as:
- A calendar view of events  
- An advanced commenting system with replies and reactions  
- A map displaying nearby events  
- A carousel-based user interface  
- Personalized recommendations  
- Accessibility enhancements  
- A messaging system  
- Downloadable confirmation tickets in PDF format  
# ## 👥 Team