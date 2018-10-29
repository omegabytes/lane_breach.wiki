# Lane Breach

Welcome to the wiki for Lane Breach! We will try to keep our documentation up-to-date in terms of what we're working on and what our goals are. If any of our information is out of date, please feel free to open an issue on the GitHub issues page.

## Goals

Our current [[short term goals]] are focused on building the initial [technology](#technology) infrastructure to have a working prototype. We will present this prototype to the San Francisco [Bicycle Action Committee](https://sfgov.org/bac/). What we learn will end up informing our [[long term goals]].

## Technology

Our service has a few main components, each of which has their own separate development structure. The main controller of data is the [[backend service|Backend]]. This service coordinates communication with SF's [311](https://sf311.org/) database, and supplies information used by the [[web page|WebPage]]. Our [[iOS app|iOSApp]] also allows communication via the [[backend service|Backend]] to report lane obstructions in real time and visualize current 311 issues.

For each piece of technology, we outline the main design goals and how they fit in with the other components:

- [[iOS App|iOSApp]]
- [[Backend Service|Backend]]
- [[Web Page|WebPage]]
- [[Twitter Bot|twitterBot]]