# Clima · OpenWeatherMap + ASP.NET Core

App de clima hecha con ASP.NET Core (.NET 8) y un frontend estático. Muestra el
clima actual, el pronóstico de los próximos días y un mapa para elegir el punto.

[Ver la demo](https://demo-clima-openweather.netlify.app/) — el backend está en el plan
gratuito de Render, así que la primera consulta puede tardar unos segundos mientras levanta.

![Clima en Bariloche: mapa interactivo, tarjeta con la temperatura actual y pronóstico de 5 días](docs/captura.png)

## Tecnologías

- ASP.NET Core 8 (Minimal API)
- HttpClient tipado + Polly (reintentos)
- Caché en memoria
- Leaflet + OpenStreetMap
- xUnit

## Requisitos

- .NET 8 SDK
- Una API key gratuita de [OpenWeatherMap](https://openweathermap.org/api)

## Instalación

```bash
git clone https://github.com/camiloquirogadev/clima-openweather.git
cd clima-openweather
dotnet user-secrets set "OpenWeather:ApiKey" "TU_API_KEY"
dotnet run
```

Abrir `http://localhost:5108`.

> La key recién creada puede tardar un par de horas en activarse.

## Configuración

La key no va en ningún archivo del repo. En local se guarda con `user-secrets`, como arriba.
En Docker o en Render se pasa por variable de entorno, con doble guión bajo en lugar de los
dos puntos:

```
OpenWeather__ApiKey=tu_api_key
```

Está el `.env.example` como referencia. Si falta la key, la app no arranca y avisa en el log
en vez de fallar recién en la primera consulta.

## Endpoints

Ambos aceptan `?ciudad=` o `?lat=&lon=`.

```
GET /api/clima?ciudad=Bariloche
GET /api/pronostico?lat=-41.13&lon=-71.31
```

Respuesta:

```json
{
  "ciudad": "San Carlos de Bariloche",
  "pais": "AR",
  "descripcion": "Nubes",
  "iconoCodigo": "04d",
  "iconoUrl": "https://openweathermap.org/img/wn/04d@2x.png",
  "temperaturaC": 6.5,
  "sensacionC": 4.2,
  "humedadPct": 71,
  "vientoKmh": 11.2,
  "lat": -41.1335,
  "lon": -71.3103
}
```

Errores: 400 si la ubicación viene incompleta o fuera de rango, 404 si OpenWeather no
devuelve nada para ese punto.

## Tests

```bash
dotnet test tests/ClimaOpenWeather.Tests
```

Cubren el mapeo de la respuesta de OpenWeather, el caché, los reintentos de Polly y el
manejo de errores de la API.

## Despliegue

El backend se publica con el `Dockerfile` (expone el puerto 10000, que es lo que espera
Render). El frontend de `wwwroot/` se publica aparte como sitio estático; la URL de la API
está en `wwwroot/index.html`, en `API_BASE_URL`.

## Estructura

```
Program.cs        Minimal API y configuración
Dtos/             DTOs de OpenWeather y los propios
Services/         Consumo de la API y mapeo
wwwroot/          Frontend (HTML, CSS, íconos)
tests/            Tests de ClimaService
docs/             Capturas
```

## Créditos

Íconos [Meteocons](https://github.com/basmilius/weather-icons) de Bas Milius (MIT).
Datos de [OpenWeatherMap](https://openweathermap.org).
Mapas de [OpenStreetMap](https://www.openstreetmap.org/copyright).

## Licencia

MIT. Ver [LICENSE](LICENSE).
