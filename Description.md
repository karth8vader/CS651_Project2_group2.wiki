## Introduction
PicPlate is a Single Page Application (SPA) designed to provide AI-powered mood-based food and restaurant recommendations to users based on the emotions, colors, and labels detected from their uploaded or selected photos.

By combining Google Photos API, Google Vision API, Google Vertex AI (Gemini models), and Google Firestore database, PicPlate delivers a seamless and highly personalized food discovery experience.
Users can sign in using their Google Photos account, select an image from their personal gallery, have the image analyzed for emotional tones and themes, and receive custom recipe suggestions along with recommended restaurants nearby.

## Scope of Work
1. User Authentication and Access
* Integrated Google OAuth 2.0 login for secure access.
* Users authenticate using Google Photos login flow.
* User access tokens are stored securely to retrieve photos and profile info.

2. Google Photos Integration
* Connected to the Google Photos API to fetch the user's top 20 photos.
* Displayed the fetched images in a dynamic, scrollable, and animated layout.

3. Image Analysis (Google Vision API)
* Analyzed selected photos using Vision API:
   - Label detection (objects, food, places)
   - Color analysis (dominant colors)
   - Emotion detection (facial expressions)
* These analyses form the foundation for customized food recommendations.

4. AI Recipe and Restaurant Suggestions (Vertex AI Gemini)
* Generated meal suggestions using Gemini models.
* Suggested local restaurants serving similar dishes, based on extracted dish names and user-provided zip code.

5. User History and Firestore Database
* Saved each analysis session (photo URL, recipe suggestion, restaurant suggestion) into Google Firestore.
* Provided the ability to view, expand, and delete saved search histories through a responsive UI.

6. Frontend UX Enhancements
* Developed beautiful animated backgrounds using GSAP.
* Responsive layouts with Bootstrap styling and custom CSS.
* Smooth modal transitions, floating images, and sectioned navigation.

## Future Scope
1. Food Delivery Integration : Connect with APIs like Uber Eats, DoorDash, or Grubhub to allow users to directly order recommended dishes.
2. Expanded Google Photos Access : Allow users to select albums or search inside Google Photos based on filters like places, faces, or objects.
3. Rating and Review System : Allow users to rate the suggested restaurants and improve the AI model's next recommendations.

## Conclusion
PicPlate demonstrates the power of integrating multiple Google Cloud APIs to create a unique, AI-driven, highly personalized web experience.
The application blends artificial intelligence, image recognition, cloud database storage, and modern web design to offer users a fun and meaningful way to discover food and dining options based on their moods.

This project lays a strong foundation for future enhancements that could extend the platform's capabilities, making PicPlate a real-world, scalable, and commercial product.

### Major code file Changes and it's functions
Backend
| File | Purpose |
|:--------|:--------|
| app.js | Main Express app server. Sets up routes (/api/photos, /api/vision, /api/gemini, /api/history, /api/auth). |
| bin/www | Entry point to run the backend server. Handles listening on a port (3001) and error handling. |
| firebase.js | Initializes Firebase Admin SDK using the service account. Connects to Google Firestore for storing user history. |
| routes/auth.js | Handles Google OAuth login. Saves basic user profile info (name, email) into Firestore. |
| routes/photos.js | Connects to the Google Photos API using user's access token. Fetches the user's first 20 photos. |
| routes/vision.js | Sends selected photos to Google Vision API for label detection, emotion detection, and color detection. Returns analyzed image data to frontend. |
| routes/gemini.js | Connects to Google Vertex AI (Gemini models). - /generate-recipe: Creates a mood-based recipe. - /generate-restaurants: Suggests restaurants based on dish and location. |
| routes/history.js | Handles user history. Allows saving a search (photo + recipe + restaurant suggestions) into Firestore. Also allows fetching and deleting history entries. |

Frontend
| File | Purpose
|:--------|:--------|
| src/pages/Home.js | Home page. Give the basic description of app and features used for this app.|
| src/pages/Login.js | Login page. Lets users sign in using Google Photos OAuth. After login, redirects to Profile page. Handles background animation using GSAP.|
| src/pages/Profile.js | Main user page after login. Displays: 1) User's Google Photos 2) Analyze selected photo 3) Generate recipe and restaurants 4) Save or delete history. Includes modals, tabs, and UI state handling. |
| src/components/Navbar.js | Reusable navigation bar at top of Login and Profile pages. |
| src/assets/images/ | Folder with background floating food images and Google Photos icon. Used for animations and UI design. |

## App Deployed URL
[PicPlate](https://picplate-login-app.wl.r.appspot.com/)