## Server

|Property|Type|Required|Description|Default|
|:-------|:--:|:------:|:----------|:-----:|
|host|string|yes|The ip address of the mumble server.||
|port|int|no|The port of the mumble server.|64738|
|username|string|yes|The username which the bot should have.||
|password|string|no|The password of the server.||
|certificate_path|string|no|The path to the certificate file. __Important:__ Backslashes __\\__ need to be escaped __\\\\__||
|keyfile|string|no|The private jey coming with the client certificate.||
|reconnect|bool|no|Should the bot try to reconnect if a connection error occurs?|True|
|tokens|list|no|Channel access tokens as a list of strings||
|default_channel|string/int|no|The channel to which the bot should automatically switch after connecting. Can be either the channel ID or the name.||

## Other

|Property|Type|Required|Description|Default|
|:-------|:--:|:------:|:----------|:-----:|
|command_prefix|string|no|How the commands should be prefixed. It can be a single character like *__!__* or a character group like *__/do__*.|!|

## Example

```yml
server:
  host: "example.domain.com"
  port: 1337
  username: "MumbleRoni"
  password: "123456"
  reconnect: False
  tokens:
    - "token_1"
    - "token_2"
    - "token_3"
  default_channel: 1
command_prefix: "!"
```