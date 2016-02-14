###Example Script:
```
"EngineData"
{
    "source"
	{
	    "package_base" "engines/source_engine.rar"
	}
}
```

###Now some in depth explanations
* **package_base**: Contains engine files which will allow you to for example host servers, open up some SDK, etc...

###Finally
Save your script and upload it to your webserver, in order to load your file in the application you need to make sure that the manifest.txt file loads the file you uploaded to your webserver, the manifest file is located under BaseLauncher/config/manifest.txt

**Example**: "EngineDataURL" "http://www.blabla.com/DeadBread/EngineData.txt"