PicPlate uses Google Gemini API (Vertex AI & GenAI) to generate:
* Recipe Suggestions based on user's selected photo (labels, emotions, colors)
* Photos of the recipe to inspire users
* Restaurant Recommendations based on the generated main dish

The Gemini API makes the app creative and personalized each suggestion is dynamic.

## How Gemini API Was Connected
1.Setup Gemini Access
* Enable Vertex AI API in Google Cloud Console.
* Create a Service Account and download the JSON Key file (saved as gemini-key.json in the backend).
* Get API key from Gemini AI Studio
* Install necessary library:
```
npm install @google-cloud/vertexai
npm install @google/genai
```
2.Backend initialization (routes/gemini.js):

<img src="https://github.com/user-attachments/assets/1f2d03cd-6b6f-4781-ad0e-8da272ff7b35" />



* ### Generate Recipe
Route: /api/gemini/generate-recipe

<img src="https://github.com/user-attachments/assets/45fdad7a-764f-4848-b5d8-eb39bf258481" />

<img src="https://github.com/user-attachments/assets/d69ec85e-db55-4c07-a5ab-3cc6cb212885" />


* ### Generate Images

<img src="https://github.com/user-attachments/assets/bed24c51-b1ae-4b32-b59e-af10359a65ac" />


* ### Generate Restaurants
Route: /api/gemini/generate-restaurants

<img src="https://github.com/user-attachments/assets/4bab247a-67fb-42c8-9dfe-c6bbc4a472b3" />

<img src="https://github.com/user-attachments/assets/f3f01957-d5f4-4872-8b6b-c6d58da37273" />


### Example Recipe Text:

Okay, let's create a fun and playful main course inspired by that adorable, button-eyed toy!

### "Amigurumi Meatballs in Cozy Tomato Nests"

**Description:** This is a playful take on classic meatballs and pasta. The "Amigurumi" meatballs, shaped like our little toy friend, are nestled in a cozy bed of spaghetti "nests," smothered in a warm tomato sauce. It's a dish designed to bring out the inner child, much like the toy in the image.

**Yields:** 4 servings
**Prep time:** 20 minutes
**Cook time:** 30 minutes

**Ingredients:**

*   **For the Meatballs:**
    *   1 pound ground beef (or a mixture of beef and pork)
    *   1/2 cup breadcrumbs
    *   1/4 cup grated Parmesan cheese
    *   1 egg, lightly beaten
    *   2 tablespoons minced onion
    *   1 clove garlic, minced
    *   1 tablespoon chopped fresh parsley
    *   1/2 teaspoon salt
    *   1/4 teaspoon black pepper
    *   24 Black Olives (for eyes)
*   **For the Tomato Nests:**
    *   1 pound spaghetti
    *   2 tablespoons olive oil
    *   1 (28 ounce) can crushed tomatoes
    *   1 (15 ounce) can tomato sauce
    *   1 teaspoon dried oregano
    *   1/2 teaspoon dried basil
    *   Salt and pepper to taste
    *   Fresh basil leaves, for garnish

**Instructions:**

1.  **Make the Amigurumi Meatballs:** In a large bowl, combine ground beef, breadcrumbs, Parmesan cheese, egg, onion, garlic, parsley, salt, and pepper. Gently mix until just combined. Be careful not to overmix. Roll the mixture into small, round meatballs. Cut the olives in half and gently place olive halves on to the meatball to be the eyes.
2.  **Brown the Meatballs:** Heat 1 tablespoon of olive oil in a large skillet over medium-high heat. Add the meatballs and cook, turning occasionally, until browned on all sides. Remove meatballs from the skillet and set aside.
3.  **Simmer the Sauce:** In the same skillet, add the remaining olive oil. Add the crushed tomatoes, tomato sauce, oregano, and basil. Season with salt and pepper to taste. Bring to a simmer, then gently add the browned meatballs back into the sauce. Cover and simmer for at least 20 minutes, or until meatballs are cooked through.
4.  **Cook the Spaghetti:** While the sauce is simmering, cook the spaghetti according to package directions. Drain well.
5.  **Create the Nests:** Use tongs to arrange portions of spaghetti on plates, forming small "nests."
6.  **Nestle the Meatballs:** Spoon the tomato sauce and meatballs over the spaghetti nests. Garnish with fresh basil leaves.

**Appetizer Suggestion:** A simple Caprese salad – fresh mozzarella, tomato slices, and basil – keeps the Italian theme going.

**Side Suggestion:** Garlic bread.

**Dessert Suggestion:** Mini cannoli! A sweet treat that feels as playful as the rest of the meal.

screenshot

### Example Restaurant Suggestions:

Okay, I understand. Here are three restaurant suggestions in the 95391 zip code that might fit the "carnivore-friendly, inspired by our canine friend" theme:

**Please Note:** It's important to remember that the "inspired by our canine friend" part is a bit abstract. I'm interpreting this as a focus on meat-heavy, simple, and satisfying dishes. Also, restaurant information can change, so it's always best to confirm details with the restaurant directly.

*   **Restaurant Name:** The Oak Barrel
    *   This restaurant is known for its hearty portions of grilled meats and classic American fare, perfect for a carnivore craving a satisfying meal.
    *   [https://www.oakbarrel.com/](https://www.oakbarrel.com/)

*   **Restaurant Name:** The Pizza Factory
    *   While primarily a pizza place, they offer a variety of meat-topped pizzas and other dishes that can satisfy a carnivore's appetite.
    *   [https://www.pizzafactory.com/](https://www.pizzafactory.com/)

*   **Restaurant Name:** Subway
    *   Subway offers a variety of meat-filled sandwiches that can be customized to your liking, making it a quick and easy option for a carnivore-friendly meal.
    *   [https://www.subway.com/](https://www.subway.com/)

### Special Feature

Temperature control: Recipe generation uses temperature: 1.0 for more creative, diverse results, and increases temperature by 0.2 each regeneration; restaurant generation uses temperature: 0.2 for more focused results.
