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

<img width="1316" alt="Screenshot 2025-04-28 at 10 57 06 PM" src="https://github.com/user-attachments/assets/7bc83d33-aece-49b0-96f7-404692e81f5f" />

2.History Document (subcollection to particular user)

<img width="1266" alt="Screenshot 2025-04-28 at 11 44 40 PM" src="https://github.com/user-attachments/assets/a2a989ec-c6f2-4995-b2a6-a6bdf67b92af" />

<img width="1267" alt="Screenshot 2025-04-28 at 11 44 51 PM" src="https://github.com/user-attachments/assets/8077ec0e-2689-440e-af39-6c731006818c" />


3.* Database before saving any new user login and picture history

![Screenshot 2025-04-28 at 4 55 27 PM](https://github.com/user-attachments/assets/6b9c21be-ea38-4f6b-bd56-82e4eb827e07)

* Database after saving new user and picture analysis

![Screenshot 2025-04-28 at 4 56 08 PM](https://github.com/user-attachments/assets/83fc83cf-ad24-48d5-a05b-2cb2de783290)

<img width="1263" alt="Screenshot 2025-04-28 at 11 45 04 PM" src="https://github.com/user-attachments/assets/3b8735e0-45c5-4703-8a12-4b06e88e0260" />


Add Code Snippets of Database

Save:

<img width="823" alt="Screenshot 2025-04-29 at 12 31 50 AM" src="https://github.com/user-attachments/assets/95220bd8-9a12-451a-85f7-d37c98eb40ca" />

Fetch:

<img width="918" alt="Screenshot 2025-04-29 at 12 32 06 AM" src="https://github.com/user-attachments/assets/87351580-5940-4dc7-a6eb-b87085fc6932" />

Delete:

<img width="875" alt="Screenshot 2025-04-29 at 12 32 19 AM" src="https://github.com/user-attachments/assets/4f64a4ed-70f7-44fe-ac5f-4ffcd539fd55" />

