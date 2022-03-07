This document describes the way for Screening integrate with Dkjord system

### Listen Dkjord's event hub
On Dkjord system, there is an event hub publishing events once a location is created/updated/deleted. Screening subscribes the event hub to get notifications on it. Following steps:
1. We need to get configuration values of event hub namespace connection string, event hub name
2. In Screening Api, the event hub is subscribed at start up
3. After receiving events and processing those events, Screening Api will follow the action type:
- `LocationDelete`: the api will delete screenings belongs to the location
- `LocationCreate` or `LocationCreate`: the api will calculate automatic screening
### Dkjord Api
Beside the subscription to event hub, Screening also need to call Dkjord Api to fetch the location data
  - GET https://dkjord-api.{environment}.miljoeportal.dk/api/Locations/{location number}?projectIndicator=true&currentTargetAreaIndicator=true&currentUseIndicator=false&parcelIndicator=false&plannedActionIndicator=false&pollutantIndicator=true&pollutionCauseIndicator=true&projectPhaseIndicator=true&section8AutorizationIndicator=false&statusDeclarationIndicator=true
