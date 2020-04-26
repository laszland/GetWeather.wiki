# GetWeather
Ideas, APIs, Thoughts & Questions

## openweathermap.org/api
planned API: One Call API
it requires:
* lat & long coordinates
* registration

! The temperature unit format can be changed. [How?](https://openweathermap.org/api/one-call-api#data) !

! The response includes a description of the current weather, even the language can be selected. [How?](https://openweathermap.org/api/one-call-api#multi) !

! The API also offers a set of icons to use. [How?](https://openweathermap.org/weather-conditions#Weather-Condition-Codes-2) !

! For historical data a different API call is needed. !


## Testing
I'm planning to use [Jest.js](https://jestjs.io/docs/en/tutorial-react-native).


## UTC Time
Having a UTC from a date it easy in JavaScript.
`new Date('2012.08.10').getTime() / 1000`

But [Moment.js](https://momentjs.com/docs/#/parsing/utc/) has interesting build-in features for handling UTC.


## Graph
I'm planning to use [react-native-svg-chart](https://www.npmjs.com/package/react-native-svg-charts) for rendering the historical data on the statistic screen.


## Autocomplete Components in React-Native
This [video](https://www.youtube.com/watch?v=UFiTL8lAktU) is a nice introduction to how can you set up and use [react-native-google-autocomplete](https://www.npmjs.com/package/react-native-google-autocomplete) in your project.


## Store data on the device
In order not to ask the user at every start of the app about the location, we can store data on the device in the AsyncStorage.