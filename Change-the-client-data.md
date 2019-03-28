To change what data the client should load you have to open up the manifest file which lies under BaseLauncher/config/ and change the url's.

### Example Script:
```
"Manifest"
{
    "AppDataURL" "http://www.data.net/files/DeadBread/AppData.txt"
	"GameDataURL" "http://www.data.net/files/DeadBread/GameSelection.txt"
	"MirrorDataURL" "http://www.data.net/files/DeadBread/MirrorInfo.txt"
	"EngineDataURL" "http://www.data.net/files/DeadBread/EngineData.txt"
}
```