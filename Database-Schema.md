#  Database Schema

## Purpose

Detail the structure of the Firestore database used in the SquadUp app, including collections, document fields, data types, and relationships. This schema ensures consistency in backend development, debugging, and data modeling.

---

## Database Diagram



![chats_messagesFlowchart](https://github.com/user-attachments/assets/09e4d66e-7128-4b34-a980-0d11981d110f)
![chatsFlowchart](https://github.com/user-attachments/assets/21e8eca2-ec0b-4def-84ac-8c12f3c51bac)
![usersFlowchart](https://github.com/user-attachments/assets/7c1ba6ff-dac2-401d-abd7-d86a24a049f6)


## Collections and Documents

### `users` Collection (Summary)

Stores individual user profiles and account information.

- **email**: `String` — User's email address (used for login/identity).
- **display_name**: `String` — Public display name or username.
- **photo_url**: `String` — Path to the user's profile image.
- **uid**: `String` — Unique identifier tied to Firebase Authentication.
- **created_time**: `Timestamp` — Time when the user account was created.
- **first_name**: `String` — User's given name.
- **last_name**: `String` — User's family name.
- **city**: `String` — User's current city.
- **state**: `String` — State or province.
- **birthday**: `Timestamp` — Date of birth.

---

### `chats` Collection (Summary)

Manages chat sessions between users.

- **users**: `Array<DocumentReference>` — List of user references participating in the chat.
- **created_users**: `DocumentReference` — Reference to the user who started the chat.
- **last_message**: `String` — Most recent message text.
- **last_message_datetime**: `Timestamp` — Time of the last message.
- **created_datetime**: `Timestamp` — Time the chat was created.
- **unread_users**: `Array<DocumentReference>` — List of users who haven't read the last message.

---

### `chats_messages` Collection (Summary)

Stores individual messages within chat sessions.

- **chat_ref**: `DocumentReference` — Link to the parent `chats` document.
- **message**: `String` — Text content of the message.
- **datetime**: `Timestamp` — When the message was sent.
- **created_by**: `DocumentReference` — User who sent the message.

---

## Fields and Data Types

| Collection        | Field                | Data Type             | Description                                      |
|-------------------|----------------------|------------------------|--------------------------------------------------|
| `users`           | `email`              | `String`               | Email used for login and identity                |
|                   | `display_name`       | `String`               | Public-facing username                           |
|                   | `photo_url`          | `String`               | Profile image URL                                |
|                   | `uid`                | `String`               | Firebase Authentication UID                      |
|                   | `created_time`       | `Timestamp`            | Account creation time                            |
|                   | `first_name`         | `String`               | First name                                       |
|                   | `last_name`          | `String`               | Last name                                        |
|                   | `city`               | `String`               | City of residence                                |
|                   | `state`              | `String`               | State or region                                  |
|                   | `birthday`           | `Timestamp`            | Date of birth                                    |
| `chats`           | `users`              | `Array<DocumentRef>`   | List of participating users                      |
|                   | `created_users`      | `DocumentReference`    | Chat creator                                     |
|                   | `last_message`       | `String`               | Latest message                                   |
|                   | `last_message_datetime` | `Timestamp`         | When the last message was sent                   |
|                   | `created_datetime`   | `Timestamp`            | Chat creation time                               |
|                   | `unread_users`       | `Array<DocumentRef>`   | Users who haven't read the last message          |
| `chats_messages`  | `chat_ref`           | `DocumentReference`    | Reference to the chat this message belongs to    |
|                   | `message`            | `String`               | Message content                                  |
|                   | `datetime`           | `Timestamp`            | When the message was sent                        |
|                   | `created_by`         | `DocumentReference`    | Sender of the message                            |

---

## JSON Schema (305Soft Standard)

### `users` Document (example)
```json
{
  "email": "example@email.com",
  "display_name": "hooper_joe",
  "photo_url": "https://.../profile.jpg",
  "uid": "user_abc123",
  "created_time": "2024-06-01T12:00:00Z",
  "first_name": "Joe",
  "last_name": "Smith",
  "city": "Providence",
  "state": "RI",
  "birthday": "2001-08-21T00:00:00Z"
}
