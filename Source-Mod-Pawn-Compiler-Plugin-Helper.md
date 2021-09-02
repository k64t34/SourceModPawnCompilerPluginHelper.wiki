# Source Mod Pawn Compiler Plugin Helper SMcompiler.exe

Source Mod Pawn Compiler Plugin Helper (далее Помощник) выполняет следующие функции: 
- Запускает компиляцию плагина;

- Копирует на сервер скомпилированный файл плагина и прочие файлы плагина (звуки, перевод фраз и т.п.) ;

- Перезапускает плагин на сервере и(или) TODO:перезапускает карту и(или) TODO:перезапускает сервер.

- TODO: Открывает лог работы сервера, лог ошибок SourceMod

- TODO: Позволяет отправлять команды на сервер

# Условия использования
Наличие папки с SourceMod. __Далее для примера используется папка__ ```C:\USERS\<UserName>\PROJECT\SOURCEMOD```

	1.	Скачать файл дистрибутива SourceMod sourcemod-1.10.0-gitXXXX-windows.zip с https://www.sourcemod.net/downloads.php?branch=stable.

	2.	Распаковать в какую-нибудь папку. Далее для примера используется папка C:\USERS\<UserName>\PROJECT\SOURCEMOD 

RU: Установка Helper
1.	Скачать SMcompiler.exe с https://github.com/k64t34/SourceModPawnCompilerPluginHelper/releases.
2.	Скопировать SMcompiler.exe и smcmphlp.ini в папку C:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting
3.	Отредактировать в файле smcmphlp.ini пути к папкам SourceMod, библиотекам;
    Адрес, логин, пароль к Source Dedicated Serverи т.п.  https://developer.valvesoftware.com/wiki/Source_Dedicated_Server:ru

RU: Исходные данные

1. Папка SourceMod. Далее для примера используется папка C:\USERS\<UserName>\PROJECT\SOURCEMOD
2. Папка с плагином. Далее для примера используется папка C:\USERS\<UserName>\PROJECT\<Your Plugins> 

В простейшем случае должно быть две папки:

C:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      └─ <Your Plugins>					  

	
3. Папки с библиотеками (при необходимости). Далее для примера используется папка с библиотекой SMLIB C:\USERS\<UserName>\PROJECT\smLIB и папка C:\USERS\<UserName>\PROJECT\smK64.
4. Source Mod Pawn Compiler Plugin Helper ( далее Помощник)
	Скачать SMcompiler.exe с https://github.com/k64t34/SourceModPawnCompilerPluginHelper/releases.
	Скопировать SMcompiler.exe и smcmphlp.ini в папку C:\USERS\<UserName>\PROJECT\SOURCEMOD\
	Отредактировать в файле smcmphlp.ini пути к папкам SourceMod, библиотекам, SRCDS Source Dedicated Serverи т.п.  https://developer.valvesoftware.com/wiki/Source_Dedicated_Server:ru
	
	C:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting		
	
В простейшем случае должно быть две папки:

C:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      ├─ <Your Plugins>					  
                      ├─ smLIB 
                      └─ smK64T					  
					  
В простейшем случае должно быть две папки:

C:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      ├─ <Your Plugins>					  
                      ├─ smLIB 
                      └─ smK64T					  
					  

0.Перед запуском SMcompiler.exe должена существовать папка SourceMod со всей файловой структурой.
Оптимально размещать файл SMcompiler.exe и smcmphlp.ini в папке ...\SOURCEMOD\addons\sourcemod\scripting
В дальнейшем описании для примера будем использовать папку D:\USERS\<UserName>\PROJECT внутри которой будут папки с проектами.

```sh

C:\USERS\<UserName>\PROJECT\SOURCEMOD
├───addons
│   ├───metamod
│   └───sourcemod
│       ├───bin
│       ├───configs
│       │   ├───geoip
│       │   └───sql-init-scripts
│       │       ├───mysql
│       │       └───sqlite
│       ├───data
│       ├───extensions
│       ├───gamedata
│       │   ├───core.games
│       │   ├───sdkhooks.games
│       │   ├───sdktools.games
│       │   └───sm-cstrike.games
│       ├───logs
│       ├───plugins
│       │   └───disabled
│       ├───scripting
│       │   ├───admin-flatfile
│       │   ├───adminmenu
│       │   ├───basebans
│       │   ├───basecomm
│       │   ├───basecommands
│       │   ├───basevotes
│       │   ├───funcommands
│       │   ├───funvotes
│       │   ├───include
│       │   ├───playercommands
│       │   └───testsuite
│       └───translations
│           ├───ar
│           :
│           └───zho
└───cfg
    └───sourcemod
```
При использовании библиотеки smK64t  также необходимо клонировать https://github.com/k64t34/smK64t.sourcemod с подмодулем smLib https://github.com/bcserv/smlib

В итоге должно быть три папки

D:\USERS\<UserName>\PROJECT
                      ├─ SOURCEMOD
                      ├─ SMK64T.SOURCEMOD 
                      └─ PLUGIN


1. Параметры коммандой строки SMcompiler.exe
SMcompiler.exe <path\plugin.sp>, где <path\plugin.sp> - имя файла с исходным кодом. 

2.Файловая структура проекта плагина или только один файл
1. Только один файл.т.е. в папке проекта используется только один файл в формате *.sp
2. Файловая структура проекта плагина имеет следующий формат:
```sh

D:\USERS\<UserName>\PROJECT\PLUGIN
 ├── GAMEMOD
 │   ├── ADDONS  
 │   │   ├── SOURCEMOD
 │   │       ├── [TRANSLATIONS]
 │   │       │     ├── [plugin.phrases.txt]
 │   │       │     ├── [RU]
 │   │       │     │    └── [plugin.phrases.txt]
 │   │       │     :
 │   │       └── SCRIPTING
 │   │             ├── [INCLUDE]
 │   │             │    ├───── [file1.inc]
 │   │             │    ├───── [file2.inc]
 │   │             │    :
 │   │             └─ plugin.sp #` исходный файл 
 │   ├── [CFG] 
 │   │    └── [SOURCEMOD] 
 │   │         └── [plugin.cfg]
 │   ├── [DOWNLOAD] 
 │   │    ├── [MAPS]
 │   │    ├── [MODELS]
 │   │    ├── [MATERIALS]
 │   │    ├── [RESOURCE]
 │   │    │   ├── [OVERVIEWS]
 │   │    │   : 
 │   │    ├── [SOUND]
 │   │    ├── [USER_CUSTOM]
 │   ├── [CUSTOM] 
 │        ├── [PLUGIN]
 │             ├── [MODELS]
 │             │    ├───── [plugin_model1.mdl]
 │             │    ├───── [plugin_model2.mdl]
 │             │    :
 │             ├── [MATERIALS]
 │             │    ├───── [plugin_material1.vmt]
 │             │    ├───── [plugin_material2.vmt]
 │             │    :
 │             ├── [VGUI]
 │             │    ├───── [plugin_ui_thing.res]
 │             └── [plugin.vpk] 	
 └── smcmphlp.ini                # `параметры компилятора`
 
 
 
```

3. Конфигурация работы помощника SMcompiler.exe
Файл smcmphlp.ini 

SMcompiler.exe сначала читает файл smcmphlp.ini из той же папки что и он сам, затем из корневой папки проекта плагин. 
Если в разных файлах smcmphlp.ini встречается один и тот же параметр с разными значениями, то параметр перезаписыватся из последнего прочитанного файла.

```sh

Описания параметров в файле smcmphlp.ini

Пути к файлам и папкам можно указывать как асболютный так и относительный.
Точкой отсчета относительного пути к файлу или папке явлется папка текущего проекта.
Пример указания асболютного пути: 
D:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting 
Пример указания относительного пути: 
..\SOURCEMOD\addons\sourcemod\scripting 

[Compiler]
;Файл компилятора плагинов для SourceMod. 
Compilator="spcomp.exe" 
;Параметры, передаваемы в коммандную строку компилятора плагина
Parameters=

;TODO:make descriptipn
Include=..\smk64t\scripting\include;..\smk64t\sourcemod-1.7.3-git5301\include;..\smk64t\smlib\scripting\include;

;Default included:
;sourcemod\scripting\include 

;TODO:make descriptipn
;smK64t\scripting\include
;smlib\scripting\include


;Папка где расположен файл компилятора. В данном случае это папка D:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting 
;Можно указывать абсолютный путь. D:\USERS\<UserName>\PROJECT\SOURCEMOD\addons\sourcemod\scripting 
;Можно указывать путь относительно папки текущего проекта. ..\SOURCEMOD\addons\sourcemod\scripting 
Compilator_Folder=..\SOURCEMOD\addons\sourcemod\scripting
;Указать автора плагина
Plugin_Author="Plugin_Author"

; Параметры для отладки плагина на сервере
[Server]
rcon_address=ip-address
rcon_port=port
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

---

##Changelog 
* Unreleased 
- fix rcon bug
* 1.0.5.3  
-  Autoclose app 
* 1.0.5.0  
 - Added.двойные кавычки в пути -D.  
* 1.0

Use hard datetime format in datetime.inc to prevent locale isses  like "Map_Elections" (╨Я╤В, 15.╨░╨┐╤А.2016 16:00:14) by KOM64T. 
Установлен жесткий формат даты и времени для избежания проблем с форматом локализации.

Add parameter MapReload. If MapReload=true, then server will _restart after plugin copy to server. 

В ini добавлен параметр MapReload. Если MapReload установить в true, то сервер будет перезагржен после копирования плагина на сервер.  

Add show plugin info after restart plugin in server.

* 0.3 1st Realese


##Plans

- [x] Удалять datetime.inc после компиляции
- [ ] Добавить в INI пункт сохранять или удалаять .err
- [ ] Добавить фильтр для исключения файлов для копирования на сервер
- [ ] Распозонвание простой структуры плагина
- [ ] need test  Наладить распознование абсолютных и относительных путей 
- [ ] Отображать как абсольные так и относительные пути
- [ ] Получать лог с сервера для слежения за плагинами 
- [ ] Добавить консоль сервера
- [x] При отсутствии действий в окне - закрыть через таймаут
- 


 
https://help.github.com/articles/basic-writing-and-formatting-syntax/
http://keepachangelog.com/ru/
Added для новых функций.
Changed для изменений в существующей функциональности.
Deprecated для функциональности, которая будет удалена в следующих версиях.
Removed для функциональности, которая удалена в этой версии.
Fixed для любых исправлений.
Security 

Usage: MySMcompiler <path\file.sp>

Edit with https://markdown-editor.andona.click/#pVnbbhvXFX2fr9iWDYRkRNKSkhZgFRZB0CQP8kvqPhkCOSJH4tgkh+CMbKd1BUl27ARK7Dpp0TRomjgPeaZoMaIulIF+wZlfyJd07X3mSo7oICUsiTPnnH2/rLP982cvSH3j76qBv69O1YUakb/rP5SvQ/wc+XtYwDe6YfbvNJ17XcO4SuqfaqBeYvks2HZKrSXjavbCMhayV1Z4JXvpLVnKXntbr2Uv/sYw1N/UoTqGRo8joUukvoOSY3WuRv5uxTDWnL7VIbvnbneo6bSdPrm2R2bH8kolbI4o+Afk74HysTrC41N/H/Z4RuoVE8MfrJyrC/8zefAfirEu1AnxF2yBRGpcgkR/V2dyjLmrkZrgzJ4apLYROIygyQC/z/lhiA3C6ALCyArV//t98I/UkMRJE/8xfJaTjSO46wA/DyHQSJ3kU/QN9V2Se3qNF2FGnHzCAmg1f0/qP9DnTI3xFoeuUOXNJdhO/QAip3weREj9hPVdyHHAYk9gpSfMBwcHeBqLNrlCwfX6TnerUMgTq3oKTrswwRhq5Aq2Z7btBi8NI4+BT22JZMu5+PasRvUa9B6zQFQv1NlGYlXwhBIcAxMWkyOCwD6QUQ2MWm05RUkNajUCtSS5BL1AoSxKhUJhZYoUXjGpFK3XCMcWSDPhTJOHoXjoXLyE55IRuU2bFbQmsN0+rH2SEK1Ey/wEAfzPOQioviMiaF6vJNzOOLcTylAx8cjBBEGjEM3gVqSdHc649JK62NmBkF+BBefXsYQk+54l4Wh4RnFAlKje6tdBaYWwcwjmnFcX2CAJoO23IpngP4KBkCMG29wwfv7Xj6T+DXLMeCxxO5QAm2hL7EHwsWTqKdJXpxtXNTDglN/XDCb4+lDMses/CziPNBH/k5iIFD8OsUWqF/nXm3WEYyFhrjkPhvpS3P1TSBlm59qAh1O2ZInemk7rqC4cEaTVOo5kx7nm+wU7T0cFu+o8yw5huMZKDP6fo4RPAQk5pUsy6H7RHkN9C93PA33m+OwrqX1DkWa0iKCRUnqIWE6YJ60OGyglNekCDN+yWVEZx/4jjgKuU7LwRHx7grRaKs3YZjIraJZlln/1SbYX+M4aTFaWM1cMRD2/mWhiQY9AIH1OkmaniJDrpaTF5z0Z6kVsdKneg7DT4du5Gku8xQV+zoPInGgFudmwDurhTXOjnofJi8WiEbR1SecXOHeALZyaMbpAieH034OCRbqFv+Em8aJne21rPdfyvF6lXLbum51e2yo1nE6ZFoIWP+R8v7LAHOfQEimP59CT80kROYbSFYU7fVA3/YfsHd3XOZ7n8V6/tbQe2upImoh2+Hi6QE+dWv5Vp+zmeoluiW0udHpQesN6aAuBfayfNG4UULsJPSBshebZWwKfbrIhFwwImbm7Z25ZBsuSudq2u3dcgJgZgnljjuSZpNyW0/fSnitGnpEmcB7nE8PePUFxZ4IkdV4xtDrzn8IqXF9EHOY+kobK0CWqP4N0VKsfYbZ9oXKQxDIIgEYMGahereNcleZg0NetvmYdPUhXv0iYWOkAtI6AEUN1od7zoOByELwM0cgiKxGW2SdSNhhEzFSpUYpZhXXLhudaci69idqPN8vTb/CuSulGqqFExIdtz9vU15D+Ey2xtBXJy6OscjQM4elAY6EEAM5XhBh/rrnOdr9h0Tu0abet2pbl1RpO17O6npt7I4y0Xqv3Rv53kd8vkSERAuKSD96/gVDQcEyK95C1gQtWuA4HryXaH0HeHGyHCkJ1tVfPZ4E5zYVRVbJHREmse8QzdQyRAOzGsYwh6AzPG0a9Xm95nbax2rTvUqNtuu47C6ZbbFlm0+ovVKXWr7aWqgLBIKL/3P+U+ayW8VKv9qpzInK13Ksaq2VQrzIvYXjbvGu6jb7d84TAtdzmdrfh2U43l6e/EF/D/goTy+7w/jSM7CaZHMjPAalhqr6UaayQiJ2xoFeB4kcabB9KJT8PzM+RMWV/5EzK/gLEEzdIqk+ZqhM4ekGSW/1DfDSeEi0SWCoKc55iuyjpFsXP5RIfSUKd6GsXk56JH+nmVK+r5xz9RaQBJ0EOoYQ9kKjEhg3i9xtGhXJ/mGjLpgI3vRq1TrPtpS9HxpVb67lyudc2G1bLaTdLtldevn79/tL16/kMMuinTALspAlX+Py7eOFZ973L6KDpxG1Vji1kkC4m20RF322PNAZDYvA7fYfTF5VT/s5QKNHJg+OoDdojcps51dUzguoXDALA94Axn/9UX7qZDEPAo2CmMgnmAeLSwwA0pNJfBgrDoD/xZfuxHBzpG5SuJ8f6Hsnt+PVGymfjmRk7pRuj2H/akoAPHXTupfXL15bnrK2sQ+CAQoWypTVCMjMblt5ObljJ2BBQSPXgr8OODusdR3icUdKHN2+spRMyDvIbSZDNKf6pIEldRKM+jiNMBAU3yu8JJ4REDvMo6h6auh5w++ULQtx+p6q/uH2ggy4EzbrM4uFQ378XpYDHioEeD1ZYGum36kue/EinG+tLkW66UbamZlUF1qRG0ONbLhxxXUO0fyEqrKKSx8VND2gWqsm5zWrZ6lSZTnBC0gT1llbtqX12lSdqOsb3g1sLiUGweaOqJ0Or5Y3qopAL1iNyej3aFjyWUjejwBOSYhdSAfcX065mSxUlrV7K7T5tTm2rlLPB4NISb4QTyDgypnnNTBxjD/nPdGtO+CgJz2ZHizLsGsv4a47Lakmr17I8Ew7aLndHrabNW6tl+iIe47F1dDtPJd8Pcp+UIuYfaBgquDEAkdEEh4epPBEZ6ZnMfkY9ZrPoGZq8DahCLEFyDKXCLgp1vhcmkhMw9ft23/XoQwEvRA/ojxYQXDN4wfLGH6ymno33NNaj96x2m88mn+cvpuLxFf86FHA5YMXPpDKOgzhl7wnUDYIOMj+guVLTA2NK0mnJZcc8AekX7TDSWPKVwI5hFLSAYAfBq4mukNGQN/DyGUrWY51iWVNyDVxGwTQGt0zRfc3a9Irvtu2trtUUqSASlE68+cjeannRC2hSmdI+/VwsVqbsU2HtG04bYNt2BemDalC50ZOLYaqE8wysEgK+87H02kKBwvPLifM8fJcav0vx50Hi+7Wl5ZUss3NdFxSUeW5n59pvd3YeyCwxLivJPEiVjMtKWQIGjRenRtGMKxaTw/uTqPUcT894p4fNQc7LECdG5rq0UtTe9AA4uGpEgFdGevz/CUJUKmWyhFylNZ4FICjQpFbdjtluV2+FhRd9SEMbF9hmy/Za2xsCbRLrye952sQdJCrRPbPv2tJBhGqSwXtO07ph9/tOP4JODbzqyKtS1/LKmpbXssi8Z7lOxyL3465n3i+2EJdtjk1EpdW0PaefxWDNvmtR7gMRubjZNu/iqtTMZypzeyOhhKaYj5X4w6UsIkFKt91IC9fZ9O6ZuJaZXdtsuCWnvyXvytHustUNlNMKUbQCW5HdJWfb6217xPagjbbTuONmcb/tFpsWFPOsTKWaZveOs2Xa5XifZrr1Z7vXY07OJjVNzyTPoY55xyLcHDfxAwH+9NFazPJ/