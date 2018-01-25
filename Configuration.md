## Server

|Property|Type|Required|Description|
|:-------|:--:|:------:|:----------|
|host|string|yes|The ip address of the mumble server.|
|port|int|no|The port of the mumble server. (default=64738)|
|username|string|yes|The username which the bot should have.|
|password|string|no|The password of the server.|
|default_channel|no|string/int|The channel to which the bot should automatically switch after connecting. Can be either the channel ID or the name.|

## Other

|Property|Type|Required|Description|
|:-------|:--:|:------:|:----------|
|command_prefix|string|yes|How the commands should be prefixed. It can be a single character like *__!__* or a character group like *__/do__*.|

## Example

```yml
server:
  host: "example.domain.com"
  username: "MumbleRoni"
  password: "123456"
  default_channel: 1
command_prefix: "!"
```