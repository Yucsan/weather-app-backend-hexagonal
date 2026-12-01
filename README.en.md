# Weather App: Hexagonal Architecture Backend

[Versión en español](README.md)

Weather app backend implemented with **Hexagonal Architecture** as a learning project. This repository contains the backend; the Angular frontend is in [weather-app-angular](https://github.com/Yucsan/weather-app-angular/tree/main/frontend) and works with this backend unchanged.

## Migration: layered → hexagonal

**Original version (layered architecture):**
- Backend: [weather-app-angular/backend](https://github.com/Yucsan/weather-app-angular/blob/main/backend/server.js)
- Frontend: [weather-app-angular/frontend](https://github.com/Yucsan/weather-app-angular/tree/main/frontend)

**Hexagonal version (this project):**
- Backend: [WeatherController.js](https://github.com/Yucsan/weather-app-backend-hexagonal/blob/main/src/interfaces/controllers/WeatherController.js)

The weather provider also changed: the original uses WeatherAPI.com and this version uses OpenWeatherMap.

## Project structure

```
index.js                     # Express app, wiring and routes
src/
├── domain/
│   ├── entities/
│   │   ├── Location.js
│   │   └── Weather.js
│   ├── ports/
│   │   └── WeatherRepository.js
│   └── value-objects/
│       └── WindDirection.js
├── application/
│   └── use-cases/
│       └── GetCurrentWeather.js
├── infrastructure/
│   └── adapters/
│       └── WeatherApiAdapter.js
└── interfaces/
    └── controllers/
        └── WeatherController.js
```

## Installation

### Requirements
- Node.js v18+
- npm
- OpenWeatherMap API key

```bash
git clone https://github.com/Yucsan/weather-app-backend-hexagonal.git
cd weather-app-backend-hexagonal
npm install
```

Create a `.env` file (do not commit it) with your key:

```
OPENWEATHER_API_KEY=YOUR_KEY
```

```bash
npm start        # run the server
npm run dev      # run it with nodemon
```

To use the frontend, in another terminal (it calls `http://localhost:3000/api`; it needs a Node.js version supported by Angular 20):

```bash
git clone https://github.com/Yucsan/weather-app-angular.git
cd weather-app-angular/frontend
npm install
npm start        # app at http://localhost:4200
```

Do not run the weather-app-angular backend at the same time: both use port 3000.

There are no automated tests yet.

## Differences: layered vs hexagonal

| Aspect | Layered architecture | Hexagonal architecture |
|---------|---------------------|------------------------|
| **Structure** | Horizontal layers (Controller → Service → Repository) | Core + Ports + Adapters |
| **Dependencies** | Upper layers depend on lower ones | The outside depends on the core |
| **Business logic** | Mixed into services and controllers | Isolated in the domain |
| **Data access** | Repository as the lower layer | Secondary adapter |
| **Testing** | Tests coupled to infrastructure | Core can be tested independently of the outside |
| **Flexibility** | A provider or DB change affects several layers | A change only affects the adapter |

### Practical example (simplified)

**Layered (server.js):**
```javascript
app.get('/api/weather/:city', async (req, res) => {
  const { city } = req.params;
  const response = await axios.get(`${BASE_URL}/current.json?key=${API_KEY}&q=${city}&lang=es`);
  res.json(formatWeatherData(response.data)); // HTTP + external API + formatting together
});
```

**Hexagonal (WeatherController.js):**
```javascript
async getWeatherByCity(req, res) {
  const { city } = req.params;
  const weather = await this.getCurrentWeather.byCity(city);
  res.json(weather.toJSON()); // HTTP adaptation only
}
```

The current weather goes through its use case. The forecast endpoints still call the repository directly from the controller.

## Technologies

- **Backend**: Node.js, Express, Axios
- **External API**: OpenWeatherMap
- **Patterns**: Hexagonal Architecture, Repository Pattern

## API endpoints

```
GET /api/weather/:city                # Current weather by city
GET /api/weather/coords/:lat/:lon     # Current weather by coordinates
GET /api/forecast/:city               # Forecast by city (every 3 hours)
GET /api/forecast/coords/:lat/:lon    # Forecast by coordinates (every 3 hours)
GET /api/test                         # Test endpoint
GET /api/debug/test-api               # Checks the connection to OpenWeatherMap
GET /api/saludo                       # Greeting
```

## Response structure

`GET /api/weather/:city` returns: `location`, `temperature`, `feelsLike`, `description`, `humidity`, `pressure`, `windSpeed`, `windDirection`, `windDegrees`, `windGust`, `visibility` and `icon`.
