PicPlate uses the Google Cloud Vision API to analyze user-selected photos for:
* Detecting faces and emotions (e.g., joy, sorrow)
* Detecting labels (e.g., 'food', 'dessert')
* Detecting dominant colors (for mood analysis)

These Vision results are used to generate:
* Personalized recipe ideas via Gemini AI
* Restaurant recommendations

## Google API Console Setup
1. Create/Use a Google Cloud Project
    - Go to [Google Console](https://console.cloud.google.com/welcome?organizationId=563623475875)
    - Use your existing project (e.g., PicPlate) or create a new one.
2. Enable Vision API
    - Navigate to APIs & Services > Library.
    - Enable Cloud Vision API.
3.Service Account Key
    - Go to APIs & Services > Credentials.
    - Create Service Account Key (JSON).
    - Assign it roles/owner or roles/visionai.user.
    - Save the downloaded vision-key.json securely.
This service account is used on the backend to authenticate Vision requests.

## How App Connects to Vision API
In PicPlate:
   - Vision API is used from the Node.js backend.
   - Using Google's Node.js SDK @google-cloud/vision.

```bash
npm install @google-cloud/vision
```
<img width="666" alt="Screenshot 2025-04-29 at 12 25 22 AM" src="https://github.com/user-attachments/assets/fdfc29a9-31fc-451e-8c50-8104ed6352e4" />


```
const vision = require('@google-cloud/vision');
const client = new vision.ImageAnnotatorClient({
  keyFilename: path.join(__dirname, '../vision-key.json')
});

router.post('/', async (req, res) => {
  const { imageUrl, accessToken } = req.body;

  const [faceResult] = await client.faceDetection(imageUrl);
  const [labelResult] = await client.labelDetection(imageUrl);
  const [imagePropsResult] = await client.imageProperties(imageUrl);

  // Process Vision results and send back
});
```
The backend sends the imageUrl to Vision API to extract faces, labels, and color properties.

Face Detection Result
```
{
  "faceAnnotations": [
    {
      "joyLikelihood": "VERY_LIKELY",
      "sorrowLikelihood": "VERY_UNLIKELY",
      "angerLikelihood": "VERY_UNLIKELY",
      "boundingPoly": { ... }
    }
  ]
}
```

Face Censoring Code: 

<img width="651" alt="Screenshot 2025-04-28 at 10 40 27 PM" src="https://github.com/user-attachments/assets/99972a57-0cd7-4524-b959-8cc3b837ba5f" />


Label Detection Result:

```
{
  "labelAnnotations": [
    { "description": "Food", "score": 0.98 },
    { "description": "Dessert", "score": 0.87 }
  ]
}
```

Color Detection Result:

```
{
  "imagePropertiesAnnotation": {
    "dominantColors": {
      "colors": [
        { "color": { "red": 255, "green": 200, "blue": 150 }, "score": 0.45 },
        ...
      ]
    }
  }
}
```
This processed data is stored temporarily in React state and used immediately for:
* Detecting faces for censoring 
* Sending prompts to Gemini AI for recipe generation.
* Sending prompts to Gemini AI for restaurant suggestion.

<img width="855" alt="Screenshot 2025-04-29 at 12 27 31 AM" src="https://github.com/user-attachments/assets/764b8fc0-c6a2-4016-ad32-bef1ae14ff78" />

