PicPlate uses the Google Photos API to allow users to sign in with their Google account and fetch their personal photos securely. These photos are later analyzed by Google Vision and Gemini AI models to recommend recipes and restaurants.

## Google API Console Setup
To connect Google Photos API with the PicPlate application, the following steps were followed:
1. Create a Project
> * Go to [Google Console](https://console.cloud.google.com/welcome?organizationId=563623475875)
> * Create a new project named PicPlate (or your desired name).

2.Enable Required APIs
> * Navigate to APIs & Services > Library.
> * Enable the following APIs:
>       - Google Photos Library API, OAuth 2.0 API (built-in),People API (optional, if you want more profile info)

3.Configure OAuth Consent Screen
> * Go to APIs & Services > OAuth consent screen.
> * Choose External (for public apps).
> * Fill out the required App Info (app name, support email, logo optional).
> * Add Scopes:
