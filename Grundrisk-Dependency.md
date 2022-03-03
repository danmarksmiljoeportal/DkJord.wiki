# Introduction
This document describes the way for GrundRisk integrate with Dkjord system

# Fetching data from Dkjord's event hub
On Dkjord system, there is an event hub publishing events once a location is created/updated/deleted. GrundRisk need to subscribe to the event hub to get notifications on it. Following steps describe the way to fetch data from Dkjord:
1. We need to get configuration values of event hub namespace connection string, event hub name
2. Create an azure function with EventHubTrigger type, provided connection string got from previous step. This function received events from the event hub and processing those events by sending event type `DKJordLocationListenedEvent` to event grid topic inside GrundRisk resource group.
3. Once an event is sent to event grid topic, another azure function called FetchDKJordLocation will be triggered by the event grid and then processing data.

# Fetching data from Dkjord via APIs
Beside the subscription to event hub, grundrisk also need to call APIs to Dkjord to fetch data related to location, those are:
- Get location data, by calling API: 
  - GET https://dkjord-api.{environment}.miljoeportal.dk/api/Locations/{location number}?projectIndicator=true&currentTargetAreaIndicator=true&currentUseIndicator=false&parcelIndicator=false&plannedActionIndicator=false&pollutantIndicator=true&pollutionCauseIndicator=true&projectPhaseIndicator=true&section8AutorizationIndicator=false&statusDeclarationIndicator=true
- Get the landfill activity codes via API: 
  - GET https://dkjord-api.{environment}.miljoeportal.dk/api/locations/landfills/activities
- Get the landfill pollution cause codes via API:
  - GET https://dkjord-api.{environment}.miljoeportal.dk/api/locations/landfills/pollutioncauses
- Get the landfill pollutants via API:
  - GET https://dkjord-api.{environment}.miljoeportal.dk/api/locations/landfills/pollutants

These APIs will be used during fetch location data and screening process.