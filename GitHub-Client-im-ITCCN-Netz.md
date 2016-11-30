Eine Detailierte Erklärung zum Github Client finden Sie [**HIER**](https://github.com/Sharkesh/Website/wiki/GitHub-Client).

1. Starten Sie die Git Shell.
2. Legen Sie den Proxy für HTTP und HTTPS wie folgend fest: ```````git config --global http.proxy http://10.0.254.240:8080``````` bzw. ```````git config --global https.proxy https://10.0.254.240:8080```````
3. Kontrollieren Sie diese Einstellung mittels: ```````git config --global --get http.proxy``````` bzw. ```````git config --global --get https.proxy```````
4. Nun sollte das Klonen von Projekten über den Client oder der Console Funktionieren!