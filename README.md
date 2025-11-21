🌦️ Weather Web App

A simple and responsive Weather Web Application that allows users to:

Get current weather by searching any city

Automatically fetch user’s current weather via geolocation

Display live date & time (auto-updated every second)

Use clean UI with Bootstrap and custom CSS

Fetch weather conditions using OpenWeatherMap API

🚀 Features
✔️ User Location Weather

Uses Geolocation API to detect user’s latitude & longitude

Converts coordinates to city name via OpenWeatherMap Reverse Geo API

Shows:

City name

Current temperature

Weather icon

Loading placeholders while fetching

✔️ City Weather Search

Enter any city name to fetch weather in real time

Displays:

Temperature in °C

Weather condition (description)

Country code

Weather icon

✔️ Live Date & Time

Automatically updates every second

✔️ Fully Responsive UI

Works on mobile, desktop, and large screens

Uses Bootstrap + custom CSS styling

Background images with blur and fixed scrolling

📂 Project Structure
├── index.html      # Main HTML structure
├── index1.css      # Styling and responsive design
├── app.js          # All JavaScript logic (API calls, geolocation, DOM updates)
└── Assets/
      ├── background1.jpg
      └── LoadingWeather.gif

🔧 Technologies Used

HTML5, CSS3, JavaScript

Bootstrap 5

OpenWeatherMap API

Geolocation API

📌 How It Works
1️⃣ Geolocation Weather

On page load, the app calls:

navigator.geolocation.getCurrentPosition(successCallback, errorCallback);


On success → Fetch user's city & weather
