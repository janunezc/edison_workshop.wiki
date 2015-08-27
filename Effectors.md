[[Home]] | [[pvCloud]]

## Description
In this exercise,you will team up with another pair and create a system that reads the sensor data from pvCloud sent by one Edison and Actuate an effector (Display?, Servo Motor?) based on that data in another Edison.

### HATS
* The Gurú in `Edison`, `Electronics`, `pvCloud`, `Web Communications`
* `Extrovert`, `Outgoing` or `Collaborative` `Genius` (if such thing existed)
* You are here because of a transcendental reason.

## Considerations
1. You may need to connect your Edison to another app in pvCloud so that two edisons are connected to the same app. To do so, you run the wget command of that downloads the pvCloud driver for a specific app in two Edisons.

1. You can use any of the Retrieval functions in pvCloud library to get last values registered in pvCloud with a particular label:
   * `pvCloud.RetrieveStringValue(label)` 
   * `pvCloud.RetrieveFloatValue(label)` 
   * `pvCloud.RetrieveLongValue(label)` 
   * `pvCloud.RetrieveIntValue(label)` 

1. Good Luck!

