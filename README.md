# Watt O'Clock

A small web app that finds the greenest time to run household appliances in Great Britain.

Enter a postcode and the app reads the next 24 hours of the regional carbon intensity forecast for your area. For each appliance (dishwasher, washing machine, tumble dryer, oven, EV charge, immersion heater) you can set the run time, and it recommends the start time that puts the appliance's heaviest power draw on the cleanest electricity.

## How it works

- Forecast data comes live from the NESO Carbon Intensity API (`api.carbonintensity.org.uk`), half-hourly, by postcode region.
- Each appliance has a consumption profile: a fixed heating burst at the start, an optional burst at the end (such as a dishwasher's hot rinse), and a low-power middle that stretches with the run time you choose.
- You can say how long each appliance can wait to start (4 to 48 hours). Only starts within that limit are considered. With no limit, the app looks at the next 24 hours.
- The chart shows either today, midnight to midnight, or the next 24 hours. NESO publishes recorded carbon only for Great Britain as a whole, so past bars are its regional estimate and the blue line is the recorded GB average.
- The app scores every possible start time by the energy-weighted carbon intensity the appliance would actually see, and picks the lowest.

The app has three tabs: **Grid** (the carbon chart, with the generation mix for any half-hour you drag to), **Plan** (a list of your appliances with a start time for each; tap one to set its run time and how long it can wait) and **Settings** (postcode, Octopus tariff and version, appearance, and which appliances you have). Settings are saved in your browser only.

If you're on Octopus Agile or Tracker, each recommendation can be set to Greenest, Balanced or Cheapest.

The whole app is a single file, `index.html`, with no build step or server.

## Limitations

- Forecasts are indicative and are revised every 30 minutes, so recommendations can change between refreshes, especially for times many hours ahead.
- Appliance profiles and energy figures are typical values. Your own machine will differ; the energy figure can be edited in the app.
- Great Britain only. Northern Ireland is on a separate grid.

## Data licence

Carbon intensity data: [NESO Carbon Intensity API](https://carbonintensity.org.uk), licensed under CC BY 4.0.
