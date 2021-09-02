# Конфигурационный файл smcmphlp.ini

## Путь к папкам и файлам
Пути к файлам и папкам можно указывать как абсолютный так и относительный.
Точкой отсчета относительного пути к файлу или папке является папка текущего проекта.  
Пример указания абсолютного пути:  
```C:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting``` 

Пример указания относительного пути:  
```..\SOURCEMOD\addons\sourcemod\scripting```

## Параметры в файле smcmphlp.ini

### Раздел [Compiler] 
Параметры для компиляции плагина
```ini
;Parameters for compiling plugin
[Compiler] 

;Параметры, передаваемы в командную строку компилятора spcomp.exe 
;Optional
Parameters=

;Пути поиска библиотек ( в данном случае файлов *.ins) 
;Default included sourcemod\scripting\include 
;Delimiter is semicolon
;Optional
Include=..\smlib\scripting\include;

;Папка где расположен файл компилятора. В данном случае это папка C:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting 
;Можно указывать абсолютный путь. D:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting 
;Можно указывать путь относительно папки текущего проекта. ..\SOURCEMOD\addons\sourcemod\scripting 
;Если параметр не задан, то Compilator_Folder присваивается значение папка расположения SMcompiler.exe
;Optional
Compilator_Folder=..\SOURCEMOD\addons\sourcemod\scripting

;Plugin author
;Optional
Plugin_Author=
```
### Раздел [Server]
Параметры для отладки плагина на сервере 
```ini
;Parameters for debug plugin in server
[Server]

;Parameters for copy plugin files to Source Dedicated Server over SMB share or local 

;IP address or domain name of host to copy plugin files.
;If the Hostname parameter value is not set and the SRCDS_Folder parameter is not a link to a valid local disk, then copy process will not start.
;Optional
Hostname=

;Shared resource name. \\Hostname\Share must combine valid network path
;If the Share parameter value is not set and the SRCDS_Folder parameter is not a link to a valid local disk, then copy process will not start.
;Optional
Share=tmp

;Optional
Share_User=

;Optional
Share_Password=

;Path to local or remote folder of Source Dedicated Server game mod.
;For remote folder  \\Hostname\Share\SRCDS_Folder must combine valid network path 
;Example for local folder: d:\srcds\cstrike
;Example for remote folder: srcds\cstrike
;Optional
SRCDS_Folder=

;IP address or domain name of Source Dedicated Server.
;If the rcon_address parameter value is not set, then try use value of Hostname parameter.
;and
;the value of the SRCDS_Folder parameter is not set or the value of the SRCDS_Folder parameter is not a link to a valid local disk,
;then the program will stop.
;Optional
rcon_address=

;Port Source Dedicated Server
;Default:27015
;Optional
rcon_port=

rcon_password="password"
; Путь куда копировать скомпилированный плагин по протоколу SMB. Путь в формати URI. Это может быть локальный диск или  удаленный сервер
;path to folder in LAN or
SRCDS_Folder=\\server1\c$\srcds\game\addons\sourcemod\plugin
; Путь куда копировать скомпилированный плагин по протоколу FTP. Путь в формати URL.
SRCDS_FTP=ftp://server/game/addons/sourcemod/plugin
;Перезапусить srcds перед отладкой новой скомпилированной версии плугина
RestartServer=False
;Перезапусить карту на srcds  перед отладкой новой скомпилированной версии плугина
RestartMap=No



```