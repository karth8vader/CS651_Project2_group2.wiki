PicPlate uses the Google Photos API to allow users to sign in with their Google account and fetch their personal photos securely. These photos are later analyzed by Google Vision and Gemini AI models to recommend recipes and restaurants.

## Google API Console Setup
To connect Google Photos API with the PicPlate application, the following steps were followed:
1. Create a Project
> * Go to [Google Console](https://console.cloud.google.com/welcome?organizationId=563623475875)
> * Create a new project named PicPlate (or your desired name).

2.Enable Required APIs
> * Navigate to APIs & Services > Library.
> * Enable the following APIs:
>    - Google Photos Library API, OAuth 2.0 API (built-in),People API (optional, if you want more profile info)

3.Configure OAuth Consent Screen
> * Go to APIs & Services > OAuth consent screen.
> * Choose External (for public apps).
> * Fill out the required App Info (app name, support email, logo optional).
> * Add Scopes:
>    - https://www.googleapis.com/auth/photoslibrary.readonly
>    - https://www.googleapis.com/auth/userinfo.email
>    - https://www.googleapis.com/auth/userinfo.profile
> * Add Test Users (your own Google account email).

4.Create OAuth Credentials
> * Go to APIs & Services > Credentials.
> * Click Create Credentials > OAuth Client ID.
> * Application Type: Web Application
> * Set Authorized JavaScript Origins:
>     - Your production frontend URL
> * Set Authorized Redirect URIs
You will get:
> * Client ID
> * Client Secret
Save these safely.

## How App Connects to Google Photos
In PicPlate, connection is implemented using:
* @react-oauth/google library for React frontend.
```bash
npm install @react-oauth/google
```

add code snippets
