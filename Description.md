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
