We choose Firestore as the database for PicPlate due to its scalability, real-time data synchronization, and seamless integration with other Google Cloud services. Firestore’s NoSQL structure allows flexibility in storing and managing unstructured data, making it ideal for handling diverse user data such as images, metadata, and API responses.

## Part 1: Setting Up Firestore and Data Structure

1. Setting Up Google Firestore 
a. Create a Firebase Project:

* Go to [https://console.firebase.google.com/u/0/](Firebase Console)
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
