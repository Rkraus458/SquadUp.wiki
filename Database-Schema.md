
# Firestore Data Model

This section outlines the structure of key Firestore collections used in the **SquadUp** app, including the `users`, `chats`, and `chats_messages` collections.

---

## `users` Collection (Summary)

Stores individual user profiles and account information.

- **email**: User's email address (used for login/identity).
- **display_name**: Public display name or username.
- **photo_url**: Path to the user's profile image.
- **uid**: Unique identifier tied to Firebase Authentication.
- **created_time**: Timestamp indicating when the user account was created.
- **first_name**: User's given name.
- **last_name**: User's family name.
- **city**: User's current city of residence.
- **state**: U.S. state or regional equivalent.
- **birthday**: User's date of birth.

---

## `chats` Collection (Summary)

Manages chat sessions between users.

- **users**: List of document references to user profiles involved in the chat.
- **created_users**: Document reference to the user who initiated the chat.
- **last_message**: The most recent message sent in the chat.
- **last_message_datetime**: Timestamp of when the last message was sent.
- **created_datetime**: Timestamp indicating when the chat was created.
- **unread_users**: List of user references who have not yet read the last message.

---

## `chats_messages` Collection (Summary)

Stores individual messages within chat sessions.

- **chat_ref**: Reference to the parent chat document in the `chats` collection.
- **message**: The text content of the message.
- **datetime**: Timestamp of when the message was sent.
- **created_by**: Reference to the user who sent the message.
