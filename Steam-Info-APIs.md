##APIs

### greenworks.initAPI()

Returns a `Boolean` whether Steam APIs were successfully initialized or not.

Note: When testing this, you need to launch and log in the Steam Client, and put `steam_appid.txt` under your app directory.

### greenworks.getSteamId()

Returns an 'Object' represents extensive information of the current Steam user.

* Result `Object`
  * accountId `Integer`: Steam account ID
  * staticAccountId `Integer`: Static steam ID
  * screenName `String`:  Steam screen name
  * level `Integer`: Steam level
  * isValid `Boolean`: whether is a valid account
  * type `Object`: represents user account type
    * name `String`: User account type name
    * value `Integer`: User account type id 
  * flags `Object`: represents describing types of user account information
    * anonymous `Boolean`: whether is an anonymous account
    * anonymousGameServer `Boolean`: whether is an anonymous game server account
    * anonymousGameServerLogin `Boolean`: whether is an anonymous game server account login request
    * anonymousUser`Boolean`: whether is an anonymous user account
    * chat `Boolean`: whether is a chat account
    * clan `Boolean`: whether is a clan account
    * consoleUser `Boolean`: whether is a console user(PSN) account
    * contentServer `Boolean`: whether is a content server account
    * gameServer `Boolean`: whether is a game server account
    * individual  `Boolean`: whether is a individual account
    * gameServerPersistent `Boolean`: whether is a persistent game server account
    * lobby `Boolean`: whether is a lobby(chat) account

### greenworks.activateAchievement(achievement, success_callback, [error_callback])

* `achievement` String
* `success_callback` Function()
* `error_callback` Function(err)

The `achievement` represents the unlocked achievement in your game.

### greenworks.getCurrentGameLanguage()

Returns a `String` represents the current language from Steam specifically set for the game.

### greenworks.getCurrentUILanguage()

Returns a `String` represents the current language from Steam set in UI.

### greenworks.getCurrentGameInstallDir()

Not implement yet.

### greenworks.getNumberOfPlayers(success_callback, [error_callback])

* `success_callback` Function(num_of_players)
  * `num_of_players` Integer: the current number of players on Steam.
* `error_callback` Function(err)

### greenworks.activateGameOverlay(option)

* `option` String: valid options are `Friends`, `Community`, `Players`, `Settings`, `OfficialGameGroup`, `Stats` and `Achievements`.

Activate the game overlay with the `option` dialog opens.

### greenworks.isGameOverlayEnabled()

Reture `Boolean` indicates whether Steam overlay is enabled/disabled.
