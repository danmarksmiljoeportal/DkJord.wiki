It is planned that DKJord and its related systems must change from using Standat to instead using Stancode for pollutant component parameters.

## Development Stages

This conversion will happen in four stages:

Stage 1 of this process will be the change of DKJord to support both Standat and Stancode for all endpoints. I.e. for all input objects, where user can specify a Standat pollution parameter code, it should also be possible to instead specify a Stancode parameter code. For all output objects, the system will offer systems a choice between Standat and Stancode value.

Stage 2 should be that third party systems (JAR) change from using Standat to using Stancode.

Stage 3 will be that Grundrisk/Screening change from using Standat to using Stancode.

Stage 4 will be that DKJord removes Standat from all methods.

Stage 1 has been completed.

## DKJord Stage 1 Changes

The methods and objects that have been changed are:
| Method | Object | Change |
| --- | --- | --- |
| POST / api / locations | "pollutants":[] | Now contains attribute "pollutantComponentSc1008" both at root level and within projectPhases |
| GET / api / locations / {locationReference} | "pollutants":[] | Now contains attribute "pollutantComponentSc1008" both at root level and within projectPhases |
| GET / api / locations / landfills / pollutants | "pollutants":[] | Now contains attribute "pollutantComponentSc1008" both at root level and within projectPhases |
| PUT / api / locations / {id} | "pollutants":[] | Now contains attribute "pollutantComponentSc1008" both at root level and within projectPhases |

We have also prepared a number of public functions that external systems can call in order to map from Standat to Stancode or Stancode to Standat as well as return Stancode values. Please go this page to read more: https://github.com/danmarksmiljoeportal/DkJord/wiki/Public-API-Guideline
The functions to look at are:
- Get Stancode1008
- Convert Standat to Stancode
- Convert Stancode to Standat


