A simple and elegant Android weather app that displays real-time weather information using OpenWeatherMap API.

 Features
 Current Weather Display
Temperature - Current temperature in Celsius

City Name - Location name

Weather Condition - Description (Sunny, Rainy, Cloudy, etc.)

Min/Max Temperature - Daily temperature range

Humidity - Current humidity percentage

  API Integration
OpenWeatherMap API - Real-time weather data

Retrofit - Efficient API calls

GSON - JSON parsing

Error Handling - Network error handling

Checking Weather
Default City: App loads London weather on startup

Search City: Enter city name and click Search

Refresh: Click Refresh button to update current city

Features
Real-time Data: Gets current weather from API

Multiple Cities: Search any city worldwide

Metric Units: Temperature in Celsius

Error Messages: Clear feedback for invalid cities

Key Components
ApiClient.java - Retrofit client setup

WeatherApi.java - API endpoint definitions

WeatherResponse.java - Data model classes

MainActivity.java - UI and business logic
