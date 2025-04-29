PicPlate uses Google Gemini API (Vertex AI) to generate:
* Recipe Suggestions based on user's selected photo (labels, emotions, colors)
* Restaurant Recommendations based on the generated main dish

The Gemini API makes the app creative and personalized each suggestion is dynamic.

## How Gemini API Was Connected
1.Setup Gemini Access
* Enable Vertex AI API in Google Cloud Console.
* Create a Service Account and download the JSON Key file (saved as gemini-key.json in the backend).
* Install necessary library:
```
npm install @google-cloud/vertexai
```
2.Backend initialization (routes/gemini.js):

Screenshot

* ### Generate Recipe
Route: /api/gemini/generate-recipe

Screenshot

* ### Generate Restaurants
Route: /api/gemini/generate-restaurants

Screenshot


### Example Recipe Text:

```
Main Course: Spicy Thai Green Curry
Ingredients: Chicken, coconut milk, green curry paste, bamboo shoots, basil
Steps: Sauté paste, add chicken and coconut milk, simmer, finish with basil.
Appetizer: Papaya Salad (Som Tum) - refreshing start
Dessert: Coconut Sticky Rice with Mango - sweet tropical ending

```

screenshot

### Example Restaurant Suggestions:

```
**Thai House Express**  
Authentic Thai flavors with a modern twist. [Visit Site](https://thaihouseexpress.com)

**Osha Thai**  
Trendy Thai eatery known for bold curries. [Visit Site](https://oshathai.com)

**Lers Ros Thai**  
Highly rated for traditional spicy curries. [Visit Site](https://lersros.com)

```

### Special Feature

Temperature control: Recipe generation uses temperature: 1.0 for more creative, diverse results; restaurant generation uses temperature: 0.2 for more focused results.
