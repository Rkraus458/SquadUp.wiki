# F. API Documentation

## Purpose
Document the Web APIs and custom cloud functions used by the SquadUp app, including endpoints, request methods, and data formats used for communication between the frontend and backend.

## API Endpoints

- `findNearbySportsFields` (POST): Returns a list of nearby sports fields based on the user's selected sport and geographic location.
- `NearbyPlaces` (GET): Uses the Google Places API to retrieve nearby parks or recreational areas based on user location and search keyword.
- `cordsToAddress` (GET): Converts GPS coordinates into a human-readable address using the Google Geocoding API.
- `addressToCords` (GET): Converts a user-entered address into latitude and longitude coordinates via the Google Geocoding API.
- `fourSquarePlaces` (GET): Retrieves sports courts or venues using Foursquare category data based on location and category filters.

## Request and Response Formats

- All API calls use `application/json` for request and response content.
- POST requests include a JSON body containing user inputs or search filters.
- GET requests use query parameters such as `lat`, `lng`, `keyword`, `address`, or `categories`.
- Responses are in JSON format and typically return structured location data including names, addresses, coordinates, and distances.
- Variables used in API calls are dynamically set within the app based on user input or state.

## Authentication

- Google APIs (Places and Geocoding) require an API key. These keys are stored securely in environment variables and restricted via Google Cloud Console using domain whitelisting and usage quotas.
- Custom cloud functions (such as `findNearbySportsFields` and `fourSquarePlaces`) handle their own authentication internally if they interface with external services (e.g. Foursquare), and no sensitive credentials are exposed to the frontend.
- For user authentication, SquadUp uses Firebase Authentication. Users can log in with built-in email/password authentication or optionally sign in using Google OAuth. Firebase manages session tokens and user identity securely across the app.
