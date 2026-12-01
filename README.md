# Weather App: backend con arquitectura hexagonal

[English version](README.en.md)

Aplicación del clima implementada con **Arquitectura Hexagonal** como proyecto de aprendizaje.

## Migración: Arquitectura Clásica → Hexagonal

### Repositorios de Referencia

**Versión Original (Arquitectura en Capas):**
- Backend: [weather-app-angular/backend](https://github.com/Yucsan/weather-app-angular/blob/main/backend/server.js)
- Frontend: [weather-app-angular/frontend](https://github.com/Yucsan/weather-app-angular/tree/main/frontend)

**Versión Hexagonal (este proyecto):**
- Backend: [weather-app-backend-hexagonal](https://github.com/Yucsan/weather-app-backend-hexagonal/blob/main/src/interfaces/controllers/WeatherController.js)
- Frontend: el mismo de [weather-app-angular/frontend](https://github.com/Yucsan/weather-app-angular/tree/main/frontend), en su propio repositorio. Llama a `http://localhost:3000/api`, así que funciona con este backend sin cambios

También cambia el proveedor de datos: la versión original usa WeatherAPI.com y esta usa OpenWeatherMap.

## Estructura del Proyecto

### Backend (este repositorio)
```
index.js                     # App Express, inyección de dependencias y rutas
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

### Frontend (en [weather-app-angular](https://github.com/Yucsan/weather-app-angular/tree/main/frontend))
```
frontend/
├── public/                  # Recursos estáticos
└── src/
    ├── app/
    │   ├── header/          # Componente header
    │   ├── services/        # Servicios de Angular
    │   ├── sidebar/         # Componente sidebar
    │   ├── weather/         # Componente principal del clima
    │   ├── app.component.ts
    │   ├── app.config.ts
    │   ├── app.html
    │   └── app.routes.ts
    ├── index.html
    └── main.ts
```

## Instalación y Ejecución

### Prerequisitos
- Node.js v18+ para el backend; para el frontend, una versión compatible con Angular 20
- npm
- API Key de OpenWeatherMap

### Backend (este repositorio)
```bash
git clone https://github.com/Yucsan/weather-app-backend-hexagonal.git
cd weather-app-backend-hexagonal
npm install
```

Crea un archivo `.env` (no lo subas a Git) con tu clave:

```
OPENWEATHER_API_KEY=TU_CLAVE
```

```bash
npm start        # Servidor en http://localhost:3000
```

### Frontend (en otra terminal)
```bash
git clone https://github.com/Yucsan/weather-app-angular.git
cd weather-app-angular/frontend
npm install
npm start        # Aplicación en http://localhost:4200
```

No arranques a la vez el backend de weather-app-angular: los dos usan el puerto 3000.

## Diferencias: Clásica vs Hexagonal

| Aspecto | Arquitectura Clásica | Arquitectura Hexagonal |
|---------|---------------------|------------------------|
| **Estructura** | Capas horizontales (Controller → Service → Repository) | Núcleo + Puertos + Adaptadores |
| **Dependencias** | Capas superiores dependen de inferiores | Exterior depende del núcleo |
| **Lógica de negocio** | Mezclada en servicios y controladores | Aislada en el dominio |
| **Acceso a datos** | Repositorio como capa inferior | Adaptador secundario |
| **Testing** | Tests acoplados a infraestructura | Tests independientes del exterior |
| **Flexibilidad** | Cambio de DB afecta múltiples capas | Cambio de DB solo afecta adaptador |

### Ejemplo de Diferencia Práctica (simplificado)

**Clásica (server.js):**
```javascript
app.get('/api/weather/:city', async (req, res) => {
  const { city } = req.params;
  const response = await axios.get(`${BASE_URL}/current.json?key=${API_KEY}&q=${city}&lang=es`);
  res.json(formatWeatherData(response.data)); // HTTP + API externa + formato mezclados
});
```

**Hexagonal (WeatherController.js):**
```javascript
async getWeatherByCity(req, res) {
  const { city } = req.params;
  const weather = await this.getCurrentWeather.byCity(city);
  res.json(weather.toJSON()); // Solo adaptación HTTP
}
```

El clima actual pasa por su caso de uso. El pronóstico todavía llama al repositorio directamente desde el controlador.

## Tecnologías

- **Frontend** (en su repositorio): Angular 20, TypeScript, Angular Material
- **Backend**: Node.js, Express, Axios
- **API**: OpenWeatherMap
- **Patrones**: Hexagonal Architecture, Repository Pattern

## Scripts Disponibles

```bash
npm start          # Ejecutar el servidor
npm run dev        # Ejecutarlo con nodemon
```

Todavía no hay tests automatizados.

## API Endpoints

```
GET /api/weather/:city                # Clima actual por ciudad
GET /api/weather/coords/:lat/:lon     # Clima actual por coordenadas
GET /api/forecast/:city               # Pronóstico por ciudad (cada 3 horas)
GET /api/forecast/coords/:lat/:lon    # Pronóstico por coordenadas (cada 3 horas)
GET /api/test                         # Prueba
GET /api/debug/test-api               # Comprueba la conexión con OpenWeatherMap
GET /api/saludo                       # Saludo
```

## Estructura de Respuesta

`GET /api/weather/:city` (valores de ejemplo):

```json
{
  "location": "Almería, ES",
  "temperature": 22,
  "feelsLike": 22,
  "description": "cielo claro",
  "humidity": 60,
  "pressure": 1015,
  "windSpeed": 18,
  "windDirection": "NE",
  "windDegrees": 45,
  "windGust": 29,
  "visibility": 10,
  "icon": "https://openweathermap.org/img/wn/01d@2x.png"
}
```
