## B. Architecture

### Purpose  
This section outlines the structural design of the **SquadUp** application, highlighting the interaction between the frontend and backend components. The architecture is designed to be scalable, responsive, and real-time, enabling users to create and join pickup games with ease.

---

### Architecture Diagram  
A simplified view of the architecture:

![architectureFlowchart](https://github.com/user-attachments/assets/a69f63ef-6f6e-4fd5-8425-556f625bc75c)


---

### Frontend Architecture  

The frontend is built using **FlutterFlow** for rapid UI design and **Flutter** for adding advanced customizations and features not natively supported by FlutterFlow.

**Key components:**
- **UI Layer:** Created primarily with FlutterFlow’s visual editor and exported into Flutter code.
- **Custom Flutter Logic:** Written in Dart for features that require more control or aren't supported by FlutterFlow.
- **Navbar:** Managed using Flutter’s `Navigator` system.
- **Gamecard:** To post the games.
- **Google Maps API Integration:** Allows users to pick a location for their pickup games.
- **CreateChat:** Component to invite users to messages.


---

### Backend Architecture  

The backend is entirely managed through **Firebase**, enabling real-time data handling and simplified deployment without managing a traditional server.

**Key components:**
- **Firebase Authentication:** Manages user sign-in and identity securely.
- **Cloud Firestore Database:** Stores all user information, game sessions created, and chat messages.
  - `users` collection – stores profile info and game history
  - `created_games` collection – stores game details (type, location, time, players)
  - `chats_messages` collection – stores real-time chat data
  - `chat` collection – stores real-time chat data


