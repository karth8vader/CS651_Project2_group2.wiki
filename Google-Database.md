We choose Firestore as the database for PicPlate due to its scalability, real-time data synchronization, and seamless integration with other Google Cloud services. Firestore’s NoSQL structure allows flexibility in storing and managing unstructured data, making it ideal for handling diverse user data such as images, metadata, and API responses.

## Part 1: Setting Up Firestore and Data Structure

1. Setting Up Google Firestore 
a. Create a Firebase Project:

* Go to [Firebase Console](https://console.firebase.google.com/)
* Create a New Project: Click on "Add Project" and follow the steps to create a new Firebase project.
* Enable Firestore Database:
>  * Go to the Firestore section from the Firebase Console and click on "Create Database".
> * Select "Start in test mode" to quickly set up Firestore. For production apps, you should set up rules to control access (more on this later).

b. Install Firebase SDK in Your App:
* Install Firebase SDK via npm (if you are using Node.js/React).
 ```bash
npm install firebase
```
* Generate Service Account Key
> * Go to: **Project Settings → Service accounts**
>  * Click **"Generate new private key"**
>  * A `.json` file (e.g., `serviceAccountKey.json`) will be downloaded
>  * Save it to your backend project root (do **not** commit this to GitHub)


* Configure Firebase: In your React app (or any frontend app), create a Firebase config file.
```bash
const admin = require('../firebase');

// Example: Get Firestore instance
const db = admin.firestore();

// Example: Use Cloud Storage
const bucket = admin.storage().bucket();
```
c. Data Structure
* Collection: ```userRecommendations```
* Document ID: Auto-generated
* Fields:
> * email: ```string```
> * picture: ```string```(Image string: base64 encoding)

## Part 2:Here's how the data for PicPlate is stored:
1.Users Document

![Screenshot 2025-04-28 at 4 45 24 PM](https://github.com/user-attachments/assets/96c6ac80-ca3c-45f1-a578-a44051f1f64a)


2.History Document (subcollection to particular user)

![Screenshot 2025-04-28 at 4 46 52 PM](https://github.com/user-attachments/assets/68f17f68-a8d2-4e79-b380-2a91f46d70d8)

![Screenshot 2025-04-28 at 4 51 09 PM](https://github.com/user-attachments/assets/ab02b871-4498-4611-84d9-83b9097ec5b7)


3.* Database before saving any new user login and picture history

![Screenshot 2025-04-28 at 4 55 27 PM](https://github.com/user-attachments/assets/6b9c21be-ea38-4f6b-bd56-82e4eb827e07)

* Database after saving new user and picture analysis

![Screenshot 2025-04-28 at 4 56 08 PM](https://github.com/user-attachments/assets/83fc83cf-ad24-48d5-a05b-2cb2de783290)

![Screenshot 2025-04-28 at 4 58 21 PM](https://github.com/user-attachments/assets/b8c531b1-8dd8-4962-a4b3-d49e98c3cb33)

Add Code Snippets of Database
