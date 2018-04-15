## Command list
This is a list of commands from my bot. Click on the commands to view their full description.<br>
( ) argument is necessary, [ ] argument is optional.
<br>**Note: the default prefix is `!!`, but the prefix can be changed!**
- !!<a href="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#timeplayed-user">timeplayed</a> [@user] [game]
- !!<a href="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#status-user">status</a> [@user]
- !!<a href="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#playing-game">playing</a> [game]
- !!<a href="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#top-user">top</a> [@user] **(premium only)**
- !!<a href="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#private">private</a>
- !!<a href ="https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#setconfig-key-value">setConfig</a> (key) (value)
- !!<a href = "https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#showconfig">showConfig</a>
- !!<a href = "https://github.com/iGotYourBack/TimePlayed/blob/master/README.md#setdefault">setDefault</a>

## Command descriptions
### !!timeplayed [@user]
View the playtime of yourself or someone else, can be per game.
_Takes the default guild game if the game argument isn't specified._
Example: `!!timeplayed @xVaql Fortnite`
### !!status [@user]
View the presence of yourself or someone else.
Example: `!!status @xVaql`
### !!playing [game]
Get a list of who's playing a game
_Takes the default guild game if the game argument isn't specified._
Example: `!!playing Fortnite`
### !!top [@user]
Get the personal leaderboard of yourself or someone else.<br>
**Note: The leaderboard function is only available to premium guilds, because this takes a lot of hosting power. If you host the bot yourself, you don't need premium to unlock this function.**
### !!private
Set your TimePlayed profile to private. You will also no longer appear in the leaderboard.
### !!setConfig (key) (value)
Change a config value.
Visit the <a>Customization/config</a> page to view all the keys with descriptions.
Example: `!!setConfig prefix -`
**Administrator permission required!**
### !!showConfig
View the current server configuration
**Administrator permission required!**
### !!setDefault
Set the config back to default
**Administrator permission required!**