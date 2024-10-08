Please note that: GUI text of player temperature is customizable as well, via copy-pasting the [Optional] text datablock in this wiki and thereafter changing the block content.

```
{
  "ID": 0, // main layer layout id
  "Definition": {
    // default suit temp on drop.
    // Player in zone without `DecreaseRate` setup (see below) will have his/her temperature gradually restore to this value as well. 
    "StartTemperature": 0.5, 

    "JumpActionHeatGained": 0.1,
    "SprintActionHeatGained": 0.1,
    "CrouchActionHeatGained": 0.0,
    "StandingActionHeatGained": 0.0,
    "LadderClimbingActionHeatGained": 0.02,
    "Zones": [
      {
        "DimensionIndex": "Reality", // when player being in this zone
        "LayerType": "MainLayer",
        "LocalIndex": "Zone_0",
        
        "Temperature_Downlimit": 0.3, // When player being in the zone, his/her temperature won't be lower than this value
        "Temperature_Normal": 0.5,   // If player's current action (stand still, crouch, etc) does not increase/decrease his/her temperature,
                                     // the temperature value will fluctuate around this value.
        "Temperature_Uplimit": 0.7, // When player being in the zone, his/her temperature won't be higher than this value
        "FluctuationIntensity": 0.05 // How intense would the aforementioned fluctuation be.
      } 
    ],
    "Settings": [
      // NOTE: there should be a temperature setting with "Temperature" == 0.0.
      // if there isn't, the first setting (in this template, this corresponds to settings with `Temperature: 0.3`) will be applied when player temperature is too low
      { 
        "Temperature": 0.0, // when suit temperature is greater than 0.3
        "Damage": 0.0,
        "DamageTick": 0.01, 
        "SlowDownMultiplier_Reload": 1.5, // apply on reload time
        "SlowDownMultiplier_Melee": 1.5, // apply on melee charge time
        "SlowDownMultiplier_Move": 0.5 // apply on move speed
      },

      { 
        "Temperature": 0.3, // when suit temperature is greater than 0.3
        "Damage": 0.0,
        "DamageTick": 0.01, 
        "SlowDownMultiplier_Reload": 1.5, // apply on reload time
        "SlowDownMultiplier_Melee": 1.5, // apply on melee charge time
        "SlowDownMultiplier_Move": 0.5 // apply on move speed
      },
      {
        "Temperature": 0.5, // when suit temperature is greater than 0.5
        "Damage": 0,
        "DamageTick": 0, 
        "SlowDownMultiplier_Reload": 1.0,
        "SlowDownMultiplier_Melee": 1.0,
        "SlowDownMultiplier_Move": 1.0
      },
      {
        "Temperature": 0.7, // when suit temperature is greater than 0.7
        "Damage": 0,
        "DamageTick": 0, 
        "SlowDownMultiplier_Reload": 0.5,
        "SlowDownMultiplier_Melee": 0.5,
        "SlowDownMultiplier_Move": 1.0
      }
    ]
  }
}
```