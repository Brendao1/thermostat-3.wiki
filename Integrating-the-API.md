- Go to https://home.openweathermap.org
- Sign up, and request and API key. This will take a couple of hours to activate
- Load index.html of the Thermostat-3 app
- in the console, type: 
```
$.get('http://api.openweathermap.org/data/2.5/weather?q=London,uk&appid=<API KEY>', function(data) {
 console.log(data);
})
```
- If the API key isn't yet activated, it will say 'invalid API key', otherwise it will return the following:
```
{readyState: 1, getResponseHeader: ƒ, getAllResponseHeaders: ƒ, setRequestHeader: ƒ, overrideMimeType: ƒ, …}
VM162:2 
{coord: {…}, weather: Array(1), base: "stations", main: {…}, visibility: 10000, …}
base: "stations"
clouds: {all: 0}
cod: 200
coord: {lon: -0.13, lat: 51.51}
dt: 1555829913
id: 2643743
main: {temp: 281.74, pressure: 1023, humidity: 71, temp_min: 278.15, temp_max: 285.37}
name: "London"
sys: {type: 1, id: 1414, message: 0.0116, country: "GB", sunrise: 1555822362, …}
visibility: 10000
weather: [{…}]
wind: {speed: 1.5, deg: 340}
__proto__: Object
```
- Explore weather details in 'main'

## Convert temperature to celsius
- Add units=metric to the API call and request specifically (data.main.temp)

```$.get('http://api.openweathermap.org/data/2.5/weather?q=London,uk&units=metric&appid=765b7effb4fe3023c06c61344f418207', function(data) {
  console.log(data.main.temp);
})```

## Putting the info onto the page
1. Create the function in interface.js, inside ```$document.ready()```
```
  function updateWeather() {
  $.get('http://api.openweathermap.org/data/2.5/weather?q=London,uk&units=metric&appid=765b7effb4fe3023c06c61344f418207', function(data) {
    $('#current-temperature').text(data.name + ": " + data.main.temp + "°C")
  })
  }
```

2. Call the function after creating the Thermostat object (in interface.js)
3. In index.html, create a placeholder where the info will be displayed:
```<section>
  <h1>Current temperature: <span id="current-temperature"></span></h1>
</section>
```