# GPS Route Planner

Search for two places on the map, see the driving route with its distance and time, and save it to use again. I built it as a take-home test. This is the web app; the API is in [gps-route-planner-api](https://github.com/Totoland1101/gps-route-planner-api).

## What it does

- Finds places as you type, using Google Maps
- Draws the driving route and shows the distance and travel time
- Saves a route with a name and a description
- Lists saved routes, so you can open one on the map or delete it

## How it fits together

```mermaid
flowchart LR
  A["Web app<br>Next.js"] -->|places and directions| B["Google Maps"]
  A -->|saved routes| C["REST API<br>Express"]
  C --> D[("PostgreSQL")]
```

## Built with

Next.js 16, React 19, Ant Design, Google Maps (`@vis.gl/react-google-maps`)

## Run it

1. Start the [API](https://github.com/Totoland1101/gps-route-planner-api) first. It runs on port 4004.
2. Get a Google Maps key with the Maps JavaScript, Places and Directions APIs turned on.
3. Install and start the web app:

   ```bash
   npm install
   cp .env.example .env.local    # add your Google Maps key
   npm run dev                   # http://localhost:3000
   ```

To add a route, click the **+** button and choose **Saved Place Create**. To see your routes, choose **Saved Place**.

## Structure

```
src/app/page/main/       the map page
src/app/component/       search box, route line, save and list dialogs
src/app/core/services/   calls to the API
src/app/core/context/    routes shared between components
```
