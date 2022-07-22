### Teleporting a player to pits

`/pit <id>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| id        | The car ID or name of the player to be teleported             |

### Kicking a player

`/kick <id> <reason>`  
`/kick_id <id> <reason>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| id        | The car ID or name of the player to be kicked                 |
| reason    | Optional, will display a reason on why the player was kicked. |

### Banning a player

`/ban <ID> <reason>`  
`/ban_id <ID> <reason>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| id        | The car ID or name of the player to be banned                 |
| reason    | Optional, will display a reason on why the player was banned. |

### Unbanning a player

`/unban <steamId>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| steamId   | The steamID64 (Dec) of the blacklisted player                 |

The server does not need to be restarted for the command to take effect.

### Setting the server time

`/settime <secondOfDay>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| secondOfDay | 0 - 86400, second of day that the time is to be set to      |

### Setting a weather configuration

`/setweather <weatherId>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| weatherId | The ID of the weather specified in the `server_cfg.ini`<br/>For example, if you want to use `WEATHER_0`, type `/setweather 0`       |

### Get a list of CSP weather types

`/cspweather`

### Setting a weather type

`/setcspweather <weatherType> <transitionDuration>`

| Parameter | Description                                                   |
| --------- | ------------------------------------------------------------- |
| weatherType | WeatherFX type ([list of possible values](https://github.com/compujuckel/AssettoServer/wiki/WeatherFX-Types)) |
| transitionDuration | How long the weather transition should take (seconds), only functional when `EnableWeatherFx` is set to `true` in `extra_cfg.yml` |

### Setting the maximum afk time

`/setafktime <minutes>`

| Parameter | Description                                                      |
| --------- | ---------------------------------------------------------------- |
| minutes   | The time in minutes a player can be afk without getting kicked.  |

### Forcing headlights for a player

`/forcelights <on/off> <id>`

| Parameter | Description                                                             |
| --------- | ----------------------------------------------------------------------- |
| on/off    | On = Active forcing of headlights, Off = Disable forcing of headlights  |
| id        | The car ID or name of the player                                        |

Not specifying an id will enable/disable forced headlights for all players on the server.

**NOTE**: Forcing headlights for a player will still give him the opportunity to turn on/off his lights locally. His
lights will however appear turned on for all other players.

### Show player information (IP address, Steam profile)

`/whois <id>`

| Parameter | Description                                                             |
| --------- | ----------------------------------------------------------------------- |
| id        | The car ID or name of the player                                        |

### Change a configuration value

`/set <key> <value>`

| Parameter | Description                                                             |
| --------- | ----------------------------------------------------------------------- |
| key       | Name of the configuration field                                         |
| value     | New value                                                               |

Values in `server_cfg.ini` are prefixed with `Server.`, values in `extra_cfg.yml` with `Extra.`.  
Not all values can be changed at runtime.

**Only use this for testing! All changes made with this command will be lost after a server restart.**

#### Examples
`/set Server.Name Start 123` - changes Server name to `Start 123`  
`/set Extra.AiParams.MinAiSafetyDistanceMeters 100` - set minimum distance between AI cars to 100 meters  
`/set Extra.AiParams.SplineHeightOffsetMeters 0.2` - set spline height offset to 0.2 meters

### Whitelist a SteamID

`/whitelist <guid>`

| Parameter | Description                                                             |
| --------- | ----------------------------------------------------------------------- |
| guid      | The SteamID of the player                                               |