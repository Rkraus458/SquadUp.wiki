# Backend Services

## Purpose
Detail the configuration and usage of various backend services integrated into the SquadUp app to support core functionality, user management, and performance tracking.

---

## Authentication

- SquadUp uses **Firebase Authentication** to manage user accounts.
- Supports both **email/password** login and **Google Sign-In**.
- User credentials are securely managed by Firebase.
- Firebase handles session management and token-based access control.
- Custom Firebase rules restrict access to authenticated users only, based on user ID or resource ownership.

---

## Cloud Functions

- Custom **Google Cloud Functions** are used to extend backend logic and interface with external APIs.
- Deployed using Firebase CLI and hosted via Google Cloud Run.
- Main functions include:
  - `findNearbySportsFields`: Triggered by a POST request, queries nearby sports fields using coordinates and sport type.
  - `fourSquarePlaces`: Triggered by a GET request, retrieves sports courts using Foursquare’s API based on location and category.
- Cloud Function code is documented inline using JSDoc comments and organized in modular Node.js scripts.
- Functions are stateless and respond to HTTPS triggers only.

---

## Database Security

- Firebase Firestore is used as the primary database.
- Security rules are written in the Firebase console under the **Firestore Rules** tab.
- Rules enforce:
  - Read/write access only for authenticated users.
  - Users can only access or modify their own documents.
  - Data validation rules ensure data integrity and structure.

---

## Metrics / Analytics

- **Firebase Analytics** is used to track user behavior and measure the performance of key app features.
- These metrics help guide product decisions, feature improvements, and UX enhancements.

### Key Events Tracked:

- **Signup Rate**:  
  - Measures the ratio of users who create accounts compared to total app downloads.  
  - Important for evaluating onboarding effectiveness and potential guest-to-user conversion.

- **User Engagement**:
  - **Daily Active Users (DAU)**: Tracks daily usage.
  - **Game Sign-Up Rate**: Measures how often users sign up for games.
  - **Messages Sent**: Tracks how actively users engage in chat.

- **Games Created**:  
  - Logged when the "Create Game" button is successfully used.  
  - Indicates usage of the app's core feature and user interest in organizing events.

- **Retention Rate**:  
  - Measures how many users return to the app after a defined period (e.g., 7 or 30 days).  
  - Formula: `(Returning users ÷ Total users in cohort) × 100`

- **Game Join Rate**:  
  - Compares games joined vs. games created.  
  - Reflects user engagement and interest in participating in existing events.

---

## A/B Testing

- A/B testing has been conducted using **Firebase A/B Testing** and **Remote Config**.
- A past test included toggling different background styles to assess user preference and visual appeal.
- Metrics used included session duration, screen views, and user retention.
- No active tests are currently running.

---

## Remote Configuration

- Remote Config has been **deployed in the past** to support A/B testing (e.g., background styling).
- Currently, Remote Config is not active in the production app.
- The infrastructure is available for future use to toggle UI elements or roll out features without requiring an app update.

---

## Other Services Used


- **Google Cloud Console** is used to manage API keys, usage quotas, and billing for integrated APIs (e.g., Maps and Places).

---

