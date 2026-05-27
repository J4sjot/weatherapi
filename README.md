# Weather App

A simple, beginner-friendly Python weather application that fetches real-time weather data using the OpenWeather API.

## Features

- 🌍 Get current weather for any city in the world
- 🌡️ Display temperature and "feels like" temperature
- 💧 Show humidity percentage
- 🌤️ Display weather conditions (sunny, rainy, cloudy, etc.)
- ❌ Error handling for invalid cities and network issues
- 🔄 Search multiple cities in one session
- 💬 Clear, beginner-friendly code with detailed comments

## Prerequisites

- Python 3.6 or higher
- Active internet connection
- Free OpenWeather API key

## Installation

### Step 1: Clone or Download This Project

Make sure all files are in the same directory:
- `weather_app.py` - The main application
- `requirements.txt` - Project dependencies
- `README.md` - This file

### Step 2: Install Dependencies

Open your terminal/command prompt in the project directory and run:

```bash
pip install -r requirements.txt
```

This will install the `requests` library needed to make API calls.

### Step 3: Get Your Free API Key

1. Go to [OpenWeatherMap](https://openweathermap.org/api)
2. Click on "Sign Up" and create a free account
3. Once logged in, go to "My API Keys" or [this link](https://openweathermap.org/api/one-call-api)
4. You'll see an API key listed (usually called "Default" key)
5. Copy your API key (a long string of characters)

### Step 4: Add Your API Key to the App

1. Open `weather_app.py` in a text editor
2. Find this line (should be near the top):
   ```python
   API_KEY = "YOUR_API_KEY_HERE"
   ```
3. Replace `"YOUR_API_KEY_HERE"` with your actual API key
4. For example:
   ```python
   API_KEY = "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
   ```
5. Save the file

## How to Run

In your terminal/command prompt, navigate to the project directory and run:

```bash
python weather_app.py
```

## Usage Example

```
Welcome to the Weather App!
==================================================
Enter a city name (or 'quit' to exit): London
Fetching weather for London...

==================================================
Weather in London, GB
==================================================
Temperature: 15.2°C
Feels like: 14.8°C
Humidity: 72%
Condition: Partly cloudy
==================================================

Enter a city name (or 'quit' to exit): New York
Fetching weather for New York...

==================================================
Weather in New York, US
==================================================
Temperature: 22.1°C
Feels like: 21.5°C
Humidity: 65%
Condition: Sunny
==================================================

Enter a city name (or 'quit' to exit): quit
Thank you for using Weather App. Goodbye!
```

## Troubleshooting

### "City 'xyz' not found"
- Check the spelling of the city name
- Try using major cities or cities with English names
- Some very small towns may not be recognized

### "Network error"
- Check your internet connection
- Make sure you're not behind a restrictive firewall
- Try again in a few moments

### "ERROR: Please set your API key"
- You haven't replaced `"YOUR_API_KEY_HERE"` with your actual API key
- Follow Step 4 above to add your API key

### "ModuleNotFoundError: No module named 'requests'"
- You haven't installed the required packages
- Run: `pip install -r requirements.txt`

## API Key Privacy Note

⚠️ **Important**: Never share your API key publicly!
- Don't push it to GitHub or other public repositories
- The free tier has rate limits (~60 calls per minute)
- For production apps, consider using environment variables or .env files

## Code Structure

The application has three main functions:

- `get_weather(city_name)` - Fetches weather data from the API
- `display_weather(weather_data)` - Formats and displays the results
- `main()` - Handles user interaction and loops

Each function has detailed comments explaining what it does.

## Next Steps for Learning

Once you have this working, try:
- Converting temperatures to Fahrenheit
- Adding forecasts for multiple days
- Saving weather history to a file
- Creating a GUI using tkinter
- Using environment variables for the API key

## License

This project is open source and free to use.

## Resources

- [OpenWeatherMap API Documentation](https://openweathermap.org/api)
- [Python Requests Library](https://requests.readthedocs.io/)
- [Python Official Documentation](https://docs.python.org/)

---

**Happy coding! 🚀**
