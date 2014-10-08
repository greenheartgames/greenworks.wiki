### Library not loaded: @loader_path/libsteam_api.dylib (or .dll for windows)

That means you didn't copy this file to your app directory and it can't link it at runtime.

### SteamAPI_Init() failed; unable to locate a running instance of Steam, or a local steamclient.dll

Your steam client should be running (or you can copy the steamclient dynamic library into your app directory).
    
### SteamAPI_Init() failed; no appID found.

Steam can't determine for which steam application you are trying to initialise the API. Either launch the game from Steam, or put the file `steam_appid.txt` containing the correct appID in your app folder. steam_appid.txt should contain just your application id, nothing else.


### PublishWorkShopFile API returns `k_EResultInsufficientPrivilege`

This indicated your Steam account is limited, missing some features of Steam.
You need to do one of the following things to access all Steam features:

1. Purchase a game for Steam store
2. Redeem a Steam gift
3. Complete a microtransaction 

For more details, please refer to [Steam support](https://support.steampowered.com/kb_article.php?ref=3330-IAGK-7663).
