# Proposal for Project 2 (CS651 - WebSystems)
## # Group Members
* Aditi Bhate
* Karthikeyan Vijayaraj
* Arnav Saraf

## 1. **Project Title**:
PicPlate - AI-Powered Mood-Based Recipe & Restaurant Recommender

## 2. **Objective**:
This project aims to create a Single Page Application (SPA) that allows users to upload images from Google Photos. The application will use the Google Vision API to identify faces, emotions, and dominant colors in the image, blur faces for privacy, and leverage the Google Gemini API to suggest mood-based healthy recipes and recommend nearby healthy restaurants.

## 3. **Features**:
User Features:
* **User Authentication**: Login via Google Photos.
* **Image Upload**: Users can upload images from their Google Photos Account.
* **Image Recognition (Google Vision API)**:
    * Detects faces, emotions (joy, sorrow, anger, etc.), and dominant colors in the image.
    * Blurs detected faces for privacy.
* **Analysis (Google Gemini API)**:
    * Suggests healthy meal recipes based on the identified emotions or colors and user location.
    * Recommends nearby healthy restaurants based on user location.
    * Generate the image of a food it suggests.

## 4. **System Architecture**:
* **Frontend**: React.js (SPA) - Ensures a seamless, interactive user experience. 
* **Backend**: Node.js with Express - Handles API requests and processes data. 
* **Database**: Google Firestore - Stores user search logs, including image analysis results, Gemini recommendations, and user preferences.
* **Deployment**: Google Cloud Run or GAE (Google App Engine) - Scalable cloud hosting. 
* **APIs Used**:
  * **Google Vision API**: Identifies faces, emotions, and colors from uploaded images.
  * **Google Gemini API**: rovides mood-based recipe suggestions and restaurant recommendations.

## 5. **Workflows**:
1) User logs in and connects their Google account.
2) Retrieve images from the connected account.
3) Google Vision API identifies faces, emotions, and dominant colors in the image.
4) Adds a black box over detected faces.
5) Pass the image, emotion/color data, and user location to Google Gemini API.
6) Google Gemini API suggests mood-based meal recipes and restaurant recommendations.
7) Google Gemini generates the image of the food it suggests.
8) Store the image analysis results, Gemini recommendations, and user location in Firestore.
9) Display recommendations in an interactive dashboard, including past search history.

![Blank diagram](https://github.com/user-attachments/assets/b308f584-f532-42fe-859f-20edbf1f66c7)

## App Deployed URL
[PicPlate](https://picplate-login-app.wl.r.appspot.com/)