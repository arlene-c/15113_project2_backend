This project is an upgraded version of HW4. The website provides customized outfit and accessory recommendations for a user based on the weather in their current location, mood, style preferences, and color preferences. Based on these inputted preferences, the algorithm outputs specific, appropriate tops, bottoms, outerwear, and shoes, along with accessories that may go along well with the clothes. It also displays color recommendations based on the scheme chosen and fashion tips like layering for cold weather or opting for loose clothing during hot weather. To use it, a user can simply input their current location into the field and fill in the drop down menus with their preferred styles. They can then generate an outfit and the website will display clothes and images to help the user determine what to wear. A feature I'm proud of is the account feature, using the mongoDB database. A user can create an account and log in to the website. This allows them to have a more personalized experience, as they are able to save outfits to their own collection. Every time they log in, they will be able to see past saved outfits in their archive. They can also input colors they have in their closet, so that the algorithm will consistently offer recommendations based on those colors and preferences. Another feature I added was an AI chatbot fashion assistant. The user can click the "AI" button at the corner of the site and a popup with a chatbot will appear. Users can ask questions and get feedback from this chatbot, which I created by calling Gemini's API. Secret API keys are handled by storing them in an .env file, not visible in github. This ensures safety and security of the website.

Instructions to run this project locally:

Before you begin, ensure you have the following installed on your machine:
* [Python 3.8+](https://www.python.org/downloads/)
* [MongoDB](https://www.mongodb.com/try/download/community) (Running locally, or a MongoDB Atlas account)
* A modern web browser

## API Keys Required
You will need free API keys from the following services:
1. **OpenWeather API:** [Get an API key here](https://openweathermap.org/api)
2. **Unsplash API:** [Get an Access Key here](https://unsplash.com/developers)

## Local Setup & Installation

Clone the repository. 
Create an .env file and place the API keys in there.
Start the flask server, then open the index.html file to open the website in your browser. 


