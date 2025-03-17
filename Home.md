1. **Project Title**:
PicPlate (AI-Powered Meal Planner)

2. **Objective**:
This project aims to create a Single Page Application (SPA) that allows users to upload any images from Pinterest/Google Photos, use the Google Vision API to identify the photo and blur the faces of the person, and leverage the Google Gemini API to suggest healthy recipes. The application will also enable users to have a suggestions of some healthy restaurant near their location.

3. **Features**:
User Features:
* User Authentication: Login via Google or email authentication.
* Image Upload: Users can upload images from their device or import from Pinterest Photos.
* Image Recognition (Google Vision API):
    * Detects person's face in the image.
* We will blur all the faces detected in the image
* Analysis (Google Gemini API):
    * Suggests healthy meal recipes based on environment of the photo.
    *  Recommends nearby healthy restaurants based on user location.
    * Generate the image of a food it suggests.

4. **System Architecture**:
Frontend: React.js (SPA) - Ensures a seamless, interactive user experience. 
Backend: Node.js with Express - Handles API requests and processes data. 
Database: Google Firestore - Stores user food logs, calorie data, and fitness goals. 
Deployment: Google Cloud Run or GAE (Google App Engine) - Scalable cloud hosting. APIs Used:
* Google Vision API: Identifies person's face from uploaded images.
* Google Gemini API: Provides a meal suggestion and restaurants nearby.

5.Workflows:
1. User logs in and connects their Pinterest account.
2. Retrieve images from the connected account.
3. Google Vision API identifies person's face in the image.
4. Blur the person's face and give the image to google gemini.
5. Google Gemini API suggests meal recipes.
6. Find and recommend healthy restaurants near user location.
7. Display recommendations in an interactive dashboard.
8. Data is stored in Firestore, allowing users to retrieve and compare past searches.


5. **Workflow**:
1.     User logs in and connects their Pinterest account.
2.     Retrieve images from the connected account.
3.     Google Vision API identifies person's face in the image.
4.     Blur the person's face and give the image to google gemini.
5.     Google Gemini API suggests meal recipes.
6.     Find and recommend healthy restaurants near user location.
7.     Display recommendations in an interactive dashboard.
8.     Data is stored in Firestore, allowing users to retrieve and compare past searches.
