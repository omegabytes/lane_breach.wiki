# Lane Breach Web Portal

Our web page is the user-facing interface where we can visualize and interact with all of the data that's been collected for Lane Breach. It will mostly focus on communicating with the [[backend|Backend]] in order to collect data that can be visualized using a [mapbox](https://www.mapbox.com/). The initial [design](#design) will be focused on a minimal MVP and providing a small interface to work with the data, and a landing page that gives a little bit of information about who we are.

## Goals

Initially, we have only a few small goals:

- Alarm the user by displaying a striking statistic about recent bicycle accidents in the city.
- Provide a link to the [[iOS app|iOSApp]].
- Show the [twitter feed](https://twitter.com/bikelanes_sf)
- Show an interactive map of the data from the [[backend|Backend]] overlaid with types of bike lanes.

## Design

The initial design is a simple two-panel scrolling page that will look like the following rough sketch:

![Web page design](https://i.imgur.com/7TE06LP.jpg)

By scrolling down, the user will effectively enter the "interactive" mode and all further scroll events will be interpreted as such. There should be an anchor for that interactive mode so that we can go directly there from a given link.

## Technology

The web site is built in [Elm](https://elm-lang.org). More info to come.